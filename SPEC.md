# Safety Second (s2nd)

Opinionated, minimal S3 folder sync.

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
- Multipart upload (files > 5 GB)
- Symlinks, named pipes, sockets, or other special files
- Empty directory sync (S3 cannot represent empty directories)

## 3. Design Philosophy

1. **S3 metadata sidecars are the authoritative record of synced state.** They are the shared source of truth that all clients read and write. If a client's local view disagrees with S3 metadata, S3 wins (except during conflict, where both versions are preserved).
2. **Local state is a disposable cache.** The `state.json` file accelerates change detection but is never required for correctness. Deleting it causes a full rescan, not data loss.
3. **Never silently overwrite conflicting data.** If two versions of a file exist and the engine cannot determine a safe winner, both versions are preserved.
4. **Never depend on wall-clock time for correctness.** Timestamps are informational. Conflict detection uses content hashes and S3 ETags.
5. **Fail loudly if the environment is unsafe.** Lock contention, auth failures, and corrupted metadata halt the affected operation with a clear error.
6. **Per-file resilience.** A problem with one file should not prevent other files from syncing. Only fundamental environment failures (auth, lock) halt the entire cycle.

## 4. Practical Limits

| Constraint | Limit | Rationale |
|---|---|---|
| Max files per sync root | ~10,000 | Full metadata listing every cycle via `ListObjectsV2`. Feasible at 10K; painful at 100K. |
| Max single file size | 5 GB | S3 single-PUT limit. Multipart upload is a non-goal for v0.1. |
| Min single file size | 0 bytes | Empty files are valid. They have a hash and metadata like any other file. |
| Max path length | ~1,000 bytes (UTF-8) | S3 key limit is 1,024 bytes. The `files/` prefix consumes some of that. |
| Max filename component | 255 bytes | Common filesystem limit (macOS APFS, Linux ext4). |

These limits are not enforced in code for v0.1 but define the design target. The sync engine is designed for personal use: a few thousand files across 2-3 machines.

## 5. Local Layout

```
~/s2nd/
  .meta/
    config.json
    state.json
    status.json
    lock
    logs/
      current.log
    problems/
  <user files>
```

### 5.1 `.meta/config.json`

Client-local configuration. Not synced.

```json
{
  "bucket": "mybucket",
  "prefix": "s2nd",
  "endpoint": "https://s3.us-west-002.backblazeb2.com",
  "region": "us-west-002",
  "clientId": "adams-macbook",
  "syncIntervalSeconds": 60,
  "exclude": [
    ".meta/",
    ".DS_Store"
  ]
}
```

**Fields:**

- `bucket`: S3 bucket name.
- `prefix`: Key prefix for all objects. Allows multiple sync roots to share a bucket.
- `endpoint`: S3-compatible endpoint URL.
- `region`: S3 region.
- `clientId`: Human-readable identifier for this client (e.g., `adams-macbook`, `linux-desktop`). Used in conflict filenames and metadata. Must be unique across all clients sharing a prefix.
- `syncIntervalSeconds`: Interval between sync cycles in daemon mode.
- `exclude`: List of glob patterns for files/directories to ignore. Matched against the path relative to the sync root. A trailing `/` matches directories only.

### 5.2 `.meta/state.json`

Disposable per-file cache. Accelerates change detection by avoiding unnecessary hashing and remote comparisons.

```json
{
  "lastSync": "2026-02-18T06:12:01Z",
  "files": {
    "notes/todo.txt": {
      "localSize": 1234,
      "localMtime": "2026-02-18T06:10:00Z",
      "localHash": "sha256:abc123...",
      "remoteEtag": "\"d41d8cd98f00b204e9800998ecf8427e\""
    }
  }
}
```

**Per-file fields:**

- `localSize`, `localMtime`: Filesystem fingerprint. If both match, the file is assumed unchanged and hashing is skipped.
- `localHash`: SHA-256 of local content at last sync.
- `remoteEtag`: S3 ETag of the metadata sidecar (`meta/<path>.json`) at last sync. Used to detect remote changes.

**If deleted or corrupted:** Full rescan of local filesystem and remote metadata. Every file is hashed and compared. No data is lost. Previously-deleted files may reappear locally (see Section 12).

### 5.3 `.meta/status.json`

