# Getting started

[← Guide](README.md)

## Look at the sample first

Choose **File ▸ Open Sample Lighting Plot**. It is a small studio theatre: three electrics
and a front-of-house truss, soft goods, a stage, seating, and four sheets of drawings and
paperwork. Everything in this guide can be tried on it.

![The sample plot](../images/plan.png)

- Click a lighting device: **Object Info** on the right shows its channel, address,
  colour and the rest. Change a value and the label on the plot follows.
- In **Navigation**, switch to the **Sheet Layers** tab and click a sheet to see the
  printed pages.
- Choose **View ▸ Standard Views ▸ Right Isometric** to see the rig in 3D, and
  **⌘5** to come back to the plan.

## Start your own drawing

1. **File ▸ New** (⌘N).
2. **Tools ▸ Options ▸ Document Setup** sets the units and the grid.
3. In **Navigation ▸ Design Layers**, set the layer's scale (1:50 is a common choice
   for a plot).
4. Draw the room: rectangle (`4`), line (`2`), polyline (`5`), wall (`9`). Press **Tab**
   while drawing to type an exact length and angle.
5. Draw a hanging position, then place lighting devices on it
   ([Lighting design](lighting.md)).
6. Add a sheet layer, put a viewport on it, and export a PDF
   ([Layers, classes and sheets](sheets.md)).

Save with **⌘S**. Drawings are saved as `.vcd` files. Autosave keeps backup copies while
you work (**VectorCraft ▸ Preferences ▸ Autosave**).

## Coming from Vectorworks

- The menus are in the same order: File, Edit, View, Text, Modify, Model, Spotlight,
  Tools, Window, Help.
- The keys are Vectorworks' defaults: `X` selects, `2` draws a line, `4` a rectangle,
  ⌘I shows Object Info. [All shortcuts](shortcuts.md).
- **File ▸ Import ▸ Vectorworks** opens a `.vwx` file directly. See
  [File formats](files.md) for what comes across.
- Design layers, classes, sheet layers, viewports, symbols, records and worksheets all
  work the way you expect.

## Bringing in a venue drawing

**File ▸ Import** reads DWG, DXF, PDF and image files. DWG and DXF layers become classes
or design layers and blocks become symbols. A PDF page comes in as editable geometry, and
an image as an underlay to trace over.
