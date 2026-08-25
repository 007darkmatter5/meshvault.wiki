# Painting

Optional, and **off by default**. An administrator turns it on under
**Settings → General → Painting**, then reloads the page.

Turning it off later hides everything without deleting a thing, and turning it back on
brings it all back exactly as it was.

It adds three things: a paint rack, painting schemes on models, and photos of how they
turned out.

---

## 1. Set up brands first

**Settings → Paint brands.**

This starts **empty on purpose**. A built-in list of every paint maker is wrong the week it
ships, and most people own two or three makes rather than fourteen. Add the ones you
actually use.

Add a brand, then add its **ranges** — the lines within it. Citadel has Base, Layer, Shade,
Contrast, Dry, Technical. Vallejo has Model Color, Game Color, Xpress. The Army Painter has
Warpaints and Speedpaint.

Ranges belong to one brand, and that is the point: choosing Citadel when adding a paint
offers Citadel's ranges and nobody else's. The Range field stays disabled until a brand is
picked.

Both fields still accept anything typed, so a one-off brand never stops you recording a
paint you own.

Removing a brand changes what gets **suggested**. Paints already recorded against it keep
the text they were given.

---

## 2. Your paint rack

**Paints** in the top bar.

Your rack is **private to your account**. Other people on the same instance keep their own —
it is a physical shelf, and two people rarely share bottles.

Each paint has a name, brand, range, colour swatch, finish, notes, a **bottle count**, and
a **stock state**:

| State | Means | Counts as on the shelf |
| --- | --- | --- |
| **Have** | Got it | Yes |
| **Low** | Running out | Yes — running low is still paint |
| **Out** | Empty | No |
| **Want** | On the shopping list | No — a plan is not a bottle |

Set stock with one click from the rack; that is the edit you make constantly, usually while
standing at the shelf. Bottle count has its own **−  +** buttons.

**Bottles and stock are separate on purpose.** Neither can be worked out from the other: two
bottles both a third empty is *Low* with a quantity of *2*.

Out and Want together make the **shopping list**, shown as a banner and a stat.

Filter the rack by search, brand or stock. Filtering to Want gives you your buy list.

---

## 3. Schemes on a model

A **scheme** is a named recipe for painting one model — "Red dragon", "Bronze dragon". Add
one from the Painting panel on any model page.

**A model can carry several, and they are visible to everyone.** The same miniature painted
red and bronze is two recipes, not a disagreement. Each belongs to whoever wrote it, and
only they can change theirs.

A scheme is made of ordered **steps**, each one *paint + technique + area*:

```
Basecoat        Mephiston Red        scales
Wash            Nuln Oil             recesses
Edge highlight  Wild Rider Red       spines
```

Paints suggest from your own rack, but you can type a name you do not own — recording a
recipe you have not bought for yet is a normal thing to want.

### The bit that makes it worth having

Because racks are private and schemes are public, **any scheme is measured against your own
shelf**. A scheme shows either "You have every paint" or "**3 to buy**", with the missing
ones underlined in the step list.

So reading somebody else's recipe tells you what you would have to buy before you start.
Paints marked **Out** or **Want** count as missing, because they are.

### Photos

The **Photo** button on a scheme uploads a picture of the finished model — JPEG, PNG or
WebP, up to 12 MB.

Photos hang off the **scheme**, not the model, so "Red dragon" and "Bronze dragon" each keep
their own results.

They are stored in `/data/photos`, never in your model library. The library holds files you
put there and is usually mounted read-only; anything MeshVault makes belongs with
MeshVault's own data — and so gets picked up by the same backup.
