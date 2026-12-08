# File formats

[← Guide](README.md)

VectorCraft saves its own drawings as `.vcd` files. Everything else comes in through
**File ▸ Import** and goes out through **File ▸ Export**.

| Format | Import | Export | Notes |
|---|---|---|---|
| VectorCraft `.vcd` | ✅ | ✅ | Older files keep opening in newer versions |
| Vectorworks `.vwx` | ✅ | ✅ | See below |
| DWG | ✅ | ✅ | Reads AutoCAD 2000 to current; writes AutoCAD 2004 |
| DXF | ✅ | ✅ | |
| MVR | ✅ | ✅ | |
| GDTF | ✅ | in MVR | |
| Lightwright XML | ✅ | ✅ | |
| Console patch | ✅ | ✅ | ETC Eos CSV, USITT ASCII, grandMA CSV |
| CSV | ✅ | ✅ | Instrument data and worksheets |
| OBJ, STL | ✅ | ✅ | |
| glTF | | ✅ | |
| PDF | ✅ | ✅ | Pages import as editable geometry |
| PNG, JPEG | ✅ | ✅ | Images import as underlays |
| SVG | | ✅ | |
| IFC4 | | ✅ | |
| Excel `.xlsx` | | ✅ | Worksheets |

## Export options

Each export asks what to include (visible objects, everything, or the selection) and how
to map it: units, layers, symbols as blocks, colours, fills and line weights.

![Export options for DWG](../images/export.png)

## Vectorworks files

VectorCraft reads and writes `.vwx` directly; Vectorworks does not need to be installed.

What comes across: design layers and classes, 2D and 3D geometry, symbols, records,
sheet layers and viewports, and Spotlight objects such as lighting devices and hanging
positions, with their data.

What doesn't yet: walls, hatches and label legends. Complex files may open with pieces
missing or drawn differently.

Treat an imported drawing as a starting point and check it against a PDF from the
original before relying on it. If a file opens badly, MVR (for the rig) and DWG (for the
drawing) are good second routes out of Vectorworks.

## DWG and DXF

- Layers become classes or design layers, your choice on import.
- Blocks become symbols; hatches become fills.
- Export writes sheet layers as paper-space layouts with viewports, in true colour.

## MVR and GDTF

MVR carries the rig between drawing programs, consoles and visualisers: fixtures with
their patch, focus points, positions, hoists and screens. Objects are matched by their
IDs, so re-importing an MVR updates the rig instead of doubling it.

**MVR-xchange** shares the rig with other programs on the same network without passing
files around.

GDTF describes a fixture type: its DMX modes, wheels and 3D shape. An exported MVR
includes a GDTF for every fixture type in it.

## Lightwright and consoles

- **Lightwright**: export the instrument data, edit it there, and import the changes
  back. Rows are matched by ID.
- **Console patch**: read or write the patch as ETC Eos CSV, USITT ASCII or grandMA CSV.

## Autosave and backups

**VectorCraft ▸ Preferences ▸ Autosave** saves every so many minutes or operations, either over the file
or as dated copies in a "VC Backup" folder next to it (or a folder you choose).
