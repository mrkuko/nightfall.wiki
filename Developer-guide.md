# Developer guide

This is the starting point for working on NIGHTFALL: adding animals and plants, changing behaviour, fixing bugs.

## Principles

- **C99, libc and libm only.** No ncurses, no other libraries, no build system beyond `make`. It must build with gcc,
  clang and MinGW-w64.
- **Warning-free.** CI builds with `-std=c99 -Wall -Wextra -pedantic -Werror`. A warning is a broken build.
- **Cheap to run.** It is a screensaver: well under a millisecond per frame, one `write()` per frame, only the
  changed cells. Static scenery is drawn once and reused.
- **Deterministic.** Everything random comes from seeded generators (`src/rng.h`). The same `--seed` builds the same
  scene. Weather and events have their own streams, so adding an event does not change how a seed looks.
- **Behaviour comes from data.** A sprite advertises what can be done with it through properties (`point.*`,
  `path.*`, tags, a `creature` profile); the engine reads them. Interaction is never hard-coded to a sprite name if
  a property can say it.
- **English everywhere** in the repository: code, comments, UI strings, assets and documentation.

## Repository layout

```text
src/            the engine (C99)
  main.c          options, modes
  gallery.c       the scene composer, the director (who arrives), the playground, the gallery, snapshots and recordings
  world.c/.h      objects, places, paths and links, stimuli, wind, the ground, rendering of a frame
  actor.c         the creature brain: profiles, intents, plans, steps, reactions
  event.c         the rare events and their director
  weather.c       wind fronts, fog, rain, lightning
  gen.c/.h        procedural generators: trees, branches, plants, bushes, rocks, fungi, fallen trees, sky …
  sprite.c/.h     the shape library and the .spr parser
  raster.c/.h     the colour raster with a z-buffer and depth fog
  screen.c/.h     the diff renderer to ANSI true colour
  term.c, term_win.c   the terminal layer (POSIX, Windows console)
  sheet.c         sprite sheets as images
  common.h, rng.h, noise.h   basic types, the seeded generator, hash and value noise
win/            the native Windows screensaver (nightfall.scr): a GDI window per monitor; #includes src/gallery.c
assets/         creatures/*.spr, biomes/biomes.spr, FORMAT.md (the format reference)
tools/          embed.c (packs the assets into the binary), sketch_rig.py (builds creature sprites),
                ref/ (the painted reference sheets and their grids), make_screenshots.sh
docs/           the man page (nightfall.6) and the README images
packaging/      nfpm definition and scripts for .deb / .rpm / Arch packages and the release archives
.github/        CI, release and branch-sync workflows and their scripts
```

## The everyday loop

```sh
make                                              # build ./nightfall (must print no warnings)
./nightfall --play                                # look at it
./nightfall --gallery --assets assets             # browse shapes; edit a .spr and press r to reload
./nightfall --snap shot.ppm --seed 7 --time 60    # headless: simulate 60 s, print the log, save the frame
./nightfall --sheet sheet.ppm --filter fox        # every frame of the fox in one image
```

There is no test suite; checking is done by looking at rendered images and reading the event log, plus long runs
under the sanitizers. See [Testing and debugging](Testing-and-debugging).

## Where to read next

| You want to … | Read |
|---|---|
| understand how a frame is made and what the depth numbers mean | [Architecture](Architecture) |
| change how animals decide and react | [Creature behaviour](Creature-behaviour) |
| draw or change a sprite, a plant generator or a biome | [Sprites and assets](Sprites-and-assets), [`assets/FORMAT.md`](https://github.com/mrkuko/nightfall/blob/main/assets/FORMAT.md) |
| add a new animal or object | [Adding a creature or object](Adding-a-creature-or-object) |
| give an animal a painted look | [Painted reference workflow](Painted-reference-workflow) |
| build for Windows, cut a release | [Building, CI and releases](Building-CI-and-releases) |

## Contributing

- Keep changes small and focused; one feature or fix per commit.
- Commit messages are one line in the [conventional commits](https://www.conventionalcommits.org/) style with a
  scope, because the release notes are generated from them: `feat(roe): …`, `fix(fox): …`, `docs(readme): …`.
  Keep scopes consistent (`creatures`, `scene`, `weather`, `events`, an animal's name, `ci`).
- Update the docs with the change: [`assets/FORMAT.md`](https://github.com/mrkuko/nightfall/blob/main/assets/FORMAT.md)
  for any new property, profile key or intent; the README and `docs/nightfall.6` for options and keys; this wiki for
  anything a user or contributor would look for.
- New images that a sprite is built from (`tools/ref/*.png`) belong in the same commit as the sprite.
