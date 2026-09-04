# Organizing files

Works out where every file belongs, shows you the whole plan, and — when you say so — moves
them. It is the one part of MeshVault that writes to your library.

Reach it from the **move** icon on a library's row under **Settings → Libraries**.

> **Nothing happens until you press Apply.** The plan is a preview and costs nothing to look
> at. Read [Sculpts and variants](Sculpts-and-variants) first if you have not — the whole
> page is built on those four words.

## Presets

A ladder, each rung adding one thing to the one above. Picking one is easier than authoring
a template, and the templates are only meaningful in combination.

| Preset | What it does |
| --- | --- |
| **By designer** | Every model in its designer's folder, packed as it is now |
| **A folder per mini** | Splits a pack into one folder per sculpt, and gathers separate supported and hollowed folders of one mini back together |
| **By designer and collection** | The same, with collections as a level in between |
| **Tidy the names too** | The same again, every filename put into one consistent case |
| **Rebuild the names** | Renames each file to its sculpt and the variants that make it unique |

The last two rename files, which is the only choice here that discards anything. They sit at
the bottom so you meet the safe options first.

**Custom** is a tab of its own if none of them fit.

## Templates

A folder template decides where each model belongs, relative to the library root. Slashes
make folders.

```
{designer}/{collection}/{sculpt}   →  Dungeon Blocks/Orc Warband/Orc Chief
{designer}/{model}                 →  Prusa Research/3DBenchy
{year}/{designer}/{sculpt}         →  2026/Cinderwing3D/Articulated Dragon
```

| Token | What it is | When empty |
| --- | --- | --- |
| `{sculpt}` | The mini, read from the file's name | *level closes up* |
| `{model}` | The folder's name | `Unnamed` |
| `{designer}` | Who made it | `Unsorted` |
| `{collection}` | The collection you starred on it | *level closes up* |
| `{source}` | Where it came from | `Unknown source` |
| `{tag}` | Its first tag, alphabetically | `Untagged` |
| `{year}` | Year it was added to MeshVault | `Undated` |
| `{license}` | Its licence | `Unlicensed` |

Most tokens name something every model has, so a gap is worth marking and you get a
placeholder folder. `{sculpt}` and `{collection}` are different — a model either has one or
it does not — so those levels **close up** instead, and you do not end up with most of your
library inside a folder called "Unfiled".

### `{sculpt}` is the one that changes how many folders come out

Worth understanding on its own, because it works in both directions at once:

* A pack folder holding ninety-eight minis becomes **ninety-eight folders**
* Four folders holding one mini between them become **one**

Same rule both ways: a sculpt gets a folder, and its exports live in it.

That is also why a pack's `readme.txt` follows the pack rather than picking a mini at
random — it goes to the folder all the minis from that pack now share.

## Renaming files

Off by default, and worth leaving off until you have thought about it.

Original filenames often carry the only record that a mesh is pre-supported, or hollowed, or
version two. `UD-001-SUP-Wall.stl` says something `Wall-1.stl` does not.

Two presets rename, and they differ in exactly one way.

**Tidy the names too** keeps every original name and only fixes its case. Nothing can be
lost, because the creator's own shorthand is preserved.

```
UD-001-SUP-Wall.stl    →    ud-001-sup-wall.stl
```

**Rebuild the names** builds the name from what MeshVault read — so it is wrong wherever the
reading is wrong. Check the Sculpts panel on a model or two first.

```
UD-001-Wall.stl          →    ud-001-wall.stl
UD-001-SUP-Wall.stl      →    ud-001-wall--supported.stl
UD-001-SUP-HOL-Wall.stl  →    ud-001-wall--hollowed-supported.stl
```

### The double dash

`--` separates the sculpt from its variants. Everything before it is which mini; everything
after is which copy.

One dash would not do, because a single dash is also a word break: `wall-no-logo` cannot say
whether the sculpt is "Wall" or "Wall No". An underscore would not do either — snake_case
spends underscores on every word, so the boundary would vanish under it.

Variants read **alphabetically**, so a name looks the same however you tune the preview
order. A file with no variants gets no dangling separator: `ud-001-wall.stl`, not
`ud-001-wall--.stl`.

Extra tokens for file names: `{file}` (the original name without its extension), `{variant}`,
`{index}`, `{kind}`. **The extension is never templated** — it is what tells every other
program what the file is.

## Reading the plan

A row per destination, showing where files are now and the full path each one would end up
at.

```
Orc Warband   →   Dungeon Blocks/Orc Warband/orc grunt/orc-grunt.stl
                  Dungeon Blocks/Orc Warband/orc grunt/orc-grunt-supported.stl
                  carrying    Plain, Supported
                  designer = Dungeon Blocks  collection = Orc Warband  sculpt = orc grunt
```

Three things under each destination:

* **The whole path per file.** A folder is a sculpt, so two cuts of one mini land in the same
  folder *on purpose*. That reads as a collision right up until the filename is on the end
  of it
* **carrying** — which variants this row is moving, which is what tells two rows of the same
  sculpt apart
* **The tokens it resolved.** A rendered path looks like any other; this says which token
  produced which part of it. A token with nothing behind it is called out rather than shown
  as its placeholder, because "Unsorted" the answer and "Unsorted" the designer's name look
  identical written down

Rows it will not touch say why — a clash, a missing designer, a file with no sculpt name.
*Only what would change* hides everything already in place.

**Clashes are reported, never resolved silently.** Two different minis wanting one name are
skipped rather than merged.

## Applying

Tick the rows you want — or **All** — and press Apply. It runs in the background with a
progress bar, so you can leave the page.

What it guarantees:

* **Files, never folders.** Every file is either moved and written down, or not attempted.
  There is no half-moved folder
* **Never overwrites.** A file that would land on an existing name stays where it is and says
  so. Two files that look like copies are both hashed before either is removed
* **The catalog follows in the same breath.** Tags, notes, favourites and collections stay
  with their models. A scan afterwards sees nothing unexpected
* **Undo.** Every move is recorded from and to. **Undo last run** puts them back

Applying also **saves the convention** you applied. It has to: the library would otherwise
stay configured as something else, and the next plan would offer to undo the work you just
did. Previewing still saves nothing.

## The "Organize allowed" switch

Each library shows **Organize allowed** or **Read-only** under Settings → Libraries. This
gates real behaviour — a read-only library refuses to be organized, and the refusal is
enforced when applying rather than only hidden in the page.

**On Unraid, check the mount.** The template mounts `/models` read-only at the Docker level
by default. That has to be `rw` before anything can move, whatever this switch says.

## Before a big run

1. Look at the plan with *Only what would change* on, and read a few rows properly
2. Open one or two models and check the Sculpts panel agrees with you
3. Back up `/data` — see [Backups and updating](Backups-and-updating)
4. Run it on a handful of ticked models first, look at the result, then do the rest