Machine-readable status for UI integration.

```json
{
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

Rotated daily. Keep last 7 days.

Logs are for observability only. They are never used for sync correctness.

### 5.5 `.meta/problems/`

Human-readable marker files for problems requiring manual attention:

- Case collisions
- Corrupted remote metadata
- Conflicts created
- Hash verification failures
- Unsupported file types encountered

One file per problem, named after the affected path (with `/` replaced by `--`).

Example: `.meta/problems/notes--todo.txt.conflict`

These are never auto-deleted. The user removes them after resolving the issue.

## 6. Remote Layout (S3)

All S3 keys are prefixed with the configured `prefix` value. Examples below assume `prefix: "s2nd"`.

```
s2nd/
  files/<canonical-path>           # File content
  meta/<canonical-path>.json       # Per-file metadata sidecar
```

- `files/` contains raw file content, keyed by canonical (lowercase) path.
- `meta/` contains JSON metadata sidecars, one per file. These are the authoritative record of synced state.

There are no shared configuration objects in S3. All configuration is client-local.

## 7. Canonical Path Rules

S3 keys use **lowercase** canonical paths for consistent cross-platform lookup.

Local files **preserve their original case**. The original case is stored in the metadata sidecar's `path` field.

**Normalization rules:**

1. The path relative to the sync root is computed.
2. Path separators are normalized to `/`.
3. The canonical key is the path converted to lowercase.
4. The original-case path is stored in metadata.

**Case collision detection:**

If two local files map to the same canonical key (e.g., `README.md` and `Readme.md`), this is a case collision. The sync engine:

1. Skips both files.
2. Writes a problem marker.
3. Continues syncing other files.

The user must resolve the collision (rename or delete one file) before these files will sync.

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
  "path": "Notes/Todo.txt",
  "hash": "sha256:e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "size": 1234,
  "lastModifiedBy": "adams-macbook",
  "clientTime": "2026-02-18T06:12:01Z",
  "deleted": false
}
```

**Fields:**

- `path`: Original-case relative path. Used when creating local files to preserve the author's intended casing.
- `hash`: `sha256:<hex>` content hash. Authoritative content fingerprint.
- `size`: File size in bytes.
- `lastModifiedBy`: `clientId` of the client that last modified this file. Informational. Used in conflict filenames.
- `clientTime`: Wall-clock time of the client when the metadata was written. **Informational only.** Never used for conflict resolution or ordering.
- `deleted`: Tombstone flag. When `true`, the file has been intentionally deleted. See Section 12.

**Tombstones** (`deleted: true`) are permanent. They are never automatically garbage-collected. A `s2nd gc` command may be added in a future version.

## 9. Clock Skew Check

Nothing in the sync protocol depends on wall-clock time for correctness. Timestamps in metadata (`clientTime`) and conflict filenames are informational only.

However, a grossly wrong clock makes logs and conflict filenames confusing. As a UX safeguard, s2nd performs a simple NTP-based clock check:

- **`s2nd init`:** Performs an NTP check during setup. If skew exceeds 5 minutes, warns the user. Does not block initialization.
- **`s2nd doctor`:** Queries a public NTP server (e.g., `pool.ntp.org`) via a single SNTP UDP packet. Reports the skew. This is a diagnostic, not a gate.
- **`s2nd daemon`:** Performs an NTP check once at startup. If skew exceeds 5 minutes, logs a warning. Does not block sync.
- **`s2nd sync`:** No clock check. Single-shot commands should be fast.

The NTP check is best-effort. If the NTP server is unreachable, the check is silently skipped.

## 10. Single Instance Enforcement

s2nd must never run concurrently on the same sync root.

**Implementation:**

- Lock file: `~/s2nd/.meta/lock`
- On start: attempt an exclusive OS-level file lock (`flock` / `fcntl`).
- If the lock is held: exit immediately with error code 2.
- On crash: the OS releases the lock automatically.

No concurrent sync cycles are allowed. The daemon loop acquires the lock once at startup and holds it for the process lifetime.

## 11. Sync Algorithm

### 11.1 Overview

Each sync cycle runs these steps in order:

