# Creature behaviour

The brain lives in `src/actor.c`; the types are in `src/world.h`. The per-intent rules (what exactly `shelter`,
`drink`, `meet` … do) are documented in
[`assets/FORMAT.md`](https://github.com/mrkuko/nightfall/blob/main/assets/FORMAT.md#intents-intents); this page
explains how the pieces fit together.

## Profile

A creature's character comes from the `creature` block of its `.spr`:

```text
creature
  move ground climb          # where it may move: ground climb air perch hidden
  lane 0.2                   # preferred ground row: 0 = by the trunks, 1 = the front row
  speed walk=16 run=46 climb=30
  anim idle=idle move=hop run=run look=look eat=eat groom=groom|scratch
  intents forage=5 wander=3 look=3 hide=2 leave=1
  homes bush log hollow
  fear 0.6
  curiosity 0.5
  scares rabbit mouse        # whom it frightens
  chases rabbit mouse        # whom it runs after out of curiosity
  meets badger               # whom it stops nose to nose with
  shelter rain
  point head 7 -10
end
```

## Drives and intents

Every creature has four drives that change over time: **hunger**, **fatigue**, **boredom** and **fear**. When its
plan runs out, the brain picks the next **intent** by weight: the profile's weight × the matching drive (hunger →
`forage`, fatigue → `rest`, boredom → `leave`, fear → `hide`) × a little randomness. An intent that cannot be done
right now (no free hideout, no trunk to climb, no puddle) gets weight 0.

The intents: `wander forage look groom rest hide peek leave climb perch flee follow watch pass hover sniff emerge
vanish roost chase frolic hunt shelter wallow dig bedding call drink meet`.

## Plans and steps

An intent is expanded into a **plan**: a short list (at most 16) of **steps** that are executed one after another.

| Step | Does |
|---|---|
| `ST_MOVE`, `ST_RUNTO` | walk / run along the ground to x, easing into a lane depth `z` |
| `ST_CLIMB`, `ST_PATH` | climb a trunk / move along a path (a branch, a log) |
| `ST_FLY`, `ST_HANG` | fly to a point / hang under a branch |
| `ST_ANIM` | play a logical animation for a time |
| `ST_FACE`, `ST_DEPTH` | turn towards x / step to another depth |
| `ST_ENTER`, `ST_EXIT`, `ST_PEEK`, `ST_HOLLOW`, `ST_SHELTER` | use a place: go into a hideout, come out, peek, sit in a hollow, wait under leaves |
| `ST_CHASE`, `ST_PURSUE`, `ST_HUNT` | run after a creature / keep a place behind it (events) / the owl's stoop |
| `ST_BOUND`, `ST_ROOT`, `ST_TUNNEL`, `ST_DIG`, `ST_BEDDING` | species moves: leaping, rooting, the mole underground, digging a sett, hauling bedding |
| `ST_CALL`, `ST_DRINK`, `ST_DROP`, `ST_FEED`, `ST_MEET` | the pack call, drinking, putting meat down, eating it, meeting nose to nose |
| `ST_DESPAWN` | leave the world |

Ground movement is split into short hops with little pauses (sniff, look) so it looks lively. Steps that use a
place reserve it; a place holds one creature.

## Logical animations

The brain asks for **logical** animations (`idle`, `move`, `run`, `look`, `alert`, `sniff`, `eat`, `groom`, `rest`,
`freeze`, `climb`, `play`, `call`, `drink`, `carry` …); the profile's `anim` line maps them to the sprite's clips.
Missing ones fall back sensibly (`run` → `move` → `idle`). A mapping can list variants (`rest=lie|sleep|sit`); one is
picked each time. A clip `X_in` plays once before `X` and `X_out` once after it (lying down, getting up), and the
creature does not move while they play. On a branch, `X_perch` replaces `X` when the sprite has it.

## Perception and interruption

Each tick a creature that is not driven by an event perceives the **stimuli** around it:

- `ST_DANGER` from a predator that `scares` it raises fear by distance. Running predators are felt from about
  110 px, walking ones from 50, resting ones hardly at all. In fog the radius shrinks to about a third.
- `ST_NOISE` makes the curious turn their heads.
- `ST_GLOW` draws creatures with `attracted glow` (moths).

Enough fear **interrupts** the plan: the creature freezes, flees to the nearest free hideout or off the screen, and
later peeks out. Other triggers can also break into a calm activity: a creature with `chases` may notice someone to
run after, a wary grazer (`wary`) lifts its head and may bolt, rain sends `shelter rain` creatures under the leaves,
two creatures with `meets` may come together. Each trigger names the intents it may interrupt, so, for example, a
meeting is not cut short by a chase.

## Navigation

| `move` | How it moves |
|---|---|
| `ground` | along the ground, in **lanes** of different depth: a closer lane is lower on the screen. A climber walks back to the trunk lane before it climbs. |
| `climb` | up and down trunks along `path.climbN`, onto branches along linked `path.walkN` |
| `air`, `perch` | flies to points in the sky, lands on perches (branches, tops of stumps), roosts in hollows or hangs under branches |
| `hidden` | lives in hideouts only (the eyes in the dark) |

Places come from the sprites' `point.*` properties; paths from `path.*`. The playground's debug view (`d`) shows all
of them.

## Events drive creatures too

An event (`src/event.c`) can **script** a creature: `actor_script()` replaces its plan and sets `scripted`, which
turns off its own perception and choices until the plan ends (normally by leaving). The dhole chase, the bear and the
roe deer herd work this way; the herd's alarm re-scripts every member at once. When a scripted plan is over, the
creature returns to its own brain.

## Two-creature behaviours

Some behaviours involve two creatures and are coordinated through their plans:

- **The pack** (`pack N`): following the others, calling them (`call`), sleeping in a heap (`heap`).
- **Chases**: `chases` starts a curious sprint after a creature, then `play` and `sniff`.
- **Meetings** (`meets`, step `ST_MEET`): both walk into a shared row, stand nose to nose by their `point head`, the
  first to arrive waits for the other, they sniff together, then part or the more fearful one gives way. It is the
  base for future greetings and tug-of-war in the pack.
- **The owl's hunt** (`hunts`): it eyes prey from a perch or a hollow, stoops and catches it or misses.
