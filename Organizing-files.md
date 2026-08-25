# Organizing files

> **Planning only.** This page works out where every model *would* go and shows you the
> whole plan. **It cannot move anything yet** — applying a plan is not built. Nothing on this
> page writes to your library.

Reach it from the **move** icon on a library's row under **Settings → Libraries**.

## Templates

A folder template decides where each model belongs, relative to the library root. Slashes
make folders.

```
{designer}/{model}              →  Prusa Research/3DBenchy
{source}/{designer}/{model}     →  MakerWorld/Prusa Research/3DBenchy
{year}/{designer}/{model}       →  2026/Cinderwing3D/Articulated Dragon
```

| Token | What it is | When empty |
| --- | --- | --- |
| `{model}` | The model's name | `Unnamed` |
| `{designer}` | Who made it | `Unsorted` |
| `{source}` | Where it came from | `Unknown source` |
| `{collection}` | Your first collection containing it | `Unfiled` |
| `{tag}` | Its first tag, alphabetically | `Untagged` |
| `{year}` | Year it was added to MeshVault | `Undated` |
| `{license}` | Its licence | `Unlicensed` |

Empty values fall back to a placeholder rather than collapsing, so a model with no designer
lands somewhere obvious instead of loose at the library root.

## Renaming files too

Off by default, and worth leaving off unless you have thought about it.

Original filenames often carry the only record that a mesh is pre-supported, or is version
two, or is the left arm. A template cannot reconstruct that, and once `dragon_presupported.stl`
becomes `Dragon-1.stl` the knowledge is gone.

The default file template keeps both:

```
{model} - {file}    →    Dragon - presupported.stl
```

Extra tokens for file names: `{file}` (the original name without its extension), `{index}`,
`{kind}`. **The extension is never templated** — it is what tells every other program what
the file is.

## Reading the plan

Four counts, then a row per model showing its current path and where it would go.

| | |
| --- | --- |
| **Would move** | Real moves |
| **Already right** | Where the rules already put them |
| **Clashing** | Two models want the same folder — both skipped, neither merged |
| **File renames** | Only when renaming is on |

*Only what would change* hides the models already in place.

**Clashes are reported, never resolved silently.** Two models called "Dragon" by the same
designer would otherwise end up inside one another. Give them different names, or different
designers, and the clash goes away.

## Why applying it is not built yet

This would be the first feature that writes to your library, and it needs two things it does
not have:

1. **A journal and an undo.** Every move recorded from and to, and one button to put them all
   back.
2. **The move and the database update as one unit.** MeshVault matches models to rows by
   their path. If files moved without the database following in the same breath, the next
   scan would see the old path gone and a new one appear — and treat it as a deletion and a
   new model, taking your tags, notes and favourites with it.

Until both exist, this page plans and nothing more.

## The "Organize allowed" switch

Each library shows **Organize allowed** or **Read-only** under Settings → Libraries. Today
that setting **gates nothing**, because nothing writes. It records what you would permit.

Note also that the Unraid template mounts `/models` read-only at the Docker level. Even when
applying is built, that mount would have to change to `rw` first.
