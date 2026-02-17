# Safety Second (s2nd)

Opinionated, minimal S3 folder sync.

> This spec describes **v0.1**. Features planned for future versions are listed in Section 19.

## 1. Goals

Safety Second is a simple, single-folder sync tool with:

- One local root: `~/s2nd` (parameterized in the engine, hardcoded in CLI for v0.1)
- One backend: Backblaze B2 (S3-compatible)
- No central database
- No server component
- Deterministic conflict behavior
- Manual recovery acceptable
- Data safety prioritized over automation

## 2. Non-Goals (v0.1)

- Realtime collaboration
- CRDTs or file merging
- Block-level delta sync
- Online-only placeholder files
- iOS client
- Arbitrary sync roots
- Multi-bucket support
- Selective sync (per-prefix filtering)
- Sharing (multi-user access to prefixes)
- Rename detection (renames are treated as delete + create)
- Multipart upload
- Symlinks, named pipes, sockets, or other special files
- Empty directory sync (S3 cannot represent empty directories)
- File permissions or ownership preservation (execute bits, ACLs, etc.)

## 3. Design Philosophy

1. **S3 metadata sidecars are the authoritative record of synced state.** They are the shared source of truth that all clients read and write. If a client's local view disagrees with S3 metadata, S3 wins (except during conflict, where both versions are preserved).
2. **Local state is a disposable cache.** The `state.json` file accelerates change detection but is never required for correctness. Deleting it causes a full rescan, not data loss.
3. **Never silently overwrite conflicting data.** If two versions of a file exist and the engine cannot determine a safe winner, both versions are preserved.
4. **Never depend on wall-clock time for correctness.** Timestamps are informational. Conflict detection uses content hashes and S3 ETags.
5. **Fail loudly if the environment is unsafe.** Lock contention, auth failures, and corrupted metadata halt the affected operation with a clear error. Fundamental environment failures (auth, locking, NTP) halt the entire sync cycle.
6. **Per-file resilience.** A problem with one file (hash mismatch, case collision, corrupted sidecar) does not prevent other files from syncing. Per-file errors are logged and produce problem markers, but the cycle continues. This is distinct from principle 5: environment failures are fatal; per-file failures are not.
7. **Excluded files are invisible.** The sync engine never uploads, downloads, or deletes excluded files. Exclusion means the engine pretends the file does not exist.

## 4. Practical Limits

| Constraint | Limit | Rationale |
|---|---|---|
| Max files per sync root | ~10,000 | Full metadata listing every cycle via `ListObjectsV2`. Feasible at 10K; painful at 100K. |
| Max single file size | 1 GiB (enforced) | Conservative v0.1 safety limit. Larger files are skipped with a problem marker. |
| Min single file size | 0 bytes | Empty files are valid. They have a hash and metadata like any other file. |
| Max path length | ~1,000 bytes (UTF-8) | S3 key limit is 1,024 bytes. The `files/` prefix consumes some of that. |
| Max filename component | 255 bytes | Common filesystem limit (macOS APFS, Linux ext4). |

In v0.1, the 1 GiB file-size limit is enforced. Other limits are design targets and may produce degraded performance or per-file errors if exceeded. The sync engine is designed for personal use: a few thousand files across 2-3 machines.

## 5. Local Layout

```
~/s2nd/
  .meta/
    config.json
    state.json
    status.json
    lock
    staging/
    logs/
      current.log
    problems/
  <user files>
```

The `.meta/` directory is always excluded from sync. The local filesystem scan skips `.meta/` unconditionally, regardless of the user's `exclude` configuration. Temp files created in `.meta/staging/` during downloads are invisible to the scan.

### 5.1 `.meta/config.json`

Client-local configuration. Not synced.

```json
{
  "version": 1,
  "bucket": "mybucket",
  "prefix": "s2nd",
  "endpoint": "https://s3.us-west-002.backblazeb2.com",
  "region": "us-west-002",
  "clientId": "adams-macbook",
  "syncIntervalSeconds": 60,
  "ntpServer": "pool.ntp.org",
  "tombstoneRetentionDays": 90,
  "exclude": [
    ".DS_Store",
    "*.tmp"
  ]
}
```

**Fields:**

- `version`: Schema version. Must be `1`.
- `bucket`: S3 bucket name.
- `prefix`: Key prefix for all objects. Allows multiple sync roots to share a bucket.
- `endpoint`: S3-compatible endpoint URL.
- `region`: S3 region.
- `clientId`: Human-readable identifier for this client (e.g., `adams-macbook`, `linux-desktop`). Used in conflict filenames, metadata, and the S3 advisory lock. Must be unique across all clients sharing a prefix.
- `syncIntervalSeconds`: Interval between sync cycles in daemon mode.
- `ntpServer`: NTP server hostname for clock-skew checks. Default: `pool.ntp.org`. Home users should keep the default; advanced users may point this to a local NTP server.
- `tombstoneRetentionDays`: How long tombstones are retained before `s2nd gc` may prune them. Default: `90`. See Section 13.
- `exclude`: List of glob patterns for files and directories to ignore. See below.

**Exclude pattern rules:**

Patterns follow a simplified glob dialect:

- `*` matches any characters within a single path component (does not cross `/`).
- `**` matches zero or more path components (crosses `/`).
- `?` matches exactly one character (not `/`).
- Patterns are matched against the path relative to the sync root.
- All matching is unanchored: `*.log` matches `foo.log` but not `a/b/foo.log`. Use `**/*.log` to match at any depth.
- A trailing `/` restricts the pattern to directories only.
- Negation patterns (e.g., `!important.log`) are not supported.
- The `.meta/` directory is always excluded implicitly. It cannot be un-excluded.

