# Downloading files

Getting models back out of the library, without going to the share.

Everything here is **read-only**. Nothing a download does touches your files, and a library
mounted read-only is fine.

## The four buttons

| Where | Gives you |
| --- | --- |
| **Download**, on a model's page | Every file of that model, as a ZIP |
| Download icon on a **sculpt heading** | Every export of that one sculpt |
| Download icon on a **file row** | That single file, exactly as it sits |
| Download icon on a **collection card** | Every model in the collection, as one ZIP |

## The sculpt one is the useful one

A pack of ninety-eight minis is a single model. Wanting to print one of them is the ordinary
case, and fetching all ninety-eight to get it is not.

The file table groups meshes under the sculpt they are exports of. The download icon on that
heading hands you **that sculpt and nothing else** — supported, unsupported, hollowed,
whichever versions the creator shipped — while leaving the other ninety-seven alone.

Headings that name a file *kind* rather than a sculpt have no icon. There is nothing
meaningful to hand back for "Image".

## Grouped models bring the whole group

If you have grouped several folders as one sculpt, the model page shows all of them as one
thing — so its Download button gives you all of them too, one folder per member. A button
that quietly returned only the folder you happened to arrive at would hand back less than
the page in front of you is showing.

Collections do the same for the same reason: Browse lists one card per group, so a
collection holding that card means the sculpt, not that single folder.

## Collections

The Collections page asks before it starts, because a collection is not a model:

> **3 models, 214 files, 8.4 GB before compression.**

Above a couple of gigabytes it also warns that the download cannot be resumed. Read that
number before clicking — see [Speed and size](#speed-and-size) below.

## What is inside the ZIP

Files keep their layout beneath the model's folder, so subfolders survive the round trip:

```
Orc Warband.zip
├── readme.txt
├── orc-grunt.stl
└── supported/
    └── orc-grunt-supported.stl
```

When a download covers more than one model — a collection, or a grouped model — each gets a
folder named after the model:

```
To print next.zip
├── Orc Warband/
│   └── ...
└── Dragon/
    └── ...
```

Two models with the same name do not land on top of each other; the second becomes
`Dragon (2)`.

## You need an account

Downloading always requires signing in, **even with [public browsing](Accounts-and-access)
turned on**.

A signed-out visitor gets the 3D viewer, which sends a reduced copy of the mesh built for
the browser. A download hands over the creator's file exactly as it came. Those are
different things to leave open to anyone who can reach the address.

Every signed-in account can download, Member or Administrator. There is no per-library or
per-model download permission — if someone can see a model, they can fetch its files.

## Speed and size

Downloads are read straight off the library share, which on a typical home server is the
slowest part of the system. A large model takes as long as reading it takes.

**Single files** are ordinary downloads: the browser knows how big they are, shows real
progress, and can resume one that drops.

**ZIPs are built as they are sent**, not prepared on disk first. That keeps MeshVault from
needing room for a second copy of your library, at two costs:

* The browser cannot show how far along it is — no percentage, no estimate.
* A ZIP that drops **cannot be resumed**. It starts again.

For a collection of tens of gigabytes over a slow share, that is a long and fragile
transfer. Downloading a few models at a time is more likely to succeed than one enormous
archive, and you can tell how far you got.

Two archives are built at once at most. A third person's download waits its turn rather than
making the share useless for everybody. Background preview building also stands aside while
a download is running, so previews may pause for the duration and resume afterwards.

## Compression

Meshes and gcode compress well — a binary STL roughly halves. Files that are already
compressed (`.3mf`, `.ctb`, images, ZIPs) are stored as they are rather than run through
compression that would gain nothing.

So the size quoted before a collection download is the size **before** compression, and the
file that arrives is usually smaller.

## If a file has gone missing

If something was indexed but has since been moved or deleted on the share, it is left out of
the archive and the rest still arrives. An archive short of a file beats a truncated one,
which looks the same and tells you less.

A [rescan](Libraries-and-scanning) brings the index back in line with what is actually
there.
