# Configuration

There are two kinds of setting, and they live in different places on purpose.

**Deployment settings** are environment variables: where the data goes, which folders to
scan. They belong to the container.

**Choices** are made in the app and stored in its database: which features are on, whether
registration is open. They survive an update and are not repeated in the container config.

---

## Environment variables

Nesting uses a double underscore, so `MeshVault:DataPath` is written
`MeshVault__DataPath`.

| Variable | Default | What it does |
| --- | --- | --- |
| `MeshVault__DataPath` | `/data` | Database, thumbnails, preview cache, photos, sign-in keys |
| `MeshVault__Libraries__0__Name` | — | Display name for the first library |
| `MeshVault__Libraries__0__Path` | — | Path to it inside the container |
| `MeshVault__Libraries__0__AllowOrganize` | `false` | Whether MeshVault may move files there |
| `MeshVault__ScanOnStartup` | `true` | Scan libraries when the app starts |
| `MeshVault__RescanIntervalHours` | `12` | Skip that scan if one ran this recently |
| `TZ` | `Etc/UTC` | Timezone for dates shown in the interface |

Add more libraries by counting up: `MeshVault__Libraries__1__Name`, and so on.

The `Libraries__*` variables **only matter on first run**, when the library row is created.
After that, change a library's name or its organize permission from **Settings →
Libraries**, using the gear icon on its row.

### Rescan interval

A full walk of a large library on a network share takes minutes, so rescanning on every
container restart is pure waste. The default skips the startup scan when the library was
scanned within the last 12 hours.

Set it to `0` to always rescan on start. You can always trigger one by hand from
**Settings → Libraries**.

---

## What lives in `/data`

| | |
| --- | --- |
| `meshvault.db` | Everything you have typed: tags, notes, designers, collections, paints |
| `thumbnails/` | Rendered previews and card images |
| `geometry/` | Cached mesh payloads for the 3D viewer |
| `photos/` | Finished-model photos attached to painting schemes |
| `keys/` | Data protection keys |
| `staging/` | Temporary copies made while reading models; safe to lose |

**`keys/` matters more than it looks.** Those keys encrypt the sign-in cookie. Lose them and
everyone is signed out on every update, and forms break mid-session. It is the main reason
`/data` has to be a real persistent volume rather than something inside the container.

---

## Features

Under **Settings → General**, both off by default:

**Painting** adds paint racks, schemes and photos. See [Painting](Painting).

**Public browsing** lets anyone reach the catalog without signing in, read-only. See
[Accounts and access](Accounts-and-access) before you turn it on.
