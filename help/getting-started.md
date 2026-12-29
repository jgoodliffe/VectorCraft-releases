# Getting started

[← Guide](README.md)

A short tour of the sample plot, then a first plot of your own, step by step. If you
know Vectorworks Spotlight, read [Coming from Vectorworks](#coming-from-vectorworks)
first.

## Look round the sample plot

Choose **File ▸ Demo Projects ▸ Sample Lighting Plot** (or **Window ▸ Home Screen** ▸ **Sample
Lighting Plot**). It replaces the drawing in the current tab, so use
**File ▸ New Tab** (⌥⌘N) first if you want to keep that.

![The sample plot](../images/getting-started-sample.png)

The sample is a small proscenium studio theatre, drawn in metres:

- On the **Stage** layer: the proscenium walls, the stage and its steps, the centre line,
  masking (borders, legs, a traveller and a cyc), side screens with their projectors, and
  curved rows of audience seating.
- On the **Lighting** layer: a front-of-house truss and three electrics with their
  lighting devices, focus points, a power distributor with cables to each position,
  hoists, and loudspeakers.
- A hidden **Photometrics** layer with a photometric grid.
- Four sheets: **LX-1** Light Plot, **LX-2** Paperwork, **LX-3** Hookup and **LX-4**
  Rigging, and a Rigging Costs worksheet.

Things to try:

1. **Click a lighting device.** **Object Info** on the right shows its channel, address,
   colour, purpose and the rest. Change the channel and press `Return`: the label on the
   plot follows.
2. **Switch layers.** In the View bar's **Layers/Classes** group, pick another layer from
   the active layer pop-up. **Layer Options** beside it chooses whether the other layers
   show, grey or hide.
3. **Colour by data.** In the View bar's **Visualization** group, switch on the
   **Purpose** data visualization to colour the devices by what they are for.
4. **See the printed sheets.** In **Navigation** (⇧⌘N), open the **Sheet Layers** tab and
   click the **Act** button beside **LX-1**, or pick it from the View bar's active layer
   pop-up.
5. **See it in 3D.** Choose **View ▸ Standard Views ▸ Right Isometric**, then
   **View ▸ Render Style ▸ Shaded** (⇧⌘G). Drag the view cube in the top-right corner to
   turn the view. **View ▸ Standard Views ▸ Top/Plan** (⌘5) brings you back.

![The sample's Light Plot sheet, LX-1](../images/getting-started-sheet.png)

![The sample in 3D](../images/getting-started-3d.png)

[The window](workspace.md) names every part of the screen.

## A first plot, step by step

### 1. Start a drawing

Choose **File ▸ New Tab** (⌥⌘N) for an empty drawing in a new tab. It counts in
millimetres and has two design layers, **Stage** and **Lighting**, both at 1:50.

- **File ▸ Document Settings ▸ Units…** changes the units.
- To change a layer's scale, make it active and click the scale in the View bar's
  **Scale** group (at the right end).

If you have a template, start from it instead: **Window ▸ Home Screen**, then click the
template's name. See [Open, save and back up drawings](opening-files.md).

### 2. Draw the room

1. Make **Stage** the active layer in the View bar's active layer pop-up.
2. Draw the room with the Basic tools: **Rectangle** (`4`), **Line** (`2`),
   **Polyline** (`5`), and **Wall** (`9`, in the Building Shell tool set).
3. While drawing, press `Tab` to type an exact length and angle in the data bar beside
   the pointer.

Or bring in the venue drawing: see [Bring in a venue drawing](#bring-in-a-venue-drawing).

See [Drawing](drawing.md) and [Walls](walls.md).

### 3. Hang a lighting position

1. Make **Lighting** the active layer.
2. In the **Tool Sets** palette, pick the **Rigging** set, then the **Lighting Pipe**
   tool (**Straight Truss** for truss).
3. Click the start of the pipe, then its end.
4. In Object Info, give it a name such as "1st Electric" and set its height.

See [Hanging positions](hanging-positions.md).

### 4. Place lighting devices

1. Click the **Resource Manager** tab on the drawing's right edge.
2. Find a fixture in the library and click it: it is added to the drawing, and the
   **Lighting Device** tool is picked with it ready to place. (A fixture type already in
   the drawing is listed under **Fixture Types**; click it to use it.)
3. Click on the pipe to place a device. Near a hanging position the device hangs on it by
   itself.
4. Place as many as you need, then press `X` for the Selection tool.

See [Lighting devices](lighting-devices.md) and [Resource Manager](resource-manager.md).

### 5. Fill in the data

1. Select a device and set its **Purpose**, **Color** and the rest in Object Info.
   Select several to change a field on all of them at once.
2. Choose **Production ▸ Device Numbering…** (⌥⇧⌘N) to number channels, units or
   addresses in order.
3. **Production ▸ Lighting ▸ DMX Patch…** patches the rig.

See [Numbering](numbering.md) and [DMX patch](dmx-patch.md).

### 6. Make a sheet and a PDF

1. In **Navigation**, open the **Sheet Layers** tab and click **New Sheet**.
2. Make a design layer active again and choose **View ▸ Create Viewport…** (or click
   **Create Viewport…** in the Sheet Layers tab) to put the plot on the sheet.
3. Choose **File ▸ Export ▸ PDF…**.

See [Sheets](sheets.md) and [Viewports](viewports.md). For instrument schedules and
paperwork, see [Paperwork](paperwork.md).

### 7. Save

Press ⌘S and choose a name and place. Drawings are saved as `.vcd` files. Autosave keeps
backup copies as you work: see
[Open, save and back up drawings](opening-files.md#autosave-and-backups).

## Where to go next

Once the first plot works, these pages cover the usual next jobs. The contents page has
more under [Common tasks](README.md#common-tasks).

- **Aim the lights**: [Focus points](focus.md).
- **Send the rig to a console or visualiser**: choose **File ▸ Export ▸ MVR…**, as in
  [Export an MVR file](gdtf-mvr.md#export-an-mvr-file).
- **See it lit**: [Show the rig lit](showcase.md#show-the-rig-lit) and
  [The Visualiser](visualiser.md).
- **Check the power and the rigging**: [Cables and power](cables-power.md) and
  [Truss, rigging and hoists](rigging.md).
- **Share the drawing with a team**: [Project Sharing](project-sharing.md).
- **A word you do not know**: the [Glossary](glossary.md).

## Bring in a venue drawing

**File ▸ Import** reads other drawings into the current one:

- **DXF / DWG…**: the file's layers become classes or design layers, and its blocks
  become symbols. See [DWG and DXF](dwg-dxf.md).
- **PDF…**: a page comes in as editable geometry. See [PDF and images](pdf-images.md).
- **Image…**: a picture to trace over.

**File ▸ Open…** opens a DWG, DXF, Vectorworks, MVR or IFC file as a new drawing of its
own instead.

## Coming from Vectorworks

Use these controls to get started.

- **The window** has the View bar along the top, the Tool bar with
  the tool's modes under it, Basic and Tool Sets on the left, Object Info (with Shape,
  Data and Render tabs) and Navigation on the right, the Resource Manager as an edge tab,
  and the status bar along the bottom. See [The window](workspace.md) and
  [Palettes](palettes.md).
- **The menus** include File, Edit, View, Modify, Model, Spotlight,
  Tools, Text, Window, Help, with the commands in their usual places.
- **Keyboard shortcuts** help you draw quickly. `X` selects, `2` draws a line, `4` a rectangle,
  ⌘I shows Object Info, ⇧⌘N Navigation. `U`, `I`, `O`, `P`, `[` and `]` step through a
  tool's modes. See [Keyboard shortcuts](shortcuts.md).
- **Design layers, classes, sheet layers, viewports, symbols, records, worksheets, saved
  views and data visualization** work as you expect.
- **Vectorworks files**: **File ▸ Open…** (or a double-click in the Finder) opens a
  `.vwx` file as a new drawing; **File ▸ Import ▸ Vectorworks…** brings one into the
  current drawing. **File ▸ Export ▸ Vectorworks (.vwx)…** writes one. See
  [Vectorworks files](vwx.md) for what comes across.
- **Vectorworks libraries**: see [Vectorworks libraries](vectorworks-libraries.md).

Things that differ:

- VectorCraft saves `.vcd` files, not `.vwx`.
- **File ▸ New** replaces the current drawing; **File ▸ New Tab** keeps it open beside
  the new one.
- **VectorCraft ▸ Settings…** (⌘,) opens the preferences, which Vectorworks calls
  Vectorworks Preferences.
- There is no Phasing, no Cloud menu and no notifications bell.

## See also

- [Install and update](install.md)
- [The window](workspace.md) · [Palettes](palettes.md)
- [Lighting design](lighting.md)
- [FAQ](faq.md)
