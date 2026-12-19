# DWG and DXF

[← Guide](README.md)

Bring in a venue plan from AutoCAD or another CAD program, or send your drawing to
someone who works in one. VectorCraft reads and writes DWG itself: no converter or
AutoCAD is needed.

## Which releases

| | Reads | Writes |
|---|---|---|
| DXF | ASCII DXF from R12 to current AutoCAD releases; binary DXF too | AutoCAD 2004 ASCII DXF (AC1018) |
| DWG | AutoCAD 2000 to current releases (2000, 2004, 2007, 2010, 2013, 2018 formats) | AutoCAD 2004 DWG (AC1018) |

AutoCAD 2004 files open in every AutoCAD release since 2004 and in most CAD programs.

## Import a DWG or DXF file

1. Choose **File ▸ Import ▸ DXF / DWG…** and pick the file. Large files are read in the
   background with a progress window.
2. The **Import DWG** (or **Import DXF**) dialog shows the file's release, how many
   objects, layers and blocks it holds, and the drawing's size in your units. Check the
   size: it is the quickest way to see whether the units are right.
3. Set the options:

   | Option | What it does |
   |---|---|
   | File units | The units the file is drawn in: Millimetres, Centimetres, Metres, Inches, Feet or Yards. Taken from the file when it says; otherwise guessed, with a note asking you to check the size. |
   | DWG/DXF layers become | **Classes** (all on one new design layer) or **Design Layers** (one per CAD layer). |
   | Onto new design layer | With Classes: the new layer's name (the file's name to start with). |
   | Layer scale | The scale of the new layer(s), 1:… Starts at the active layer's scale. |
   | Position | **Keep coordinates**, or **Centre on origin**. Centre is chosen for you when the drawing lies more than 100 m from the origin. |
   | Colours | **Draw everything in black**, ignoring the file's colours. |
   | Layouts | **Paper space as sheet layers**. Shown only when the file has paper-space layouts; on by default. |

4. Below the options, the dialog lists anything that won't be imported ("Not imported:
   3 IMAGE, 1 ACAD_PROXY_ENTITY").
5. Click **OK**. The drawing is framed and the status bar says what came in, for
   example "Venue.dwg: imported 8,412 object(s), 23 new class(es), 41 block(s) as symbols,
   2 layout(s) as sheet layers with 3 viewport(s); skipped 3 IMAGE".

![A small DXF venue plan imported with the default options: its layers became classes on a new design layer named after the file](../images/dwg-dxf-imported.png)

The whole import is one undo step. You can also open a DWG or DXF from **File ▸ Open…**
or the Finder as a new drawing (see [Opening files](opening-files.md)).

## What comes across on import

**Layers and attributes**

- CAD layers become classes or design layers, as you chose.
- Layer colours, line types (dashed, dotted, dash-dot) and line weights become class
  attributes. Layers that are off or frozen become hidden classes.
- Objects keep their own colours (AutoCAD index colours, true colours and colour-book
  colours), and by-block colours.

**Geometry**

- Lines, arcs, circles, ellipses, splines and polylines (including curved segments and
  old-style POLYLINEs).
- Solids, 3D face edges, points (as loci), and wipeouts (as white masks that hide what's
  behind them).
- Polyface and polygon meshes with height come in as 3D meshes that show in 3D views;
  flat ones as their plan outline.

**Blocks**

- Named blocks become symbols in the Resource Manager, including nested blocks,
  mirrored inserts and array inserts.
- Block attributes come in as text.

**Text and dimensions**

- TEXT and MTEXT, in the text style's TrueType face (or the font the MTEXT names),
  wrapped at the MTEXT's width, with its line spacing. Special characters (⌀, °, ±) and
  Unicode escapes are decoded.
- Leaders, and multileaders in DXF (leader lines, dogleg and text).
- Dimensions become live VectorCraft dimensions: aligned, horizontal and vertical,
  angular, radius, diameter and ordinate, with text overrides kept. Dimensions whose
  value disagrees with their geometry, arc-length dimensions and tables come in as the
  lines and text they draw.

**Fills**

- Solid hatches become fills in their colour.
- Gradient hatches become gradient resources at the hatch's angle.
- Pattern hatches become hatch resources with their pattern lines.
- Holes in hatches are kept, and fills go behind the linework.

**Layouts**

- Paper-space layouts become sheet layers with their paper size and paper-space drawing.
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
- Dimension styles: arrowheads, text height and units come from VectorCraft's own
  settings.
- 3D layout viewports come in as plan views. Viewport layer freezes and clip outlines
  are lost.
- SHX stroke fonts (shown in VectorCraft's sans-serif face), MTEXT columns, and mixed
  fonts within one MTEXT.
- ACIS 3D solids, images (raster pictures) and external references (xrefs).

## Export a DWG or DXF file

1. Choose **File ▸ Export ▸ DWG (AutoCAD 2004)…** or **File ▸ Export ▸ DXF…**.
2. In the **Export DWG** (or **Export DXF**) dialog, choose **What to export**: visible
   objects, all objects, or the selection (see [File formats](files.md)).
3. Set the options:

   | Option | Default | What it does |
   |---|---|---|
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
- Symbols as blocks (nested symbols as nested blocks), and their instances as inserts,
  turned, scaled and mirrored. A symbol that Data Visualization recolours goes out as
  its drawing instead.
- Aligned dimensions as AutoCAD dimensions with a Standard dimension style in the
  drawing's units.
- Text with line or paragraph spacing as MTEXT spaced as VectorCraft draws it.
  Characters outside the basic set (such as φ) are written as Unicode escapes.
- Sheet layers as paper-space layouts with their paper size, title block and drawing.
  Each plan viewport becomes a live layout viewport at its scale (turned ones too).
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
  layout viewports. Model space holds only the plan.
- 3D solids are not written; DWG and DXF carry the 2D plan.
- DWG in releases newer than AutoCAD 2004 (Unicode DWG).

## Tips

- If an imported plan is the wrong size, cancel, import again, and change **File
  units** until the drawing size in the dialog looks right.
- To work on top of a venue plan, choose **Classes** and give the new design layer a
  name such as "Venue": you can then lock or grey the whole plan with one layer.
- A drawing far from the origin is centred for you on import. Keep coordinates only when
  you need to line it up with other files.

## Limits

- DWG from R13/R14 and password-protected DWG aren't read.
- Images, xrefs and ACIS solids don't import; images don't export.
- Dimension styles are replaced by VectorCraft's own.
- Export writes AutoCAD 2004 only.

## See also

- [File formats at a glance](files.md)
- [Layers and classes](layers-classes.md) · [Symbols](symbols.md) · [Sheets](sheets.md)
- [Vectorworks files](vwx.md) for `.vwx`
