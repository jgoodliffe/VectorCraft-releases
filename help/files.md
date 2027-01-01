# File formats at a glance

[← Guide](README.md)

VectorCraft saves its own drawings as `.vcd` files. Other programs' files come in
through **File ▸ Import** and go out through **File ▸ Export**. This page lists every
format, the menu item for it, and where to read more.

## Every format

![File ▸ Import: every format VectorCraft reads](../images/files-menu-import.png)

| Format | Import (File ▸ Import ▸) | Export (File ▸ Export ▸) | More |
|---|---|---|---|
| VectorCraft `.vcd` | **File ▸ Open…** | **File ▸ Save** | [Opening files](opening-files.md) |
| Vectorworks `.vwx` | **Vectorworks…** | **Vectorworks (.vwx)…** | [Vectorworks files](vwx.md) |
| DWG | **DXF / DWG…** | **DWG (AutoCAD 2004)…** | [DWG and DXF](dwg-dxf.md) |
| DXF | **DXF / DWG…** | **DXF…** | [DWG and DXF](dwg-dxf.md) |
| PDF | **PDF…** | **PDF…** | [PDF and images](pdf-images.md), [Sheets](sheets.md) |
| PNG, JPEG | **Image…** | **Image (PNG, JPEG)…** | [PDF and images](pdf-images.md) |
| Rendered picture of a 3D view | | **Render (lit 3D view)…** | [Rendering](rendering.md) |
| SVG | **SVG…** | **SVG…** | [PDF and images](pdf-images.md) |
| MVR | **MVR…** | **MVR…** | [GDTF and MVR](gdtf-mvr.md) |
| GDTF fixture types | **GDTF Fixture Types…** | inside MVR | [GDTF and MVR](gdtf-mvr.md) |
| IFC | **IFC…** | **IFC…** (IFC4) | [IFC](ifc.md) |
| glTF (`.glb`, `.gltf`) | **3D Model (OBJ, STL, glTF, 3DS, FBX)…** | **glTF 3D Model (GLB)…** | [3D models](3d-formats.md) |
| OBJ | **3D Model (OBJ, STL, glTF, 3DS, FBX)…** | **OBJ 3D Model…** | [3D models](3d-formats.md) |
| STL | **3D Model (OBJ, STL, glTF, 3DS, FBX)…** | **STL 3D Model…** | [3D models](3d-formats.md) |
| FBX | **3D Model (OBJ, STL, glTF, 3DS, FBX)…** | **FBX 3D Model…** | [3D models](3d-formats.md) |
| 3D Studio `.3ds` | **3D Model (OBJ, STL, glTF, 3DS, FBX)…** | **3DS 3D Model…** | [3D models](3d-formats.md) |
| DWG or DXF, 3D | **DXF or DWG…** | **DWG 3D Model…** or **DXF 3D Model…** | [3D models](3d-formats.md) |
| Screens as UV-mapped OBJ, with a list | | **Screens for Media Servers (OBJ)…** | [LED walls](led-walls.md#screens-for-a-media-server) |
| Equipment and connections: JSON | | **Show Data (JSON)…** | [Show data](show-data.md) |
| Instrument data: CSV, Excel `.xlsx` and `.xls` | **Instrument Data (CSV, Excel)…** | **Instrument Data (Excel, CSV)…** | [Paperwork](paperwork.md) |
| Lightwright XML | **Lightwright XML…** | **Lightwright XML…** | [Paperwork](paperwork.md) |
| ETC Eos patch CSV | | **ETC Eos Patch (CSV)…** | [Paperwork](paperwork.md) |
| USITT ASCII (`.asc`) | | **USITT ASCII Showfile (.asc)…** | [Paperwork](paperwork.md) |
| grandMA patch CSV | | **grandMA Patch (CSV)…** | [Paperwork](paperwork.md) |
| Any report: Excel `.xlsx`, CSV | | **Report (Excel, CSV)…** | [Paperwork](paperwork.md) |
| Cable list: Excel `.xlsx`, CSV | | **Cable List (Excel, CSV)…** | [Cables and power](cables-power.md) |
| Record data CSV | **Tools ▸ Database ▸ Import Records from CSV…** | **Tools ▸ Database ▸ Export Records to CSV…** | [Records](records.md) |
| Worksheets: CSV, Excel `.xlsx` | **File ▸ Import ▸ Worksheet…** (also `.xls`, tab-separated, DIF, SYLK) | **File ▸ Export ▸ Worksheet…** (CSV, tab-separated, `.xlsx`, PDF) | [Worksheets](worksheets.md) |

![File ▸ Export: every format VectorCraft writes](../images/files-menu-export.png)

**File ▸ Open…** also opens Vectorworks, MVR, DWG, DXF, IFC and GDTF files directly as
new drawings, and **File ▸ Batch Convert…** saves every drawing in a folder in another
format. See [Opening files](opening-files.md).

## Export options

DXF, DWG, Vectorworks, SVG, IFC, MVR, glTF, OBJ, STL, FBX, 3DS, DXF 3D, DWG 3D, show data and screens for media servers ask a few questions
before they write the file. The choices are kept until you quit.

Every one of these dialogs starts with **What to export**:

| Choice | What goes out |
|---|---|
| Visible objects | What you can see: objects on visible design layers in visible classes. The default. |
| All objects (hidden layers and classes too) | Everything, whatever is hidden. |
| Selected objects only | Only the selection. Greyed out when nothing is selected. Sheet layers stay behind. |

Then come the format's own options:

| Format | Options |
|---|---|
| DXF, DWG | Units; which AutoCAD layers to make (from classes, design layers, or both as Layer-Class); sheet layers as paper-space layouts; symbols as blocks; true colour; solid fills; hatch patterns; line weights. See [DWG and DXF](dwg-dxf.md). |
| Vectorworks | Sheet layers with their viewports; record data attached to objects. See [Vectorworks files](vwx.md). |
| SVG | Black and white. |
| OBJ, STL | Units and up axis. See [3D models](3d-formats.md). |
| Screens for media servers | A file for each screen or one for all; units and up axis. See [LED walls](led-walls.md#screens-for-a-media-server). |
| glTF, FBX, 3DS | Fixed units and axes, stated in the dialog. |
| IFC | None beyond the scope; the schema is IFC4. |
| MVR | Layer, object types, model format, GDTF updates, truss as GDTF, mesh quality. See [GDTF and MVR](gdtf-mvr.md). |

![The Export DWG options: scope, units, layers, layouts, blocks, colours, fills and line weights](../images/export.png)

PDF and Image (PNG, JPEG) export use the sheet dialog instead: tick the sheets to send
and, for images, the resolution and PNG or JPEG. See [PDF and images](pdf-images.md) and
[Sheets](sheets.md).

Instrument data and the cable list ask for Excel or CSV; instrument data can be for the
selected lights only. The other paperwork exports (Lightwright, console patches) go straight
to the save dialog, named after the drawing.

## Drop files on the window

Drag files from Finder onto the window. Drawings (`.vcd`, `.vwx`, `.mvr`, DWG, DXF, IFC) and
GDTF fixture types open as they do from **File ▸ Open…**. Pictures, PDFs and SVGs open their
placement options for the drawing in front, and an Excel or CSV table opens **Review
Instrument Data**.

## Lightwright and lighting consoles

- **Lightwright XML** exchanges instrument data with Lightwright. Export it, edit in
  Lightwright, and import it back: rows are matched to devices by their ID (or by
  position and unit number). For a live two-way link, use **Production ▸ Lighting
  Reports ▸ Lightwright Data Exchange…**. See [Paperwork](paperwork.md).
- **Console patches** go out as ETC Eos CSV (for Eos, Nomad, Gio and Apex), USITT ASCII
  (`.asc`), or grandMA CSV (grandMA2 and grandMA3, with positions in metres).
  **File ▸ Import ▸ Console Patch…** reads a patch back (USITT ASCII, Eos CSV or grandMA
  CSV) and matches it to devices by channel. Nothing changes until you have reviewed it: a
  dialog lists the address changes, the conflicts (ambiguous or repeated channels,
  addresses outside the DMX range or running past slot 512, overlaps with another
  device), console channels the drawing lacks and drawing devices the file does not
  mention. **Apply** makes every listed change as one undo step; **Cancel** leaves the
  drawing untouched. Conflicting channels are left as they are. Only the universe and
  address are imported (not mode or labels).

## Lists

- **Instrument Data** writes one row per lighting device with every device field,
  plus a `Record.Field` column for each field of any record attached to a device. A
  hidden `__UID` column identifies each device. Edit the file in a spreadsheet and import
  it again to update the devices: rows are matched by that ID, so import updates the
  devices you have and adds none. Import also reads Excel workbooks and other tables, matched
  by channel or by position and unit number. See
  [Paperwork](paperwork.md#exchange-device-data-as-csv-or-excel).
- **Cable List** lists the cables in the drawing.
- **Report** writes one list, chosen in the window, as it would be placed: hookups, pulls, LED walls, signal circuits, power and network sheets and more. Schematics and keys, which are drawings, aren't offered.
- Records and worksheets have their own CSV commands (see the table above).

## Status bar reports

Every import ends with a line in the status bar saying what came in and what was
skipped, such as "imported 1204 object(s), 12 new class(es), 3 block(s) as symbols;
skipped 4 IMAGE". Each import is one undo step: **Edit ▸ Undo** takes the whole import
back.

Large Vectorworks, DWG, DXF, MVR and 3D model files are read in the background with a
progress window, so VectorCraft keeps responding while it works.

## Limits

- Console patch files (Eos, USITT ASCII, grandMA) can be written, and read back with **File ▸ Import ▸ Console Patch (ASCII / Eos / grandMA)…**: see [Consoles](consoles.md). Import changes universe and address only; it does not touch fixture modes or labels.
- Instrument data CSV import updates existing devices only; it does not create new ones.
- SVG export writes the design layers (not sheet layers) at the active
  layer's scale. For sheets, use PDF.
- Export dialog choices are forgotten when you quit.

## See also

- [Opening files](opening-files.md): File ▸ Open, Finder, Batch Convert
- [Vectorworks files](vwx.md) · [DWG and DXF](dwg-dxf.md) · [IFC](ifc.md) ·
  [PDF and images](pdf-images.md) · [3D models](3d-formats.md) · [GDTF and MVR](gdtf-mvr.md)
