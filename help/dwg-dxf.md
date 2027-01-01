# DWG and DXF

[← Guide](README.md)

Bring in a venue plan from AutoCAD or another CAD program, or send your drawing to
someone who works in one. VectorCraft reads and writes DWG itself: no converter or
AutoCAD is needed.

## Which releases

| | Reads | Writes |
|---|---|---|
| DXF | ASCII DXF from R12 to current AutoCAD releases; binary DXF too | AutoCAD 2004 ASCII DXF (AC1018) |
| DWG | AutoCAD 2000 to current releases (2000, 2004, 2007, 2010, 2013, 2018 formats) | AutoCAD 2018 DWG by default; 2004, 2007, 2010 and 2013 as options |

For an older CAD program, choose AutoCAD 2004: every AutoCAD release since then opens it.

## Import a DWG or DXF file

1. Choose **File ▸ Import ▸ DXF / DWG…** and pick the file. Large files are read in the
   background with a progress window.
2. The **Import DWG** (or **Import DXF**) dialog shows the file's release, how many
   objects, layers and blocks it holds, and the drawing's size in your units. Check the
   size: it is the quickest way to see whether the units are right. A size no venue has
   (40 km across, say) shows a warning, with a button for units that would suit it.
3. Set the options:

   | Option | What it does |
   |---|---|
   | Layers | Open the list and untick the CAD layers you don't want. **All** and **None** tick or untick the ones listed. Blocks used only by what you leave out don't come in either. |
   | File units | The units the file is drawn in: Millimetres, Centimetres, Metres, Inches, Feet or Yards. Taken from the file when it says; otherwise guessed, with a note asking you to check the size. |
   | DWG/DXF layers become | **Classes** (all on one new design layer) or **Design Layers** (one per CAD layer). |
   | Onto new design layer | With Classes: the new layer's name (the file's name to start with). |
   | Layer scale | The scale of the new layer(s), 1:… Starts at the active layer's scale. |
   | Position | **Keep coordinates**, **Centre on origin**, or **Origin at**: a point of the file, such as a survey mark, to put at the origin. Centre is chosen for you when the drawing lies more than 100 m from the origin. |
   | Colours | **Draw everything in black**, ignoring the file's colours. |
   | Include | **Text and dimensions**: untick to leave out text, leaders, dimensions and tables. **Model space** and **Paper space as sheet layers** are shown when the file has paper-space layouts. |

4. Below the options, the dialog lists anything that won't be imported ("Not imported:
   3 MULTILEADER, 1 ACAD_PROXY_ENTITY"), and anything that will come in differently
   ("Imported with changes: 1 MESH creases (ignored)"). Blocks are counted once each,
   however often they are placed.
5. Click **OK**. The drawing is framed and the status bar says what came in, for
   example "Venue.dwg: imported 8,412 object(s), 23 new class(es), 41 block(s) as symbols,
   2 layout(s) as sheet layers with 3 viewport(s); skipped 3 MULTILEADER".

![A small DXF venue plan imported with the default options: its layers became classes on a new design layer named after the file](../images/dwg-dxf-imported.png)

The whole import is one undo step. You can also open a DWG or DXF from **File ▸ Open…**
or the Finder as a new drawing (see [Opening files](opening-files.md)).

## What comes across on import

**Layers and attributes**

- CAD layers become classes or design layers, as you chose.
- Layer colours, line types (dashed, dotted, dash-dot) and line weights become class
  attributes. Layers that are off or frozen become hidden classes.
- A layer frozen in one layout viewport is hidden in that viewport only, including
  where blocks use it. With **Classes** the viewport hides the class; with **Design
  Layers** it leaves the design layer out. You can change either in Object Info (see
  [Viewports](viewports.md)). Entries that name no layer in the file, or can't be read,
  are counted after the import and the layer is left showing.
- Objects keep their own colours (AutoCAD index colours, true colours and colour-book
  colours), and by-block colours.
- Transparency comes in as fill and pen opacity, whether the file sets it on the object,
  on its layer or on the block that holds it. A layer's transparency becomes its class's
  opacity. Where inserts of one block need different transparency, the extra ones become
  symbols of their own, named with the opacity (for example **Truss (50% opaque)**).
  Wipeouts stay opaque.

**Geometry**

- Lines, arcs, circles, ellipses, splines and polylines (including curved segments and
  old-style POLYLINEs).
- 2D solids, 3D face edges, points (as loci), and wipeouts (as white masks that hide what's
  behind them).
- Polyface and polygon meshes with height come in as 3D meshes that show in 3D views;
  flat ones as their plan outline.
