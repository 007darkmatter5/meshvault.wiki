# Roadmap

Where MeshVault actually is, rather than where it is heading in the abstract.

Kept honest on purpose: a feature listed as shipped works, and a feature that is half-built
says so. If you are deciding whether MeshVault does what you need, the second table is the
one to read.

---

## Shipped

| | |
| --- | --- |
| **Libraries** | Add, rename, rescan, remove. Scanning reconciles, so tags and notes survive |
| **Sidecar import** | Reads `datapackage.json` from MakerWorld and Printables downloads |
| **Previews** | Background thumbnail rendering, pausable, stands aside while you browse |
| **Browse** | Search, filters by library, designer, collection, source and tag, three sorts |
| **Model pages** | Rename, designer, source link, licence, tags, notes, file listing |
| **3D viewer** | STL and 3MF, view presets, turntable, snapshot as card image, remembered angle |
| **Multi-Edit** | Designer, tags, collection and favourites across a whole selection at once |
| **Collections and favourites** | Private to each account |
| **Download** | A file, one sculpt, a model or a whole collection, zipped on the way out |
| **Designers** | Collected automatically, with profile links and notes |
| **Accounts** | Administrator and member roles, registration control, last-admin guardrails |
| **Public browsing** | Optional read-only access without an account |
| **Painting** | Optional. Brands and ranges, private racks, shared schemes, finished photos |
| **Diagnostics** | Self-check page, connection banner, copyable report |

---

## In progress

### Organizing files — planning only

[Organizing files](Organizing-files) works out where every model would go under a folder
template, and shows the whole plan with clashes flagged. **It cannot apply that plan.**

What is missing before it can:

* **A journal and an undo.** Every move recorded from and to, and one button to put them all
  back. Moving several hundred folders with no way back is not something to ship.
* **The move and the database update as one unit.** MeshVault matches models to their rows
  by path. Files moving without the database following in the same breath would look like a
  deletion and a new model on the next scan, taking tags, notes and favourites with them.

Until both exist, the page plans and nothing more, and nothing on it writes to your library.

---

## Planned

Roughly in the order they would be built, because each leans on the one before.

**1. Organize: apply and undo.** Finishing the above. This is also the first feature that
writes to a model library at all, so it is where the write-safety machinery gets built.

**2. Upload.** Adding models through the browser. Deliberately last: it needs a writable
library, and it should reuse the safety built for organizing rather than inventing a second
way to write.

Nothing here has a date. This is a self-hosted project maintained in spare time.

---

## Known gaps

Things that are true today and worth knowing before they surprise you.

**"Organize allowed" gates nothing.** Every library shows the setting and it can be changed,
but no feature moves or renames files yet, so today it records intent and nothing more.

**Model notes are not private.** They are visible to every signed-in account, and to anyone
at all if [public browsing](Accounts-and-access) is on.

**A ZIP download cannot be resumed, and shows no progress.** Archives are built as they are
sent rather than staged on disk, so the browser is never told how big the result will be. A
transfer that drops starts again. It is the difference between a nuisance and a real problem
only on very large collections over a slow share — see
[Downloading files](Downloading-files).

**Anyone signed in can download anything they can see.** There is no per-library or
per-model download permission, so a Member has the same reach as an administrator here.

**Only STL and 3MF get a preview.** Everything else is catalogued and listed but has no
thumbnail and no 3D view. OBJ, PLY, STEP and the rest are inventory, not preview.

**Uploaded photos are served at full size.** Painting photos are stored as you uploaded them
and scaled by the browser. Fine for a few per scheme; a library with hundreds would want
proper thumbnailing, which is not built.

**No search inside archives.** A ZIP is listed as a file. MeshVault does not look inside it,
so a folder containing only ZIPs is not a model until something is extracted.

---

## Suggesting something

Open an issue at
[github.com/007darkmatter5/meshvault/issues](https://github.com/007darkmatter5/meshvault/issues).

The most useful suggestions describe the situation rather than the feature — what you were
trying to do with your library and where MeshVault got in the way. Several things on the
shipped list above started as somebody explaining a nuisance rather than requesting a
button.
