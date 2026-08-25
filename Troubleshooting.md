# Troubleshooting

## Start here: the Diagnostics page

**Settings → Diagnostics**, as an administrator.

It is deliberately a plain page that does not need a live connection, so it still works when
the rest of the app has gone quiet. It reports:

* **Browser checks**, measured in the browser you are holding — whether Blazor and MudBlazor
  loaded, whether the live connection is up, whether a WebSocket can be opened at all, and
  whether Cloudflare is rewriting the page
* **Server report** — version, environment, uptime, whether `/data` is writable, whether each
  library path is reachable from inside the container, catalog counts, preview progress
* **Recent warnings and errors**, so you do not have to reach for `docker logs`

**Copy report** puts all of it on the clipboard, ready to paste into an issue. It works even
when nothing else on the page does.

---

## Everything loads but nothing responds

Pages look perfect. Buttons, dialogs and filters do nothing at all.

**This is almost always the live connection, not a broken feature.** MeshVault runs its
interface over a persistent connection to the server. Without it the browser still receives
a fully rendered page — it just has nothing behind it.

A banner along the bottom of the page says so when this happens. If you see
*"Not connected to the server"*, that is this.

Causes, most common first:

**1. Your reverse proxy is not passing WebSockets.** Nginx Proxy Manager hides this behind a
*Websockets Support* toggle that is **off by default**. Turn it on for the MeshVault host.

**2. Cloudflare Rocket Loader.** It defers and reorders every script on the page, including
the one that starts the interface. Turn it off for this hostname — Speed → Optimization, or
a configuration rule. Diagnostics detects it and says so by name.

**3. Cloudflare Bot Fight Mode or "I'm Under Attack" mode.** Both can challenge the
connection, which no browser can answer on the app's behalf.

Diagnostics will tell you which. If *Interactive rendering* is the only red line, it is the
transport.

---

## Previews are failing

The Libraries page shows a failed count.

Only `.stl` and `.3mf` can be rendered. Everything else is catalogued without a preview and
is not counted as a failure.

Genuine failures are usually a malformed or truncated mesh — a download that did not
finish. Opening that model in the viewer will fail the same way.

## Models are not appearing

Check **Settings → Diagnostics** for the library path. If it says *exists False*, the mount
is wrong — the path MeshVault sees is the one **inside the container** (`/models`), not the
Unraid path.

Otherwise, remember a folder only becomes a model when it **directly** contains a mesh or
CAD file. A folder of ZIPs is not a model until something is unzipped.

Then trigger a rescan from **Settings → Libraries**.

## Everyone gets signed out after an update

`/data` is not persisting, or `/data/keys` is being lost. Those keys encrypt the sign-in
cookie. See [Configuration](Configuration).

## The database is locked, or behaving strangely

`/data` is on a network share. SQLite over SMB or NFS is unreliable. Move it to cache or an
unassigned SSD.

## Nothing here matches

Open an issue at
[github.com/007darkmatter5/meshvault/issues](https://github.com/007darkmatter5/meshvault/issues)
with the **Copy report** output from Diagnostics. It answers most of what would otherwise be
asked back and forth: version, environment, mounts, and what actually went wrong.
