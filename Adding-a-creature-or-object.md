# Adding a creature or object

Interaction is never hard-coded to a sprite. A sprite **advertises** what can be done with it through properties
(`point.*`, `path.*`, `leaves`, tags, a `creature` profile) and the world and the brains read them. So a new thing is:
make the sprite, export the right properties, and only when no existing behaviour fits, add a new place type or
intent. Always look for an existing mechanism first.

## 0. Decide what it is

- **Decoration** (a new plant, a stone): a generator, tags, a sway clip.
- **A hideout, perch or climbable thing**: a generator plus `point.*` properties (place types `peek`, `entry`, `top`,
  `shelter`, `under`, `perch`, `hollow`, `hollow_eye`, `sett`) or `path.climbN` / `path.walkN` / `path.hangN`.
- **A living thing**: a `.spr` with a `creature` profile; new behaviour only if nothing existing fits.
- **Something that only happens now and then** (a herd passing far back): an [event](#event).

## 1a. A creature

1. **The sprite.** Add a `def name(out)` to `tools/sketch_rig.py` and register it in `CREATURES`. For a painted look
   follow the [Painted reference workflow](Painted-reference-workflow); otherwise copy a similar animal built from
   shapes (`owl`, `mouse`, `badger`, `quad` / `emit_quad` for four-legged ones). Everything faces right; far legs
   `z-2`, near legs `z+1`.
2. **Generate** to a temporary file and copy:
   `python3 tools/sketch_rig.py NAME > /tmp/x.spr && cp /tmp/x.spr assets/creatures/NAME.spr`.
3. **The profile** (`creature` block): `move`, `lane`, `speed`, `anim`, `intents` weights, `homes`, `fear`,
   `curiosity`, and as needed `scares`, `chases`, `meets`, `hunts`, `shelter rain`, `pack N`, `point head` (where the
   head is: used for peeking out of openings and for meetings), `point mouth` (drinking). Keep the clips the profile
   names; a clip `X_in` / `X_out` plays automatically around `X`.
4. **Let it arrive.** Add it to `SPECIES[]` in `src/gallery.c` (name, base frequency, how many at once) and list it in
   the biomes that should have it (`creatures NAME=weight` in `assets/biomes/biomes.spr`). A species no biome lists
   never arrives, unless with `--spawn-rate`.
5. **Let others react.** Add its name to the `scares`, `chases`, `meets` or `hunts` lists of the animals that should
   notice it, and add it to theirs where it should notice them.
6. Optionally a spawn key in the playground (`src/gallery.c`) and a line in the README.

## 1b. A procedural object (`src/gen.c`)

```c
static void gen_thing(sprite_t *s, uint64_t seed)
{
    rng_t r = rng_seed(seed);              /* the only randomness: every instance differs */
    /* choose the parameters once, outside the frame loop, so every sway frame shows the same plant */
    for (int fi = 0; fi < SWAY_FRAMES; fi++) {
        float bend = sway_bend(fi);
        char name[16];
        snprintf(name, sizeof name, "bend%d", fi);
        frame_t *f = sprite_add_frame(s, name, W, H, W / 2, H - 1);   /* anchor: the base on the ground */
        /* draw with cv_line / cv_disc / cv_capsule / cv_leaf / cv_set(f, x, y, colour, z) */
        frame_rimlight(f, C_MOON, 0.1f);   /* the moonlit rim */
    }
    add_sway_clips(s, 0);                  /* idle, the param clip `sway`, rustle_l / rustle_r */
    set_point(s, "shelter0", dx, dy);      /* interaction points, relative to the anchor */
}
```

Register it at the bottom of the file: `{ "thing", gen_thing, "plant ground sway" }`.

Rules that bite:

- **Depth.** The `z` of `cv_set` is a per-pixel offset, higher is closer. What creatures walk behind gets a lower z,
  what is in front a higher one. A creature must never show through a roof: draw roofs in front.
- **Coordinates.** Compute exported points from the same geometry you drew (take them from the middle sway frame),
  relative to the anchor, unmirrored; the engine mirrors flipped objects.
- **NaN.** `powf` of a negative number with a fractional exponent gives NaN, which silently corrupts exported
  points. Clamp with `fmaxf(0, …)`.
- **Variety.** Random asymmetry, skipped parts and a slightly varied palette, so no two neighbours look alike.
- Size variants are thin wrappers: `gen_x_big(s, seed) { gen_x_scaled(s, seed, 1.3f); }`.

## 2. Put it into the scene

The scene composer (`build_scene` in `src/gallery.c`) picks objects from the biome lists through
`BP("key", ALL_X)`: `trees stumps logs bushes floor fungi plants plants_near plants_far rocks moss puddles big_leaf`.
Add the new name to the default `ALL_*` array (used without a biome) **and** to the biomes that should have it. A
genuinely new category needs a new key parsed in `gallery.c`, documented in the header of `biomes.spr` and in
`FORMAT.md`. The depth and position of a category are set in its placement loop (a z range,
`world_ground_at(…) + dy`); see the depth table on [Architecture](Architecture).

Places are made automatically from `point.*` by `world_places_from_object` (`src/world.c`), and paths from `path.*`
are linked by the world. A **new place type** needs a `PL_*` in `world.h`, its `point.` key parsed in
`world_places_from_object`, and an intent that uses it.

## 3. New behaviour

Reuse first: the stimuli (`ST_DANGER`, `ST_NOISE`, `ST_GLOW`), the places and the intents that target them
(`IN_SHELTER`, `IN_HIDE`, `IN_ROOST` …), the rain props (`leaves`, `drips`), the meeting (`meets`).

A new intent needs:

1. `IN_X` in the enum in `src/world.h` and its name in `INTENT_NAMES` in `src/actor.c` (the names are what profiles
   use);
2. a plan builder that turns it into steps (existing `ST_*`, or a new `ST_X` handled in `exec_step`);
3. a weight in the brain (the profile weight × a drive; 0 when it cannot be done);
4. any new profile key parsed in `profile_parse`;
5. a paragraph in `assets/FORMAT.md`.

Lessons learned the hard way:

- `nact` shrinks when the last actors die: validate stored actor indices, and store the actor's id next to its slot
  (`(slot << 16) | (id & 0xffff)`, as the events do) to notice a reused slot.
- Choose a side or a target point **once**, not every tick, and clamp targets to the screen.
- A place holds one creature: free it on every way out (`actor_script` frees it for you).
- `plan_interrupt` restarts the current step, so guard one-shot effects inside a step with a flag.
- A trigger that breaks into calm activities must list which intents it may interrupt, or two behaviours will fight
  (a chase cutting a meeting short).

## Event

A rare happening with its own actors goes into `src/event.c`: an `EV_*` value in `src/world.h` (before `EV_COUNT`),
a `start_x()` that spawns and scripts the actors with `actor_script()`, an `update_x()` that watches them and ends the
event, a weight in the director in `events_update`, a name in `event_start` (so `--event x` works), optionally a key
in the playground, and a paragraph in the comment at the top of the file. Events use `e->rng`, never the world's
stream. The bear (`start_bear`) is the smallest example; the roe deer herd (`start_roe`) shows a group and a mid-event
change of plan.

## 4. Check it

Follow [Testing and debugging](Testing-and-debugging): build without warnings, look at the sheet and at snapshots
with several seeds, read the event log, run it for 15 minutes under the sanitizers.

## 5. Document it

`assets/FORMAT.md` for any new property, profile key or intent; the README and `docs/nightfall.6` for options and
keys; the wiki pages a user would look at ([Creatures](Creatures), [Events](Events)).
