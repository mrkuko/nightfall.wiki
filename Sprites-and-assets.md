# Sprites and assets

Everything you see is a **sprite**: frames with a colour and a depth for every pixel, animation clips, and string
properties. A sprite comes either from a text file or from a procedural generator.

| Kind | Source | Used for |
|---|---|---|
| hand-drawn / rigged | `assets/creatures/NAME.spr`, packed into the binary at build time | animals and anything with poses |
| procedural | `gen_NAME(sprite_t *, seed)` in `src/gen.c`, registered in `GENS[]` | trees, branches, plants, bushes, rocks, fungi, logs, fallen trees, the sky, fireflies; every instance differs by its seed |

The complete reference is [`assets/FORMAT.md`](https://github.com/mrkuko/nightfall/blob/main/assets/FORMAT.md). This
page is a short tour.

## The `.spr` format

```text
sprite beetlet
tags creature ground tiny insect
anchor 5 4                     # the pivot: x y in pixels (the feet's bottom row for ground animals)
palette
  b 3a4a2c ~4                  # key, colour, ~N = a little brightness noise
  B 3a4a2c ~4 z+1              # the same colour one step closer (near legs)
  g 1e2616 z-1                 # far legs, behind the body
  e 0a0806
  w d8e0e8 glow                # glows: not dimmed by the depth fog
end
frame step0
|..bbbbb...
|.bbbbbbbe.
|.bbbbbbbbb
|..B.g.B.g.
frame step1 copy step0         # a copy …
patch 0 3                      # … with a patch at x y
|..g.B.g.B.
clip walk loop fps=8 speed=6 : step0 step1     # speed = px/s of movement the clip matches
clip idle loop fps=2 : step0*4                 # name*N holds a frame for N ticks
creature
  move ground
  speed walk=6 run=14
  anim idle=idle move=walk
  intents wander=4 forage=3 hide=1
  homes log
end
end
```

- **Frames** are drawn facing right with palette keys; `.` is transparent. A frame can have its own anchor
  (`frame hop1 at 11 19`) and a **depth map** (`depth` followed by rows of `1`–`9` closer, `a`–`i` farther).
- **Clips** are `loop`, `once` or `param` (picked by a value such as the wind: plants' `sway`).
- **Properties** (`prop NAME VALUE`, and the `point …` / `path …` forms) advertise interaction: `point.hollow`,
  `point.peek0`, `point.shelter0`, `path.climb0`, `path.walk0`, `leaves`, `drips` …
- **Tags** classify the sprite (`creature ground small mammal shy`, `plant sway`, `tree trunk climbable` …); the
  scene composer and the world look things up by them.
- The **creature profile** is described on [Creature behaviour](Creature-behaviour).

### Trying changes without rebuilding

```sh
./nightfall --gallery --assets assets     # edit a .spr, press r to reload
./nightfall --play --assets assets        # the living scene with your files
```

`make` packs the files into the binary (`tools/embed.c` → `build/assets_embed.c`).

## Creature sprites are generated

Most `assets/creatures/*.spr` are not drawn by hand. They are written by
[`tools/sketch_rig.py`](https://github.com/mrkuko/nightfall/blob/main/tools/sketch_rig.py), one function per animal:

- the older animals are composed from shaded ellipses and capsules (pose functions like `squirrel_parts`, `quad` for
  four-legged ones), with depth through palette keys;
- the deer, the boar and the spirit stag are one sculpted silhouette with jointed legs, the coat sampled from a
  painted reference;
- the fox, the dhole, the rabbit, the bear and the roe deer are sampled pixel by pixel from painted reference sheets
  (see [Painted reference workflow](Painted-reference-workflow)).

```sh
python3 tools/sketch_rig.py --list                       # the animals it knows
python3 tools/sketch_rig.py fox > /tmp/fox.spr && cp /tmp/fox.spr assets/creatures/fox.spr
python3 tools/sketch_rig.py fox | diff -q - assets/creatures/fox.spr     # is the asset what the rig makes?
```

Always generate to a temporary file and copy: a failing script with `>` straight onto the asset leaves it empty.
**Never run `--all`**: it overwrites every creature, including any edited by hand. If you edit a generated `.spr` by
hand, the next rig run will replace your edit, so change the rig instead.

## Procedural generators (`src/gen.c`)

A generator draws one instance from its seed into frames (`sprite_add_frame`), usually several sway frames for the
wind, with helpers for lines, discs, capsules, leaves and a moonlit rim light. It exports the same things as a file:
clips (`sway`, `rustle_l/r`, `open0` …), points and paths computed from the geometry it drew. It is registered in
`GENS[]` with its tags. A few globals let the scene composer vary it before placing an object (the tree scale of the
far rows, the size of a clearing's sky, the length of a fallen tree).

Good generators to copy from: `gen_sprouts` (smallest), `gen_bush_common` (a hideout with openings and rustle
clips), the trunk and branch generators (paths, hollows), `gen_butterbur_scaled` and `gen_hosta_scaled` (shelter
points, leaves and drips for the rain).

## Biomes

Biome definitions are data in `assets/biomes/biomes.spr`; the keys are described on [Biomes](Biomes) and in the
file's header.
