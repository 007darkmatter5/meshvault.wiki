# The 3D viewer

Every model with an `.stl` or `.3mf` file gets a viewer on its page.

## Controls

| | |
| --- | --- |
| **Drag** | Rotate |
| **Right-drag** | Pan |
| **Scroll** | Zoom |
| **Front / Left / Right / Top / 3/4** | Snap to an angle |
| **Recentre icon** | Back to the default framing |
| **Spin icon** | Turntable rotation |

When a model has several meshes, a dropdown picks which one you are looking at.

## Setting the card image

Rotate to an angle that shows the model off, then **Set as image**. That view becomes the
model's card image everywhere in the app, replacing the automatic render.

It also **remembers the angle**. Reopen the model later and the viewer starts where you left
it, rather than at the default three-quarter view. **Recentre** always gets you back to the
standard framing.

The angle is stored relative to the model's size, so it still frames correctly if you later
replace the file with a version exported at a different scale.

Images set before this feature existed have no angle recorded — set them again and they
will.

## Why big models take a moment

The first time you open a model, its mesh is read off the library share and converted into
a compact form for the browser. That conversion is cached, so it is only slow once.

If the background preview builder has already reached that model, the cache is warm and it
opens instantly. That is most of what the preview builder is for.

Very dense meshes are simplified before being sent to the browser — you will see
"(simplified)" next to the triangle count. This uses vertex clustering, which keeps the
shape recognisable, rather than dropping triangles, which would shred a dense model into
confetti.

## If it will not load

"Timed out reading this model" usually means a large model on a slow share with a cold
cache. Try again once previews have finished building.

Nothing at all happening — no rotation, no buttons responding — is not a viewer problem.
See [Troubleshooting](Troubleshooting).
