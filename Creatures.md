# Creatures

Every animal has its own small brain. It feels hunger, tiredness, boredom and fear, and from these and its own
character it picks what to do next: forage, wander, look round, groom, rest, hide, climb, leave. Each choice becomes
a short plan (walk there, climb this trunk, enter that bush, peek out, play an animation). Danger, noises and other
animals can interrupt the plan at any time. How this works inside is on [Creature behaviour](Creature-behaviour).

![The creature sheet](https://raw.githubusercontent.com/mrkuko/nightfall/main/docs/images/creatures-sheet.png)

Animals arrive from the edges of the screen, or come out of a hideout, by the chances of the [biome](Biomes). They
leave when they are bored, frightened away or done.

## Small mammals

| Animal | What it does |
|---|---|
| **Rabbit** | Hops about, sniffs, grazes, washes its face and scratches behind an ear, sits up tall when alert, freezes flat when something dangerous is near and bolts into a bush, under a log or into a hollow. When it is happy among other animals it does a twisting leap (a binky). Painted look. |
| **Squirrel** | Climbs trunks along real climbing lanes, runs out onto branches, eats up there, flicks its tail, hides in hollows. |
| **Mouse** | Darts about close to the camera, sniffs, eats, grooms, freezes; very shy, lives under logs, in bushes and hollows. |
| **Dormouse** | A climber like the squirrel, smaller and shyer; lives in hollows and bushes. |
| **Hedgehog** | Shuffles along sniffing; curls into a ball when frightened. |
| **Mole** | Surfaces out of a fresh molehill, sniffs about, digs, and vanishes underground again, leaving molehills behind. |
| **Weasel** | Quick and nervous; looks round a lot, frightens mice and frogs, hides in logs, brushwood and bushes. |

## Predators

| Animal | What it does |
|---|---|
| **Fox** | Trots, sniffs, sits, chases rabbits, mice and moles out of curiosity and pounces. Small animals keep away from it. Meets a badger nose to nose now and then. Painted look. |
| **Badger** | Forages and sniffs along the ground. Digs its own sett in a few stages (soil flies, the hole grows), dives in nose first and comes out head first, peeks out. Rakes bedding together and shuffles backwards with it into the sett. Meets a fox nose to nose now and then. |
| **Wildcat** | Stalks low, sits, looks round; rabbits, mice, squirrels and weasels keep away. |
| **Pine marten** | Climbs high, walks and rests along branches with its legs and tail hanging down, lives in hollows, chases squirrels and mice. |
| **Dhole** | A wild dog living in packs of up to four. The pack plays, chases small animals, whistles to call the others, sleeps together in a heap, rolls on its back in something it smelled, drinks from puddles and goes under big leaves when it rains. It is also the hunter in the [dhole chase](Events#dhole-chase). Painted look. |

## Large animals

| Animal | What it does |
|---|---|
| **Deer** | Grazes with its head down, lifts it now and then to listen, and sometimes bolts away in long leaps. Rests for a long time. |
| **Wild boar** | Roots along the ground leaving turned-up earth behind, wallows, shakes itself; noisy, scares the small animals. |
| **Brown bear** | Only far back between the trees, with the [bear event](Events#bear). Painted look. |
| **Roe deer** | Does and a buck with short antlers, only far back, with the [roe deer herd](Events#roe-deer-herd). Painted look. |

## Birds and bats

| Animal | What it does |
|---|---|
| **Owl** | Perches on branches, roosts in a hollow where only its glowing eyes show, pokes its head out, sleeps. It hunts mice: it glides over, stoops in a dive, strikes with spread talons, and either flies off with the mouse in its talons or misses. In fog it hunts by ear. |
| **Bat** | Flits about and hangs upside down under branches. Also comes in a [bat swarm](Events#bat-swarm). |

## Small things

| Animal | What it does |
|---|---|
| **Frog** | Hops close to the camera, croaks, rests; lives under stones and logs. |
| **Salamander** | Walks very slowly, hides under logs and brushwood. |
| **Snail**, **slug** | Crawl very slowly; the snail pulls into its shell when frightened. |
| **Beetle**, **stag beetle** | Crawl along the ground; the stag beetle now and then rears up with its jaws open in a threat pose. |
| **Moth** | Flutters about and is drawn to things that glow, such as fireflies and the forest spirit. |
| **Firefly** | Blinks slowly and drifts; sometimes they [synchronize](Events#fireflies). |

## The mysterious ones

| Creature | What it does |
|---|---|
| **Eyes in the dark** | Pairs of eyes light up in a bush, a hollow or under a log, watch, follow something with their gaze and go out again. |
| **Forest spirit** | A small glowing figure that wanders, looks round and hides. |
| **Spirit stag** | A huge glowing stag that only comes with a [lightning strike](Events#lightning-and-the-spirit-stag). While it is there the forest falls still and the animals hide. |

## How animals react to each other and to the world

- **Fear.** Predators frighten the animals on their list. Running or chasing they frighten from far away; walking
  less; resting they are hardly noticed. A frightened animal freezes, then runs to the nearest free hideout (a bush,
  a log, a hollow, a sett) or out of the picture, and later peeks out.
- **Curiosity.** Foxes, dholes and martens sometimes dash after a rabbit or a mouse, then play and sniff. It is not
  hunting; nobody gets hurt. Only the owl really hunts.
- **Meeting.** A fox and a badger that come close may meet nose to nose, sniff each other and then part, or one of
  them gives way.
- **Rain.** Dholes, foxes, badgers, rabbits, hedgehogs and others go under the big leaves of butterbur and hosta,
  lie there until it has been dry for a while and shake themselves off. See [Weather](Weather).
- **Fog.** Animals see a predator later and notice whom they could chase only close by.
- **Noises.** A rustling bush, a call or a thunderclap makes curious animals turn their heads.
- **Depth.** Ground animals walk in rows of different depth, from right by the trunks down to the foreground plants,
  so they pass in front of and behind each other, the plants and the logs.

## Painted look

The fox, the dhole, the rabbit, the brown bear and the roe deer are coloured straight from painted reference sheets;
the deer, the boar and the spirit stag take their coat from one. The other animals are built from simple shaded
shapes and will be repainted one by one. How it is done: [Painted reference workflow](Painted-reference-workflow).
