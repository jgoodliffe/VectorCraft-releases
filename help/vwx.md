# Vectorworks files

[← Guide](README.md)

VectorCraft reads and writes Vectorworks `.vwx` files itself: Vectorworks does not need
to be installed. Use this to take a plot over from Vectorworks, or to hand your drawing
back to someone who uses it.

## Which files

- **Import** reads files saved by Vectorworks 2024 or later (2024, 2025, 2026 and 2027).
  A file saved by an older release is refused with a message naming the release that
  saved it: open it in Vectorworks 2024 or later, save it, and import that copy.
- **Export** writes a Vectorworks 2027 file. It opens in Vectorworks 2027 without a
  conversion prompt. Older Vectorworks releases can't open it: for them, send DWG (the
  drawing), MVR (the rig) or IFC (the building) instead.

## Import a Vectorworks file

1. Choose **File ▸ Import ▸ Vectorworks…** and pick the `.vwx` file.
2. A progress window shows the file's name and size and what it is doing ("Decoding …
   records…", "Adding layers, symbols & objects to document…"), with a timer. Large show
   files are read in the background, so VectorCraft keeps responding.
3. The **Import Vectorworks** dialog asks:

   | Option | What it does |
   |---|---|
   | Sheet layers: Sheets and their viewports | On (default): sheet layers come in with their viewports. Off: only design layers. |
   | Hidden classes: Objects in classes the file hides | On by default. Turn off to omit objects in hidden classes. Grey objects are kept. |
   | Position: Keep coordinates / Centre on origin | Keep the file's coordinates, or move what came in so its middle is on the origin. |

4. Click **OK**. The drawing is framed and the status bar reports what came in, for
   example "Plot.vwx: 3,412 objects on 9 layers, 41 symbols, 57 classes (212 lighting
   devices, 18 hanging positions, 12 hoists); 840 records in 6 formats; 4 sheet layers
   with 7 viewports; skipped …".

The whole import is one undo step. You can also open a `.vwx` straight from **File ▸
Open…** or the Finder as a new drawing (see [Opening files](opening-files.md)).

## What comes across on import

**Organisation**

- Design layers with their names, scales and elevations, in order.
- Classes by name, including nested class names. An empty drawing takes
  its active class and visibility settings from the opening pane. A drawing
  with objects keeps its active class and existing visibility choices.
  New classes take their saved visibility from the file.
- Symbol definitions with their Resource Manager folders, and symbol instances (turned
  and mirrored). Hybrid symbols keep their 3D part for 3D views.
- Sheet layers with their number, title and page size, and what is drawn on them.
- Saved views, when you open the file rather than import it into a drawing with objects:
  where each one looks (plan, 3D or a sheet), its active layer, and the layers and classes
  it shows.
- Viewports with their place, size, scale, plan rotation, crop, the design layers they
  show and the classes they hide. Elevations, isometrics, sections and perspectives
  keep their 3D view; viewport annotations come in over the viewport.
- Title block borders on sheets become VectorCraft title blocks (sheet size, margins,
  their drawing as the layout). See [Title blocks](title-blocks.md).

**Drawing**

- Lines, rectangles and rounded rectangles, ovals, circles, arcs, polygons, polylines
  (with their curve points, still editable), groups, 2D loci, NURBS curves, and PNG and
  JPEG images.
- Text, turned, aligned and sized as in the file, with each run's face, size, bold,
  italic and underline. Fonts map to the faces installed on your Mac. Text that wraps in its
  box comes in with a line break where each line ended.
- Text styles, with the texts and classes that use them. A text keeps its own settings
  instead when it doesn't match its style's font, size and colour, and in symbols and
  viewport annotations.
- Dimensions, as live dimensions.
- Custom RGB colours, dashed line types and line types made of geometry.
- Hatches, gradients, tiles and image fills, on objects and classes, laid as each
  object places them. See [Fills](fills.md).
- Walls (straight and curved) with their thickness, heights, and the doors and windows
  in them. Wall styles come in as Wall Style resources with their components, and their
  walls stay linked to them. Doors and windows standing on their own come in as
  VectorCraft doors and windows. See [Walls](walls.md).
- Floors, slabs and roof faces, as [slabs and roof faces](tools-building-shell.md) you can
  edit, at their height, thickness and slope. A floor drawn in several pieces comes in as a
  group of slabs. Their component layers and styles don't come in.

**3D**

- Extrusions, multiple extrudes, 3D polygons, meshes, solid additions, subtractions
  and intersections, sweeps, NURBS surfaces and generic solids come in as 3D solids where
  they stand. A solid whose shape can't be read comes in as its wireframe rather than
  vanishing.
