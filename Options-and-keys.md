# Options and keys

`nightfall --help` prints the same list.

## Modes

| Command | |
|---|---|
| `nightfall [options]` | the screensaver: the living scene, no HUD, any key quits |
| `nightfall --play [options]` | the playground: the same scene with a HUD, spawn and event keys and a debug view |
| `nightfall --gallery` | the library browser: every shape with its animations |

## Scene options

These work in the screensaver and in the playground.

| Option | |
|---|---|
| `--seed N` | a reproducible scene and behaviour; the same seed builds the same forest |
| `--scene-time S` | compose a new scene every *S* seconds (`0` = never, default `600`) |
| `--biome auto\|off\|NAME\|list` | the biome: `auto` picks one by the seed (default), `off` allows anything, `list` prints them; see [Biomes](Biomes) |
| `--event NAME` | start an event right away: `fireflies`, `dholes`, `bats`, `ghost`, `bear`, `roe`, `lightning`, `stag`; see [Events](Events) |
| `--weather auto\|NAME` | `auto` (default): fog and rain come and go; or one that stays: `clear`, `mist`, `fog`, `drizzle`, `rain`, `rainfog`, `storm` |
| `--weather-in NAME` | start clear, then let *NAME* roll in as a front and stay |
| `--weather-time M` | about how long one weather lasts, in minutes (default `6`, randomly 0.6–1.4 ×; `0` = no weather) |
| `--weather-timelapse K` | the fronts move *K* times faster, everything else in real time (for recording timelapses) |
| `--spawn-freq F` | how often creatures arrive (`1` default, `2` twice as often, `0` none) |
| `--max-creatures N` | the most creatures about at once (`0` = automatic, grows with the screen width) |
| `--spawn-rate NAME=F …` | override spawn chances, e.g. `--spawn-rate dhole=0.3 rabbit=0`; see [Biomes](Biomes#spawn-chances) |
| `--grass-density F` | foreground plant density (default `1`) |
| `--grass-spread F` | randomness of the gaps between plants (`0` even … `2` clumpy, default `1`) |
| `--grass-zspread F` | how deep the foreground reaches: `0` one layer, `1` a strip by the ground, `2` half way down the dirt, `3` and more all the way to the bottom edge (default `3`); creatures walk on that ground too |

```sh
nightfall --biome taiga --spawn-rate dhole=0.4 owl=0.3
nightfall --seed 42 --scene-time 0 --grass-density 0.6
nightfall --play --biome swamp --weather rainfog
nightfall --play --event roe
```

## Authoring options

| Option | |
|---|---|
| `--assets DIR` | load `.spr` files from a folder instead of the built-in ones (`r` reloads them in the gallery) |
| `--sheet OUT.ppm [--filter X] [--depth] [--scale N] [--width PX]` | export the library, or the shapes matching *X*, to one image |
| `--snap OUT.ppm [--time S] [--spawn NAME …] [--shot-scale N] [--width COLS] [--rows N]` | run the playground without a terminal for *S* seconds of simulated time, print the event log, save the last frame |
| `--record DIR --record-time S [--record-fps F] [--follow NAME] [--crop W H]` | with `--snap`: also write the frames `f0000.ppm …` (for GIFs) |
| `-h`, `--help` / `-v`, `--version` | |

How these are used for development is on [Testing and debugging](Testing-and-debugging).

## Playground keys

| Key | | Key | |
|---|---|---|---|
| `q` | quit | `space` | pause |
| `l` | a new scene | `+` / `-` | simulation speed |
| `B` | next biome (auto → each biome → off) | `n` | someone arrives now |
| `h` | toggle the HUD | `d` | the debug view: places, paths, links |
| `W` | roll in the next weather | `1`–`7` | pick a weather and keep it: clear, mist, fog, drizzle, rain, rainfog, storm |
| `0` | weather back to auto | `L` | a lightning strike now |
| `S` | a strike that brings the spirit stag | `f` | the fireflies event now |
| `P` | a dhole pack chases a deer now | `V` | a bat swarm pours out now |
| `G` | the ghost walk now (the figure shows in fog: press `3`) | `U` | a bear goes by far back between the trees |
| `R` | a roe deer herd comes far back between the trees | | |

**Spawn a creature:** `r` rabbit · `s` squirrel · `x` fox · `o` owl · `v` bat · `e` eyes · `g` spirit · `j` deer ·
`b` boar · `c` wildcat · `m` mole · `w` weasel · `p` dhole · `k` pine marten

The debug view (`d`) draws the paths creatures move along: pink = climbing lanes, blue = walkways, orange = hanging
lines, yellow = links between paths, crosses = hideouts and perches.

![The playground debug view](https://raw.githubusercontent.com/mrkuko/nightfall/main/docs/images/playground.png)

## Gallery keys

| Key | | Key | |
|---|---|---|---|
| `←` `→` | previous / next shape | `↑` `↓` | previous / next animation |
| `space` `.` `,` | pause, step, step back | `z` | zoom |
| `d` | depth view (warm = closer) | `o` | grass blades in front of / behind the shape |
| `f` `m` `b` | flip, walk, background | `p` | properties and the creature profile |
| `s` | regenerate a procedural shape with a new seed | `r` | reload the assets (with `--assets`) |

![The gallery: a dhole's frames in colour and in the depth view](https://raw.githubusercontent.com/mrkuko/nightfall/main/docs/images/gallery.png)
