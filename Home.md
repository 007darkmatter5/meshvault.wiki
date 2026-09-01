# MeshVault

A self-hosted catalog for a 3D printing model collection.

MeshVault indexes the model folders you already have. It reads them where they sit and
never moves or renames anything, and adds the things a folder full of ZIPs cannot give
you: search, tags, designers, source links, collections, rendered thumbnails and an
in-browser 3D preview you can spin and take a picture of.

It is built for a home server. One container, one SQLite database, no cloud account.

---

## Getting started

* **[Installation](Installation)** — running it on Unraid, or anywhere with Docker
* **[Configuration](Configuration)** — environment variables and where data lives
* **[Libraries and scanning](Libraries-and-scanning)** — how a folder becomes a model

## Using it

* **[Browsing and searching](Browsing-and-searching)** — filters, tags, collections
* **[Editing a model](Editing-a-model)** — designers, tags, notes, source links
* **[Multi-Edit](Multi‐Edit)** — changing many models at once
* **[The 3D viewer](The-3D-viewer)** — controls, and setting a card image
* **[Downloading files](Downloading-files)** — a file, a sculpt, a model or a collection
* **[Painting](Painting)** — paint racks, schemes and finished photos
* **[Organizing files](Organizing-files)** — planning a folder layout

## Running it

* **[Accounts and access](Accounts-and-access)** — roles, registration, public browsing
* **[Backups and updating](Backups-and-updating)** — what to keep, how to upgrade
* **[Troubleshooting](Troubleshooting)** — when something is not working

## Project

* **[Roadmap](Roadmap)** — what is shipped, what is half-built, what is next

---

## What it does not do

Being straight about the edges, so nothing here is a surprise. The [Roadmap](Roadmap) has
the full picture.

* **It does not move or rename your files.** [Organizing files](Organizing-files) can plan a
  layout and show you exactly what it would do, but applying that plan is not built yet.
* **There is no upload.** Models get into the library by you putting them there — over SMB,
  a share, however you already work. Getting them back out is built:
  [Downloading files](Downloading-files).
* **It reads STL and 3MF.** Other formats are catalogued and listed, but only these two get
  a thumbnail and a 3D preview.

## Formats

| Kind | Extensions | Preview |
| --- | --- | --- |
| Mesh | `.stl` `.3mf` | Thumbnail and 3D viewer |
| Mesh | `.obj` `.ply` | Catalogued only |
| CAD | `.step` `.stp` `.f3d` `.scad` `.ipt` `.blend` | Catalogued only |
| Sliced | `.gcode` `.bgcode` `.ctb` `.form` | Catalogued only |
| Image | `.png` `.jpg` `.jpeg` `.webp` `.gif` `.bmp` | Catalogued only |
| Document | `.txt` `.md` `.pdf` | Catalogued only |
| Archive | `.zip` `.7z` `.rar` | Catalogued only |

Anything else is still listed against its model as an "Other" file. Nothing is ignored just
because MeshVault cannot open it.
