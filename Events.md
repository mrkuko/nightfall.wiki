# Events

Events are the rare moments in the forest. Only one runs at a time. The first one comes a few minutes after a
scene starts, then one every few minutes; sometimes the forest just stays quiet for a while. Each time, the event
director draws one event by weight, from those that fit the moment: the ghost walk prefers fog, the bat swarm the
early night, the dhole chase needs dholes about. In rain no event starts.

Events have their own random stream, so they never change how a seed builds the scene. You can start any of them
yourself with `--event NAME` or with a key in the playground.

| Event | `--event` | Key |
|---|---|---|
| [Fireflies](#fireflies) | `fireflies` | `f` |
| [Dhole chase](#dhole-chase) | `dholes` | `P` |
| [Bat swarm](#bat-swarm) | `bats` | `V` |
| [Ghost walk](#ghost-walk) | `ghost` | `G` |
| [Bear](#bear) | `bear` | `U` |
| [Roe deer herd](#roe-deer-herd) | `roe` | `R` |
| [Lightning and the spirit stag](#lightning-and-the-spirit-stag) | `lightning`, `stag` | `L`, `S` |

## Fireflies

The fireflies on the screen stop and hang in the air. Their blinks, out of step at first, fall into one rhythm. The
rhythm speeds up and every blink is brighter than the last, until one sudden flash lights the whole forest, and
they are gone as if they had never been there. When the director picks this event and there are only a few
fireflies, more drift in during the half minute before it starts.

## Dhole chase

A deer bursts in from one edge and runs flat out across the screen, with a pack of three or four dholes on its heels
in a loose row. Dholes that were already on the screen watch it go by and fall in. Everything small the dholes
frighten hides as the pack goes past, and the deer and the pack leave over the other edge.

Usually (about two times in three) the hunt was a success: half a minute or so later the pack comes back from that
edge at a tired walk, the first one with a piece of meat in its mouth. In the middle of the screen it puts the meat
down, the others gather round, and they eat bite by bite until it is gone.

## Bat swarm

Out of one spot, a hollow in a trunk or else a branch high up, ten to sixteen bats pour out one after another. They
rise in a loose column, then scatter across the sky in zigzags. Most leave over the edges; one or two stay and go on
as ordinary bats. It happens mostly early in the night.

## Ghost walk

Something nobody can see walks slowly through the forest. First the forest falls silent: the curious animals turn to
where it comes from, the timid ones slip away into hiding. Then pale, frosted shoe prints appear on the ground one by
one, each seeping in from heel to toe with a thread of cold mist curling up from it. A step into a puddle leaves only
a ring. The plants it passes bend aside.

The walker itself shows only in fog, where the mist parts around a tall hooded figure. In clear air there are only
the prints. It walks off the edge, or turns into the forest somewhere in the middle and dissolves upwards. After the
last step the prints go out one after another, the oldest first. It happens in any weather but rain, most often in
fog (press `3` in the playground for fog, then `G`).

## Bear

Far back, behind the two nearer rows of trees, a brown bear gallops across the forest: small with the distance, deep
in the fog, the trunks passing in front of it. Now and then it pulls up halfway, stands up on its hind legs or sniffs
the air, and runs on.

## Roe deer herd

Far back, like the bear, three to five roe deer come walking in a loose line, often with a buck among them. Somewhere
on the way they spread out: they graze, nibble leaves, lift their heads, look this way, lick a flank, and now and then
one lies down for a moment. Then they walk on and leave over the other edge. Sometimes one of them barks in alarm:
they all stop and look, and the herd bounds away.

## Lightning and the spirit stag

In the `storm` weather the lightning is calm, because this is a screensaver: mostly distant sheet flashes, a dim
blue-white glow from the sky, sometimes a double or triple flicker. Every so often a bolt strikes into the scene
behind the trunks, and the animals turn to the thunder.

Rarely, at most once in a storm, a strike leaves the **spirit stag** standing where it hit. While it is there the
forest falls still and the animals hide. A little later another strike takes it away again.

`--event lightning` (key `L`) strikes right away in any weather; `--event stag` (key `S`) strikes and brings the stag.
