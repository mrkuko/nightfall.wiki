# The scene

Every scene is composed from the seed: first a [biome](Biomes), then a composition, then dozens of objects, each
generated with its own seed so that no two trees, bushes or stones are alike. `--seed N` gives the same forest every
time. In the screensaver a new scene is composed every 10 minutes (`--scene-time`).

## Compositions

| Composition | What it looks like |
|---|---|
| **giant left**, **giant right** | one huge old trunk fills one side of the picture |
| **trunk frame** | trunks on both sides frame the forest behind |
| **grove** | several trunks of similar size stand together |
| **clearing** | the trees thin out in the middle and the canopy opens to the sky |
| **thicket** | dense trunks, bushes and undergrowth |

The scene is mirrored at random as well, so a composition can lean either way. The playground HUD shows the
composition and the biome.

## Layers in depth

Every pixel carries its own depth, and everything is drawn with a depth test, so things pass in front of and behind
each other as they should. From the back to the front:

1. **The sky** and, in a clearing, stars and sometimes the moon over the far forest edge.
2. **Far silhouettes**: background trees deep in the fog.
3. **Three rows of trees.** The further back a row, the thinner its trees, the higher their feet on the screen, the
   denser they stand and the deeper they are in the fog. Only the nearest row can be climbed and has branches. Far
   back, behind the two nearer rows, the [bear](Events#bear) and the [roe deer](Events#roe-deer-herd) go by.
4. **The main trunks** with roots, branches, hollows, ivy, lichen, hanging moss, spiders and webs. Trees beyond the
   left and right edges reach in with their branches.
5. **The ground**: logs, stumps, stones, bushes, mushrooms (some of them glowing), puddles, big leaves of butterbur
   and hosta. Ground animals walk here in rows of different depth.
6. **The foreground**: ferns, grass, nettles and flowers close to the camera, by default reaching down to the bottom
   edge (`--grass-zspread`). Animals walk among them too.
7. **The canopy** at the top and **moonbeams** slanting down through it.

Now and then a thick trunk stands close in front at one edge, cut off by the frame.

## Clearings

Many scenes have one or two stretches where the rows of trees thin out and the canopy opens (in the *clearing*
composition one big one). Through the gap you see the night sky with stars, sometimes the moon, and the far forest
edge of the biome's trees. A moonbeam comes down, the ground there is lit by the moon, low grass and flowers grow in
the meadow, there are no bushes, and puddles are more likely.

## Fallen trees

In about half of the scenes a tree of the biome lies on the ground, most often in a clearing. It is either uprooted,
with a standing plate of roots and soil and a pit beside it, or snapped above a jagged stump with pale splinters. The
trunk has broken branch stubs, moss, bracket fungi and mushrooms, and the bare dead crown at its end. Small animals
hide under it.

## Light and fog

The night is lit by the moon: a pale rim light on the upper edges of trunks, leaves and animals, moonbeams, glowing
fungi and fireflies. Distance fog grows with depth, so the far rows fade into the night. Things that glow (eyes,
fireflies, glowing mushrooms) are not dimmed by it. [Weather](Weather) adds fog banks and rain on top.

## Size

The scene is as big as the terminal: one column is one pixel wide, one row two pixels tall. On a very tall screen the
trees, the canopy and the moonbeams grow taller to reach past the top edge. The Windows screensaver spreads one wide
scene across all monitors.