- 3D solids, bodies and surfaces (AutoCAD's ACIS objects) come in as 3D meshes, in DWG and
  DXF. Curves are drawn in flat steps, 10° each on arcs, so the solids aren't editable as the
  shapes they were made from. A flat region comes in as its outlines. A face that can't be
  read is left out and counted.
- A MESH (DXF) comes in as a 3D mesh from its control cage, facing outwards. A smoothed
  one comes in as an editable subdivision at its level, where the cage is closed; an open
  one shows its cage and is counted. One creased along every edge keeps its flat faces;
  other creases are ignored and counted. MESH in DWG files is still skipped.
- A HELIX comes in as a 3D curve on its spline's points (a flat spiral as a polyline).
  Its radius and turn settings aren't kept as editable values.

**Construction lines**

- XLINEs and RAYs have no end, so each comes in as an ordinary line, cut a tenth of the
  drawing's size beyond the rest of what was imported (in a block, beyond the block's
  other contents; on a layout, at the paper's edge). The message after import says how
  many were cut. A line that passes near the drawing without crossing it keeps a short
  piece beside it; one a long way off is left out and counted. A file holding only
  construction lines gets 10 m lines (5 m for a ray) from their points.

**Blocks**

- Named blocks become symbols in the Resource Manager, including nested blocks,
  mirrored inserts and array inserts.
- Block attributes come in as text.

**Linked drawings (external references)**

- A drawing the file links to comes in as a symbol, placed as the link is. Its layers and
  blocks are named after the link: `Survey|WALLS`.
- Like pictures, it is looked for only in the drawing's own folder and the folders inside it,
  whatever path the link gives. Put the linked DWG and DXF files there before you import.
- The dialog lists each link and whether it was found. A missing one keeps its link, with
  nothing drawn.
- Untick **Linked drawings** to leave them all as links, for exporting back to DXF. Choose a
  placement in **Navigation ▸ References** to edit it.
- Links inside a linked drawing are followed too, except its overlays, which AutoCAD leaves out
  as well.
- A link comes in once: import again to pick up later changes to its file. It keeps the scale
  the link gives, so check the size of one drawn in other units.

**Text and dimensions**

- TEXT and MTEXT, in the text style's TrueType face (or the font the MTEXT names),
  wrapped at the MTEXT's width, with its line spacing. Special characters (⌀, °, ±) and
  Unicode escapes are decoded.
- Leaders, and multileaders in DXF (leader lines, dogleg and text).
- Dimensions become live VectorCraft dimensions: aligned, horizontal and vertical,
  angular, radius, diameter and ordinate, with text overrides kept. Dimensions whose
  value disagrees with their geometry, arc-length dimensions and tables come in as the
  lines and text they draw.

**Pictures**

- IMAGE comes in as a picture object placed as in the file, with its rotation,
  mirroring, unequal pixel size, rectangular clip (as a crop) and fade (as opacity). The
  picture is stored in your drawing. Brightness, contrast and inside-out clips aren't
  applied, and a polygon clip becomes a crop to its bounds; each is counted.
- The file usually records where the picture was on someone else's computer. VectorCraft
  looks only in the drawing's own folder and the folders inside it: for the end of that
  path, then for the file name up to three folders down. Put the pictures beside the DXF
  or DWG before you import. If the drawing sits loose in your home folder, only that
  folder is looked in, not everything below it.
- The dialog says how many pictures were found. A missing one comes in as an outline of
  the right size, labelled with its file name. PNG, JPEG, BMP, TIFF and TGA are read, up
  to 40 MB each.

**PDF underlays (DXF only)**

- The page comes in as lines, shapes, text and pictures you can edit, in one group on the
  underlay's own layer. It keeps its size, rotation, mirroring, clip and fade (as opacity).
- The PDF is looked for in the same folders as pictures, up to 40 MB each. A missing or
  unreadable one leaves a label, with an outline if the underlay was clipped. The page's
  size isn't in the DXF, so check it against a known length.
- An underlay that was switched off isn't imported. Monochrome, contrast and inside-out
  clips aren't applied; each is counted. **Draw everything in black** leaves the page's own
  colours.
- PDF underlays in a DWG are skipped and counted. Import the PDF with **File ▸ Import**
  instead.

**Dimension styles**

- Each style a live dimension uses becomes a
  [dimension standard](dimensions-notes.md) of the same name: arrowheads (filled, open,
  tick or dot), text and arrowhead size, the gap and overshoot of extension lines,
  baseline spacing and a second unit.
- Sizes are converted to printed millimetres at the **Scale** you import at. Import at
  the scale the drawing was made for, so that text comes in at its usual size.
- A dimension that overrides its style gets a variant, such as **Plan (text 5 mm)**.
  In DWG files, a dimension's own change of arrowhead isn't read.
- A standard you already have is never changed: a different style of the same name
  comes in as **Plan 2**.

**Feature control frames**

- TOLERANCE comes in as a group of lines and text: its compartments and rows, the
  geometric symbols and material-condition letters (drawn by VectorCraft, so no special
  font is needed), at its insertion point and direction, as high as its dimension style's
  text. A symbol VectorCraft has no drawing for shows as its letter and is counted. DWG
  files use the default text height (2.5 mm, or 0.18 in), whatever their style says.

**Fills**

- Solid hatches become fills in their colour. White fills stay white. AutoCAD's colour 7
  comes in as black, as it prints on white paper.
- Gradient hatches become gradient resources at the hatch's angle.
- Pattern hatches become hatch resources with their pattern lines.
- Holes in hatches are kept.
- A fill has no edge of its own: the outline you see is the one the file draws.

**Drawing order**

- Objects stack as the file draws them, so a white fill or wipeout hides what was drawn
  before it and nothing drawn after it. This applies to model space, layouts and blocks.
- AutoCAD's **Draw Order** settings (bring to front, send to back) are followed. Without
  them the order of the file is used. A damaged draw order table is left out, and the
  message after import says so; nothing is lost.
- A transparent fill keeps its place in that order and lets what is under it show. A
  pattern hatch shown as a tint when drawing in black is a solid grey, so it goes
  underneath the linework around it.
- With **Design Layers**, each AutoCAD layer is stacked whole, so a fill on one layer can
  cover lines the file draws later on a lower layer. Use **Classes** to keep the exact order.
- On a layout, the viewports stay behind everything else.

**Layouts**

- Paper-space layouts become sheet layers with their paper size and paper-space drawing.
- A layout has a name and no number, so its sheet is numbered L-1, L-2 and so on.
  A layout VectorCraft wrote brings back its sheet number and name; if you renamed it
  in another program, the sheet takes the new name and keeps its number. A number the
  drawing already uses gets a mark (A-101'), so every sheet stays its own.
- A viewport gets a border when AutoCAD would print its frame: its layer is on, thawed
  and plotted, isn't Defpoints, and the viewport isn't hidden. A clipped viewport goes
  by its boundary's layer. A drawing label and number that VectorCraft wrote come back
  as the viewport's own; if the label text was edited or moved elsewhere, it stays as
  ordinary text.
- Each layout viewport becomes a sheet viewport showing the imported layers at its
  scale and centre, turned as in the file. See [Viewports](viewports.md).

**Data**

- VectorCraft extended data comes back as records on the objects. Field types,
  number formats, defaults and choices travel with the values. Existing fields
  in the destination keep their definitions. A missing or damaged format
  description leaves the stored text available.
- Place a new Data Tag on the imported object to show a live value. **Add Field**
  quotes dotted record names and names containing a literal `#` for you.
  Imported tag graphics are static.

## What doesn't come across (yet)

- DWG files from AutoCAD R13 and R14, and password-protected DWG files. Save them as a
  newer DWG or as DXF first.
- Multileaders in DWG files (counted as skipped), and multileaders that hold a block.
- Parts of a dimension style VectorCraft has no setting for, such as colours, text
  style and placement, tolerances, or a different arrow at each end. Custom arrowheads
  come in as filled arrows.
- 3D layout viewports come in as plan views, except parallel wireframe or hidden-line
  views of a model made only of 3D meshes.
- A viewport's per-layer colours, line types and line weights.
- SHX stroke fonts (shown in VectorCraft's sans-serif face), MTEXT columns, and mixed
  fonts within one MTEXT.
- PDF underlays in DWG files.

## Export a DWG or DXF file

1. Choose **File ▸ Export ▸ DWG…** or **File ▸ Export ▸ DXF…**.
2. In the **Export DWG** (or **Export DXF**) dialog, choose **What to export**: visible
   objects, all objects, or the selection (see [File formats](files.md)).
3. Set the options:

   | Option | Default | What it does |
   |---|---|---|
   | Format | AutoCAD 2018 | The DWG release to write. DXF is always AutoCAD 2004. |
   | Units | Millimetres | Millimetres, Centimetres, Metres, Inches or Feet. |
   | AutoCAD layers from | Classes | **Classes**, **Design layers**, or **Design layer and class (Layer-Class)**. |
   | Sheet layers | On | As paper-space layouts with viewports. Greyed out when exporting the selection. |
   | Symbols | On | As blocks; off draws each symbol out in place. |
   | Colours | On | True colour (24-bit); off uses only AutoCAD's 256 index colours. |
   | Fills | On, On | **Solid fills** and **Hatch patterns**. |
   | Line weights | On | Each object's line weight. |

4. Click **OK** and choose where to save.

![The Export DWG options](../images/dwg-dxf-export-dwg.png)

**File ▸ Publish…** can also write a DWG of the drawing beside the sheets' PDFs (see
[Sheets](sheets.md)).

## What comes across on export

- Classes (or layers) become AutoCAD layers with their pen colour and line style.
- Lines, arcs, circles, points, polylines and text, in true colour (with the nearest
  index colour for older readers), with line weights and the DASHED, DOT and DASHDOT
  line types scaled to the layer's scale.
- Fills as solid, pattern and gradient hatches.
- Opacity as AutoCAD transparency, on fills, lines, text and dimensions: the object's
  own, a paint's and its layer's together, in whole percentages. Opaque objects are
  written without any. Every release VectorCraft writes can hold it; old programs may
  ignore it, and AutoCAD prints it only with **Plot transparency** on. A gradient has
  one transparency, the average of its two ends. A symbol used on layers of different
  opacity goes out as one block for each. AutoCAD's own settings stop at 90 %
  transparent; a fainter object is written as it is.
- Symbols as blocks (nested symbols as nested blocks), and their instances as inserts,
  turned, scaled and mirrored. A symbol that Data Visualization recolours goes out as
  its drawing instead.
- Aligned dimensions as AutoCAD dimensions with a Standard dimension style in the
  drawing's units. A dimension with a named [dimension standard](dimensions-notes.md)
  has a dimension style of its own, and comes back with that standard. A symbol used
  as a marker goes out as a filled arrow.
- Text with line or paragraph spacing as MTEXT spaced as VectorCraft draws it.
  Characters outside the basic set (such as φ) are written as Unicode escapes.
- Sheet layers as paper-space layouts with their paper size, title block and drawing.
  Each plan viewport becomes a live layout viewport at its scale (turned ones too).
  The viewport is its own border; one without a border goes on a layer that doesn't
  print. Its drawing label goes out as text on the sheet. A 3D viewport exported without
  live 3D views is drawn out as loose lines, border and label included.
  The sheet's number travels with the layout as extended data, which other programs
  ignore. Layouts can't share a name, so a second **Stacking** sheet goes out as
  **Stacking (2)** and comes back as **Stacking**.
- What a viewport hides is frozen in that viewport only: classes you hide in it and
  design layers it leaves out. Where one AutoCAD layer holds both hidden and shown
  objects, some of them go out on a second layer, named for what tells them apart. For
  example, with layers from classes, a viewport showing only the Rig design layer can
  give **Walls** and **Walls (Ground)**. Grayed classes aren't frozen: they print in
  their own colours. With **Symbols** off, a class hidden only for part of a symbol
  isn't kept.
- A class or design layer hidden in the drawing but shown in a viewport goes out too,
  frozen in the viewports that hide it. CAD can't freeze a layer in the Model tab
  alone, so other programs show it there. VectorCraft hides it again on import. To
  leave it out, untick **As paper-space layouts with viewports** or hide it in the
  viewport.
- Lighting devices, positions and other objects go out as the 2D graphics they draw.
- Attached records use extended data under the application name VECTORCRAFT.
  Short, plain fields use `Record.Field=Value`. Long, multiline, non-ASCII or
  ambiguous fields use numbered `VC1=` chunks with a checksum. Optional `VCF1=`
  chunks describe the fields. A receiving app must preserve the groups in order.
  Older readers may only show the plain fields.
- DWG limits the extended data on each entity. If a field or its format description
  cannot fit, the writer omits that group and tries the next one. Keep the original
  drawing and use DXF for large notes.

## What doesn't go out (yet)

- Images (raster pictures) are left out.
- 3D viewports on sheets go out as the lines they draw, cut to their frame, not as live
  layout viewports. Model space holds only the plan. (DXF has a live option for simple
  solids and walls; a 3D view that shows none of them turns it off.)
- DWG and DXF carry the 2D plan. For the 3D model as meshes, use **File ▸ Export ▸ DWG 3D Model…** or **DXF 3D Model…** ([3D models](3d-formats.md)). Solids that a CAD program can edit as solids are not written.

## Tips

- If an imported plan is the wrong size, cancel, import again, and change **File
  units** until the drawing size in the dialog looks right.
- To work on top of a venue plan, choose **Classes** and give the new design layer a
  name such as "Venue": you can then lock or grey the whole plan with one layer.
- A drawing far from the origin is centred for you on import. Keep coordinates only when
  you need to line it up with other files.

## Limits

- DWG from R13/R14 and password-protected DWG aren't read.
- The PDF underlays of a DWG don't import, and clipped links come in whole; images don't export.
- Only the Dimension tool's aligned dimensions (and imported plain ones) go out as
  AutoCAD dimensions; other kinds, and their standards, go out as lines and text.
- DXF export writes AutoCAD 2004 only.

## See also

- [File formats at a glance](files.md)
- [Layers and classes](layers-classes.md) · [Symbols](symbols.md) · [Sheets](sheets.md)
- [Vectorworks files](vwx.md) for `.vwx`