1. **Safety gates:** Acquire lock. Verify S3 connectivity and auth.
2. **Local scan:** Walk the filesystem. Compute fingerprints.
3. **Remote listing:** `ListObjectsV2` on the `meta/` prefix. Fetch metadata sidecars.
4. **Reconcile:** Compare local and remote state. Classify each file into an action.
5. **Apply:** Execute uploads, downloads, tombstones, and conflict copies.
6. **Persist:** Update `state.json` and `status.json`.

### 11.2 Change Detection

Change detection uses two independent signals:

**Local change:** The file's current `(size, mtime)` differs from `state.json`'s cached `(localSize, localMtime)`. If the fingerprint differs, the file is hashed. If the hash differs from `state.json`'s `localHash`, the file has changed locally.

**Remote change:** The S3 ETag of `meta/<path>.json` differs from `state.json`'s cached `remoteEtag`. If the ETag differs, the metadata sidecar is fetched and its contents examined.

**After a state reset** (state.json missing or empty): every local file is hashed, every remote metadata sidecar is fetched. The engine has no prior knowledge, so it compares content hashes directly. See Section 11.3 for how each case is handled.

### 11.3 Reconciliation Cases

For each file known locally or remotely, classify into one of these cases:

**A. Local only** (file exists locally, no remote metadata)

New local file. Upload.

1. PUT content to `files/<canonical-path>`.
2. PUT metadata sidecar to `meta/<canonical-path>.json`.
3. Content is PUT first so that no client ever sees metadata pointing to nonexistent content.

**B. Remote only, not tombstoned** (metadata exists remotely, no local file)

Two sub-cases:

- **Prior local state exists for this file:** The file was previously synced and has since been deleted locally. This is a local delete. Write a tombstone (see Section 12).
- **No prior local state:** This is either a new remote file or a state reset. Download.
  1. Download content to a temp file in `.meta/`.
  2. Verify SHA-256 matches metadata's `hash` field.
  3. If hash matches: atomic rename to final path (using the `path` field from metadata for original case).
  4. If hash does not match: skip this file, write a problem marker, log an error. The file will be retried on the next cycle (the content PUT and metadata PUT may have been non-atomic; see Section 11.4).

**C. Remote tombstoned** (metadata has `deleted: true`)

Two sub-cases:

- **Local file unchanged** (hash matches `state.json`'s `localHash`, or no local file exists): Delete the local file if it exists. No further action.
- **Local file changed** (hash differs from what was last synced): Conflict. The local version is preserved as a conflict copy (see Section 13). The tombstone stands.

**D. Both exist, content matches** (local hash equals remote metadata hash)

No action. Update `state.json` cache.

**E. Both exist, content differs**

Three sub-cases determined by change detection:

| Local changed? | Remote changed? | Action |
|---|---|---|
| Yes | No | Upload (same as Case A steps). |
| No | Yes | Download (same as Case B steps). |
| Yes | Yes | Conflict (see Section 13). |

"Changed" means: the current hash differs from the hash recorded in `state.json` at last sync. After a state reset, if the local hash and remote metadata hash differ, both sides are considered changed, and this is a **conflict**. This is the safe default: preserve both versions and let the user sort it out.

### 11.4 Crash Recovery

**Crash during upload** (content PUT succeeded, metadata PUT did not):

- Remote `files/<path>` has new content, but `meta/<path>.json` still has old metadata (or doesn't exist).
- On next sync: the local file still exists, is unchanged. The engine sees it as "local changed, remote unchanged" and re-uploads. The content PUT is idempotent (same bytes overwritten). The metadata PUT completes. No data loss.
- Other clients may temporarily see a hash mismatch when downloading (content is newer than metadata). They skip the file and retry next cycle.

**Crash during download** (temp file written, rename did not happen):

- The temp file is left in `.meta/`. On next sync, the file still appears as "remote only" and the download is retried. Stale temp files can be cleaned up by `s2nd doctor`.

**Crash during tombstone write:**

- The local file was already deleted. The tombstone metadata was not written. On next sync: the file is still "local file missing, remote exists, prior state exists." The tombstone write is retried.

In all crash cases, the next sync cycle self-heals. No manual intervention required.

## 12. Deletes

Deletes are detected by the sync engine when a file that was previously tracked in `state.json` is no longer present on the local filesystem. Users delete files with normal OS tools (`rm`, Finder, etc.).

### Local Delete

1. The sync engine notices a file in `state.json` is missing from the local filesystem.
2. The metadata sidecar is updated: `deleted: true`, `lastModifiedBy: <clientId>`.
3. The content object in `files/` is left in place (B2 retention / future recovery).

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

Tombstones are permanent. They are never automatically garbage-collected. This ensures that a client coming online after a long absence does not resurrect deleted files.

At personal-use scale (hundreds to low thousands of files), the storage and listing cost of permanent tombstones is negligible.

A `s2nd gc` command for manual tombstone cleanup may be added in a future version.

## 13. Conflict Handling

When conflicting changes are detected, s2nd **never overwrites either version**. Instead:

1. The remote version wins the canonical path (it is downloaded or left in place).
2. The local version is renamed to a conflict copy:

```
<filename> (conflict <clientId> <YYYY-MM-DD>).<ext>
```

Example: `notes/todo.txt` becomes `notes/todo (conflict adams-macbook 2026-02-18).txt`

3. The conflict copy is a normal file. It will be uploaded to S3 on the next sync cycle as a new file.
4. A problem marker is written to `.meta/problems/`.

The user resolves conflicts manually: keep one version, merge them, or delete the unwanted copy.

If a conflict copy filename already exists (e.g., two conflicts on the same day), a numeric suffix is appended: `todo (conflict adams-macbook 2026-02-18 2).txt`.

## 14. CLI

### Commands

| Command | Description |
|---|---|
| `s2nd init` | Initialize a sync root. Creates `~/s2nd/.meta/` and `config.json`. Prompts for bucket, endpoint, and credentials. Verifies S3 connectivity. |
| `s2nd sync` | Run one sync cycle. |
| `s2nd daemon` | Run continuous sync loop at the configured interval. |
| `s2nd status` | Print human-readable summary from `status.json`. |
| `s2nd logs` | Print recent log entries in human-readable format. |
| `s2nd doctor` | Run diagnostics: check S3 connectivity, NTP clock skew, orphaned temp files, problem markers. |
| `s2nd reset` | Delete `state.json` and force a full rescan on next sync. Does not delete files. |

### Exit Codes

| Code | Meaning |
|---|---|
| 0 | Clean sync (no warnings, no errors). |
| 1 | Completed with warnings (conflicts created, files skipped). |
| 2 | Hard failure (lock held, auth failure, unrecoverable error). |

## 15. Safety Rules

1. Never overwrite conflicting content. Both versions are always preserved.
2. Never use wall-clock time for conflict resolution. Hashes and ETags only.
3. Never run two instances concurrently on the same sync root.
4. Never depend on local state for correctness. `state.json` is a performance optimization, not a source of truth.
5. All information required for correct syncing must exist in S3 metadata sidecars.
6. Never silently skip errors. Every skipped file gets a problem marker and a log entry.

## 16. Recovery Model

| Scenario | Behavior |
|---|---|
| `state.json` deleted | Full rescan. All files compared by hash. Remote-only files downloaded. Previously-deleted files may reappear. No data loss. |
| `state.json` corrupted | Treated as deleted. Same as above. |
| Logs deleted or corrupted | Delete and recreate. No impact on sync correctness. |
| Remote metadata sidecar corrupted (invalid JSON) | Skip that file. Write problem marker. Other files continue syncing. |
| Remote metadata sidecar missing (but content exists) | Content is orphaned. `s2nd doctor` can detect this. No automatic action. |
| Local file modified during sync | The modified file may be detected as changed on the next cycle. If the upload already started with the old content, the next cycle will detect the change and re-upload. |
| Network failure mid-cycle | Partial progress is lost. `state.json` is only updated for files that completed successfully. Next cycle retries everything that didn't finish. |

## 17. Scenarios

These scenarios document expected behavior for edge cases.

### 17.1 First Sync (Empty Local)

Client A runs `s2nd init` then `s2nd sync` with an empty `~/s2nd/` and populated remote.

1. `state.json` is empty (no prior state).
2. Remote has files. Local doesn't.
3. All remote files are Case B (remote only, no prior state). They are downloaded.
4. No tombstones are created. No deletes happen.

### 17.2 Second Client Bootstrap

Client B joins after Client A has been syncing. Client B runs `s2nd init` pointing at the same bucket/prefix.

Same as 17.1. Client B downloads everything. Its `state.json` is populated from scratch.

### 17.3 State Reset

Client A deletes `.meta/state.json` (or runs `s2nd reset`).

1. Next sync does a full rescan.
2. Files that exist both locally and remotely: compared by hash. If hashes match, no action. If they differ, treated as conflict (both sides "changed" since there's no baseline).
3. Files that exist only remotely: downloaded (not treated as local deletes).
4. Files that exist only locally: uploaded.
5. Remote tombstones: applied normally (local files deleted if present).

### 17.4 Concurrent Edits

Client A edits `todo.txt` offline. Client B edits `todo.txt` offline. Client A syncs first.

1. Client A uploads new content and metadata. Remote ETag changes.
2. Client B syncs. Local hash differs from `state.json`. Remote ETag differs from `state.json`. Both changed. Conflict.
3. Client B's version is saved as `todo (conflict bobs-laptop 2026-02-18).txt`. Remote version is downloaded.

### 17.5 Delete vs Edit

Client A deletes `todo.txt`. Client B edits `todo.txt`. Client A syncs first.

1. Client A writes tombstone (`deleted: true`).
2. Client B syncs. Sees tombstone. Local file has changed since last sync. Conflict.
3. Client B's edited version is preserved as a conflict copy. The file is not deleted locally.

### 17.6 Crash During Upload

Client A is uploading `big-file.pdf`. Content PUT succeeds. Process crashes before metadata PUT.

1. `files/big-file.pdf` has new content. `meta/big-file.pdf.json` has old metadata (or doesn't exist).
2. Client B syncs. Old metadata hash doesn't match downloaded content. Hash verification fails. Client B skips the file and writes a problem marker.
3. Client A restarts, syncs. Detects local file unchanged, remote metadata unchanged (from A's perspective). Re-uploads content and metadata. Both complete.
4. Client B's next sync succeeds. Problem marker can be cleaned up manually.

### 17.7 Case Collision

User creates both `README.md` and `readme.md` on a Linux client.

1. Both map to canonical key `readme.md`.
2. Sync engine detects the collision before uploading either file.
3. Both files are skipped. Problem marker created.
4. User renames or deletes one file. Next sync proceeds normally.

## 18. Future Enhancements (Non-breaking)

These enhancements are compatible with the current architecture. None require breaking changes to the metadata format or sync protocol.

- **Append-only remote change log:** A single object listing recent changes, so clients can check for updates without listing all metadata. Reduces API calls for large file sets.
- **Optional SQLite state cache:** Replace `state.json` with SQLite for faster lookups at scale. Still disposable.
- **Menu bar UI wrapper:** macOS/Linux tray app reading `status.json`.
- **System service integration:** `systemd` / `launchd` unit generation.
- **Bandwidth throttling:** Rate-limit uploads/downloads.
- **Encryption layer:** Client-side encryption before upload.
- **Selective sync:** Per-client prefix filtering. Clients subscribe to a subset of prefixes within the bucket. Requires only config changes; the sync algorithm is prefix-agnostic.
- **Sharing:** Scoped B2 application keys grant another user access to a specific prefix. Their client syncs only that prefix. No protocol changes needed; sharing is an access-control concern, not a sync-protocol concern.
- **Rename detection:** Hash-based detection of renames to avoid re-uploading identical content under a new key.
- **Tombstone garbage collection:** `s2nd gc` command to prune tombstones older than a configurable age.
- **Resumable downloads:** Range-based GET for large file downloads interrupted by network failure.

## 19. Summary

Safety Second is:

- **Minimal:** One folder, one bucket, one prefix. No database, no server.
- **Opinionated:** Lowercase keys, permanent tombstones, hash-based conflict detection.
- **Deterministic:** Same inputs always produce the same sync decisions.
- **Data-preserving:** Conflicts create copies. Deletes create tombstones. Nothing is silently lost.
- **Recoverable:** Delete local state and rescan. The worst case is re-downloading files.
- **Cron-friendly:** `s2nd sync` is a single-shot command with meaningful exit codes.
- **S3-native:** All shared state lives in S3. No proprietary protocols.

It is not magic. It is safe enough.
