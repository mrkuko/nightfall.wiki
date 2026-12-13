# Weather

## Wind

A slowly turning wind sends gusts through the forest from one side, with calm in between. Every plant is a damped
spring: it sways as a gust passes and settles again. An animal walking through the grass bends only the plants it
actually brushes against.

## Fog and rain

Fog and rain are two independent layers. Each has a strength and a **front** that travels with the wind:

- A **fog bank** pours in from the side along the forest floor (its lower part leads) and rolls out the same way. Fog
  is thicker near the ground and in the distance, and drifts in wisps.
- A **rain front** sweeps across: first a drop here and there, then thicker, with slanted streaks (the closer ones
  longer and faster), splashes on the ground and rings in the puddles. Rain darkens the scene a little.

Because the layers are separate, fog can roll out while rain is arriving, and "a little fog, a lot of rain" is simply
two layers at different strengths.

![The weather patterns: clear, mist, fog, drizzle, rain, rain and fog](https://raw.githubusercontent.com/mrkuko/nightfall/main/docs/images/weather-patterns.png)

| Pattern | Fog | Rain |
|---|---|---|
| `clear` | – | – |
| `mist` | light | – |
| `fog` | thick | – |
| `drizzle` | light | light |
| `rain` | – | heavy |
| `rainfog` | medium | medium |
| `storm` | a little | heavy, with [lightning](Events#lightning-and-the-spirit-stag) |

With `--weather auto` (the default) a weather lasts a few minutes, then the next one rolls in. Clear nights are the
most common. The [biome](Biomes) tilts the odds: the alder swamp is foggy, the rocky pine wood rarely is.

```sh
nightfall --weather fog              # fog that stays
nightfall --weather-in rain          # start clear and let the rain roll in
nightfall --weather-time 2           # change the weather about every 2 minutes
nightfall --weather-time 0           # no weather at all
```

In the playground: `W` rolls in the next weather, `1`–`7` pick one and keep it, `0` goes back to auto.

![A rain front sweeps in and a dhole pack runs under the hosta leaves](https://raw.githubusercontent.com/mrkuko/nightfall/main/docs/images/weather-rain.gif)

## How the animals react

- **Rain.** Dholes, foxes, wildcats, badgers, weasels, rabbits and hedgehogs break off what they are doing and go to
  the nearest free spot under the big leaves of butterbur or hosta (running in heavy rain). They lie there until it
  has been dry for a few seconds, shake themselves off and carry on. Drops land on the leaves (a splash, the leaf
  twitches) and it stays dry underneath; the hosta tips keep dripping for a while after the rain stops.
- **Fog.** Animals see a predator later (in thick fog at about a third of the distance), and chases only start close
  by. The owl hunts by ear: it goes only for prey that moves, sniffs or eats.
- **Storm.** The animals turn to the thunder. The ghost walk does not happen in rain; it prefers fog, where its
  figure shows.

![Fog rolling in from the left, a timelapse](https://raw.githubusercontent.com/mrkuko/nightfall/main/docs/images/weather-fog.gif)
