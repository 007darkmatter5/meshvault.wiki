# Sculpts and variants

Four words, used consistently everywhere in MeshVault. They are worth five minutes because
almost everything about organizing follows from them.

| Word | What it means |
| --- | --- |
| **Sculpt** | Which mini. The grouping, and the folder once you have organized |
| **Model** | A sculpt plus the variants that make one copy of it unique. One file |
| **Variant** | A tag on a model — Supported, Hollowed, No logo. Several can apply at once |
| **Collection** | A pack, or any grouping of your own. Can name a folder level |

An example that has all four in it. You buy a pack called **Orc Warband** containing three
minis, each shipped plain and pre-supported:

```
Orc Warband                 ← a collection (the pack)
    Orc Chief               ← a sculpt
        plain              ← a model
        supported          ← a model (sculpt + the Supported variant)
    Orc Grunt               ← a sculpt
    Orc Shaman              ← a sculpt
```

The pack is not a sculpt. "Orc Warband" is not the name of any mini you can print — it is
the name of the box they came in. That distinction is why organizing splits a pack into a
folder per mini and keeps the pack's name as the level above.

## Where variants come from

MeshVault reads them out of filenames. Creators encode the same handful of things over and
over — `_supported`, `-SUP-`, `presupported`, `no-logo`, `NL`, `hollowed`, `HOL` — and
**Settings → Variants** is the list of words it recognises.

The list starts populated and is meant to be edited. Every creator invents their own
shorthand, so a list frozen into the app is wrong the first time you buy from somebody new.

Each variant has a **preview order**. Lowest wins, and it decides which copy the 3D viewer
opens on and which one a card image is taken from. Supports rank last by default, so you
see the mini rather than the scaffolding — but that is a preference on a row you own, not a
rule in the code. Put supports first if you would rather see them.

A file can carry **several** variants at once. `UD-001-SUP-HOL-Wall.stl` is both Supported
and Hollowed, and shows as `Hollowed, Supported`.

## When it guesses wrong

It will. No list of words can spell-check a creator's typo, and a mini genuinely called
*Hollow Knight* will have half its name eaten.

Open the model and use the **Sculpts** panel:

* **Rename a sculpt** — reaches every file that carries it, in one go
* **Merge two sculpts** — rename one to the other's name. That is all merging is
* **Move models between sculpts** — tick them, pick the sculpt, move
* **Set variants on several at once** — tick, choose, apply

Anything you set by hand is **pinned**. Rescans, vocabulary changes and later passes all
leave it alone — that is the whole point of correcting it. A pin shows as a small marker
next to the model, and **Back to detected** removes it.

### "Needs a name"

Sometimes a filename says only what flavour it is: `presupported.stl`. That names no mini,
so MeshVault refuses to guess and lists the file under **Needs a name** in the Sculpts
panel. Organizing will not file it until you give it one.

It used to borrow the containing folder's name, which reads fine for `Goblin/supported.stl`
and badly for anything dropped loose in a folder — a download in the inbox became a sculpt
called "inbox". A folder is a sculpt often enough to be tempting and a container often
enough to be wrong.

## Sculpts across several folders

Creators often ship one mini as several folders — `Supported/`, `Hollowed/`, `No logo/`.
MeshVault notices that they hold the same sculpt and **shows them as one card** in Browse,
with all their files on one page. Nothing is moved; it is a display grouping, worked out
from the files and kept up to date on every scan.

To separate two folders it has grouped, correct the sculpt on one of them. There is no
"ungroup" button, because grouping is read from the files rather than stored as a decision —
anything that overrode it would come back on the next scan.

## Collections

A collection is a grouping of your own: a pack, a print queue, a project, a gift list. A
model can be in as many as you like.

Collections are **shared with everyone** on the instance, because they can name a folder on
disk — see [Organizing files](Organizing-files). That makes a collection a fact about the
model rather than about who is looking. Favourites are the opposite and stay private to
your account.

### The star

A model in several collections still lives in one folder, so something has to decide which
collection names it. That is the **star** in the collections list on a model's page.

* One collection is starred implicitly — there is nothing to choose between
* Add a second and the first keeps the star, so nothing moves on disk
* Unstar everything and the collection level simply drops out of that model's path

Without a star, `{collection}` renders as nothing and the folder level closes up rather than
filing the model under a folder called "Unfiled".