**Excluded files are never uploaded, downloaded, or deleted by the sync engine.** If a previously-synced file later matches an exclude pattern, it remains on disk and on S3 but is no longer touched by the engine. The `s2nd doctor` command detects these "orphaned excluded files" and reports them for manual cleanup (see Section 15).

### 5.2 `.meta/state.json`

Disposable per-file cache. Accelerates change detection by avoiding unnecessary hashing and remote comparisons.

**Important:** `state.json` is written atomically: contents are written to a temporary file in `.meta/`, fsynced, then renamed to `state.json`. This prevents corruption from crashes mid-write.

```json
{
  "version": 1,
  "lastSync": "2026-02-18T06:12:01Z",
  "gcEpoch": 12,
  "files": {
    "notes/todo.txt": {
      "localSize": 1234,
      "localMtimeNs": 1779423000000000000,
      "localHash": "sha256:abc123...",
      "remoteEtag": "\"d41d8cd98f00b204e9800998ecf8427e\""
    }
  }
}
```

**Per-file fields:**

- `localSize`, `localMtimeNs`: Filesystem fingerprint. `localMtimeNs` is the raw nanosecond mtime from `stat`, stored as an integer. If both match, the file is assumed unchanged and hashing is skipped.
- `localHash`: SHA-256 of local content at last sync.
- `remoteEtag`: S3 ETag of the **metadata sidecar** (`meta/<path>.json`), not the content object in `files/`. This is used to detect remote changes: if the sidecar's ETag has changed, another client has updated the file's metadata, and the engine must fetch and examine the sidecar. This works because any change to a file's content results in a new sidecar being written with an updated hash, which changes the sidecar's ETag.

**Top-level fields:**

- `gcEpoch`: Last observed remote garbage-collection epoch (see Sections 6 and 13). If the remote epoch increases, this client must run `s2nd reset` before syncing.

If `gcEpoch` is missing in local state (first run, older state format, or after `s2nd reset`), the next sync seeds it from remote `gc.json` and continues.

**If deleted or corrupted:** Full rescan of local filesystem and remote metadata. Every file is hashed and compared. No data is lost. Previously-deleted files may reappear locally (see Section 13).

### 5.3 `.meta/status.json`

Machine-readable status for UI integration. Written atomically (same strategy as `state.json`).

```json
{
  "version": 1,
  "state": "idle",
  "lastSync": "2026-02-18T06:12:01Z",
  "lastSyncDuration": 2.3,
  "files": {
    "uploaded": 2,
    "downloaded": 1,
    "conflicts": 1,
    "skipped": 0,
    "errors": 0
  }
}
```

- `state`: One of `idle`, `syncing`, `error`.

### 5.4 `.meta/logs/current.log`

JSONL format. One JSON object per line.

```json
{"ts": "2026-02-18T06:12:01Z", "level": "info", "event": "upload", "path": "notes/todo.txt"}
{"ts": "2026-02-18T06:12:03Z", "level": "error", "event": "hash_mismatch", "path": "photos/dog.jpg"}
```

**Rotation:** At the start of every sync cycle (both `s2nd sync` and `s2nd daemon`), the engine checks the date of `current.log`. If it was created on a previous calendar day (UTC), it is renamed to `YYYY-MM-DD.log` and a new `current.log` is created. Log files older than 7 days are deleted. Rotation is date-based, not size-based.

Logs are for observability only. They are never used for sync correctness.

### 5.5 `.meta/problems/`

Human-readable marker files for problems requiring manual attention:

- Case collisions
- Unicode normalization collisions
- Corrupted remote metadata
- Conflicts created
- Hash verification failures
- Unsupported file types encountered
- Orphaned excluded files (detected by `s2nd doctor`)

One file per problem, named after the affected path using **percent-encoding** (URL encoding) of the relative path, with a descriptive suffix.

Example: `notes/todo.txt` conflict becomes `.meta/problems/notes%2Ftodo.txt.conflict`

Percent-encoding is used because naive separator replacement (e.g., `/` to `--`) creates ambiguity when filenames contain the replacement characters.

These are never auto-deleted. The user removes them after resolving the issue.

### 5.6 Credentials

S3 credentials (access key ID and secret access key) are stored in the **OS keychain** as the primary mechanism.

**macOS:** Credentials are stored in the login keychain via the `security` CLI tool. `s2nd init` calls `security add-generic-password` with service name `s2nd` and account name equal to the `clientId`. Retrieval uses `security find-generic-password`.

**Linux:** Credentials are stored via `secret-tool` (libsecret / GNOME Keyring / KDE Wallet). `s2nd init` calls `secret-tool store` with attributes `service=s2nd` and `client=<clientId>`. Retrieval uses `secret-tool lookup`.

**Fallback (headless/CI):** If no keychain is available (detected by a failed store attempt during `s2nd init`), credentials are written to `.meta/credentials.json` with mode `0600`. The file contains:

```json
{
  "accessKeyId": "...",
  "secretAccessKey": "..."
}
```

The engine checks the keychain first, then falls back to `credentials.json`. Credentials are never synced, never logged, and never included in problem markers or status output.

## 6. Remote Layout (S3)

All S3 keys are prefixed with the configured `prefix` value. Examples below assume `prefix: "s2nd"`.

```
s2nd/
  lock.json                          # S3 advisory lock (see Section 10)
  gc.json                            # Tombstone GC epoch fence (see Section 13)
  files/<canonical-path>             # File content
  meta/<canonical-path>.json         # Per-file metadata sidecar
```

- `lock.json` is the S3 advisory lock. Only one client may hold it at a time.
- `gc.json` stores a monotonic integer epoch incremented by `s2nd gc` whenever any tombstones are pruned.
- `files/` contains raw file content, keyed by canonical (NFC-normalized, lowercase) path.
- `meta/` contains JSON metadata sidecars, one per file. These are the authoritative record of synced state.