- 3D loci and 3D lines, at their height.
- Extrusions with no height come in as flat faces.

**Spotlight**

- Lighting devices, as lighting devices with their data (instrument type, channel,
  unit number, universe and address, position, purpose, colour, gobos, wattage, mode,
  focus, weight, accessories, lamp, user fields and more), placed, turned and at their
  height, drawing what the file draws for them. They hang on the position whose name
  they give.
- Lighting pipes and Vectorworks Braceworks truss become hanging positions. Truss sections on one
  line join into one run; upright pipes and truss become booms and towers.
- Vectorworks Braceworks hoists, with their capacity, model, hook height, chain and orientation.
- Supported Spotlight cables become editable runs. Slopes, intermediate vertical
  sections and the heights at both ends contribute to the length. Curves
  become a series of straight segments. Unsupported routes stay as graphics
  with their original plug-in data.
- Level Spotlight cable paths become editable guides. A run follows a guide
  when the links in both objects and the shared geometry agree. A detour
  stays independent even if the cable has the same name as another run.
  VectorCraft keeps the join distances along the path as you reshape it.
- Stage decks, stage steps, stage ramps, soft goods (borders, legs, travellers,
  cycloramas), LED screens, video screens, speakers and speaker arrays, RenderWorks
  cameras and focus points, each as the matching VectorCraft object.
- Devices, positions, focus points and hoists inside groups stay inside them.
- Symbols in a "Label Legends" folder become label legends. See
  [Label legends](label-legends.md).

**Data**

- Records attached to objects and symbol definitions come in with their formats (text,
  integer, number, dimension, Boolean and pop-up fields), the choices in their pop-ups,
  their fields' defaults and number fields' decimals. If the drawing already has a format of the same name, that one
  is used. See [Records](records.md).
- Worksheets come in as VectorCraft worksheets: text, numbers, live formulas, column
  widths, row heights, fonts, bold, italic, text sizes, alignment, turned text, number
  formats, fills, text colours, borders heavier than the sheet's usual line, and merged cells. Database rows
  stay live when VectorCraft understands their criteria; otherwise they come in as the
  rows of values they last showed. Worksheets placed on layers come in as worksheet
  tables. See [Worksheets](worksheets.md).
- Data tag styles come in as data tag styles, and tags on design layers as data tags
  pointing at their objects. See [Data tags](data-tags.md).

A placed, single-input Spotlight distributor can become an editable power
distributor when its symbol defines the sockets and pin connections.
The cable and equipment records must identify each other and the same
socket before VectorCraft assigns an outlet. An open end stays open.
**Unrated** means the source supplied no usable current rating. The
230 V planning default is marked in Object Info. Check these settings
before using estimates. See [Editing cables in Spotlight](#editing-cables-in-spotlight) for the supported connected export.

A native photometric grid can retain different X and Y intervals,
its first sample position, tilt and rotation. The importer checks every 3D
sample position and keeps the original parameters. Readings are recalculated
in lux from the current drawing. Export writes an editable group.
Set **Spacing mm** for X. Leave **Spacing Y mm** blank to follow X,
or enter a separate interval. On tilted grids these are surface distances.
In Object Info, clear **Same as X** to set Y independently. Choose a
centred or corner **Sample origin** to position leftover space. Mirroring
also moves the sample origin to keep readings at the mirrored points.

Standard rectangular **Seating Sections** with matching straight rows,
uniform chair gaps and sequential chair numbers can become editable layouts.
VectorCraft checks the centres, heights and boundary before drawing the
chairs with its own symbols. Irregular or booked sections keep their
graphics and records. A matching backup set does not double the chair count.

For unsupported distributors, seating sections, photometric grids and
cables, look in **Object Info ▸ Data** for the VWX parameter record. The
record preserves the original fields, source height in millimetres and
rotation in degrees. An object without readable graphics comes in as a
locus at its insertion point. The import summary counts these markers.
A marker carries no electrical load, seats or lighting calculation.

Other plug-in objects come in as the geometry they draw, where they stand. They remember
their plug-in's name and parameters, so worksheet criteria that look for that plug-in
still find them.

## What doesn't come across (yet)

- Separate visibility settings for additional view panes.
- The layer and class options of saved views.
- Textures, render styles, backgrounds, slab and roof styles.
- Record formats no object uses.
- Plug-in objects VectorCraft has no equivalent for (they come in as plain geometry).
- Worksheet database rows whose criteria use
  classifications, or whose cells read plug-in data by keyword, IFC property sets or
  COBie data (these come in as their last values).
- In label legends: symbols used as containers, and alignment.
- Truss hinges, other than 2-way corner blocks whose second arm ends at another angle.
- Viewport graphic overrides, and render modes other than wireframe and hidden line
  (they come in as Shaded).
- Wall component materials, textures and functions; a hatched wall component comes in
  filled with its background colour.
- Viewports inside graphic legends.
- Files saved before Vectorworks 2021. Files from 2021 to 2023 open as far as they can be read, and the
  import summary says so: check them against the original.

## Export a Vectorworks file

1. Choose **File ▸ Export ▸ Vectorworks (.vwx)…**.
2. In the **Export Vectorworks** dialog, choose **What to export** (visible objects, all
   objects, or the selection; see [File formats](files.md)), then:

   | Option | What it does |
   |---|---|
   | Sheet layers: Sheets and their viewports | On (default): sheet layers go too. Greyed out when exporting the selection. |
   | Records: Record data attached to objects | On (default): record data goes with the objects. Off: objects go without it. |
   | Use native Spotlight cable plug-ins | Off by default. The count shows how many runs in the chosen scope can become live Spotlight cables. Other runs stay in editable groups. |

3. Click **OK** and choose where to save.

![The Export Vectorworks options](../images/vwx-export.png)

The dialog's **Format** line shows the version written: "Vectorworks 2027 (VW32)".

**File ▸ Publish…** can also write a `.vwx` of the drawing beside the sheets' PDFs (see
[Sheets](sheets.md)).

