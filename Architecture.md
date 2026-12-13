# Architecture

## From a terminal to pixels

Each terminal cell shows two square pixels with the `▀` character: the foreground colour is the top pixel, the
background colour the bottom one. A 200 × 50 terminal is a 200 × 100 pixel canvas. Shapes are drawn **facing right**;
the engine mirrors them.

## How a frame is made

1. **Static layer.** When a scene is built, every object that does not move (trunks, logs, stones, the sky, the far
   rows) is drawn once into a baked layer. Moving an object that is part of it un-bakes it.
2. **Each frame** copies the static layer, then blits the swaying plants, the actors (creatures), the weather and the
   events on top.
3. **Blit with a z-test.** Every sprite pixel has a depth: the object's depth plus the pixel's own offset (from its
   palette key or a depth map). A pixel is written only if it is closer than what is already there (`src/raster.c`).
4. **Depth fog.** Pixels are blended towards the night colour by depth: none at the front, more and more towards the
   back (`fog_near` 100, `fog_far` 40, at most 80 %, set where the scene's raster is made in `src/gallery.c`). Pixels marked `glow` (eyes, fireflies, glowing
   mushrooms) skip it.
5. **Overlays.** Fog wisps, rain streaks and flashes are added over the finished frame.
6. **Diff renderer.** `src/screen.c` compares the new cells with the previous frame and writes only the changed
   ones, in true-colour ANSI, inside synchronized-output brackets, in one `write()`, on the alternate screen.

The screensaver and the playground run at about 15 frames per second; simulation time is real time.

## The world (`src/world.c`, `src/world.h`)

| Concept | What it is |
|---|---|
| **object** | a placed sprite: position, depth (`z`), mirrored or not, its own seed, the clip it plays |
| **place** | a spot where a creature can be: a screen edge, a bush opening to peek from, a bush entrance, a hollow, a perch, a hideout under a log, the base of a trunk, a spot under big leaves, a sett. Places are made from the sprite's `point.*` properties; each holds one creature. |
| **path** | a polyline a creature moves along off the ground: a climbing lane up a trunk (`path.climbN`, bottom to top), a walkway along a branch or log (`path.walkN`), a hanging line under a branch for bats (`path.hangN`) |
| **link** | the world joins path ends that are close (a trunk's lane to a branch's walkway), so a squirrel can go from the ground up the trunk and out onto the branch |
| **stimulus** | a short-lived signal at a point with a radius: `ST_DANGER` (a predator, the spirit stag's aura), `ST_NOISE` (a rustle, a call, thunder), `ST_GLOW` (light that attracts moths) |
| **wind** | a slowly turning direction and travelling gust waves; plants pick their sway frame from the local wind |
| **ground** | a height line across the screen; `world_ground_at(x, z)` gives the ground's screen row at a depth |
| **actors** | the creatures, with their brains (`src/actor.c`), see [Creature behaviour](Creature-behaviour) |

## Depth conventions

Depth is an integer; higher is closer to the camera. The scene composer (`build_scene` in `src/gallery.c`) uses
roughly these bands:

| z | What |
|---|---|
| 2 | the sky seen through a clearing |
| 18 | the far forest edge in a clearing |
| 22–48 | far silhouettes |
| 50–56, 62–68, 74–80 | the three rows of trees (thinner, higher and foggier further back) |
| 50–58 | low bushes far back |
| 59–64 | the bear and the roe deer far back |
| 88–92 | the main trunks |
| 100 | `ground_z`: the standard creature lane, where trunks are climbed |
| 100–104 | fallen trees |
| 86 … ~196 | ground creature lanes: a profile's `lane 0` is 100, `lane 1` the front row; with the default `--grass-zspread 3` the rows reach down to the bottom edge |
| 130 | `fg_z`: the foreground plants (spread lower and closer with `--grass-zspread`) |
| `fg_z` + 50 | a thick trunk close in front at an edge |
| 140 | moonbeams |

Within a sprite, palette keys add small offsets: far legs `z-2`, near legs `z+1`; a bush's leaves are around its
depth and its openings deeper, so a creature inside shows only through them.

**Depth and height on the screen.** A closer lane is lower on the screen: in front of `ground_z` the ground goes down
towards the bottom edge (as far as the foreground reaches). Behind the creature lanes (`z < 86`) the ground rises,
like the feet of the rows of trees, so whatever walks far back stands where those trees stand.

## Determinism and random streams

`rng_t` (splitmix64, `src/rng.h`) is the only source of randomness, always seeded. The scene composer, every
generated object (its own seed), the world and creatures, the weather and the events each have their own stream.
That is why a new event or weather feature does not change how an existing seed builds its scene, and why new scene
features take care not to draw extra random numbers from the composer's stream when they are switched off.

## Modes and entry points

| Mode | Code |
|---|---|
| screensaver, playground | `main.c` → `gallery.c` (`build_scene`, the director, the loop, the HUD and keys) |
| gallery | `gallery.c` (library browser) |
| `--sheet` | `sheet.c` |
| `--snap`, `--record` | `gallery.c` (`play_snapshot`): the same simulation without a terminal |
| Windows screensaver | `win/scr.c` `#include`s `src/gallery.c` and draws the same raster into GDI windows, one per monitor |

## The asset library

At build time `tools/embed.c` packs every `assets/**/*.spr` into `build/assets_embed.c`. At start the library
registers the procedural generators (`GENS[]` in `src/gen.c`) and parses the embedded files; with
`--assets DIR` it loads the files from disk instead. See [Sprites and assets](Sprites-and-assets).
