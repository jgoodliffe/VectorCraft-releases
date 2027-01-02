# LED tape

[← Guide](README.md)

Plan LED tape along a path: lay it, feed it, see what it draws in power and DMX, order it,
and send it to a console, a pixel-mapping program or the [Visualiser](visualiser.md).

![Tape laid in plan: a patched RGB run fed from the middle, a pixel loop fed at both ends, with feeds, cut points and drivers marked](../images/led-tape-plan.png)

Most built-in tape types are generic, with typical figures. Four City Theatrical QolorFLEX tapes
have the voltage, watts, LED spacing, cut length and width from the maker's own sheets; those
give no longest run, so it's set to one 5 m reel. For another product, enter the figures from
the maker's public spec sheet and save it as your own type.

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

Tape on a pipe or truss goes with it once you [attach it](hanging-positions.md#tie-tape-lasers-and-effects-to-it).

## Make it climb

![Tape round a doorway, up a ramp and on a post](../images/led-tape-climb.png)

Every corner of a tape can have its own height. In Object Info, pick a **Corner** and set its
**Corner Height**; the tape runs straight from one corner to the next.

- **Add Upright** goes straight up at the chosen corner, with everything after it. For a doorway,
  add one at the first corner and one at the last, then set the last corner's height to the floor.
- **Even Slope** makes one steady slope from the first corner to the last.
- **Stand Up** stands the whole tape on its first corner, as long as it is.
- **Level** puts it all back at one height.

Lengths, power, feeds and orders use the real length, and the 3D view, pixel map and MVR put each
pixel at its own height. On plan an upright is a ring.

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

## Placed drivers

Until you place one, each tape draws the drivers it needs beside itself. To stand them in the drawing and share them:

- Select one or more tapes and choose **Production ▸ LED Tape ▸ Place Drivers**. Tapes with the same driver type and
  voltage share: each driver takes the nearest tapes that fit on it before another is added. Select a placed driver as well and it
  fills up first.
- **Add Driver** puts one on the pointer. Then tick it under **Plugs Into** in a tape's Object Info.

Move a driver and its leaders follow, and are ordered to their new length. Its Object Info has the driver's figures, its
size (a generic case until you type one), its circuit and what is on each output. It warns of tapes of different voltages,
too many watts or too many pixels. Feeds a driver has no room for go back to a driver of the tape's own. Tapes take
outputs in the order of their names, so adding one can renumber the outputs after it.

### Power supplies

Where the drivers or decoders run from DC, select them and choose **Production ▸ LED Tape ▸ Place Power Supplies**. Drivers of one
voltage share a supply up to 600 W, a planning figure, and each is sized for its load plus a quarter. Select a placed supply as well
and it fills up first. To feed a driver from another supply, or from the mains again, use **Powered From** in its Object Info.

The supply then has the mains load and the circuit. It warns when it carries too many watts or a driver with tape of another
voltage. The LED Tape Spec orders it once, with the cable to each driver. That length is straight there, and up or down. Cable size
and voltage drop aren't worked out.

![Two LED drivers fed from one power supply](../images/led-tape-supplies.png)

### Leaders as cables

Leaders start as dashed lines. Select tapes or placed drivers and choose **Production ▸ LED Tape ▸ Draw Leaders as Cables** to
give each feed on a placed driver a numbered cable, from the driver's output to the feed. Drag its corners to route it. Its
ends follow the driver and the tape, and a tape that moves to another output takes its leader along.

They are listed with the other [cables](cables-power.md), with their conductors and length, and come off the leader cable in the LED
Tape Spec so nothing is ordered twice. Delete one and its dashed line comes back.

![LED tapes on shared drivers with their leaders as numbered cables](../images/led-tape-leaders.png)

## Figures

Object Info lists length, runs and feeds, LEDs, pixels, power, DC amps at the tape's voltage and
at 5, 12 and 24 V, mains amps at 230 and 120 V (through the driver's efficiency), drivers, and
DMX channels and universes. Drivers fill their outputs, then their total watts, then a new
driver is added. Supply size is the load plus a quarter, to the next 10 W. Voltage drop is a
run limit per type, not a cable calculation.

## Power

The drivers' mains load counts in the [power planner](power-planner.md) like a light's: give
the tape a **Circuit Name** and **Circuit Number** in Object Info, or let **Power Plan** put it
on a distributor. A placed driver is the load instead of its tapes, and has the circuit, and a power supply is the load
instead of its drivers.

## Patch

Each feed is one fixture: a tape that is not pixel-addressed takes its kind's channels, a pixel
tape takes 3 or 4 channels for every pixel. **Auto Patch** packs the feeds from universe 1, or
from feed 1's patch. A pixel is never split between universes (170 RGB or 128 RGBW pixels fit
in one), and each pixel feed starts a universe of its own. You can also set a universe and
channel per feed by hand. Lengthen or shorten the path and each feed keeps its patch. The patched channels show on the [DMX Patch](dmx-patch.md) map, a
light on the same ones is reported as a clash, and numbering lights steps past them.

## Spec sheet and order list

**Production ▸ LED Tape ▸ LED Tape Spec** places a live report: a line per tape, its runs,
feeds and drivers, and what to order: reels rounded up (summed across tapes of a type), drivers,
power supplies, leader cable, connectors and end caps. A placed driver is listed with what is on each output and ordered once. It follows the drawing as you edit.

## Export

- **File ▸ Export ▸ MVR…** writes each tape segment as a fixture of a generated GDTF, one file
  per tape type. A pixel feed becomes one fixture per universe. They come back in
  as the same tape, moved, turned or patched again if the other program did that to all of it. If it changed only some of
  them, or dropped VectorCraft's own data from the file, they come in as fixtures. Placed drivers go out as plain 3D shapes.
- **Production ▸ LED Tape ▸ Export Fixture List…**: a CSV with a row per fixture (position, turn, climb,
  universe, address, channels, pixels, watts, driver).
- **First Fixture ID** in Object Info numbers the tape's fixtures, one ID for each. All three exports carry it, and the pixel map says which fixture every pixel is in.
- **Export Pixel Map…**: a CSV and an XML beside it with every pixel's position, universe and
  address, and a fixture list for MADRIX 5 when the tape is patched.

### Into MADRIX 5

The third file, named **… MADRIX.csv**, has a row for each patched pixel.

1. In MADRIX's Patch Editor, import it as a CSV fixture list with a comma between fields, double quotes round text and **Use Header Line** on.
2. Assign each column to the setting of the same name, and set the DMX index to **1-Based**.
3. Choose a MADRIX fixture for each product. Its name ends with the colour order and channels, such as `GRB 3 ch`.

Tape all at one height comes in as a plan with upstage at the top. Tape at different heights comes in as seen from the
front, with depth as Z. One MADRIX pixel is one tape pixel, or finer where slanting tape needs it. The file follows
MADRIX's published import settings and hasn't been tried in MADRIX itself.

## See it in the Visualiser

![The same tape lit in the Visualiser in its own colours](../images/led-tape-lit.png)

A tape is lit in its preview colour on the stage. When a recording or live DMX drives the
Visualiser, each patched tape takes its colour from its channels (each pixel its own); a tape
whose universe is missing, or any under Blackout, goes dark.

## Limits

A tape bends only at the corners of its path, and lies flat across the way it climbs. Cue levels by channel name do not drive tapes
yet, and no maker's tape or driver data is built in. The voltage lost along a leader isn't worked out. A leader whose driver is deleted stays, unplugged, until its feed is on another.

See also: [DMX patch](dmx-patch.md), [LED walls](led-walls.md), [GDTF and MVR](gdtf-mvr.md),
[Paperwork and reports](paperwork.md).
