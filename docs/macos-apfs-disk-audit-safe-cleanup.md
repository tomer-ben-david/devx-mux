# macOS APFS disk audit and safe cleanup

Battle-tested practices for measuring **real** free space on APFS, reclaiming space without corrupting live apps or cloud sync, and retiring old checkouts safely. Everything here uses standard open-source tools and built-in macOS commands unless noted.

**Principles**

- Measure **allocated** space before ranking cleanup targets; naive directory totals lie on APFS.
- Prefer **regeneration** and **eviction** over deletion when sync or databases are involved.
- Check **open files**, **symlinks**, and **running services** before unlinking anything large.

---

## 1. Measuring real APFS free space vs. clone inflation

APFS stores duplicate file data as **clones** (shared physical blocks). Tools that sum file sizes count each clone as full size, so totals can be several times larger than disk usage.

### What to run first

```bash
diskutil apfs list
df -h /
tmutil listlocalsnapshots /
```

From `diskutil apfs list`, note:

| Field | Meaning |
| --- | --- |
| **Capacity Not Allocated** | Free space on the container (what the OS can still use). |
| Per-volume **Size** / **Capacity In Use** | Logical use per APFS volume (often the Data volume matters most). |

`df -h /` gives a quick volume-level view; reconcile it with the container’s **Capacity Not Allocated** when planning large deletes.

`tmutil listlocalsnapshots /` lists local Time Machine snapshots on the Data volume. Snapshots retain blocks and can make **free space look smaller** until thinned or deleted (use Time Machine settings or `tmutil deletelocalsnapshots` only when you understand what you are removing).

### Why `du` overcounts

`du -sh <path>` (and Finder “size”) walks inode sizes. Clones share extents, but each path still reports its logical size. Examples that commonly inflate `du`:

- **Code-sign clones:** Chrome and other apps stage signed bundles under per-user temp, for example paths matching `/private/var/folders/*/*/com.google.Chrome.code_sign_clone`. `du` on that tree can show many gigabytes while allocated blocks are far smaller.
- **Google Drive — DriveFS vs. File Provider:** Current mounts usually appear under `~/Library/CloudStorage/GoogleDrive-*`. Older or supplemental state may remain under `~/Library/Application Support/Google/DriveFS/` (caches, `canceled_uploads`, metadata). Summing both with `du` does not tell you unique bytes; use Drive’s web UI for authoritative sizes and trash state.
- **Parallel git checkouts:** Two or more clones of the same repository often contain byte-identical files in the repo root and in nested `node_modules`. After copying or `git clone` on the same APFS volume, many files may already be clones; `du` on each checkout still adds full logical sizes.

### Measuring private vs. cloned blocks

Before deleting multi-gigabyte trees “because `du` said so”:

1. Compare **container free space** (`Capacity Not Allocated`) before and after a *small* test delete, or
2. Use APFS-aware tooling where available, e.g. **jdupes** in report-only mode to see duplicate groups, or **duperemove** / **ncdu** with the understanding that totals are logical until you validate with `diskutil` / `df`.

Rank targets by **expected unique blocks** and **safety**, not raw `du` alone.

---

## 2. Parallel repo checkout deduplication

Many developers keep several checkouts of the same repo (feature branches, worktrees, agent sandboxes). Identical files can be turned into APFS clones so logical size stays the same while physical use drops.

### jdupes and APFS cloning

