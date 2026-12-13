# Testing and debugging

There is no unit test suite. NIGHTFALL is checked by building strictly, by **looking** at rendered images, by
reading the event log, and by long runs under the sanitizers. All of it works without a terminal.

## Build without warnings

```sh
make 2>&1 | grep -iE 'warn|error'          # must print nothing
make CFLAGS="-std=c99 -O2 -Wall -Wextra -pedantic -Wno-unused-parameter -Werror"   # what CI does
```

## Look at the shapes: `--sheet`

```sh
./nightfall --sheet sheet.ppm --filter fox            # every frame of the fox in one image
./nightfall --sheet sheet.ppm --filter fox --depth    # the same in the depth view (warm = closer)
./nightfall --sheet sheet.ppm --filter creature --scale 4
magick sheet.ppm sheet.png
```

`--filter` matches names and tags. Interactively, `./nightfall --gallery --assets assets` shows the clips playing,
with `d` for depth, `o` for grass in front of and behind the shape and `r` to reload edited files.

## Look at the scene: `--snap`

`--snap` runs the playground without a terminal for a given simulated time, prints the event log and the list of
creatures, and saves the last frame.

```sh
./nightfall --snap shot.ppm --seed 7 --time 60 --width 240 --rows 64 --shot-scale 4 \
    --biome swamp --weather rain --spawn fox --spawn badger
```

| Option | |
|---|---|
| `--time S` | seconds of simulated time (default 30) |
| `--width COLS --rows N` | the terminal size to simulate |
| `--shot-scale N` | enlarge the saved image |
| `--spawn NAME` (repeatable) | creatures present from the start |
| `--spawn-rate`, `--spawn-freq`, `--grass-density 0.3` | make the animal you test likely and easy to see |
| `--event NAME` | start an event at once |

The log shows what happened, with times: arrivals and departures, intents (`fox#2 → wander`), events (`a bear runs by
far back`, `fox#1 and badger#3 sniff each other and part`). At the end every creature is listed with its intent,
position and depth:

```text
  fox       #1 meet    x=191 y=110 z=125
  badger    #3 meet    x=165 y=109 z=125
```

Use those coordinates to crop the image around the animal (`magick shot.ppm -crop 360x150+X+Y shot.png`, with the
coordinates multiplied by the shot scale). Snapshots at several times make a strip that shows a behaviour step by
step. Always compare with the same seeds after a change.

## Record: `--record`

```sh
mkdir -p frames
./nightfall --snap /dev/null --seed 3 --time 40 --record frames --record-time 10 --record-fps 12 \
    --follow owl --crop 160 90
ffmpeg -framerate 12 -i frames/f%04d.ppm owl.gif
```

`--time` is the warm-up before the recording starts. `--follow NAME` keeps the camera crop on the first creature of that name. `tools/make_screenshots.sh` renders all the README images
this way (it needs ImageMagick and ffmpeg).

## Sanitizers

Anything that touches actors, places or events gets a long run under AddressSanitizer and UBSan:

```sh
make                                      # makes build/assets_embed.c
cc -std=c99 -g -O1 -fsanitize=address,undefined src/*.c build/assets_embed.c -lm -o /tmp/nf_asan
/tmp/nf_asan --snap /dev/null --seed 3 --time 900 --weather auto --spawn fox --spawn badger
```

Run several seeds; any `runtime error` or `AddressSanitizer` line is a bug.

## The rig

```sh
python3 tools/sketch_rig.py NAME | diff -q - assets/creatures/NAME.spr
```

No output means the asset is exactly what the rig makes. Run it for every creature you touched and for the ones you
did not mean to touch.

## Windows pitfalls

The Windows screensaver (`win/scr.c`) `#include`s `src/gallery.c` after `<windows.h>`, and `windows.h` defines `near`
and `far` as empty macros. A variable called `near` or `far` in `src/gallery.c` or in any header breaks only the
Windows build. Check it on Linux:

```sh
cc -std=c99 -Dnear= -Dfar= -fsyntax-only src/gallery.c
```

New options must also be mirrored in `win/scr.c` (its settings dialog and argument parsing) when they matter for the
screensaver. CI builds on Windows with MSYS2 on every push.

## Debugging behaviour

- The playground HUD (`h`) shows every creature's current intent; `d` shows places, paths and links.
- `+` / `-` change the simulation speed, `space` pauses.
- Most behaviours log a line when they start (`world_log`); add one for a new behaviour, it is the easiest way to
  find it in a `--snap` run.
- To make a rare thing happen, raise its chance on the command line (`--spawn-rate`, `--event`) rather than in the
  code.