There are no shared configuration objects in S3. All configuration is client-local.

## 7. Canonical Path Rules

S3 keys use **NFC-normalized, lowercase** canonical paths for consistent cross-platform lookup.

Local files **preserve their original case and Unicode form**. The original path is stored in the metadata sidecar's `path` field.

**Normalization pipeline:**

1. Compute the path relative to the sync root.
2. Normalize path separators to `/`.
3. Apply Unicode NFC normalization. This ensures that macOS (which uses NFD on APFS) and Linux (which stores raw bytes on ext4) produce identical canonical keys for visually identical filenames (e.g., `caf\u00e9` in NFC vs `cafe\u0301` in NFD).
4. Convert to lowercase.
5. The result is the canonical key used in `files/` and `meta/` prefixes.

**Collision detection:**

If two local files map to the same canonical key after NFC normalization and lowercasing (e.g., `README.md` and `Readme.md`, or `caf\u00e9` in NFC and `cafe\u0301` in NFD), this is a collision. The sync engine:

1. Skips all colliding files.
2. Writes a problem marker for each.
3. Continues syncing other files.

The user must resolve the collision (rename or delete all but one file) before these files will sync.

**Case-only renames** (e.g., `README.md` renamed to `Readme.md` locally) are a known limitation in v0.1. The content syncs correctly (same canonical key), but the case change may not propagate to other clients.

**Unsupported entries:**

If the sync engine encounters a symlink, named pipe, socket, device file, or other non-regular file, it:

1. Skips the entry.
2. Writes a problem marker.
3. Logs a warning.
4. Continues syncing other files.

Empty directories are silently ignored (S3 cannot represent them).

## 8. Metadata Sidecar Format

Each file has a JSON metadata sidecar at `meta/<canonical-path>.json`.

```json
{
  "version": 1,
  "path": "Notes/Todo.txt",
  "hash": "sha256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "size": 1234,
  "lastModifiedBy": "adams-macbook",
  "clientTime": "2026-02-18T06:12:01Z",
  "deleted": false,
  "deletedAt": null
}
```

**Fields:**

- `version`: Schema version. Must be `1`.
- `path`: Original-case relative path (before NFC normalization and lowercasing). Used when creating local files to preserve the author's intended casing and Unicode form.
- `hash`: `sha256:<hex>` content hash. Authoritative content fingerprint.
- `size`: File size in bytes.
- `lastModifiedBy`: `clientId` of the client that last modified this file. Informational. Used in conflict filenames.
- `clientTime`: Wall-clock time of the client when the metadata was written. **Informational only.** Never used for conflict resolution or ordering. May be inaccurate if the client's clock is skewed.
- `deleted`: Tombstone flag. When `true`, the file has been intentionally deleted. See Section 13.
- `deletedAt`: ISO 8601 timestamp of when the tombstone was written. `null` when `deleted` is `false`. Used by `s2nd gc` to determine tombstone age for expiry. This timestamp is informational and based on client wall-clock time; it does not affect sync correctness.

## 9. Clock Skew Check

Nothing in the sync protocol depends on wall-clock time for correctness. Timestamps in metadata (`clientTime`, `deletedAt`) and conflict filenames are informational only.

However, a grossly wrong clock makes logs, conflict filenames, and tombstone expiry calculations unreliable. As a safety measure, s2nd performs NTP-based clock checks against `config.json.ntpServer`:

- **`s2nd init`:** Performs an NTP check during setup. If skew exceeds 5 minutes, warns the user. Does not block initialization.
- **`s2nd sync`:** Performs an NTP check. If skew exceeds 5 minutes **or the NTP server is unreachable**, exits with error code 2. Rationale: if the client has network access for S3, it has network access for NTP. A failed NTP check indicates a network configuration problem that should be investigated.
- **`s2nd daemon`:** Performs an NTP check once at startup with the same rules as `s2nd sync`. If the check fails, the daemon refuses to start.
- **`s2nd doctor`:** Queries the configured NTP server via a single SNTP UDP packet. Reports the skew.

The default NTP server is `pool.ntp.org`. The check has a 5-second timeout.

## 10. S3 Advisory Lock

To prevent concurrent sync cycles from multiple clients writing to the same S3 prefix simultaneously, s2nd uses an advisory lock object in S3.

**Lock object:** `<prefix>/lock.json`

```json
{
  "clientId": "adams-macbook",
  "lockId": "4b4f9a9c-d6db-4a53-a2fc-c9d8fdaf8a40",
  "acquiredAt": "2026-02-18T06:12:01Z",
  "expiresAt": "2026-02-18T06:17:01Z"
}
```

**Protocol:**

1. **Check:** Before starting a sync cycle, the client attempts to GET `lock.json`.
2. **Acquire attempt:** If lock is absent or expired, client writes a new lock body with fresh random `lockId`, `acquiredAt`, and `expiresAt = acquiredAt + 5 minutes`.
3. **Verify ownership:** Client immediately re-GETs `lock.json` and proceeds only if `clientId` and `lockId` match its own write. Otherwise another client won the race; exit with error code 2.
4. **Held lock:** If lock is present and not expired and belongs to another client, exit with error code 2.
5. **Lease refresh:** During sync, if remaining lease is below 60 seconds, client updates `expiresAt` to now + 5 minutes (keeping same `clientId` and `lockId`).
6. **On sync completion (success or failure):** Client re-GETs lock and DELETEs only if `clientId` and `lockId` still match. If not, it must not delete.

**Design notes:**

- S3 does not provide atomic check-and-set for this object pattern; the re-GET ownership check and unique `lockId` turn races into safe lock-acquire failures.
- The 5-minute expiry is deliberately generous. A sync cycle at personal scale should complete in seconds. The expiry exists only to recover from crashed clients.
- The lock is per-prefix, not per-bucket. Multiple sync roots sharing a bucket use independent locks.
- The S3 advisory lock is for **cross-client** coordination. The local file lock (Section 11) is for **same-machine** coordination. Both are required.

