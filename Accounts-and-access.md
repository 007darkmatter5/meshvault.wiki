# Accounts and access

## Roles

There are two.

**Administrator** — everything a member can do, plus libraries, scans, imports, accounts,
diagnostics and settings.

**Member** — browses the catalog, edits model metadata, and keeps their own collections and
favourites.

The **first account created becomes an administrator**, and creating it closes registration.
Everyone after that is created from **Settings → Accounts**, defaulting to Member.

## What is shared and what is yours

Worth knowing before you add people, because it surprises everyone once.

| Yours alone | Shared with everyone |
| --- | --- |
| Collections | Tags |
| Favourites | Designers |
| Paint rack | Source links and licences |
| | Model names and notes |
| | Card images |
| | Painting schemes (owned, but readable by all) |

Tags and designers describe the **model**, not the person looking at it, so a Member editing
tags changes them for everyone. Collections and favourites describe **you**.

## Opening registration

**Settings → Accounts** has a switch to reopen self-registration. Anyone who can reach the
site can then create their own account, as a Member.

Most self-hosted instances should leave it closed and create accounts by hand.

## Guardrails

MeshVault refuses to demote, suspend or delete the last remaining administrator, or to
delete the account you are signed in as. On a self-hosted app that mistake means editing
SQLite by hand.

Deleting an account also removes its collections and favourites, which would otherwise
linger unreachable.

---

## Public browsing

**Settings → General → Public browsing**, off by default.

Turned on, anyone who can reach the address reads the catalog without signing in.

**They get:** Browse, model pages, the 3D viewer, the designers list.

**They cannot:** change, rename, tag, favourite, upload, organise or snapshot anything, and
they **cannot download**. Collections, favourites and paint racks belong to an account and
stay hidden, as do Libraries, Accounts, Diagnostics and Settings.

[Downloading](Downloading-files) needs an account whichever way this setting is set. The
viewer sends a visitor a reduced copy of a mesh built for the browser; a download hands over
the creator's file exactly as it came, and those are different things to leave open.

The controls that write are not drawn for a signed-out visitor at all, rather than drawn and
disabled — there is nothing there to click.

### Before you turn it on

**Read means read of everything about a model, including your notes.** Notes are not private
in this design. If you keep anything in there you would not show a stranger, move it first.

And be clear about who "anyone who can reach the address" is. On a home network that is your
household. Behind a public domain or a tunnel, that is the internet, and search engines can
find it.

If you want a few specific people to see your library rather than everybody, **create Member
accounts instead**. That is what they are for.
