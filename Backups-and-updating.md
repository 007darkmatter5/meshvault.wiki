# Backups and updating

## What to back up

**`/data`, and nothing else.**

Your models are your models — back them up however you already do. Everything MeshVault
knows lives in `/data`:

| | |
| --- | --- |
| `meshvault.db` | Every tag, note, designer, collection, favourite, paint and scheme |
| `thumbnails/` `geometry/` | Rebuildable, but slowly — worth keeping |
| `photos/` | Finished-model photos. **Not rebuildable** |
| `keys/` | Sign-in keys. Lose them and everyone is signed out |
| `backups/` | Copies taken before each upgrade. Handy, not precious |
| `staging/` | Temporary. Safe to skip |

`meshvault.db` and `photos/` are the two that cannot be recreated. The caches would rebuild
themselves, but rebuilding thumbnails means reading every model off the library share
again, which on a network share is measured in hours.

On Unraid, the appdata folder is already in the standard backup plugin's remit. Check it is
actually included.

## Updating

**Unraid:** Docker tab → **Check for Updates** → **Apply Update**.

**Compose:** `docker compose pull && docker compose up -d`.

Database migrations run automatically at startup, before the app accepts any traffic. There
is no manual step and no maintenance window.

**MeshVault copies the database aside first.** Whenever an update has schema changes waiting,
it writes a snapshot to `/data/backups/` before applying them, keeping the newest five. If it
cannot write that copy it **stops rather than starting** — a server that refuses to start
tells you why and is fixable in minutes, where a database changed with no copy is not.

```
/data/backups/meshvault-20260904-181200-before-SharedCollections.db
```

Most migrations only add columns and discard nothing. **Some move rows and cannot be undone**
— the one that made collections shared merges two accounts' collections of the same name into
one, unioning their contents. That is what the automatic copy is for.

Your own backup of `/data` is still the one that matters, because it covers the photos and
the caches too. The automatic copy covers exactly one risk: an upgrade you want to walk back.

### If Check for Updates never finds one

The container image has to be public for Unraid to see it. Check that the GHCR package
visibility is **Public** under the repository's Packages settings.

## Rolling back

Pull a specific tag rather than `latest`. Images are tagged with the version and the short
commit, so `ghcr.io/007darkmatter5/meshvault:sha-abc1234` pins one exactly.

One caveat worth knowing: **migrations do not run backwards**. If a newer version added a
column, rolling back to an older image leaves that column sitting there unused, which is
harmless.

Rolling back across a migration that **moved rows** is different — the data is already merged,
and an older image cannot unpick it. That is when you restore the snapshot from
`/data/backups/`: stop the container, put the file back as `/data/meshvault.db`, and start
the older image.

## Checking what you are running

**Settings → Diagnostics** shows the version as `1.0.0+<commit>`, so you can tell exactly
which build is running rather than guessing from a date.