## 11. Single Instance Enforcement (Local)

s2nd must never run concurrently on the same sync root on the same machine.

**Implementation:**

- Lock file: `~/s2nd/.meta/lock`
- On start: attempt an exclusive OS-level file lock (`flock` / `fcntl`).
- If the lock is held: exit immediately with error code 2.
- On crash: the OS releases the lock automatically.

No concurrent sync cycles are allowed. The daemon loop acquires the lock once at startup and holds it for the process lifetime.

## 12. Sync Algorithm

### 12.1 Overview

Each sync cycle runs these steps in order:

1. **Safety gates:** Acquire local lock. Verify NTP clock skew (see Section 9). Verify S3 connectivity and auth. Acquire S3 advisory lock (see Section 10).
2. **Local scan:** Walk the filesystem (excluding `.meta/`). Compute fingerprints.
3. **Remote listing:** `ListObjectsV2` on the `meta/` prefix. Fetch metadata sidecars.
4. **GC epoch fence:** Read `gc.json` epoch (treat missing `gc.json` as epoch `0`). If local `state.json` exists and remote epoch is greater than local `state.json.gcEpoch`, abort sync with error code 2 and instruct user to run `s2nd reset`. If local state is missing/reset, seed `gcEpoch` from remote and continue.
5. **Reconcile:** Compare local and remote state. Classify each file into an action.
6. **Apply:** Execute uploads, downloads, tombstones, and conflict copies.
7. **Persist:** Update `state.json` and `status.json` (atomic writes), including the latest observed `gcEpoch`.
8. **Release:** Conditionally release S3 advisory lock (Section 10, step 6).

### 12.2 Change Detection

Change detection uses two independent signals:

**Local change:** The file's current `(size, mtimeNs)` differs from `state.json`'s cached `(localSize, localMtimeNs)`. If the fingerprint differs, the file is hashed. If the hash differs from `state.json`'s `localHash`, the file has changed locally.

**Remote change:** The S3 ETag of `meta/<path>.json` differs from `state.json`'s cached `remoteEtag`. If the ETag differs, the metadata sidecar is fetched and its contents examined.

**After a state reset** (state.json missing or empty): every local file is hashed, every remote metadata sidecar is fetched. The engine has no prior knowledge, so it compares content hashes directly. See Section 12.3 for how each case is handled.

### 12.3 Reconciliation Cases

For each file known locally or remotely, classify into one of these cases:

**A. Local only** (file exists locally, no remote metadata)

New local file. Upload.

1. Open the local file and stream its content, computing the SHA-256 hash incrementally during the same read pass.
2. If file size exceeds 1 GiB, skip this file (no upload), write problem marker, and log a warning (`file_too_large`).
3. PUT the streamed content to `files/<canonical-path>`. The hash reflects exactly the bytes uploaded. If the file is modified on disk during the read, the uploaded content may be a torn read, but the hash will be consistent with whatever bytes were actually sent.
4. PUT metadata sidecar to `meta/<canonical-path>.json` with the computed hash.
5. Content is PUT first so that no client ever sees metadata pointing to nonexistent content.
6. On the next sync cycle, if the local file was modified during upload, the mtime fingerprint will differ from `state.json`, triggering a re-upload with the correct content.

**B. Remote only, not tombstoned** (metadata exists remotely, no local file)

Two sub-cases:

- **Prior local state exists for this file:** The file was previously synced and has since been deleted locally. This is a local delete. Write a tombstone (see Section 13).
- **No prior local state:** This is either a new remote file or a state reset. Download.
  1. If metadata `size` exceeds 1 GiB, skip this file (no download), write problem marker, and log a warning (`file_too_large`).
  2. Download content to a temp file in `.meta/staging/`. (This directory is inside `.meta/` and therefore excluded from local scanning.)
  3. Verify SHA-256 matches metadata's `hash` field.
  4. If hash matches: atomic rename to final path (using the `path` field from metadata for original case).
  5. If hash does not match: skip this file, write a problem marker, log an error. The file will be retried on the next cycle (the content PUT and metadata PUT may have been non-atomic; see Section 12.4).

**C. Remote tombstoned** (metadata has `deleted: true`)

Two sub-cases:

