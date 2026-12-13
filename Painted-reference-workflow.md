# Painted reference workflow

The fox, the dhole, the rabbit, the brown bear and the roe deer are coloured straight from painted reference sheets.
The colours, the fur and the silhouette come from the painting; the rig only samples it at sprite size and adds the
few things a painting loses when it is shrunk (one eye pixel, the nose). The rig functions are `fox()`, `dhole()`,
`rabbit()`, `bear()` and `roe()` in
[`tools/sketch_rig.py`](https://github.com/mrkuko/nightfall/blob/main/tools/sketch_rig.py); the sheets and their
grids are in [`tools/ref/`](https://github.com/mrkuko/nightfall/tree/main/tools/ref).

```text
pose list  →  empty pixel grid  →  image model paints the sheet  →  measure  →  sample in the rig  →  check
```

## 1. The grid

Pick the poses the animal needs: the ones its clips use (stand or sit, look, alert, sniff, eat, rest …), a walk cycle
and a run cycle (4–5 frames each), and a few extra poses for behaviour still to come. Twenty poses fit a sheet of
5 × 4 cells.

Draw an **empty numbered pixel grid** of that layout (for example `tools/ref/rabbit_pixgrid.png`): every cell a grid
of sprite-size squares on the flat background `#0c1012`, every fifth line brighter, the column and row numbers on
the edges. Make the cells larger than the final sprite (the rabbit: 40 × 32 for a sprite about 20 px long); the
painting is shrunk later, and a larger cell gives the image model room for detail.

For an animal that already exists you can instead put its current frames into the cells, so the model keeps the
same poses.

## 2. The prompt

Give the image model the grid and a prompt like this one, adapted to the animal:

```text
Use the attached image only as a layout guide: 5 columns x 4 rows of equal cells, each cell 40 x 32 "pixels"
(one pixel = one small square of the grid). Paint one wild European rabbit in every cell, as clean pixel art
that uses the grid squares as its pixels, seen exactly from the side, facing RIGHT, at night.

Output: the same image size and the same 5 x 4 cell positions, but REMOVE all grid lines, numbers and borders -
every cell just a plain, flat, very dark background (#0c1012). No text, no ground, no grass, no shadows.

Size and placement (in grid pixels, the same in every cell): the feet rest on row 29. Sitting, the rabbit is
about 24 px long ... Keep the rabbit the same size in all cells.

Cells, left to right:
Row 1: ...
Row 2: hop cycle frames 1-4 (... the legs clearly different in every frame) | ...

The rabbit: ... Coat: ... The eye is ONE dark pixel (no shine, no white), a small dark pink nose on the tip of
the muzzle. Moonlight from the upper right: soft lit edges on the back, head and ears, the far legs darker than
the near legs. Every figure is the same rabbit with the same colours.
```

Save the result as `tools/ref/NAME_ref.png`.

What the image models do with such a sheet:

- They keep the layout only roughly: the sheet is rescaled, the rows move, and the figures do not stand on one line
  per row. Measure, do not assume.
- Walk and run cycles: some sheets have legs that really differ from frame to frame (the bear, the roe deer, the
  rabbit), some do not (the fox: all four "walk" cells were standing). Only use cells that show the asked pose;
  otherwise build the cycle from the painted stand (below).
- An eye with a white glint, shrunk to sprite size, turns into a light pixel next to a dark one and reads as looking
  backwards. That is why the rig draws the eye itself.

## 3. Measure the painting

Find, in reference pixels:

- **The cells**: the bands of rows and columns that contain the figures.
- **The ground** of each row, or of each cell when the painting is uneven: the bottom of the feet. An airborne pose
  (a leap) takes its row's ground.
- **The column anchors**: where the grid's cell centres ended up after the rescale (a linear `x0 + pitch * column`).
- **The scale** `SP`: reference pixels per sprite pixel, from the painted length of the stand and the length you want
  in the game (the fox about 46 px, the rabbit 20, the roe deer 21 because it lives far back).
- **The eyes**: the centre of the dark spot of every painted eye, and which poses have them shut.

## 4. Sample it in the rig

Copy the structure of `rabbit()` or `roe()`:

- `sample(cell, u, v)` takes 4 × 4 points over one sprite pixel. A point counts as the animal when its colour differs
  from the background by more than 24. At least `MIN` of the 16 must (6 usually; 4–5 for thin legs and ears), and
  the pixel gets their **median** colour, which keeps crisp pixel-art detail. Sampling is limited to the cell's own
  row band, so a tall frame does not pick up the feet of the figure above.
- `build(cell, layers)` fills the frame: each pixel tries the layers from the top, the rest is the body. A layer is
  a region plus a transform, which is how the variants are made. Lone stray pixels are removed.
- **The eye** is one dark pixel: the output pixel that *sampled* the painted eye's centre, so it always moves with
  the head. Shut eyes are fur-coloured. **The nose** is a dark (or pink) pixel on the frontmost pixel of the head near
  the eye.
- **Variants** move a region by **whole pixels** only: a blink, an ear twitch, a nod, a sniffing bob, chewing, a
  scratching foot, breathing. Never turn a head by a fraction of a radian: the nose moves a pixel, the eye stays, and
  the head appears to slide round a frozen eye.
- **Walk and run cycles** that were not painted are made from the painted stand by turning each leg region round its
  hip (four-beat walk, gallop), near legs over the body, far legs under it (see `fox()` and `dhole()`).
- **Small accents** (a white chest) get their own palette class, or the median-cut palette swallows them.
- Keep every **clip name and the profile** the animal had, so its behaviour does not change; update the `anchor` and
  `point head`.

Generate to a temporary file, then copy over the asset, and check that the rig reproduces it:

```sh
python3 tools/sketch_rig.py rabbit > /tmp/rabbit.spr && cp /tmp/rabbit.spr assets/creatures/rabbit.spr
python3 tools/sketch_rig.py rabbit | diff -q - assets/creatures/rabbit.spr
```

## 5. Check it

- Look at every frame (`./nightfall --sheet sheet.ppm --filter rabbit`, or a contact sheet with the frame names): the
  legs, the eye in the same place of the head in every frame, no stray pixels, the feet staying planted when a clip
  switches.
- Look at it in scenes with several seeds (`--snap … --spawn rabbit --shot-scale 4`): its size next to the other
  animals and the plants, the depth.
- Run it for 15 minutes under the sanitizers. See [Testing and debugging](Testing-and-debugging).

Commit the grid and the painted sheet (`tools/ref/NAME_pixgrid.png`, `tools/ref/NAME_ref.png`) together with the rig
change and the regenerated `.spr`.