[jdupes](https://github.com/jbruchon/jdupes) with **`-r`** (recursive) finds duplicate files; **`-B`** (**`--dedupe`**) asks the filesystem to collapse identical content via APFS **`clonefile(2)`** copy-on-write cloning. Paths stay separate files; shared blocks are reclaimed.

Typical pattern:

```bash
# 1) Read-only: list duplicate sets (no changes)
jdupes -r /path/to/checkout-a /path/to/checkout-b

# 2) Optional: stay on one APFS volume
jdupes -r -1 /path/to/checkout-a /path/to/checkout-b

# 3) After reviewing output, dedupe in place (use jdupes 1.19.0+ on APFS for metadata preservation)
jdupes -rB /path/to/checkout-a /path/to/checkout-b
```

Exclude volatile trees from the path list (or run dedupe only on stable subtrees such as `node_modules` after a clean install). Do not pass active `.next` / `dist` directories you are still building.

**Important:** Always:

- Deduplicate **after** builds succeed on each checkout — cloning does not change bytes, but tooling that assumes unique inodes is rare; still avoid deduping **active** build outputs mid-compile.
- Scope **root repo files** and nested **`node_modules`** separately; exclude volatile dirs (`.next`, `dist`, `target`, `.turbo`) from dedup passes — see below.
- Do not deduplicate **git objects** across unrelated repos unless you know they are identical blobs; prefer deduping within a family of checkouts of the **same** remote.

### Clean idle build output on inactive checkouts

Build artifacts are regenerable and often huge:

```bash
# Examples — only on checkouts you are not actively building
rm -rf path/to/inactive-checkout/.next
rm -rf path/to/inactive-checkout/apps/web/dist
```

Keep one “golden” checkout warm; trim `.next` / `dist` / `build` on branches you have not touched in weeks **after** confirming CI or local `npm run build` can recreate them.

---

## 3. Google Drive for Desktop / macOS File Provider

Google Drive on modern macOS often mounts under **File Provider** (`~/Library/CloudStorage/GoogleDrive-.../`). Legacy **DriveFS** data may still live under `~/Library/Application Support/Google/DriveFS/`. Cleanup rules differ from normal local folders.

### Shared Drives (Team Drives)

- **Never delete or modify** files in **Shared Drives** during personal disk cleanup unless your role explicitly includes that and the team expects it.
- For personal archival, copy or move content only to **your** **My Drive** (e.g. an `Archive/` folder you own), not by editing Shared Drive trees in place.

### My Drive via CloudStorage — do not `rm` synced paths

Paths under `~/Library/CloudStorage/.../My Drive/...` are backed by File Provider. **Deleting locally removes or trashes the file on Google Drive** for many configurations.

Safe approach for freeing **local** disk while keeping cloud files:

1. In Finder, select the downloaded copy → **Remove Download** (online-only / evict local cache), **not** Move to Trash for “I only wanted space back.”
2. Verify on [Google Drive](https://drive.google.com): file still present, **`trashed: false`**, exact **byte size** matches expectation.

Avoid:

```bash
rm -rf ~/Library/CloudStorage/.../My\ Drive/some-folder   # can delete cloud content
```

### canceled_uploads — check early

If an upload failed after the original folder was already deleted locally, the **only** copy may sit here:

```text
~/Library/Application Support/Google/DriveFS/canceled_uploads/
```

Inspect this directory **before** aggressive cache cleanup. Recover or re-upload anything still needed; then archive deliberately (see below).

### Safe archiving workflow (large folders)

For folders you want in My Drive but not fully hydrated on disk:

1. **Pack** with checksum on a non-synced staging area (e.g. external disk or `~/Archive-staging/` outside CloudStorage):

   ```bash
   tar --zstd -cf archive-name.tar.zst -C /parent/dir folder-name
   shasum -a 256 archive-name.tar.zst > archive-name.tar.zst.sha256
   shasum -a 256 -c archive-name.tar.zst.sha256
   ```

2. **Copy archives to My Drive** slowly — **one or two large files at a time** (e.g. under ~10 GB bursts). Flooding DriveFS with many parallel multi-GB uploads invites timeouts and **canceled_uploads** orphans.

3. **Verify each object on Drive**: exact size, not trashed, open/download test if critical.

4. Only then remove local originals and any matching residue under `canceled_uploads/` after confirming the cloud object is authoritative.

---

## 4. Open files, symlinks, and live databases

### lsof before cache and session deletes

Processes can hold deleted paths open (`UNLINK` held inode). Unlinking their backing files (e.g. browser caches, debug profiles, SQLite WAL) can cause **silent write loss** until restart.

```bash
lsof +D /path/to/cache-or-profile 2>/dev/null | head
```

If `lsof` shows listeners, **stop the app gracefully** or exclude those paths. Do not delete active browser profiles used for `--remote-debugging-port` or similar.

### Symlinks into repos

A live Chrome or tooling session may symlink a user data dir **into** a repository path. Before `rm -rf` on a repo or `node_modules`:

```bash
find /path/to/repo -maxdepth 4 -type l -ls
readlink -f suspicious/path
```

Remove the symlink target from the deletion set or stop the process using it.

### SQLite and Postgres

- **Never `VACUUM`** or delete **live** SQLite databases (editor state such as `state.vscdb`, agent history DBs) while the app is running — risk corruption and blocking.
- **Never delete** a running **PostgreSQL** data directory (`PGDATA`). Stop the server, or use `pg_dump` and official retention policies.

Quit the owning application or service first; treat “cache” vs. “database” as different classes.

---

## 5. Regenerable caches, Docker, Spotlight, retiring repos

### Regenerable dev caches (safe after quitting relevant tools)

| Area | Typical path | Notes |
| --- | --- | --- |
| VM images (keep VM defs) | `~/.tart/cache` | Keep `~/.tart/vms` |
| Node package managers | `~/.npm`, `~/.pnpm-store`, yarn cache | Recreated on install |
| Python uv | `~/.cache/uv` | Recreated on sync |
| Gradle | `~/.gradle/caches`, `~/.gradle/wrapper/dists` | Re-downloaded wrappers/deps |
| Pulumi plugins | `~/.pulumi/plugins` | Keep credentials/stacks under `~/.pulumi` |
| Homebrew | `brew cleanup -s` | Formula caches |
| Go build | `~/Library/Caches/go-build` | Rebuilt on compile |
| node-gyp | `~/Library/Caches/node-gyp` | Rebuilt per native module |

Always quit builds, IDEs, or daemons that might be writing these paths.

### Docker

```bash
docker system df
```

Prune only when **reclaimable** space is meaningful (e.g. ≥ 1 GB for your situation):

```bash
docker container prune    # stopped containers
docker image prune        # dangling images; add -a only if you accept removing unused tagged images
docker builder prune      # build cache
```

**Named volumes** may hold database data — inspect `docker volume ls` and `docker volume inspect` before any `volume prune`.

### Spotlight on heavy dev trees

Indexing large `node_modules` and cache forests slows search and grows the Spotlight store. Mark **cache and checkout roots**, not database directories:

```bash
touch ~/dev/.metadata_never_index
touch ~/.cache/.metadata_never_index
touch ~/.npm/.metadata_never_index
touch ~/.gradle/.metadata_never_index
```

Do **not** place `.metadata_never_index` inside live DB data dirs. Rebuild index only when needed (System Settings → Siri & Spotlight, or `mdutil` per Apple docs).

### Retiring old local repositories

Before `rm -rf` on a clone:

1. **Untracked secrets:** copy `.env` and similar into a password manager; verify with `shasum -a 256` **without printing secret values** to the shell history.
2. **Remote:** confirm the remote is **private** and you have pushed all branches and stashes you care about.
3. **Git state:** `git status` clean (or consciously abandon with notes).
4. Delete the local directory only after the above.

---

## Quick audit checklist

```text
[ ] diskutil apfs list — Capacity Not Allocated
[ ] df -h /
[ ] tmutil listlocalsnapshots /
[ ] Rank targets by allocated impact, not du alone
[ ] Drive: Shared Drives untouched; My Drive evicted via Remove Download, verified on web
[ ] DriveFS canceled_uploads inspected
[ ] lsof + symlinks checked on large deletes
[ ] No live SQLite/Postgres/data dirs touched while running
[ ] Docker: system df before prune; named volumes reviewed
[ ] Old repos: secrets vaulted, remotes pushed, status clean
```

---

## References

- Apple: `diskutil`, `tmutil`, File Provider / iCloud Drive behavior (Apple Support / man pages).
- [jdupes](https://github.com/jbruchon/jdupes) — duplicate detection and APFS-aware cloning (see upstream docs for flags on your version).
- Google Drive for desktop — File Provider vs. DriveFS paths; treat cloud truth as the web UI and API metadata, not local `du`.