- **Local file unchanged** (hash matches `state.json`'s `localHash`, or no local file exists): Delete the local file if it exists. No further action.
- **Local file changed** (hash differs from what was last synced): Conflict. The local version is preserved as a conflict copy (see Section 14). The tombstone stands.

**D. Both exist, content matches** (local hash equals remote metadata hash)

No action. Update `state.json` cache.

**E. Both exist, content differs**

Three sub-cases determined by change detection:

| Local changed? | Remote changed? | Action |
|---|---|---|
| Yes | No | Upload (same as Case A steps). |
| No | Yes | Download (same as Case B steps). |
| Yes | Yes | Conflict (see Section 14). |

"Changed" means: the current hash differs from the hash recorded in `state.json` at last sync. After a state reset, if the local hash and remote metadata hash differ, both sides are considered changed, and this is a **conflict**. This is the safe default: preserve both versions and let the user sort it out.

### 12.4 Crash Recovery

**Crash during upload** (content PUT succeeded, metadata PUT did not):

- Remote `files/<path>` has new content, but `meta/<path>.json` still has old metadata (or doesn't exist).
- On next sync: the local file still exists, is unchanged. The engine sees it as "local changed, remote unchanged" and re-uploads. The content PUT is idempotent (same bytes overwritten). The metadata PUT completes. No data loss.
- Other clients may temporarily see a hash mismatch when downloading (content is newer than metadata). They skip the file and retry next cycle.

**Crash during download** (temp file written, rename did not happen):

- The temp file is left in `.meta/staging/`. On next sync, the file still appears as "remote only" and the download is retried. Stale temp files are cleaned up by `s2nd doctor --fix`.

**Crash during tombstone write:**

- The local file was already deleted. The tombstone metadata was not written. On next sync: the file is still "local file missing, remote exists, prior state exists." The tombstone write is retried.

**Crash with S3 advisory lock held:**

- The lock has an `expiresAt` timestamp. After expiry, the next client to sync will detect the stale lock, overwrite it, and proceed. See Section 10.

In all crash cases, the next sync cycle self-heals. No manual intervention required.

### 12.5 Per-file State Machine (Normative)

This table defines per-file actions. Implementations must produce equivalent outcomes.

| State | Predicate | Action | Next state |
|---|---|---|---|
| `LOCAL_ONLY` | local exists, no remote sidecar | Upload content, then sidecar | `IN_SYNC` |
| `REMOTE_ONLY_NEW` | remote sidecar exists, local missing, no prior local state | Download + verify hash | `IN_SYNC` |
| `REMOTE_ONLY_DELETED` | remote sidecar exists, local missing, prior local state | Write tombstone (local delete intent) | `TOMBSTONED` |
| `REMOTE_TOMBSTONED_UNCHANGED` | remote `deleted=true`, local missing OR local hash == prior local hash | Delete local if present | `TOMBSTONED` |
| `REMOTE_TOMBSTONED_CHANGED` | remote `deleted=true`, local exists, local hash != prior local hash | Create conflict copy; keep tombstone authoritative | `CONFLICT_LOCAL_PRESERVED` |
| `BOTH_MATCH` | local hash == remote hash | No-op; refresh cache | `IN_SYNC` |
| `LOCAL_CHANGED_ONLY` | local hash != prior hash, remote unchanged | Upload content, then sidecar | `IN_SYNC` |
| `REMOTE_CHANGED_ONLY` | local unchanged, remote sidecar changed | Download + verify hash | `IN_SYNC` |
| `BOTH_CHANGED` | local changed and remote changed | Conflict workflow (Section 14) | `CONFLICT_LOCAL_PRESERVED` |
| `TOO_LARGE` | local or remote size > 1 GiB | Skip + problem marker + warning | `SKIPPED_ERROR` |

## 13. Deletes

Deletes are detected by the sync engine when a file that was previously tracked in `state.json` is no longer present on the local filesystem. Users delete files with normal OS tools (`rm`, Finder, etc.).

### Local Delete

1. The sync engine notices a file in `state.json` is missing from the local filesystem.
2. The metadata sidecar is updated first: `deleted: true`, `deletedAt: <current ISO 8601 time>`, `lastModifiedBy: <clientId>`.
3. The content object in `files/` is deleted from S3.
4. If content deletion fails, tombstone metadata remains authoritative; the content object is treated as orphanable and may be cleaned by `s2nd doctor --fix`.

### Remote Delete (Tombstone Received)

1. The sync engine sees `deleted: true` in a remote metadata sidecar.
2. If the local file is unchanged (hash matches last known): delete the local file.
3. If the local file has been modified since last sync: conflict. Preserve the local version as a conflict copy.
4. If the local file doesn't exist: no action needed.

### The State Reset Problem

**After `state.json` is deleted or reset**, the sync engine has no record of previously-known files. It cannot distinguish "user deleted this file" from "user has never seen this file."

**The rule:** If a file exists remotely (non-tombstoned) and does not exist locally, and there is no prior local state for it, **always download it.**

This means: after a state reset, previously-deleted files will reappear locally. The user deletes them again, and this time `state.json` is intact, so the tombstone is written correctly. This is an intentional trade-off: data preservation over convenience.

### Tombstone Lifecycle

Tombstones expire after `tombstoneRetentionDays` (default: 90 days, configurable in `config.json`). The `s2nd gc` command prunes expired tombstones by deleting their metadata sidecars from S3.

To make expiry explicit and deterministic for dormant clients, `s2nd gc` also maintains a remote GC epoch fence:

- `gc.json` contains `{ "epoch": <non-negative integer> }`.
- If `gc.json` does not exist, its effective epoch is `0`.
- If `s2nd gc` prunes one or more tombstones in a run, it increments `epoch` by 1.
- If no tombstones are pruned, `epoch` is unchanged.
- Each successful `s2nd sync` stores the observed epoch in `state.json.gcEpoch`.
- At sync start, if remote epoch > local `gcEpoch` (and local state exists), `s2nd sync` fails with error code 2 and instructs the user to run `s2nd reset`.

**Expiry rationale:** At personal-use scale, 90 days is long enough for any active client to learn about a delete. A client that has been offline for longer than the retention period must run `s2nd reset` before syncing. After reset, it performs a full rescan: files that exist only remotely are downloaded, and the user can re-delete any that were supposed to be gone.

**Impact of expiry on dormant clients:** If a tombstone is garbage-collected while a client is offline, the GC epoch increases. On next sync, that client fails fast and must run `s2nd reset` before any reconciliation. This prevents ambiguous interpretation of missing sidecars.

The `s2nd gc` command is manual. It is never run automatically. The user or a cron job invokes it.

## 14. Conflict Handling

When conflicting changes are detected, s2nd **never overwrites either version**. Instead:

1. The remote version wins the canonical path (it is downloaded or left in place).
2. The local version is renamed to a conflict copy:

```
<filename> (conflict <clientId> <YYYY-MM-DD>).<ext>
```

Example: `notes/todo.txt` becomes `notes/todo (conflict adams-macbook 2026-02-18).txt`

3. The conflict copy is a normal file. It will be uploaded to S3 on the next sync cycle as a new file.
4. A problem marker is written to `.meta/problems/`.

The date in the conflict filename is derived from the client's wall-clock time and is **informational only**. It helps the user identify when the conflict occurred but is not used by the sync engine for any decision-making. If the client's clock is wrong, the date will be wrong, but sync correctness is unaffected.

The user resolves conflicts manually: keep one version, merge them, or delete the unwanted copy.

If a conflict copy filename already exists (e.g., two conflicts on the same day), a numeric suffix is appended: `todo (conflict adams-macbook 2026-02-18 2).txt`.

## 15. CLI

### Commands

| Command | Description |
|---|---|
| `s2nd init` | Initialize a sync root. Creates `~/s2nd/.meta/` and `config.json`. Prompts for bucket, endpoint, and credentials (stored in OS keychain). Verifies S3 connectivity. Warns if NTP skew exceeds 5 minutes. |
| `s2nd sync` | Run one sync cycle. Exits with error if NTP check fails (skew > 5 min or NTP unreachable) or if remote `gcEpoch` is newer than local state (requires `s2nd reset`). |
| `s2nd daemon` | Run continuous sync loop at the configured interval. Refuses to start if NTP check fails. |
| `s2nd status` | Print human-readable summary from `status.json`. |
| `s2nd logs` | Print recent log entries in human-readable format. |
| `s2nd doctor` | Run diagnostics: check S3 connectivity, NTP clock skew, orphaned temp files in `.meta/staging/`, problem markers, orphaned content objects (content exists but no sidecar), sidecar-content hash mismatches, excluded files with prior remote metadata. Report-only by default. |
| `s2nd doctor --fix` | Run diagnostics and automatically repair what can be safely fixed: delete orphaned temp files, delete orphaned content objects. Problems that cannot be reliably auto-fixed (corrupted sidecars, hash mismatches, excluded-file orphans) are reported for manual resolution. |
| `s2nd gc` | Prune expired tombstones (metadata sidecars with `deleted: true` and `deletedAt` older than `tombstoneRetentionDays`). If any tombstones are pruned, increment remote `gcEpoch` in `gc.json`. |
| `s2nd reset` | Delete `state.json` and force a full rescan on next sync. Does not delete user files. The next sync seeds `gcEpoch` from remote. |

### Exit Codes

| Code | Meaning |
|---|---|
| 0 | Clean sync (no warnings, no errors). |
| 1 | Completed with warnings (conflicts created, files skipped). |
| 2 | Hard failure (lock held, auth failure, NTP check failed, `gcEpoch` fence triggered, unrecoverable error). |

## 16. Safety Rules

1. Never overwrite conflicting content. Both versions are always preserved.
2. Never use wall-clock time for conflict resolution. Hashes and ETags only.
3. Never run two sync cycles concurrently on the same prefix (enforced by local file lock and S3 advisory lock).
4. Never depend on local state for correctness. `state.json` is a performance optimization, not a source of truth.
5. All information required for correct syncing must exist in S3 metadata sidecars.
6. Never silently skip errors. Every skipped file gets a problem marker and a log entry.
7. Excluded files are never uploaded, downloaded, or deleted by the engine.
8. All local JSON files (`state.json`, `status.json`) are written atomically (write to temp file, fsync, rename).

## 17. Recovery Model

| Scenario | Behavior |
|---|---|
| `state.json` deleted | Full rescan. All files compared by hash. Remote-only files downloaded. Previously-deleted files may reappear. No data loss. |
| `state.json` corrupted | Treated as deleted. Same as above. |
| Logs deleted or corrupted | Delete and recreate. No impact on sync correctness. |
| Remote metadata sidecar corrupted (invalid JSON) | Skip that file. Write problem marker. Other files continue syncing. |
| Remote metadata sidecar missing (but content exists) | Content is orphaned. `s2nd doctor` detects this. `s2nd doctor --fix` deletes the orphaned content object. |
| Local file modified during sync | The uploaded content reflects a single read pass (stream-and-hash). The hash matches the uploaded bytes. On the next cycle, mtime fingerprint change (`mtimeNs`) is detected and the file is re-uploaded with current content. |
| Network failure mid-cycle | Partial progress is lost. `state.json` is only updated for files that completed successfully. S3 advisory lock expires after 5 minutes. Next cycle retries everything that didn't finish. |
| S3 advisory lock stuck (client crashed) | Lock expires after 5 minutes. Next client to sync detects the stale lock, overwrites it, and proceeds normally. |
| Previously-synced file now excluded | The engine ignores the file. `s2nd doctor` reports it as an orphaned excluded file. The user can remove it manually or un-exclude it. |
| Client offline longer than tombstone retention | `s2nd gc` may have advanced `gcEpoch`. Sync fails fast and requires `s2nd reset` before syncing. |

## 18. Scenarios

These scenarios document expected behavior for edge cases.

### 18.1 First Sync (Empty Local)

Client A runs `s2nd init` then `s2nd sync` with an empty `~/s2nd/` and populated remote.

1. `state.json` is empty (no prior state).
2. Remote has files. Local doesn't.
3. All remote files are Case B (remote only, no prior state). They are downloaded.
4. No tombstones are created. No deletes happen.

### 18.2 Second Client Bootstrap

Client B joins after Client A has been syncing. Client B runs `s2nd init` pointing at the same bucket/prefix.

Same as 18.1. Client B downloads everything. Its `state.json` is populated from scratch.

### 18.3 State Reset

Client A deletes `.meta/state.json` (or runs `s2nd reset`).

1. Next sync does a full rescan.
2. Files that exist both locally and remotely: compared by hash. If hashes match, no action. If they differ, treated as conflict (both sides "changed" since there's no baseline).
3. Files that exist only remotely: downloaded (not treated as local deletes).
4. Files that exist only locally: uploaded.
5. Remote tombstones: applied normally (local files deleted if present).

### 18.4 Concurrent Edits

Client A edits `todo.txt` offline. Client B edits `todo.txt` offline. Client A syncs first.

1. Client A acquires S3 advisory lock. Uploads new content and metadata. Remote ETag changes. Releases lock.
2. Client B syncs. Acquires lock. Local hash differs from `state.json`. Remote ETag differs from `state.json`. Both changed. Conflict.
3. Client B's version is saved as `todo (conflict bobs-laptop 2026-02-18).txt`. Remote version is downloaded. Lock released.

### 18.5 Delete vs Edit

Client A deletes `todo.txt`. Client B edits `todo.txt`. Client A syncs first.

1. Client A writes tombstone (`deleted: true`), deletes content from `files/`.
2. Client B syncs. Sees tombstone. Local file has changed since last sync. Conflict.
3. Client B's edited version is preserved as a conflict copy. The file is not deleted locally.

### 18.6 Crash During Upload

Client A is uploading `big-file.pdf`. Content PUT succeeds. Process crashes before metadata PUT.

1. `files/big-file.pdf` has new content. `meta/big-file.pdf.json` has old metadata (or doesn't exist). S3 advisory lock is held but will expire.
2. **If Client A recovers first:** Client A restarts, syncs. Detects local file unchanged, remote metadata unchanged (from A's perspective). Re-uploads content (idempotent, same bytes) and metadata. Both complete.
3. **If Client B syncs first (after lock expiry):** Client B sees stale lock, overwrites it. Old metadata hash doesn't match downloaded content. Hash verification fails. Client B skips the file and writes a problem marker.
4. Once Client A completes a successful sync, the metadata is consistent. Client B's next sync succeeds. Problem marker can be cleaned up manually.

### 18.7 Case Collision

User creates both `README.md` and `readme.md` on a Linux client.

1. Both map to canonical key `readme.md` (after NFC normalization and lowercasing).
2. Sync engine detects the collision before uploading either file.
3. Both files are skipped. Problem marker created for each.
4. User renames or deletes one file. Next sync proceeds normally.

### 18.8 Tombstone Expiry

Client A and Client B have been syncing. Client C has been offline for 100 days.

1. Client A deletes `old-notes.txt`. Tombstone written with `deletedAt`. Content deleted from `files/`.
2. Client B syncs within 90 days. Sees tombstone. Deletes local copy.
3. User runs `s2nd gc` on Client A. Tombstone is 100 days old, exceeds `tombstoneRetentionDays` (90). Sidecar is deleted and `gcEpoch` is incremented.
4. Client C comes online, runs `s2nd sync`. Fails because remote `gcEpoch` is newer than local `state.json.gcEpoch`. Client C must run `s2nd reset` first.
5. After reset, Client C does a full rescan. `old-notes.txt` has no remote metadata and no local file. Nothing happens. (If Client C still had a local copy, it would be re-uploaded as a new file.)

## 19. Future Enhancements (Non-breaking)

These enhancements are compatible with the current architecture. None require breaking changes to the metadata format or sync protocol.

- **File permission preservation:** Store `mode` (at minimum, the execute bit) in the metadata sidecar. Apply on download. Requires a sidecar schema version bump.
- **Append-only remote change log:** A single object listing recent changes, so clients can check for updates without listing all metadata. Reduces API calls for large file sets.
- **Optional SQLite state cache:** Replace `state.json` with SQLite for faster lookups at scale. Still disposable.
- **Menu bar UI wrapper:** macOS/Linux tray app reading `status.json`.
- **System service integration:** `systemd` / `launchd` unit generation.
- **Bandwidth throttling:** Rate-limit uploads/downloads.
- **Encryption layer:** Client-side encryption before upload.
- **Selective sync:** Per-client prefix filtering. Clients subscribe to a subset of prefixes within the bucket. Requires only config changes; the sync algorithm is prefix-agnostic.
- **Sharing:** Scoped B2 application keys grant another user access to a specific prefix. Their client syncs only that prefix. No protocol changes needed; sharing is an access-control concern, not a sync-protocol concern.
- **Rename detection:** Hash-based detection of renames to avoid re-uploading identical content under a new key.
- **Resumable uploads/downloads:** Multipart upload for large files; range-based GET for interrupted downloads.

## 20. Summary

Safety Second is:

- **Minimal:** One folder, one bucket, one prefix. No database, no server.
- **Opinionated:** NFC-normalized lowercase keys, expiring tombstones, hash-based conflict detection.
- **Deterministic:** Same inputs always produce the same sync decisions.
- **Data-preserving:** Conflicts create copies. Deletes create tombstones. Nothing is silently lost.
- **Recoverable:** Delete local state and rescan. The worst case is re-downloading files.
- **Coordinated:** S3 advisory lock prevents concurrent writes. Local file lock prevents concurrent instances.
- **Cron-friendly:** `s2nd sync` is a single-shot command with meaningful exit codes.
- **S3-native:** All shared state lives in S3. No proprietary protocols.

It is not magic. It is safe enough.

## 21. Implementation Checklist (v0.1)

This section is a build-time checklist mapping normative rules to concrete implementation points. Use it as the acceptance gate before shipping v0.1.

| Normative requirement | Spec source | Implement in | Verify with |
|---|---|---|---|
| Acquire local single-instance lock before any sync work | Section 11, Section 12.1 step 1 | `syncCycle()` preflight: `acquireLocalLock(root/.meta/lock)` | Start two `s2nd sync` processes on one root; second exits code 2 |
| Enforce NTP gate before sync and daemon start | Section 9 | `runClockCheck(config.ntpServer, timeout=5s)` in `sync` and daemon startup | Mock skew > 5 min and NTP timeout; both fail code 2 |
| Acquire S3 advisory lock with ownership verification | Section 10 | `acquireRemoteLock(prefix/lock.json, clientId, lockId)` with write + re-GET check | Simulated concurrent lock acquisition; only one proceeds |
| Refresh advisory lock lease during long cycles | Section 10 step 5 | Background ticker or periodic check in apply loop (`expiresAt` extension) | Forced long sync > 5 min keeps lock valid |
| Release advisory lock only if still owned | Section 10 step 6 | `releaseRemoteLockIfOwned(clientId, lockId)` | Simulate stale takeover; original client does not delete new owner's lock |
| Read GC epoch fence and fail fast on newer remote epoch | Section 12.1 step 4, Section 13 | `checkGcEpoch(prefix/gc.json, state.gcEpoch)` | Remote epoch incremented; sync fails code 2 with reset message |
| Seed `gcEpoch` when local state missing/reset | Section 5.2, Section 12.1 step 4 | State bootstrap path in `loadOrInitState()` | `s2nd reset` then sync on nonzero remote epoch succeeds and stores epoch |
| Walk local files excluding `.meta/` unconditionally | Section 5, Section 12.1 step 2 | `scanLocalTree()` with hardcoded `.meta` exclusion | Place files in `.meta/`; ensure never considered for actions |
| Detect canonical path collisions and skip colliding entries | Section 7 | `canonicalizePath()` + collision map before reconcile | Create `README.md` + `readme.md`; both skipped with markers |
| Reject unsupported file types (symlink, pipe, socket, etc.) | Section 7 | File-type filter in scanner (`regular file` only) | Symlink present; skipped + warning + problem marker |
| Enforce max file size (1 GiB) as per-file skip | Section 4, Section 12.3, Section 12.5 | Size guard in upload/download planners | 1 GiB+ local/remote files skipped with `file_too_large` marker |
| Perform remote metadata listing from `meta/` prefix each cycle | Section 12.1 step 3 | `listRemoteSidecars(prefix/meta/)` + sidecar fetch path | Remote-only files discovered and reconciled |
| Use `(localSize, localMtimeNs)` fingerprint before hashing | Section 5.2, Section 12.2 | `detectLocalChange(file, stateEntry)` | Stable files avoid rehash; modified mtimeNs triggers hash |
| Detect remote changes via sidecar ETag delta | Section 5.2, Section 12.2 | Compare stored `remoteEtag` vs listed ETag | Remote sidecar update triggers fetch/reconcile |
| Upload order: content first, sidecar second | Section 12.3 Case A | `applyUpload()` writes `files/` then `meta/` | Crash after content PUT causes retry behavior in next cycle |
| Download with temp file + hash verify + atomic rename | Section 12.3 Case B | `applyDownload()` via `.meta/staging/` and atomic move | Inject hash mismatch; file skipped, marker written |
| Local delete order: tombstone first, content delete second | Section 13 Local Delete | `applyLocalDelete()` writes sidecar then deletes content | Fail content delete; tombstone persists and sync remains correct |
| Apply tombstones without data loss, conflict on local edits | Section 12.3 Case C, Section 13 | `applyRemoteTombstone()` | Edited local file + remote tombstone creates conflict copy |
| Resolve content divergence via local/remote changed matrix | Section 12.3 Case E, Section 12.5 | `reconcileEntry()` decision table implementation | Unit tests for all matrix combinations |
| Never overwrite conflicts; create deterministic conflict copy | Section 14 | `createConflictCopy(path, clientId, date, suffix)` | Repeated conflicts create `(... 2)` suffix and preserve both versions |
| Write problem markers for every skipped/error file | Section 5.5, Section 16 rule 6 | `recordProblem(path, reason)` in all per-file failure paths | Fault injection confirms marker + log per skipped file |
| Atomically write `state.json` and `status.json` | Section 5.2, Section 5.3, Section 16 rule 8 | `atomicWriteJson(temp+fsync+rename)` | Crash during write never leaves partial JSON |
| Rotate logs daily (UTC), retain 7 days | Section 5.4 | `rotateLogsIfNeeded()` at cycle start | Simulate date change and retention cleanup |
| Keep per-file errors non-fatal; keep environment failures fatal | Section 3 principles 5 and 6 | Error classifier in sync loop | One bad file still syncs others; auth/NTP/lock aborts cycle |
| Implement `doctor` checks and safe `--fix` scope | Section 15 | `doctorRun(reportOnly|fix)` | `--fix` removes temp/orphan content only; others report-only |
| Implement `gc` pruning + epoch increment only when pruning occurs | Section 13, Section 15 | `gcRun()` updates `gc.json` conditionally | No-prune run leaves epoch unchanged; prune run increments |
| Honor CLI exit-code contract | Section 15 Exit Codes | Top-level command error mapping | Integration tests for clean(0), warnings(1), hard-fail(2) |

**Recommended project layout (non-normative):**

- `internal/sync/preflight.*`: local lock, NTP, S3 auth, remote lock, gcEpoch gate.
- `internal/sync/scan.*`: filesystem walk, canonicalization, collision detection, unsupported-type filtering.
- `internal/sync/reconcile.*`: decision matrix (`LOCAL_ONLY`, `BOTH_CHANGED`, etc.).
- `internal/sync/apply.*`: upload/download/tombstone/conflict operations.
- `internal/state/store.*`: state/status models and atomic persistence.
- `internal/remote/s3.*`: list/get/put/delete wrappers for `files/`, `meta/`, `lock.json`, `gc.json`.
- `internal/doctor/*` and `internal/gc/*`: maintenance commands.

Ship gate: do not mark v0.1 complete until every checklist row has at least one automated test (unit or integration) and one manual smoke test.
