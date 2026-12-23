# PDF and images

[← Guide](README.md)

Bring in a venue plan that only exists as a PDF, place a photo or a scan, and send your
drawing out as PDF, PNG, JPEG or SVG.

## Import a PDF

VectorCraft reads the PDF's own lines, fills and text, so an imported plan is editable
geometry rather than a picture.

1. Choose **File ▸ Import ▸ PDF…** and pick the file.
2. If the PDF needs a password to open, the **Password Required** dialog asks for it.
   Either the user password or the owner password opens it; a wrong one asks again. PDFs
   that are only protected against editing or printing open without asking.
3. The **Import PDF** dialog shows how many pages the file has and the size of the
   chosen page in millimetres. Set the options:

   | Option | What it does |
   |---|---|
   | Page | Which page to import (only for files with more than one). |
   | All *n* pages, side by side | Import every page, left to right: a group or a new layer each. |
   | Scale 1: | How much to enlarge the page. A plan printed at 1:100 comes in at full size with 100; 1 brings the page in at its printed size. The line below shows the size it will come in at. |
   | Put it on | **A group on the active layer** (default), or **A new design layer** (then give the **Layer name**; the file's name to start with). |
   | Position | **Centre on origin** (default) or **Corner on origin**. |
   | Include | **Text** and **Images** (both on by default). Turn them off to bring in only the linework. |

4. Click **OK**. The status bar says what came in, for example "Plan.pdf: imported 6,210
   lines and shapes, 342 texts, 2 images (4 gradient and 1 pattern fills)".

The import is one undo step. Line weights stay as printed, whatever the scale.

### Bring an imported PDF to scale

If you don't know the scale the PDF was printed at, import it at 1, then measure a
known distance: select the imported group and choose **Modify ▸ Scale Objects…**, pick
**By distance**, click **Pick in Drawing…**, click the two ends of something whose real
length you know, and type that length.

### What comes across from a PDF

- **Lines and shapes**, with their stroke and fill colours, line weights in printed
  millimetres, and dashes (as the nearest line style). Curves come in as polylines.
  Fills with holes keep their holes.
- **Text** at its size and angle, in the nearest of VectorCraft's faces. Lines of a
  paragraph come in as one text object with its line spacing.
- **Text drawn as shapes** (Type 3 fonts, as TeX and some CAD programs write) comes in
  as those filled shapes.
- **Pictures** in the PDF come in as image objects, including scanned plans (fax-style
  black and white, JBIG2 and JPEG 2000 pictures).
- **Clipping**: paths, text and pictures are cut to the PDF's clipping outlines.
- **Shadings** come in as gradient fills, and **tiling patterns** as tile fills.
- **PDF layers** (optional content) come in as classes of the same names, so you can
  hide each layer of the original as a class.
- The page's rotation and crop box are honoured.

### What doesn't come across from a PDF (yet)

- Text in fonts that carry no way to read their characters back (some embedded
  composite fonts) is counted and skipped.
- Imported text takes the nearest of VectorCraft's faces, not the PDF's own font.
- Curves become polylines; arcs and circles are not rebuilt as arcs and circles.
- A PDF has no idea of scale: you set it on import (or afterwards, as above).

## Import an image

1. Choose **File ▸ Import ▸ Image…** and pick a PNG or JPEG.
2. The **Import Image** dialog shows the picture's format and size in pixels. Set its
   size in the drawing by any one of:
   - **Width**,
   - **Height** (the width follows, keeping the picture's shape), or
   - **One pixel is**: the real size of one pixel (useful for scans of a known
     resolution).
3. Click **OK**. The picture goes in the middle of the view, on the active layer.

The picture's own file is saved inside the `.vcd`, so the drawing stays complete if you
move it to another computer.

### Change an image

Select the image. In the **Object Info** palette:

| Field | What it does |
|---|---|
| Picture | Shows the format and size in pixels. |
| X, Y | Where it is. |
| Width, Height | Its size. With **Lock Proportions** on (default) the other follows. |
| Lock Proportions | Off: width and height change on their own, and corner handles stretch the picture. |
| Restore Proportions | Back to the picture's own shape, keeping its width. |
| Rotation | Its angle. |
| Opacity | 0–100 %. Lower it to trace over a plan. |
| Crop Left, Crop Right, Crop Top, Crop Bottom | How much to cut off each side, as a percentage. **Remove Crop** puts it all back. |

You can also drag a corner handle to scale it. Images move, rotate, mirror, go in groups
and symbols, take stacking order, and show through sheet viewports.

### Make files smaller: Compress Images

Photos and scans can make a drawing large. Choose **Tools ▸ Compress Images…**:

- **largest side (px)**: pictures larger than this (256–4096, 1600 to start) are shrunk.
- **JPEG quality**: 30–95 (80 to start). Pictures with no transparency are kept as JPEG
  when that is smaller.

Only pictures that come out smaller are changed. The status bar reports the sizes before
and after. **Edit ▸ Undo** puts the originals back.

### Trace a picture: Trace Bitmap

To turn a scanned plan or logo into lines, select the picture and choose **Modify ▸
Trace Bitmap…**. Set the **brightness** (1–254, 128 to start): the parts of the
picture darker than this are outlined. Click **OK**: VectorCraft draws closed polylines
round them and selects them. Delete or hide the picture afterwards.

### Paste a picture

**Edit ▸ Paste as Bitmap** places the picture on the clipboard (from a screenshot or
another program) as an image in the middle of the view. If the clipboard holds objects
copied in VectorCraft instead, it places a picture of them.

## Export PDF

Choose **File ▸ Export ▸ PDF…**. The **Export PDF** dialog lists the sheet layers: tick
the ones to send (**All** and **None** help), then click **OK**. You get one vector page
per sheet, at its paper size. With no sheet layers, the design layers go out as one page
at the active layer's scale.

PDFs keep line weights, dashes, fills, hatches, gradients, pictures and clipped
viewports. Text set in an installed font embeds just the characters it uses. For printing, publishing a set of sheets in one go
and sheet setup, see [Sheets](sheets.md).

## Export PNG or JPEG

Choose **File ▸ Export ▸ Image (PNG, JPEG)…**. At the top of the **Export Image** dialog
pick **Sheets** (or **Design layers**), **Current view** or **Saved views**.

For sheets or design layers:

1. Tick the sheets to send (or, with no sheets, the design layers go out as one picture).
2. **Resolution**: 72, 150 (default), 300 or 600 dpi, or type any value from 30 to 1200.
3. **PNG** or **JPEG**; for JPEG, a **Quality** from 10 to 100.
4. Click **OK**. One sheet saves as one file; several go into a folder you choose, named
   after the drawing and each sheet.

![The Export Image dialog](../images/pdf-images-export-image.png)

### The current view

**Current view** saves what the drawing area shows now: the same area, zoom, plan rotation
or 3D camera, hidden objects, grayed layers and data visualization. The grid, rulers, page
edge, axes, selection marks and palettes are left out.

- **Width**: 1600, 2400 or 4000 pixels, or type a value from 64 to 8000. The height follows
  the shape of the drawing area.
- **Background**: **As on screen**, **White** or **Transparent** (PNG only).
- Picture text smaller than about three pixels is drawn as a faint bar. Use a wider picture
  to read small labels.

Some 3D render modes can't be copied exactly, and the dialog says so before you export:

| Render mode | What is written |
| --- | --- |
| Wireframe, Hidden Line, Sketch | the lines as drawn |
| Shaded and Unshaded modes | flat colours, without textures, smooth shading, shadows or moving DMX heads |
| Lit (Live Preview) | a picture from the Export Render renderer, framed like the view, with its own lighting and dark background and without screen lines such as focus lines |

While you edit a symbol, group or viewport annotation, only **Current view** is offered.

### Several saved views

**Saved views** writes a picture of each [saved view](saved-views.md) you tick, whether it is a
plan, a 3D view or a place on a sheet.

1. Tick the views, or use **All** and **None**. Beside each name is what it shows: **plan**,
   **3D** or its sheet. **as seen now** is a view that doesn't save its place, so it is drawn
   from where you are looking. A view whose sheet has been deleted can't be ticked.
2. Choose the **Width**, format and **Background**, as for the current view. They apply to every
   picture, and all of them have the shape of the drawing area.
3. Click **OK**. For one view, choose the file to save. For several, choose a folder.

Each file is named after its view, such as `Front of house.png`. Characters that a disk
refuses, such as `/` and `:`, become `_`, and views with the same name are numbered. Files
already in the folder are kept: the new ones are numbered instead.

A bar shows which view is being drawn. **Cancel** (or `Esc`) stops before the next view and
keeps the pictures already written. The drawing and the view on screen stay as they were.

For a lit, rendered picture of a 3D view with all its options, use **File ▸ Export ▸ Render (lit 3D
view)…** (see [Rendering](rendering.md)).

## Export SVG

Choose **File ▸ Export ▸ SVG…**. The **Export SVG** dialog asks **What to export**
(visible, all or selected objects) and offers **Black and white**. Click **OK** and
choose where to save.

The SVG holds the design layers at the active layer's scale: one SVG unit is one
printed millimetre, so it opens in illustration programs at its printed size. Pictures
are embedded in the file. Sheet layers don't go to SVG: use PDF for sheets.

## Copy as Picture

Use **Edit ▸ Copy** to paste a selected drawing as PDF or SVG into a compatible app
on macOS or Windows. This also works for selections on a sheet.

For a 200 dpi image, select objects on a design layer and choose **Edit ▸ Copy as
Picture**. On macOS the clipboard includes PDF and SVG as well. **Edit ▸ Paste**
in VectorCraft still pastes the objects you last copied with **Copy** or **Cut**.

## Limits

- Image import reads PNG and JPEG only (no TIFF, HEIC, GIF or WebP).
- DWG and DXF export leave images out.
- PDF import: curves become polylines, text takes VectorCraft's nearest face, and some
  composite fonts are skipped.
- File export to SVG covers design layers. The clipboard can also supply SVG for a sheet selection.

## See also

- [Sheets](sheets.md): page setup, printing, publishing
- [File formats at a glance](files.md)
- [Fills](fills.md): image fills, gradients and tiles
- [Rendering](rendering.md)
