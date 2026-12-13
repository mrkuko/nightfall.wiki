# Biomes

A biome decides which trees grow, what covers the ground, which plants fill the undergrowth, which animals may
arrive and how likely fog and rain are. With `--biome auto` (the default) the seed picks one, so every new scene can
be a different forest.

| Biome | `--biome` | Trees | Ground | Animals you meet most | Weather |
|---|---|---|---|---|---|
| Oak wood | `oak_wood` | oak, old oak, ivy oak, beech, some birch and dead trees | leaf litter, soil, moss | rabbit, squirrel, badger, fox, deer, boar, stag beetle, almost everyone | normal |
| Beech hall | `beech_hall` | beech | deep leaf litter, few plants | squirrel, dormouse, pine marten, owl, wildcat | a little foggier |
| Spruce taiga | `taiga` | spruce, pine | needles, moss | squirrel, owl, pine marten, dhole, boar, fox | foggier and wetter |
| Rocky pine wood | `pine_rocks` | pine, dead pine | stone, gravel, sand, no puddles | fox, weasel, wildcat, dhole, pine marten | rarely fog, less rain |
| Birch grove | `birch_grove` | birch | grass, moss | rabbit, mole, hedgehog, deer, frog, fireflies | more rain |
| Alder swamp | `swamp` | birch, dead trees | mud, moss, many puddles, many big leaves | frog, salamander, snail, slug, fireflies, bat, forest spirit | very foggy, wet |
| Mixed forest | `mixed` | a bit of everything | a bit of everything | anyone | normal |

```sh
nightfall --biome list          # print the names
nightfall --biome swamp         # force one
nightfall --biome off           # ignore biomes: anything goes, with a random floor mix
```

In the playground, `B` cycles through auto → each biome → off.

Some animals do not arrive by themselves at all: the brown bear and the roe deer only come with their
[events](Events), and the spirit stag only with lightning.

## Spawn chances

Every species has a base frequency and a cap on how many can be about at once. A biome lists who may come and
multiplies the base frequency. A species the biome does not list never arrives. Within a biome the chances add up
to 1.

`--spawn-rate NAME=F …` replaces the chance of a species on the same scale, even for a species the biome does not
list:

```sh
nightfall --spawn-rate rabbit=0                 # no rabbits
nightfall --biome birch_grove --spawn-rate dhole=0.2
```

In a biome without dholes the second line gives them 0.2 next to the biome's 1.0, so about every sixth arrival is
a dhole. `--spawn-freq` changes how often anyone arrives at all, and `--max-creatures` how many can be about at once.

## Making your own biome

Biomes are plain data in
[`assets/biomes/biomes.spr`](https://github.com/mrkuko/nightfall/blob/main/assets/biomes/biomes.spr). A biome is a
block of weighted lists (`name=weight`, no `=` means 1):

```text
biome taiga
  label       spruce taiga
  weight      1.2
  trees       trunk_spruce=5 trunk_pine=2 trunk_dead=1
  plants      fern=3 horsetail=2 grass_low=2
  ground      needles=6 moss=4 soil=1 stone=1
  creatures   squirrel=1.5 mouse owl=1.5 fox dhole weasel
  big_leaves  0.4
  weather     fog=1.4 rain=1.1
end
```

| Key | Meaning |
|---|---|
| `label` | the name shown in the HUD |
| `weight` | how often `--biome auto` picks it (default 1) |
| `trees` | the trunk generators for the main trees, the rows behind them and some background trees |
| `stumps`, `logs`, `bushes` | ground wood and the bushes animals hide in |
| `floor`, `fungi` | small scatter (litter, cones) and mushrooms |
| `plants`, `plants_near`, `plants_far` | the middle undergrowth band, the big plants close to the camera, the low plants just in front of the animals |
| `plant_density` | a multiplier of the foreground density |
| `rocks`, `moss` | multipliers of boulders and of moss patches |
| `puddles` | the expected number of puddles (the fraction is a chance) |
| `big_leaves`, `big_leaf` | clumps of huge leaves (butterbur, hosta) per 200 px of width, and which kinds |
| `ground`, `ground_scale` | the floor patches (`soil litter needles moss grass stone gravel pebbles mud sand`) and their size |
| `creatures` | who may arrive, with a multiplier of the species' base frequency |
| `weather` | `fog=2 rain=0.5`: how much more or less likely the weather patterns with that layer are |

A missing list means everything is allowed. You can try a changed file without rebuilding:
`nightfall --play --assets assets`. When you are happy, `make` packs it into the binary.
