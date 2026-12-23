# Focus

[← Guide](README.md)

Focus points mark where lights are aimed on stage. A device that names a focus point
aims at it in 3D, can turn to face it in plan, and is listed under it in the Focus Chart.

## Place focus points

1. Pick the **Focus Point** tool (Lighting tool set).
2. Set **Height** in the tool's preferences (the button at the right end of the Tool
   bar): how far above the floor the point sits.
3. Click on the stage for each point.

Points are named A, B, C and so on as you place them. In a 3D view, a click lands on the
floor or the top of the stage deck under the cursor, and the point goes the set height
above it (stairs and ramps count as floor).

## Edit a focus point

Select it and open **Object Info** (⌘I):

| Row | What it does |
|---|---|
| Focus Name | Its name. Renaming it carries every device focused on it over to the new name. |
| X, Y, Z | Where it is; Z is its height. |
| Shape | **Standard Hybrid** (a marker in plan, an octagon in 3D), **Standard 2D** (a marker in plan, a locus in 3D), **Standard 3D** (a locus in plan, an octagon in 3D) or **Locus Points Only** (a locus in both, not shown in renders). |
| Show Focus Point Name | Draws the name beside it. |
| Notes | Notes from the focus session. They print in the Focus Chart beside every device on this point. |
| Devices | How many devices use it, with **Select** to select them. |

## Focus devices on a point

The quickest way is the device's own **Focus** field in Object Info: a menu of the
drawing's focus points (or **None**).

For several devices at once:

1. Select the devices.
2. Choose **Production ▸ Lighting ▸ Focus Lighting Devices…** (⌥⇧⌘F), or right-click and
   choose it.
3. Pick the **Focus point** and click **OK**.

All the devices take that focus as one undo step. With auto-focus on (below),
conventional devices also turn in plan to face it.

### Fan the focus

The same dialog can spread the devices' aim around the chosen point instead of putting
them all on it. Each device then gets a focus point of its own.

1. In **Fan**, choose a **Pan** type to spread them across the stage, with its spread in
   millimetres, and/or a **Tilt** type to spread them up and down stage, with its spread.
2. Type a prefix for the **New focus points** (they are numbered 1, 2, 3… after it).
3. Click **OK**.

Devices take their places in the fan in the order listed under **Order**. It starts from
left to right in plan; the arrows beside a device move it earlier or later. The order is
kept while the dialog is open.

| Fan type | Where the devices aim |
|---|---|
| None | All at the centre. |
| Center Fan | Evenly across the spread, the first device at one edge. |
| Linear from Start | From the centre out to one side, in order. |
| Linear from End | From the far side back to the centre. |
| Fan to Center | Crossed: the first device aims at the far edge. |
| Inverted Center | The middle devices at the edges, the outer ones at the centre. |
| Fan out from Center | The middle devices at the centre, the outer ones at the edges. |

### Home and Pick Focus

Neither needs a focus point; both are one undo step for all the selected devices.

- **Home** clears the devices' focus and returns Pan and Tilt to those of a newly placed
  device (0° and 45°). Devices that auto-focus turned in plan keep their rotation.
- **Pick Focus** closes the dialog and waits for a click. Set **at height** first: how far
  above the floor to aim (the same height the Focus Point tool uses). Click in Top/Plan,
  or in a 3D view on the floor or a deck. Each device's Pan and Tilt are set to aim there
  and its Focus is cleared. **Esc** cancels.

## Focus along a path

To light a line of people, a cyc edge or a curved set piece:

1. Draw the path: a line, polyline, polygon, arc, rectangle, circle or other 2D shape.
2. Select the devices and the path (only one path).
3. Choose **Production ▸ Lighting ▸ Focus Lighting Devices Along Path…** (also on the
   right-click menu).
4. Choose the **Distribution**:
   - **Closest Point**: each device focuses on the point of the path nearest it.
   - **Evenly Between**: the beams spread evenly along the path, one at each end.
   - **Evenly Inside**: spread evenly, half a space in from each end.
5. Set the **Focus height**.
6. Leave **Create focus points** on and type a **Prefix**, or turn it off to aim the
   devices with their Pan and Tilt instead (their Focus is then cleared).
7. Click **OK**.

Devices take the points in path order, so beams don't cross. A closed path is spaced
evenly all the way round. It is one undo step.

## Aim at any named object

A device's Focus can name a scenic piece, deck or any other named object instead of a
focus point. The device then aims at the middle of the object in 3D (or at its middle in
plan, at the layer's height, when it has no 3D form) and turns to it in plan with
auto-focus. A focus point with the same name wins.

The Focus menu in Object Info lists only focus points, so type the object's name in the
Focus field with several devices selected, in the Instrument Schedule, or with Find and
Modify.

## Aim without a focus point

A device with no focus uses its **Pan** and **Tilt** fields: pan turns from the device's
front, tilt rises from straight down (0° straight down, 90° level; 45° by default).
Object Info shows the **Throw Distance** and what it was measured to: the focus, the
floor, or a stage deck the beam meets first (none when the beam never lands). See
[Lighting devices](lighting-devices.md).

## Auto-focus and focus lines

- **Production ▸ Lighting ▸ Turn Devices to Their Focus Points** (on in new drawings)
  turns conventional devices in plan to face their focus point. They follow when the
  device, its position or the point moves. Moving lights keep their plan rotation, which
  shows how they are mounted. In 3D every device aims at its focus either way.
- **View ▸ Show ▸ Show Focus Lines** (also in the **Production ▸ Lighting** menu)
  draws a dashed line from each device to its focus point. The lines belong to the focus
  point, so its class and layer show or hide them, and they print.
- A device's own **Focus Line** tick in Object Info draws its line even while Show Focus
  Lines is off.

Both settings are also in **Production Preferences**.

![Focus lines from devices to their focus points](../images/focus-lines.png)

## Focus Chart

Choose **Production ▸ Lighting Reports ▸ Place Report on Layer ▸ Focus Chart**. It lists
devices by focus point with position, unit, channel, type, colour, gobo, purpose and the
point's notes, then each unit's own **Focus Notes**, and adds a **Shutters** column once a
unit on the chart has shutter cuts. See [Paperwork](paperwork.md).

## Bring focus back from a console or Vision

- In the **Visualization** palette (**Window ▸ Palettes ▸ Visualization**), the
  **Live Preview** tab's **Read Back Focus & Look from DMX** writes live or recorded DMX
  pan, tilt, level and colour back onto patched devices, as one undo step. Tick **Pan /
  Tilt**, **Level**, **Colour** and **Clear Focus** to choose what it writes. See
  [Live Preview](showcase.md).
- **File ▸ Send to Vectorworks Vision** exports the drawing as MVR with its focus points. Focus
  changed in a console or visualiser comes back through MVR-xchange or MVR import,
  matched by ID. See [GDTF and MVR](gdtf-mvr.md).

## Limits

- Focus Along Path works on a path you have drawn; there is no tool mode for drawing it.

## See also

[Lighting design overview](lighting.md) · [Lighting devices](lighting-devices.md) ·
[Lighting tools](tools-lighting.md) · [Live Preview](showcase.md) · [Paperwork](paperwork.md)
