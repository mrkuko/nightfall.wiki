<div align="center">

<img src="https://raw.githubusercontent.com/mrkuko/nightfall/main/docs/images/icon-256.png" width="112" alt="NIGHTFALL icon: an owl in a moonlit hollow">

# NIGHTFALL

**A living night forest in your terminal.**

![NIGHTFALL as a screensaver](https://raw.githubusercontent.com/mrkuko/nightfall/main/docs/images/hero.gif)

</div>

NIGHTFALL draws a procedural pixel-art woodland at night with Unicode half blocks (`▀`) and true colour. Every
scene is generated from a seed: a biome, a composition, dozens of unique trees, logs, bushes, plants and stones, set
out in depth. Creatures arrive with their own intentions. They forage, climb trees along real paths, hide in
bushes, peek out of hollows, chase each other out of curiosity and fall asleep. The weather comes and goes, and now
and then something rare happens.

It is one small C99 program with no dependencies beyond libc and libm. It runs in any modern terminal, and on
Windows also as a native fullscreen screensaver (`nightfall.scr`).

```sh
nightfall              # screensaver: watch, any key quits
nightfall --play       # playground: HUD, spawn animals, trigger events, debug view
nightfall --gallery    # browse every shape and animation
```

## Using NIGHTFALL

| Page | What you find there |
|---|---|
| [Installing and running](Installing-and-running) | downloads, building from source, terminal requirements, using it as a screensaver (also on Windows), troubleshooting |
| [Options and keys](Options-and-keys) | every command-line option, the playground and gallery keys |
| [The scene](The-scene) | how a scene is composed: rows of trees in depth, clearings, fallen trees, the foreground |
| [Biomes](Biomes) | the seven forests, their trees, ground and animals, and how to make your own |
| [Creatures](Creatures) | every animal and what it does |
| [Events](Events) | the rare happenings: fireflies, the dhole chase, the bat swarm, the ghost walk, the bear, the roe deer herd, lightning and the spirit stag |
| [Weather](Weather) | wind, fog, rain and storms, and how the animals react to them |

## Working on NIGHTFALL

| Page | What you find there |
|---|---|
| [Developer guide](Developer-guide) | start here: principles, repository layout, the everyday build and check loop |
| [Architecture](Architecture) | how a frame is made: raster and z-buffer, world, objects, places, paths, depth conventions |
| [Creature behaviour](Creature-behaviour) | the brain: drives, intents, plans and steps, stimuli, meetings, events |
| [Sprites and assets](Sprites-and-assets) | the `.spr` text format, procedural generators, biome files |
| [Adding a creature or object](Adding-a-creature-or-object) | step by step, from the sprite to the biome lists |
| [Painted reference workflow](Painted-reference-workflow) | how the newer animals get their painted look: grid, image model, rig |
| [Testing and debugging](Testing-and-debugging) | headless snapshots, sprite sheets, recordings, sanitizers, the Windows pitfalls |
| [Building, CI and releases](Building-CI-and-releases) | Makefile, Windows build, CI, packages, versioning and release notes |

## Screenshots

| | |
|:---:|:---:|
| ![Oak wood](https://raw.githubusercontent.com/mrkuko/nightfall/main/docs/images/biome-oak.png)<br>**Oak wood** | ![Spruce taiga](https://raw.githubusercontent.com/mrkuko/nightfall/main/docs/images/biome-taiga.png)<br>**Spruce taiga** |
| ![Owl hunting a mouse](https://raw.githubusercontent.com/mrkuko/nightfall/main/docs/images/owl-hunt.gif)<br>An owl catches a mouse | ![Dhole pack](https://raw.githubusercontent.com/mrkuko/nightfall/main/docs/images/dhole.gif)<br>A dhole pack plays and chases |

The source, the issue tracker and the downloads are in the [repository](https://github.com/mrkuko/nightfall).
NIGHTFALL is MIT licensed.
