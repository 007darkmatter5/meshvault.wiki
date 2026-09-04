# Editing a model

Open any model from Browse. Everything on this page can be changed by any signed-in account.

## Name

Models are named after their folder, and follow it if organizing moves them. The **pencil**
renames one without touching anything on disk — a name you type is yours and stops tracking
the folder — and a **restore** icon appears afterwards to go back to the folder name.

Useful when the folder is called `thing_4821` or `(2) FINAL v3 supported`.

## Designer

Start typing and it suggests designers already in your catalog; type a new name and it is
created. Clearing the field unsets it.

Designers are **shared** — they describe the model. They collect on the **Designers** page,
where you can add a profile URL and notes, and click through to everything by that person.

## Source and licence

**Source URL** is where you got it. MeshVault works out the site from the address, so a
MakerWorld link shows a MakerWorld badge and turns up under the Source filter.

**Licence** is free text — `CC BY-NC 4.0` and so on. Worth filling in for anything you might
share or print for someone else.

## Tags

Type to add; suggestions come from tags already in use, which keeps you from ending up with
`dragon`, `Dragons` and `dragon-mini` meaning the same thing. The × on a tag removes it.

A tag that stops being used anywhere is deleted, so the filter list does not fill with
things counting zero.

Tags are **shared**.

## Notes

Free text: print settings, which supports worked, what to do differently. Saved with a
button rather than as you type.

Notes are shared with everyone signed in, and visible to anonymous visitors if
[public browsing](Accounts-and-access) is on.

## Collections and favourites

Tick a collection to add the model, or make a new one inline. The star at the top of the
page favourites it.

**Collections are shared** with everyone on the instance, because they can name a folder on
disk. **Favourites are private** to your account. See
[Sculpts and variants](Sculpts-and-variants) for the difference and why it falls that way.

A model in more than one collection gets a small **star** beside each. The starred one names
its folder when your template uses `{collection}`; the rest are just groupings.

## Sculpts

Which minis this folder holds, and which copy of each you own.

```
Sculpts (3)
  Orc Chief            ✎
      Plain        orc-chief.stl
      Supported    orc-chief-supported.stl
  Orc Grunt            ✎
  Orc Shaman           ✎
```

From here you can rename a sculpt in one go, merge two by renaming one onto the other, move
files between sculpts, and set variants on several at once. Anything MeshVault could not
name appears under **Needs a name** — organizing will not file those until you name them.

Corrections are pinned and survive rescans. Full detail on
[Sculpts and variants](Sculpts-and-variants).

If the panel says the folder holds several sculpts, it is a pack rather than a mini —
[Organizing files](Organizing-files) can give each one its own folder.

## Files

Everything in the model's folder, with kind, size and modified date. Hover a name for its
full path. The same rows as the Sculpts panel, seen as bytes on a disk rather than as minis.

MeshVault does not open, extract or convert these — it lists what is there.

## Doing this to many models at once

See [Multi-Edit](Multi‐Edit). Designer, tags, collection and favourites can all be applied
to a selection in one pass, which is much faster than a folder at a time.
