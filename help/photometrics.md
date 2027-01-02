# Photometrics

[← Guide](README.md)

Estimate how much light the rig puts on the stage: at a point with a **photometer**, or
over an area with a **photometric grid**. Readings update as you move, refocus, gel or dim
the devices.

The figures are planning estimates. Real lamps, lenses, gels and dimmers vary, so meter
the rig before you rely on a number.

## How the light is worked out

Each lighting device is treated as a point of light at its lens, aimed as in 3D views (at
its focus point, or by its pan and tilt). For each device VectorCraft uses:

- **A measured distribution**, if its fixture type has an IES or EULUMDAT file attached
  (see below), or
- **A modelled beam** from the type's beam and field angles and output: half the peak at
  the beam angle and a tenth at the field angle. A spot, a profile or a beam has a gate,
  which cuts its light off there, and the little that a real one spills past the edge is
  not counted. A wash, a PAR or a Fresnel fades out. The output is the type's luminous flux,
  else its power, else the device's Wattage, times a typical efficacy for that kind of
  fixture. GDTF types with a beam get a modelled table of this kind when imported.

The light is then:

- dimmed by the device's level: its **Level** field, or its channel's level in the cue
  chosen in **Levels** (see [Cues](#use-a-cue)), through any non-linear dimmer curve;
- cut by what its gel passes of its own lamp's light (Rosco, Lee, GAM and Apollo numbers
  are known; see [Gels and lamps](#gels-and-lamps));
- left out if the device is turned off.

Only devices on visible design layers count. Light reflected off surfaces is not added.

## Gels and lamps

A gel's colour and how much it keeps back depend on the light that goes into it. For a
filter given by its number, VectorCraft takes the lamp's spectrum through the filter's
transmission curve, in 3D views, renders and light levels:

- **A tungsten lamp** is warmer as it dims, so a blue gel on a dimmed PAR loses blue and
  the whole light turns duller and redder, and deep blues show their red.
- **A white LED or a discharge lamp** has its own spectrum, so the same gel looks different
  on it. Which kind a lamp is comes from its fixture type and **Lamp** field.
- Two gels in one frame (`L201+L026`) filter one after the other.

**The curves are estimates.** They are worked out from each filter's swatch colour and
published transmission, or for colour correction filters from the shift their names state,
not copied from any maker's measurements. A colour typed as `#RRGGBB` or in words stays as
typed.

## Attach an IES or EULUMDAT file

1. Open the fixture type in the Resource Manager's **Fixture Types** list.
2. Beside **Photometry**, click **Load IES / LDT…** and choose an IESNA LM-63 (`.ies`) or
   EULUMDAT (`.ldt`) file.

The type takes the file's beam and field angles and, if given, its lumens. The row then
shows the file's name, format, peak candela and angles. **Clear** goes back to the
modelled beam.

## Measure at a point

The **Photometer** tool is in the **Lighting** tool set.

1. Set the mode bar:
   - **Height**: how high above the layer the reading is taken.
   - **Surface**: **Horizontal** (a floor or table, facing up), **Vertical** (a face or
     wall turned toward a plan direction) or **Direct** (turned toward each light).
   - **Units**: lux or footcandles.
   - **Levels**: device levels, or a cue.
2. Click where you want the reading.

The photometer shows its reading in the drawing.

## Measure an area

![A photometric grid selected, with its false-colour cells](../images/photometrics-grid.png)

The **Photometric Grid** tool is in the **Lighting** tool set. Its mode bar has Height,
Surface, Units and Levels as above, plus:

- **Placement**:
  - **Corners**: click two opposite corners, square to the drawing.
  - **Center-line**: the first two clicks run along the middle of the grid, the third sets
    its width.
  - **Edge**: the first two clicks run along one edge, the third sets its width.
- Set **X Spacing** to the distance between measuring points, at least 50 mm.
  **Y Spacing** follows X until you clear **Same as X**.
- For **Sample origin**, choose a corner to start measuring at that corner.
  Choose **Centred** to share any leftover space between opposite edges.

The grid shows a reading at each point. Large grids use a wider spacing so they never have
more than 2,500 points. Object Info shows the effective intervals on both axes.

## Photometer and grid settings

Select the object and use Object Info.

| Field | Photometer | Grid | What it does |
|---|---|---|---|
| X, Y, Z | ✓ | | Where it measures. |
| Corner X/Y, Opposite X/Y, Z | | ✓ | The grid's extent and height. |
| X Spacing, Y Spacing | | ✓ | Set independent intervals or choose Same as X. |
| Sample origin | | ✓ | Centre the points or start from one of four corners. |
| Surface spacing | | ✓ | Measure the step along each sloping axis. Turn off to use plan distances. Older VectorCraft drawings use plan distances. |
| Rotation | | ✓ | Turns the grid in plan. |
| Tilt Angle X, Tilt Angle Y | | ✓ | Tilts the grid for a raked or sloped surface, up to 60°. You can type the angle or the height **offset** it gives over the grid; Z is the middle. |
| Surface, Facing | ✓ | ✓ | Horizontal, Vertical (with the plan direction it faces) or Direct. |
| Units | ✓ | ✓ | Lux or footcandles. |
| Colour cells | | ✓ | Fills each cell in its threshold colour. |
| Shadows | ✓ | ✓ | Leaves out light blocked on its way by walls, scenery, decks, truss and other 3D objects (not by the devices themselves). |
| Isolines | | ✓ | Draws contour lines at the levels you type, for example `100, 300, 500`, in the grid's units. |
| Show Elevation | ✓ | ✓ | Prints the height of each reading beside it; **Show zero** includes heights of 0. |
| Visible beams only | ✓ | ✓ | Counts only devices with Draw Beam on. |
| Show 3D Labels | ✓ | ✓ | Shows the readings in 3D views, where they are measured. |
| Use Thresholds | ✓ | ✓ | Colours the readings: one colour for zero, one below the **Lower threshold**, one between, one above the **Upper threshold**. |

Below these:

- A photometer shows its **Reading** in both units, and how many **Devices** it counts.
- A grid shows **Points**, **Minimum**, **Maximum**, **Average** and **Avg ÷ Min** (the
  uniformity; a dash when some points are dark).

## Use a cue

By default calculations use each device's own Level. To light a particular state:

1. Choose **Production ▸ Visualization ▸ Cues…** (or click **Cues…** in the photometric
   tools' mode bar).
2. Click **New**, name the cue, and type its levels one a line as `channel @ level`, for
   example `12 @ 80`. Channels the cue doesn't list are out.
3. Tick **Use in calculations**, or choose the cue in **Levels** in the mode bar.

The same cue also lights the Lit (Live Preview) view; see [Live Preview](showcase.md).

## Limits

- Light reflected from surfaces isn't counted.
- Without an IES or EULUMDAT file, the beam is a model from the angles and output, not a
  measurement.
- Readings use the object's pen and a size set by the layer scale; there is no choice of
  text style.

## See also

- [Lighting devices](lighting-devices.md) for Level, gel and Draw Beam
- [Focus](focus.md)
- [Live Preview](showcase.md)
- [Lighting tools](tools-lighting.md)
