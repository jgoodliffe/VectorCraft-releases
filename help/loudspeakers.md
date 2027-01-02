# Loudspeakers

[← Guide](README.md)

Place loudspeakers and line arrays, aim them, fly them from hoists, time delays and
map the sound level over the audience. The levels are planning estimates for laying
out a system, not an acoustic prediction.

The tools are in the **Audio/Video** tool set: **Loudspeaker** and **Listening Plane**
(with **Video Screen**, see [Video](video.md)). Neither has a default key.

## Kinds of loudspeaker

Pick the kind on the Tool bar before you click, or change it later in Object Info
(**Kind**).

| Kind | What it is | Height means | Defaults |
|---|---|---|---|
| Loudspeaker | A point-source box | Bottom of the box | 90° × 40°, 132 dB, 25 kg, 3 m up, tilted 10° down |
| Line Array | A column of boxes hung from a frame, each splayed from the one above | Trim (top of the array) | 8 boxes, 100° × 10°, 138 dB, 45 kg a box, trim 9 m, 3° splay |
| Subwoofer | A floor-standing sub | Bottom | Omnidirectional, 136 dB, 60 kg |
| Monitor Wedge | A floor wedge tilted up at the performer | Bottom | 60° × 40°, 130 dB, 18 kg, tilted 35° up |
| Ceiling Speaker | A round can set in the ceiling, its grille flush at its height, firing straight down | Grille height | 90° × 90°, 104 dB, 3 kg, 3 m |

## Place a loudspeaker

1. Choose the **Loudspeaker** tool.
2. In the Tool bar, pick the kind. If the drawing has speaker types in its
   catalogue, pick one from **Catalog:** (see below), or leave it at `<Generic>`.
3. To change the height, click the Tool preferences button at the right of the Tool
   bar. In **Loudspeaker Tool Preferences**, set **Bottom:** (or **Trim:** for a line
   array). For a line array also set **Boxes:** and **Splay:**.
4. Click where the speaker stands.
5. Click where it should aim. The speaker turns to face that point.

![The Loudspeaker tool with its Tool Preferences; the sample's arrays show their coverage wedges in plan](../images/loudspeakers-tool-prefs.png)

In plan the speaker shows its cabinet footprint, its front, and its horizontal
coverage as a dashed wedge out to its **Coverage Range**. A ceiling speaker shows its
coverage as a circle where it reaches seated ear height (1200 mm).

To place a real model, open the **Resource Manager**, go to the **Libraries** tab and
choose the **Loudspeakers** category. Use an item (double-click it, or select it and
click **Use**) and the Loudspeaker tool is set up with that model's size, coverage,
SPL and weight for the next speaker you place.

## Object Info

Select a speaker to see and change it in the **Object Info** palette.

| Field | What it does |
|---|---|
| Kind, Model | The kind and the make and model text |
| Type | A type from the drawing's speaker catalogue; see below |
| Hung From | A hoist or rigging point it is flown from, or Not flown |
| Delayed From | The main speaker it is timed to, or Not delayed |
| X, Y | Position in plan |
| Bottom (a single box) or Trim (Top) (a line array) | Height of the bottom of the box, or the top of a line array |
| Rotation, Tilt | Aim in plan, and up (+) or down (−) |
| Boxes, Splay, Box Angles | Line arrays only; see below |
| Box Width, Box Depth, Box Height | Size of one box |
| Coverage H × V | Horizontal and vertical coverage angles (where the level is 6 dB down) |
| Asymmetrical, Ranges, Shown Range, Coverage Shadow | See "Coverage and dispersion" |
| Max SPL (1 m) | The box's maximum level at 1 m |
| Weight per Box (kg) | One box's weight |
| Coverage Range | How far the coverage wedge is drawn |
| Power per Box | Mains draw of a self-powered box; 0 for a passive one. Most self-powered models in the library bring their own |
| Circuit Name, Circuit Number | Shown when Power per Box is above 0 |
| Line, Impedance, Power RMS / Peak, Tap | Electrical spec; see below |

Read-only rows show the **Vertical Coverage** of a line array, the **Total Weight**,
the **Lowest Point**, the **SPL at Range** and the **Amplifier Load**.

### How the level is estimated

**SPL at Range** is the maximum SPL at 1 m, plus 10·log10 of the number of boxes,
less 6 dB for each doubling of distance. The listening plane works per box: each box
loses level off its axis against its coverage angles, and a box heard from behind loses
18 dB more. Levels from several boxes and speakers add as power. There is no room, air
absorption or interference: treat every figure as a planning estimate.

## Line arrays

A line array hangs from its trim height. Each box is splayed down from the one above
it by **Splay**. To give each box its own angle, type them in **Box Angles**, from the
second box down, separated by commas (for example `0.5, 1, 2, 4`). Boxes you don't
list use the Splay.

The array draws in 3D box by box. In 3D views and sections, rays show its vertical
coverage: along the top and bottom edges (the top and bottom boxes) and the middle,
out to the range or the floor.

### Configure Array

To mix up to three kinds of box under one bumper, for example eight long-throw boxes
over four downfills:

1. Select the line array.
2. In Object Info, under **Configure Array**, click **+ Box Type**.
3. Set the model, the count, the weight, the height, the coverage (H × V), the
   maximum SPL and the depth for that type.
4. Click **+ Box Type** again for the next type below it. Click **×** to remove one.

The boxes take their type from the top down. Each type stacks, splays, weighs and
sounds as itself, and **Boxes** shows what the array is made of (for example
`8 × K2 + 4 × K3`).

## Coverage and dispersion

- **Asymmetrical**: tick it to set each half-angle from the aim on its own: **Left /
  Right** and **Up / Down**.
- **Ranges**: click **+ Range** to add the coverage at a frequency (Hz, H × V). A horn
  narrows as the frequency rises. Pick the one to use in **Shown Range**; it is drawn
  and used for levels and listening planes. **Nominal** uses Coverage H × V.
- **Coverage Shadow**: tick **at ear height** and set the height to see, dotted in
  plan, where the coverage lands on the listeners.

## The speaker catalogue

The catalogue is a list of your own speaker types, saved in the drawing.

- **Save a type**: select a speaker you have set up, click **Save Type to
  Catalog…**, type a name, then **Save Type** (or **Replace Type** if the name exists).
  The type keeps its size, coverage, SPL, weight, range, power and electrical spec. A
  line array's type is an array preset: it also keeps the boxes, splay, box angles
  and frame weight.
- **Apply a type**: pick it in **Type**. The speaker takes the type's data and its
  Model becomes the type's name. Its position, aim and hanging stay as they were.
- **Place by catalogue**: pick the type in **Catalog:** on the Tool bar before you
  click.
- **Delete a type**: select a speaker of that type and click **Delete Type**. Speakers
  keep their data.

## Fly an array from hoists

1. Place hoists with the **Hoist** tool (see [Rigging](rigging.md)).
2. Select the speaker. In **Hung From**, pick the hoist. Rigging points are listed too,
   marked "(point)", for a dead hang.
3. Set **Frame Weight**: the fly bar and its hardware.
4. For a second pick, choose a hoist in **Rear Pick**, and set **Pick Spacing** (the
   distance between the front and rear pick points along the aim).

**Flown Weight** shows the boxes plus the frame. With two picks it shows how the
weight splits between front and rear, from the array's centre of gravity (which
depends on the splays). If the centre of gravity falls outside the picks the row
turns to a warning colour: the array would tip. Move the picks apart or change the
splays.