## What comes across on export

- Design layers (with scale and order) and sheet layers, each with its page.
- Viewports: their box, scale, rotation, 3D view, layer and class visibility,
  annotations and crop.
- Classes with their exact colours, line types (dashed and geometry), hatches,
  gradients, tiles and image fills.
- Symbol folders and definitions, and their instances.
- Saved views: plan, turned plan, 3D or a place on a sheet, with the active layer and the
  layers and classes each shows, hides or grays. A view that didn't save its place gets the
  place the file opens on. Layer Options and data visualizations aren't included.
- 2D shapes and curves, 3D loci, images, groups and 3D solids (as meshes).
- Text with its runs of face, size, bold, italic and underline.
- Text styles, linked to the classes and texts that use them (not texts in symbols or title
  blocks, which only look the same). A style that leaves the size to its text stays in
  VectorCraft, and one with no colour goes out black.
- Aligned dimensions as Vectorworks dimensions.
- Record formats and the data attached to objects, with the choices in pop-up fields, the
  fields' defaults, and number fields' decimals and thousands separators. Text before or
  after a number (£, kg) stays in VectorCraft.
- Lighting devices, lighting pipes, truss, hoists, stage decks, stage steps, stage
  ramps, soft goods, LED screens, video screens, speakers, speaker arrays, RenderWorks
  cameras and focus points, as their Vectorworks plug-in objects.
- Walls, wall styles and their components, and doors and windows (in walls or standing
  alone).
- The legs of a hoist's bridle, as a 3D shape beside the hoist. The hoist itself doesn't know of them in Vectorworks.
- Slabs, roofs, columns, projectors, lasers, tables, site objects and other objects
  Vectorworks has no match for, as symbols with their plan drawing and their 3D shape.
  They are in the **VectorCraft Objects** folder. Seating, distributors and cables go
  out as their plan drawing only.
- Data tags, linked to their objects, and data tag styles.
- The opening view: the file opens fitted to the active layer's drawing (or the
  active sheet's page).

## Editing cables in Spotlight

Enable **Use native Spotlight cable plug-ins** to edit eligible 32 A jumpers,
five-pin DMX cables and 19-pin multicore cables in Spotlight’s Object Info.
Standalone 16 A CEE jumpers and three-pin XLR audio cables are also supported.
RJ45 requires an imported run with that connector at both ends. New
Ethernet cables specify etherCON and stay in groups.
A standalone DMX run can slope or drop vertically at an interior vertex.
Breakouts, custom weights and attached user records require groups.
Publish always uses groups.

To send a simple connected pair, choose **Power Distributor → Two-outlet CEE**
and place two new devices on the same design layer. In Object Info for
the second one, set **Fed From** to the first device and **Out 1**.
Draw a **16 A** cable in **Auto** mode at zero height between their
centres. Give each object a unique name. Select both devices and the
jumper together if exporting a selection. The native cable option shows
the eligible count. You can change the Cable Run ID in Spotlight.

