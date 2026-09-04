# Libraries and scanning

A **library** is a folder MeshVault scans. Most people have one. Manage them under
**Settings → Libraries**.

## What counts as a model

**A folder becomes a model when it directly contains a mesh or CAD file.**

Subfolders with no models of their own are absorbed into the model above them, so this:

```
Articulated Dragon/
  dragon_body.stl
  dragon_tail.stl
  supported/
    dragon_body_supported.stl
  images/
    render.png
  README.txt
```

is **one model with six files**, not four models. That matches how model downloads are
actually shaped: a folder with the meshes, a folder of pre-supported versions, some
renders and a readme.

If two sibling folders each contain their own meshes, they are two models.

## Rescanning reconciles, it does not rebuild

This is the important promise. A rescan works out what changed rather than starting over,
so **your tags, notes, designers, favourites, collections and card images survive**. Rescan
as often as you like.

What a rescan does:

* Adds models and files that appeared
* Removes ones that are gone
* Notices a file whose size or timestamp changed, and clears its derived data — hash,
  triangle count, thumbnail — so it gets rebuilt

What it never does: touch anything you typed.

Trigger one with the **refresh** icon on the library's row, or let the startup scan do it.

## Building previews

After a scan, a background worker renders a thumbnail for every mesh it has not seen
before. Progress appears at the top of **Settings → Libraries**.

This reads every model once, which on a slow network share takes a while. Two things stop
it being a nuisance:

* It **steps aside when you are using the app.** Open a model and the worker pauses so your
  request gets the share to itself.
* You can **pause it** outright with the button on the progress panel. Opening a model
  still builds its preview on demand, so nothing stops working.

Only `.stl` and `.3mf` get a rendered preview. Other formats are catalogued and listed.

## Importing sidecars

If your downloads came from MakerWorld or Printables with their `datapackage.json` sidecar
files intact, the **download** icon on a library's row reads them and fills in titles, tags,
designers, source links and licences — for the whole library at once.

This is far and away the fastest way to get from "276 unsorted folders" to something
searchable. Worth trying before you start typing anything by hand.

It never overwrites something you set yourself.

## Library settings

The **gear** icon on a library's row lets you rename it and change whether MeshVault may
organise it.

The path cannot be changed. Every model is recorded relative to it, so editing the path
would orphan the library rather than move it. To point somewhere else, remove the library
and add it again.

Removing a library removes its catalog entries. **Nothing on disk is deleted.**

## "Organize allowed" versus "Read-only"

The chip on each library says which mode it is in, and it is enforced: a **Read-only**
library refuses to be organized, checked when a plan is applied rather than only hidden in
the page. See [Organizing files](Organizing-files).

On Unraid the template also mounts `/models` read-only at the Docker level. That has to be
`rw` before anything can move, whatever this switch says.
