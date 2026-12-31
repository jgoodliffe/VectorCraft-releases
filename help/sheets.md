# Sheets and printing

[← Guide](README.md)

Sheet layers are the printed pages: paper-sized, at 1:1, holding viewports of the drawing,
a title block and paperwork. This page covers making sheets and getting them out as PDF,
images, prints and published sets.

![A sheet layer with a viewport and title block](../images/sheet.png)

## Make a sheet

**From the Navigation palette**

1. Open **Navigation ▸ Sheet Layers** (⇧⌘N, then the Sheet Layers tab).
2. Click **New Sheet**. It is A3 landscape, takes the next sheet number and comes with a
   title block.
3. Set its **Number** and **Name** in the list, and its paper in the **Paper** pop-up (A4
   to A0, Letter, Tabloid, ARCH C to E, each landscape or portrait).

**With a viewport**: on a design layer, choose **View ▸ Create Viewport…** and pick **New
sheet layer…**. Type the sheet number, name and paper there. See [Viewports](viewports.md).

**With the plot and the model on it**: **View ▸ New Plot and Model Sheet…** makes the sheet and
both viewports, and works out the scales. See
[Viewports](viewports.md#a-plot-sheet-and-a-model-sheet).

**Several at once**: **View ▸ New Sheets…** makes a sheet for each line of a list, such as
`LX-2 Section`. A line with no number takes the next free one.

**From a template**: open **Keep This Drawing's Sheets as a Template** in the same window, tick
the sheets, name them and click **Save**. In another drawing, pick the template beside **From**.
Its sheets come in with their title blocks and viewports, on free sheet numbers. Viewports show
the design layers of the same names. **Fit viewports to this drawing** centres each one on what
it shows, at the largest usual scale; turn it off to keep the template's scales.

**In Tools ▸ Organization…**: the Sheet Layers tab has **New…**, **Duplicate** (copies the
sheet and what is on it) and **Delete**.

**Delete** in the Navigation palette deletes the active sheet with everything on it (⌘Z
brings it back).

## Move between sheets

- Click the radio button in the **Act** column, or pick the sheet from the View bar's
  **Active Layer** pop-up (sheets are listed under the design layers).
- ⌘↑ and ⌘↓ step from sheet to sheet while a sheet is active.
- Each sheet remembers its own pan and zoom. **View ▸ Zoom ▸ Fit to Page Area** (⌘4) fits
  the paper.

On a sheet the grid is 5 mm and sizes are in paper millimetres.

## Paper size: Page Setup…

With a sheet active, **File ▸ Page Setup…** sets:

| Field | |
|---|---|
| Size | A standard paper, or **Custom** when the width and height match none. |
| Orientation | Landscape or Portrait. |
| Width, Height | Any size from 50 to 5000 mm. |

Click **OK**. The title block is laid out again to fit. (On a design layer, Page Setup…
sets the design layers' page instead: see [Layers and classes](layers-classes.md).)

## What goes on a sheet

- **Viewports** of the design layers, at any scale: see [Viewports](viewports.md).
- **The title block**: see [Title blocks](title-blocks.md).
- **Paperwork**: schedules, keys, hookups and worksheets placed with **Production ▸ Lighting
  Reports ▸ Place Report on Layer** stay linked to the drawing. See
  [Paperwork](paperwork.md).
- Notes, dimensions and anything else you draw, in paper millimetres.

![Paperwork on a sheet](../images/paperwork.png)

## Section viewports

Draw a section line on the plan and make a section viewport from it: the sheet shows the
model cut along the line. See [Viewports](viewports.md).

![A section viewport](../images/section.png)

## Export a PDF

1. Choose **File ▸ Export ▸ PDF…**.
2. Tick the sheets to include (**All** and **None** help). The ticks are remembered, and
   new sheets start ticked.
3. Click **OK** and choose where to save.

You get one vector page per sheet, at its paper size, in the order of the sheet list.
Viewports are clipped to their crop, and transparency prints as PDF transparency. With no
sheet layers, the design layers go out as one page at the active layer's scale.

## Export images

**File ▸ Export ▸ Image (PNG, JPEG)…** draws the chosen sheets as pictures:

- **Resolution**: 72, 150, 300 or 600 dpi, or type any value from 30 to 1200.
- **PNG** or **JPEG** (with **Quality** 10–100).

One sheet saves as one file; several go into a folder you choose, named after the drawing
and each sheet. It can also draw the current view, or several saved views in one go: see
[PDF and images](pdf-images.md). For a lit 3D picture use **File ▸ Export ▸ Render (lit 3D view)…**: see
[Rendering](rendering.md).

![The Export Image dialog](../images/sheets-image.png)

## Print

Choose **File ▸ Print…**, then tick the sheets to send. The list shows their paper sizes.

### Windows

Choose **Actual size (100%)** to keep the drawing scale. All sheets must fit the
selected paper. Marks in the printer margins may be clipped. **Fit each sheet to
the printable area** centres and scales each page. Use **Black and white** to
convert the whole page to grayscale, including pictures.

Click **OK**, then choose the printer, copies, paper and orientation in Windows.
One paper setting applies to the job. Send separate jobs for different paper
sizes at actual size. You can cancel while the job is being prepared or sent.

Direct printing rasterizes one page at a time at up to 600 dpi, with a limit of
about 60 million pixels per page. Use **Open in PDF viewer…** for a vector PDF.

### macOS

| Setting | |
|---|---|
| Sheets | Which sheets to print. |
| Printer | The system default, or any printer the system knows. |
| Copies | 1–99. |
| Paper | **Each sheet's own size**, or A4, A3, US Letter, US Legal, Tabloid, A2 or A1, with each sheet fitted to it. |
| Black and white | Prints in monochrome. |

**OK** sends the sheets straight to the printer. **Open in Preview…** opens them as a PDF
in Preview instead, for the system print dialog with its scaling and tiling. If no
printers are found, the dialog says so; use Open in Preview.

![The Print dialog](../images/sheets-print.png)

## Publish a set

**File ▸ Publish…** writes a whole issue into a folder in one go:

- **PDF**: **One file for all the sheets** or **One file per sheet**.
- **Images, one per sheet**, with the same resolution and format choices as Export Image.
- **DWG** and **DXF**: **One file of the drawing**, or **One file per sheet**, each with the model
  and that sheet's layout.
- **Vectorworks (.vwx) of the drawing**.
- **Saved views**: tick views to send each as a PDF of the drawing as that view shows it
  (or of its sheet, if the view's active layer is a sheet). A view that holds a 3D view is
  sent as that view, fitted to one page whose size you choose beside **Page for 3D views**
  (A3 landscape to begin with). Wireframe, hidden-line and shaded views go as line and
  colour drawings; a Lit view is rendered into a picture, which takes a moment.

- **Worksheets**: tick worksheets to send each as an Excel workbook.

Tick the sheets, choose what to write, click **OK** and pick a folder. Nothing already there
is replaced: a file whose name is taken gets a number.

**File names** is `{drawing} - {sheet}` to begin with, for example
`Hamlet - LX-1 Lighting Plot.pdf`. Type your own from these words:

| Word | Filled in with |
|---|---|
| `{drawing}` | The drawing file's name |
| `{show}` | The show name |
| `{sheet}` | The sheet's number and title, or the saved view's or worksheet's name |
| `{number}`, `{title}` | The sheet's number and title apart |
| `{rev}` | The last revision in the drawing's list |
| `{date}` | Today, as 2026-12-30 |
| `{set}` | The publish set, with **Publish All Sets** |

A word with nothing in it is left out, with the dash or bracket that joins it on.

- **In a folder "Rev B"** puts the issue in a folder for the drawing's last revision, so each
  revision keeps its own.
- **Keep a publish log** adds each file to `Publish Log.csv` in the folder you choose: when,
  what is in it, its revision and its set.

- **Transmittal** adds a PDF that lists the files and what is in each, with the show, client,
  revision and date.

A publish set keeps all of these choices.

![The Publish dialog](../images/sheets-publish.png)

## SVG

**File ▸ Export ▸ SVG…** writes the design layers (not the sheets) at the active layer's
scale: one SVG unit is one printed millimetre. Choose **Visible objects**, **All objects
(hidden layers and classes too)** or **Selected objects only**, and tick **Black and
white** if you want it. See [PDF and images](pdf-images.md).

## How sizes print

- **Line weights** are printed millimetres: a 0.25 mm line prints 0.25 mm wide whatever
  the scale. Inside a viewport, its **Line weight scale** multiplies them.
- **Labels, dimensions and text in a text style** are sized in printed millimetres and
  drawn at the layer's scale, so they read the same at 1:25 and 1:100.
- **Plain text** is placed at the printed size for its layer's scale when you type it.
- **Document Preferences ▸ Zoom line thickness** shows weights on screen as they will
  print.

## Black and white

- **File ▸ Document Settings ▸ Document Preferences… ▸ Black and white only** draws lines
  and text black and fills white, on screen and in PDF, image and SVG output. DXF and DWG
  keep their colours.
- **Print…** has its own **Black and white** for one print.
- **Export ▸ SVG…** has its own **Black and white**.

## Limits

- Printing goes through the system's `lp` command; on a system without it, use Open in
  Preview.
- Print has no page range or tiling of its own; Open in Preview gives the system dialog's.
- The Paper pop-up in the Sheet Layers list offers standard sizes only; use Page Setup…
  for a custom size.

## See also

- [Viewports](viewports.md)
- [Title blocks](title-blocks.md)
- [Saved views](saved-views.md)
- [PDF and images](pdf-images.md)
- [DWG and DXF](dwg-dxf.md)