This preset is an unrated drawing aid. Both generic distributors start
with zero weight and **Include in calculations** off in Spotlight. Keep
known equipment ratings.
Rated devices, Out 2, additional connections, imported devices and other
unsupported configurations use editable groups.

A shared path can go out as a native **Cable Path** when all the runs
and the guide share a design layer and a level routing height. Each run
can follow part or all of the guide in either direction. Keep one lead
point at each end. The terminals can sit at different heights.
For plain DMX runs, you can also use two or three level guides with a
straight segment between consecutive guides. Move one guide at a time in Spotlight and check
both routes before saving. If a route no longer follows one guide,
VectorCraft keeps the saved bends and any other matching guide.
If one run needs a group, the entire set stays together as groups.
Moving a path in Spotlight can assign stock parts, which also makes the
next VectorCraft export use groups.

If Spotlight assigned stock, the group carries **VWX Source Cable Parts**.
If an unrelated record already uses that name, look for a numbered
version such as **VWX Source Cable Parts 2**.
This record preserves the original part order, adapter IDs and assigned
length. It describes the source drawing. Editing the route changes the
current run length independently. Check the parts again before ordering.

Spotlight recalculates **Spare** using its own preferences. Keep the
**VectorCraft Cable Settings v1** record with the cable to restore the
original slack percentage and cable mode on return. To change that
percentage, edit **Slack Percent** in the record or adjust it after import.

## What doesn't go out as live objects

- Other dimension kinds (not aligned) go out as groups of their lines and text.
- By default cables go out as graphic groups with a **VectorCraft Cable v1** record. To
  adjust one bend in Spotlight 2027, enter the group and select the route
  polygon. In **Object Info → Shape**, set **Move** to **Vertex Only**, use
  the arrows to find the bend, then edit X or Y. Exit the group before saving.
  Keep the group and record together so VectorCraft can restore the editable
  cable on import. Leave **Vertex Offsets mm** intact. Sloped runs need
  the same number and order of vertices to preserve each height. Check the
  runs, sockets and circuit assignments after saving in another application.
  These groups do not run Spotlight's cable tools.
  Edit a shared path to change all the runs that follow it. If you change
  just one run along that path, VectorCraft keeps the detour and detaches
  the run. Leave **Route Check** unchanged. The import summary flags detached
  runs, unresolved endpoints and groups with ambiguous or incomplete routes.
- Photometric grids, other power distributors and seating go out as groups with
  VectorCraft records. Keep each group intact when moving or rotating it.
  You can edit the distributor name, location and connector, seating row
  count, first-row capacity, seat gap, row spacing and rise, or grid spacing, height
  and tilt in the record. VectorCraft redraws the object when you import it.
  Leave Frame and Settings intact. If you move an individual seat or edit a
  grid cell outline in a new export, the importer keeps the drawing as a group.
  Older files check only the first and last outlines. Changes to labels alone
  may be lost. The import summary lists groups kept and unresolved feeds.
  Check the feeder links and circuits after saving in another application.
- Data tags on sheet layers go out as groups.
- NURBS surfaces go out as meshes.

## Things to know in Vectorworks

- Vectorworks draws plug-in objects (lighting devices, decks, soft goods and the rest),
  walls and viewports from the drawing VectorCraft stores with them. What you see is
  VectorCraft's drawing until you reset the object or update the viewport in
  Vectorworks; then Vectorworks rebuilds it from its parameters.
- When it opens an exported plot, Vectorworks may report a few groups deleted as
  corrupt (two per lighting device). The devices still open and draw.
- Exported files open with the active layer's drawing in view, assuming a window of
  about 1,200 × 700 pixels.

## Tips

- Treat an imported drawing as a starting point. Check it against a PDF printed from the
  original before you rely on it.
- If a file comes in badly, try another route out of Vectorworks: **MVR** carries the
  rig with all its data (see [GDTF and MVR](gdtf-mvr.md)), and **DWG** carries the
  drawing (see [DWG and DXF](dwg-dxf.md)).
- To share with someone on Vectorworks 2026 or earlier, export DWG, MVR or IFC instead.

## Limits

- Files from before Vectorworks 2024 aren't read.
- Exported files need Vectorworks 2027.
- Worksheets and report tables go out as worksheets of what they show: database rows and
  report criteria aren't written, so they don't update in Vectorworks. Formulas
  Vectorworks has no match for go out as their results.

## See also

- [File formats at a glance](files.md)
- [Opening files](opening-files.md)
- [DWG and DXF](dwg-dxf.md) · [GDTF and MVR](gdtf-mvr.md) · [IFC](ifc.md)
