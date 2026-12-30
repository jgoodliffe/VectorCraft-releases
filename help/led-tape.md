# LED tape

[← Guide](README.md)

Plan LED tape along a path: lay it, feed it, see what it draws in power and DMX, order it,
and send it to a console, a pixel-mapping program or the [Visualiser](visualiser.md).

![Tape laid in plan: a patched RGB run fed from the middle, a pixel loop fed at both ends, with feeds, cut points and drivers marked](../images/led-tape-plan.png)

The built-in tape types are generic, with typical figures and no maker's name. For a real
product, enter the figures from the maker's public spec sheet and save it as your own type.

## Lay tape

**From a path you draw**

1. In the **Lighting** tool set choose the **LED Tape** tool (⌥⇧T on a Mac; Alt+Shift+T
   elsewhere).
2. Click each corner of the run. Double-click or press Enter at the far end.

**From a line you already have**

1. Select a line, polyline, arc, circle or outline.
2. Choose **Production ▸ LED Tape ▸ Create from Selection**.

Either way is one undo step. The tool's bar sets the **Type**, which side it is **Laid**
(Centred on the path, or Left or Right of the way it runs, with its edge on the path) and the
**Feed**.

## Types

Kinds: Mono (1 channel), Tunable white (2), RGB (3), RGBW (4), RGBWW (5), COB (1) and Pixel
(3 or 4 per pixel). Profiles: flat tape of 8 to 20 mm, or neon flex. Object Info shows the
voltage, watts per metre, LEDs per metre, pixels per metre, cut length, reel length and the
longest run one feed should drive. **Save** next to the type keeps your edited type in
`LED Tape Types.json` in VectorCraft's settings folder; it appears in every type list. The
tape keeps its own copy, so the drawing opens anywhere.

## Feeds and runs

**Feed** puts power in at the **Start**, **End**, **Both ends** (each drives half) or the
**Centre** (drives both ways). A run is cut short and another feed added when it would pass the
longest run of the tape, or what one driver output carries in watts (or pixels, for a pixel
controller). Runs are whole cut lengths. Cut points show as short red ticks, feeds as yellow
dots (F1, F2…) and drivers as boxes with a line to each feed they power.

## Figures

Object Info lists length, runs and feeds, LEDs, pixels, power, DC amps at the tape's voltage and
at 5, 12 and 24 V, mains amps at 230 and 120 V (through the driver's efficiency), drivers, and
DMX channels and universes. Drivers fill their outputs, then their total watts, then a new
driver is added. Supply size is the load plus a quarter, to the next 10 W. Voltage drop is a
run limit per type, not a cable calculation.

## Power

The drivers' mains load counts in the [power planner](power-planner.md) like a light's: give
the tape a **Circuit Name** and **Circuit Number** in Object Info, or let **Power Plan** put it
on a distributor.

## Patch

Each feed is one fixture: a tape that is not pixel-addressed takes its kind's channels, a pixel
tape takes 3 or 4 channels for every pixel. **Auto Patch** packs the feeds from universe 1, or
from feed 1's patch. A pixel is never split between universes (170 RGB or 128 RGBW pixels fit
in one), and each pixel feed starts a universe of its own. You can also set a universe and
channel per feed by hand. The patched channels show on the [DMX Patch](dmx-patch.md) map, a
light on the same ones is reported as a clash, and numbering lights steps past them.

## Spec sheet and order list

**Production ▸ LED Tape ▸ LED Tape Spec** places a live report: a line per tape, its runs,
feeds and drivers, and what to order: reels rounded up (summed across tapes of a type), drivers,
power supplies, leader cable, connectors and end caps. It follows the drawing as you edit.

## Export

- **File ▸ Export ▸ MVR…** writes each tape segment as a fixture of a generated GDTF, one file
  per tape type. A pixel feed becomes one fixture per universe. Coming back in, they are plain
  fixtures.
- **Production ▸ LED Tape ▸ Export Fixture List…**: a CSV with a row per fixture (position,
  universe, address, channels, pixels, watts, driver).
- **Export Pixel Map…**: a CSV and an XML beside it with every pixel's position, universe and
  address.

## See it in the Visualiser

![The same tape lit in the Visualiser in its own colours](../images/led-tape-lit.png)

A tape is lit in its preview colour on the stage. When a recording or live DMX drives the
Visualiser, each patched tape takes its colour from its channels (each pixel its own); a tape
whose universe is missing, or any under Blackout, goes dark.

## Limits

A tape is one polyline in plan at a height. Cue levels by channel name do not drive tapes
yet, and no maker's tape or driver data is built in.

See also: [DMX patch](dmx-patch.md), [LED walls](led-walls.md), [GDTF and MVR](gdtf-mvr.md),
[Paperwork and reports](paperwork.md).