The flown weight loads the hoists in the Rigging Report, the Hoist Report and the
**Load Overview**.

## Time a delay speaker

1. Select the fill or delay speaker.
2. In **Delayed From**, pick the main speaker it is timed to.
3. Set **Precedence**: extra milliseconds so the main is heard first.

**Delay** shows the distance between the two speakers' acoustic centres (in 3D, with
their layer elevations) at 343 m/s, plus the precedence.

## Electrical spec

In **Line**, choose **Low impedance**, **70 V constant voltage** or **100 V constant
voltage**.

- Low impedance: set the box's **Impedance** and its **Power RMS / Peak**.
- Constant voltage: set the transformer **Tap** in watts.

**Amplifier Load** shows what the speaker puts on its amplifier channel, with all
its boxes in parallel on one channel. Self-powered boxes draw mains power from
**Power per Box**; give them a circuit and they count in the power reports (see
[Cables and power](cables-power.md)).

## Map SPL with a listening plane

A listening plane samples the level from every loudspeaker on a grid at the
listeners' ear height and colours each cell.

1. Choose **Listening Plane**. Set **Ear Height** above the audience surface
   (for example 1200 mm for seated listeners) and the sampling **Spacing**.
2. In **Corner to Corner** mode click opposite corners. In **Create Polygon**
   mode click successive corners and return to the first one to close the outline.
3. To start from a seating layout, stage deck, extrusion, closed outline or
   3D polygon, select it and choose **Production ▸ Event ▸ Create Listening
   Plane from Object**. Each new plane is independent of its source. A seating
   layout uses its clipping boundary or the convex hull around the seats.
4. In Object Info, choose a **Surface Vertex** and adjust its X, Y and
   **Surface Z** values to follow the rake. Turn off **Same as X** to change
   the spacing between rows independently.

A surface must have a single closed outline without holes or self-intersections.
The tool adds the ear height to the interpolated surface height. In plan and
3D the local heatmap runs from blue (quiet, about 75 dB) through green and
yellow to red (loud, about 115 dB). Object Info shows the range, average and
half the spread between the loudest and quietest readings.

[Importing MVR results](gdtf-mvr.md#listening-planes) can supply fixed points
or coloured triangles. Use **Frequency** to choose a band and check its units.
**Clear Measurements** removes the imported results and returns to the local
calculation.

The plane uses every speaker on visible design layers and in visible classes, at each
layer's elevation. Hide a layer or class to compare systems. Very large planes are
sampled more coarsely so the grid stays at about 1600 cells.

## Limits

- Levels are a simple free-field estimate: no room reflections, air absorption,
  interference between boxes, or frequency response beyond the coverage ranges.
- The bundled catalogue starts empty; speaker types are your own. Real models come
  from the Resource Manager's Loudspeakers library.

## See also

- [Rigging](rigging.md): hoists, the Rigging Report and the Load Overview
- [Video](video.md)
- [Cables and power](cables-power.md)
- [Resource Manager](resource-manager.md)
