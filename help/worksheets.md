# Worksheets

[← Guide](README.md)

Worksheets are spreadsheets kept inside the drawing. Use them for costings, hire lists and
counts: a cell can hold a formula, and a **database row** lists objects from the drawing
and works its formulas out for each one.

![The Rigging Costs worksheet from the sample plot](../images/worksheets-window.png)

## Make or open a worksheet

Worksheets are resources of the file. They are listed in the **Resource Manager** under
**Worksheets**.

1. Open the Resource Manager and expand **Worksheets**.
2. Click **New Worksheet…**. The new worksheet opens straight away.
3. To open an existing worksheet, click its name. In the Resource Browser, double-click it
   or choose **Open**.

The list also has **Duplicate** and **Delete** for each worksheet. Deleting a worksheet also
deletes the tables that show it on layers. Undo brings both back.

A new worksheet starts with 6 rows and 4 columns. To change that, choose
**Tools ▸ Options ▸ VectorCraft Preferences…** (⌘,), open the **Worksheet** pane and set
**Rows** (1–500) and **Columns** (1–60).

![Preferences, Worksheet pane](../images/worksheets-prefs.png)

You can also bring worksheets in from other drawings and libraries through the Resource
Manager's other files (see [Resource Manager](resource-manager.md)). Their database rows
then list the objects in this drawing.

## The worksheet window

The window's title is **Worksheet:** followed by the worksheet's name. From top to bottom
it has:

- **Name**: rename the worksheet here.
- **Copy Cells** and **Paste Cells**. Pasted formulas move their references with them,
  but parts anchored with `$` (as in `$A$1` or `A$1`) stay put. Once you have clicked
  the grid, ⌘C and ⌘V copy and paste cells as well.
- **Import…**: read a spreadsheet file into the grid, starting at the selected cell (see
  [Import a spreadsheet](#import-a-spreadsheet)).
- **Insert Row** (above the selected row), **Add Row** (at the end) and **Delete Row**.
- **Insert Column** (left of the selected column), **Add Column** and **Delete Column**.
- **Place on Layer** and **Export**.
- The **formula bar**: the selected cell's text. Type and press `Return` to store it. The
  selection then moves down one row, as in a spreadsheet.
- The **format bar** for the selected cells.
- The database settings for the selected row.
- The **grid**.

Click a cell to select it. Shift-click a second cell to select a block. Click a column
letter to select the column, or a row number to select the row. The arrow keys move the
selection when you are not typing.

Inserting and deleting rows and columns rewrites references the way a spreadsheet does:
ranges grow and shrink. A reference to a deleted cell becomes `#REF!`.

## Format cells

The format bar changes every selected cell. Only the setting you change is applied, so
the cells keep their other settings.

| Setting | What it does |
|---|---|
| Number style | **General** (as worked out: up to two decimals, with lengths and areas in the document's units), **Number**, **Currency**, **Percentage** or **Date** (shown as `2026-12-06`) |
| dp | Decimal places, 0–8, for Number, Currency and Percentage |
| 1,000 | Thousands separators (Number) |
| Symbol | The currency symbol (Currency) |
| After | Text written after the number, such as ` lbs` (Number and Currency). It replaces the unit of a length or an area |
| Alignment | **Auto** (numbers right, text left), **Left**, **Center** or **Right**, then **Top**, **Middle** or **Bottom** for a row taller than its text |
| ° | Turns the text, from −90° to 90°. 90° reads upwards, which suits headings over narrow columns |
| **B**, *I* | Bold and italic |
| Font | **Table font**, or any installed font. It is used where the worksheet is placed on a drawing and in the PDF |
| Size | Text size as a percentage of the table's text size |
| Fill, Text | Cell fill and text colours. ✕ clears either one |
| Borders | **Outline**, **All Edges** or **None**. Borders are drawn heavy, in the colour beside the button. ✕ clears the colour |
| Merge, Unmerge | **Merge** shows the selected block as one cell, filled with the top-left cell's contents; the other cells in the block are cleared. Cells in a database row can't be merged |
| Column width | In characters. **Auto** (0) fits the column to its text. You can also drag the right edge of a column heading |
| Row height | In usual rows, so 2 is twice as tall. **Auto** (0) is the usual height, or taller where turned text needs it |

Turned text and row heights show where the worksheet is placed on a drawing. The window
itself keeps every row the same height and its text level.

## Write formulas

A cell holds text, a number or a formula. Formulas start with `=`. To store text that
starts with `=`, begin it with an apostrophe (`'=not a formula`).

Formulas can use:

- cell references (`B2`), anchored references (`$B$2`, `B$2`) and ranges (`B2:D4`);
- `+ - * / ^`, `&` to join text, and the comparisons `= <> < > <= >=`;
- numbers, and text in double quotes (`"each"`);
- functions. The names aren't case-sensitive, and either `,` or `;` separates arguments.

Lengths and areas keep their units through arithmetic and print in the document's units.
A length times a length is an area, and the square root of an area is a length. Dates are
day numbers, so subtracting one date from another gives the number of days between them.

### Functions

| Group | Functions |
|---|---|
| Totals | `SUM`, `AVERAGE` (or `AVG`), `MIN`, `MAX`, `COUNT`, `COUNTA`, `COUNTBLANK`, `COUNTIF`, `SUMIF`, `AVERAGEIF`, `SUMPRODUCT`, `PRODUCT` |
| Statistics | `MEDIAN`, `STDEV`, `STDEVP`, `VAR`, `VARP` |
| Rounding | `ROUND`, `ROUNDUP`, `ROUNDDOWN`, `TRUNC`, `INT`, `CEILING`, `FLOOR`, `EVEN`, `ODD`, `ABS`, `SIGN` |
| Maths | `PI`, `SQRT`, `POWER`, `MOD`, `EXP`, `LN`, `LOG`, `LOG10` |
| Trigonometry (radians) | `SIN`, `COS`, `TAN`, `ASIN`, `ACOS`, `ATAN`, `ATAN2`, `DEGREES`, `RADIANS` |
| Logic | `IF`, `AND`, `OR`, `NOT`, `TRUE`, `FALSE`, `IFERROR`, `CHOOSE`, `COALESCE` (the first argument that isn't blank) |
| Information | `ISBLANK`, `ISNUMBER`, `ISTEXT`, `ISERROR`, `ISERR`, `ISNA`, `NA` |
| Text | `CONCAT` (or `CONCATENATE`), `LEFT`, `RIGHT`, `MID`, `LEN`, `UPPER`, `LOWER`, `PROPER`, `TRIM`, `FIND`, `SEARCH`, `SUBSTITUTE`, `REPLACE`, `REPT`, `EXACT`, `CHAR`, `CODE`, `VALUE`, `SUBSTRING` |
| Number as text | `TEXT(value, pattern)`, with a pattern such as `$#,##0.00` |
| Dates | `TODAY`, `DATE(year, month, day)`, `YEAR`, `MONTH`, `DAY` |
| Lookup | `VLOOKUP`, `HLOOKUP`, `INDEX`, `MATCH` |
| Drawing data | `MATERIAL(name, property)`, `RECORDFIELD(record, field)` |

Some notes on the less familiar ones:

- `COUNTIF(range, criterion)`, `SUMIF` and `AVERAGEIF` take a value or a comparison as
  text, such as `">5"` or `"<>Pipe"`.
- `SUBSTRING(text, delimiter, n)` gives the nth piece of the text, split at the delimiter.
- `MATERIAL(name, property)` reads a material's data, as typed in the material editor's
  Data section.
- `RECORDFIELD(record, field)` reads a record field outside a database row. The record
  `Title Block Project Data` gives the drawing's project name, address, drawn by and date,
  and `Title Block Issue Data-1` (and `-2` and so on) gives each issue's number, date and
  note. Any other record is read from the first object that carries it.

### Errors

| Shown | Meaning |
|---|---|
| `#ERR` | The formula can't be read, or a function is missing an argument |
| `#NAME?` | No function has that name |
| `#REF!` | A reference to a deleted cell, or past the end of a lookup range |
| `#CIRC` | A circular reference |
| `#VALUE!` | Text where a number is needed, or an argument out of range |
| `#DIV/0!` | Division by zero, or an average of nothing |
| `#NUM!` | A result that isn't a number (such as the square root of a negative number) |
| `#N/A` | A lookup found nothing |
| `#OBJ` | An object function used outside a database row without a condition |
| `#FIELD?` | No record or field has that name |

Errors show in the warning colour in the grid.

## List objects with a database row

A database row expands into one sub-row per object that matches its criteria. The sub-rows
are numbered 2.1, 2.2 and so on, and the row's own line (marked ▾) holds its formulas.

Click a sub-row to select its object in the drawing, or a summarised one to select its whole group. Double-click to zoom
to it too. Sub-rows of what is selected are lit.

### Change objects from the list

A small corner marks a cell you can change. Double-click it, type and press `Return`, or choose from the list. `Esc`
leaves it as it was. The object in the drawing changes, and one Undo puts it back. On a summarised sub-row, every object
in the group changes.

This works for `=N`, `=C`, lighting device fields such as `='Lighting Device'.'Channel'`, and record fields. A cell that
works something out, such as `='Hire'.'Rate'*2`, can't be changed there. Nor can a locked object, or the names of
lights, distributors, network and signal devices: change those in Object Info.

1. Select a cell in the row.
2. Turn on **Row N is a database row**.
3. Set the criteria. An object must match all of them:
   - **Record**: objects with this record format attached;
   - **On**: what is on design layers, or what is on sheet layers (viewports, title blocks, notes and so on);
   - **Class**, **Layer**: objects in this class or on this layer;
   - **Type**: the object type, as Object Info names it ("Hoist", "Lighting Device"…).
   - **Symbol**: placed instances of this symbol.
   - **Equipment**: everything of one department, whatever its type: Lighting, Video, Audio, Rigging, Staging, Power,
     Signal and Network, Cables, Effects, Seating and Tables, or Site.

   **Add Search Conditions** adds conditions like those of Custom Selection. **Use Selection** keeps the row to the
   objects selected in the drawing at that moment.
4. Optionally choose a **Sort** column and **Descending**. **then by** sorts the rows that
   column leaves equal, up to three columns in all.
5. Optionally choose **Summarise by**: one sub-row per value of that column. Numbers in the
   other columns are added up, and text shows only where every object agrees. **And by…**
   adds further columns that must match too, and **Add up…** limits the totals to the columns
   you tick.
6. Optionally type a condition in **And where**: a formula worked out for each object.
   Only the objects for which it is true are listed, for example
   `AND('Rigging Hire'.'Day Rate'>10, HASRECORD("Rigging Hire"))`.
7. Type formulas into the row's cells.

A line under the criteria says how many objects (or groups) the row lists. Database rows
read every object on design layers (or on sheet layers, as chosen in **On**), including objects
inside groups. Data tags, plain groups and a viewport's annotations are left out.

In a database row, a formula is worked out for each object. It can use these object
functions:

| Function | Gives |
|---|---|
| `N` or `NAME` | The object's name, or what it is called |
| `C` or `CLASS`, `L` or `LAYER`, `T` or `TYPE` | Its class, layer and type |
| `EQUIPMENT` | The department it belongs to, as the **Equipment** criterion names it. Empty for shapes, walls and notes |
| `AREA`, `LENGTH` (or `PERIM`) | The area of a shape, stage deck or stage assembly (its level deck, less openings), the plan length of a line, wall, position or cable, or the perimeter of a closed shape, deck or assembly |
| `ROUTELENGTH` | Cable length in 3D with both connection tails, before slack. Use `=ROUTELENGTH(T="Cable")` outside the database to total all runs. |
| `WEIGHT`, `WATTS`, `MODEL` | What a light, screen, projector, loudspeaker or signal device weighs (kg, or lb in a drawing in feet), draws and is. Cables and structures have a weight too. Empty where it isn't known |
| `WIDTH`, `HEIGHT`, `X`, `Y` | Its plan size and insertion point |
| `SHEETNUMBER` | The number of the sheet it is on. Empty on a design layer |
| `COUNT` (no arguments) | 1 for each object, so a total counts them |
| `'Record'.'Field'` | A record field, for example `'Rigging Hire'.'Day Rate'`. Lighting device fields work the same way: `'Lighting Device'.'Channel'` |
| `VOLUME`, `SURFACEAREA` | Volume and surface area of a 3D object |
| `MATERIALNAME`, `MATERIALAREA(name)`, `MATERIALVOLUME(name)` | The object's material, and how much of a material it holds |
| `STYLENAME`, `SYMBOLNAME` | A wall's style; a symbol's name |
| `WALLTHICKNESS`, `WALLHEIGHT`, `WALLAREA_GROSS`, `WALLAREA_NET` | Wall data |
| `IFCENTITY` | The IFC entity the object exports as |
| `PLUGINNAME`, `PARAM(name)` | The plug-in an object is (or was when imported), and one of its parameters. Also [one figure of a piece of equipment](#equipment-figures) |
| `IMAGE` | The object's plan graphics, fitted to the cell where the worksheet is placed on a drawing. Lists and exports show "Image" |

Conditions can also use `ISTYPE(type)`, `HASRECORD(record)`, `HASMATERIAL(name)`,
`HASCOMPONENT(name)` (a wall component) and `ISIFC(entity)`.

A plug-in object's parameters read like a record named after its script, so
`'Riser'.'Width'` works for a plug-in called Riser (see [Scripts](scripts.md)).

### Equipment figures

`PARAM` reads these too. **Create Report…** lists the ones your objects have under **Equipment figures**. Lengths are in mm,
weights in kg and power in watts, and a figure that isn't known is empty.

| Object | Names |
|---|---|
| Screen | `Kind`, `Model`, `Image width`, `Image height`, `Bottom`, `Position`, `Weight`, `Power` |
| LED wall, as well | `Tiles`, `Tiles across`, `Tiles up`, `Pixels across`, `Pixels up`, `Pitch`, `Nits` |
| Projection screen, as well | `Throw`, `Throw ratio`, `Lumens`, `Projectors`, `Lux` |
| Projector | `Model`, `Lens`, `Lumens`, `Lens height`, `Throw`, `Throw ratio`, `Lens shift up` and `Lens shift across` (%), `Image width`, `Image height`, `Lux`, `Position`, `Weight`, `Power` |
| Camera | `Number`, `Type`, `Support`, `Lens`, `Focal length`, `Distance`, `Eye height`, `Pan`, `Tilt` and [the rest](tools-audio-video.md) |
| Loudspeaker | `Kind`, `Model`, `Boxes`, `Height`, `Tilt`, `Horizontal coverage`, `Vertical coverage`, `Maximum SPL`, `Weight`, `Flown weight`, `Power` |
| Hoist | `Name`, `Hoist ID`, `Model`, `Function`, `Capacity`, `Hook height`, `Lift`, `Speed`, `Position`, `Point`, `Weight`, `Chain weight per metre`; with a rigging origin, `Origin`, `Offset across`, `Offset upstage` |
| Rigging point | `Name`, `Kind`, `Capacity`, `Height` |
| Viewport | `Drawing title`, `Drawing number`, `Scale`, `View` |
| Pipe or truss | `Name`, `Kind`, `Length`, `Height`, `Weight per metre`, `Weight` |
| Soft goods | `Kind`, `Fabric`, `Width`, `Height`, `Bottom`, `Fullness`, `Position`, `Weight` |
| LED tape | `Label`, `Type`, `Length`, `Height`, `Runs`, `Feeds`, `Channel`, `Power` |
| Festoon | `Length`, `Lamps`, `Posts`, `Sag`, `Lowest point`, `Weight`, `Power` |
| Mirror ball | `Diameter`, `Height`, `Position`, `Weight`, `Power` |
| Laser | `Model`, `Height`, `Output` (W of light), `Channel`, `Power` |
| Effects machine | `Kind`, `Model`, `Channel`, `Power` |
| Distributor | `Name`, `Phases`, `Voltage`, `Feed`, `Outputs`, `Output rating`, `Inlet`, `Location`, `Weight` |
| Stage deck | `Kind`, `Model`, `Width`, `Depth`, `Height`, `Full decks`, `Cut decks`, `Smaller decks`, `Triangular decks`, `Area` (m²), `Rated load` (kg/m²), `Weight` |
| Cable | `Kind`, `Label`, `Length`, `Length needed` (with slack), `Cores`, `Conductor` (mm²), `Bundle`, `Weight` |
| Signal device | `Name`, `Kind`, `Maker`, `Model`, `Ports`, `Location`, `Rack units`, `Weight`, `Power` |
| Network device | `Name`, `Kind`, `Maker`, `Model`, `Ports`, `Location`, `Weight`, `Power` |
| Rack | `Name`, `Rack units`, `Devices`, `Depth`, `Weight`, `Capacity` |
| LED driver | `Name`, `Model`, `Outputs`, `Load` (W), `Power` |
| Microphone | `Label`, `Height`, `Kind`, `Mount`, `Source`, `Channel`, `Stage box`, `Input` |
| Stage box | `Label`, `Height`, `Inputs`, `Outputs` |
| Seating | `Rows`, `Seats`, `Wheelchair spaces`, `Row spacing`, `Rise` |
| Table and chairs | `Table number`, `Kind`, `Width`, `Depth`, `Height`, `Chairs`, `Guests` |

Whatever draws power has `Circuit name` and `Circuit number`.

Stages, scaffolds, truss arrays, stands, tracks, grip, moving arrays, site equipment and building
parts have figures of their own. **Create Report…** lists them under each object's type, with the
unit in the heading where it isn't mm, kg or W.

Within one sub-row, a reference to another cell of the same database row means that
object's value. In the sample, `=C2*D2` multiplies each hoist's day rate by its days.
Anywhere else, a reference to a database cell means all its sub-rows, so `=SUM(E2)` totals
column E of database row 2.

Outside a database row, an object function takes a condition as its first argument and
totals over every object the condition holds for: `=AREA(ISTYPE("Space"))`, or
`=MATERIALAREA(HASMATERIAL(A5), A5)`.

## Make a report with Create Report…

**Tools ▸ Create Report…** builds a worksheet for you in four steps. The first rows of the
report show under the steps as you choose, and you can go back to any step.

![Create Report](../images/worksheets-create-report.png)

1. **What to list**: all objects, a type of object, a family of equipment (Lighting, Video, Rigging…), a symbol (its placed instances), a record
   format (the objects carrying it) or what a search finds. A search takes the same conditions
   as **Tools ▸ Custom Selection…**, and **Use a Saved Selection** copies one of those. You can
   also keep to one class or layer. In a drawing with sheets, **On sheet layers** lists what is on
   them instead, such as every viewport with its sheet, title and scale.
2. **Columns**: tick fields from those the listed objects have: name, quantity, type, class,
   layer, size and place, lighting device fields, record fields and plug-in parameters. **Up**
   and **Down** set their order. **Add Formula…** makes a column of a formula you type, such
   as `='Lighting Device'.'Weight'*1.1`; **Insert Field** puts in a field for you. It is worked
   out for each object, and rows that share objects can add the results up.
3. **Group and total**: objects that match in every **Group** column share a row. **Add up**
   totals a column's numbers in those rows and in a totals row at the bottom. A column that
   is neither shows only what every object in the row agrees on. **Sort by** orders the rows,
   by up to three columns.
4. **Name**: **Place on Drawing** makes the worksheet and puts it on the active layer as a
   live table. **Keep as Resource** only makes the worksheet, and opens it.

For a count of each kind of fixture, list the type *Lighting Device*, choose the instrument
type and **Quantity**, group by the type and add up the quantity.

The result is an ordinary worksheet with a heading row, a database row and, when a column
adds up, a totals row. Edit it like any other. One Undo takes the report away.

## Put a worksheet on a drawing

Click **Place on Layer** in the worksheet window. The worksheet goes on the active layer
as a live table, with its formats, merged cells, column widths and row heights. On a sheet
layer it is placed inside the top-left corner of the title block border; on a design
layer, at the centre of the view.

**Production ▸ Lighting Reports ▸ Place Report on Layer ▸ Worksheet** places the file's
first worksheet. To show another one, choose it from the **Worksheet** pop-up in Object
Info.

Double-click a placed worksheet table to open its worksheet. The table updates as the
drawing changes and prints in the PDF.

![The sample's sheet LX-4: Rigging Costs worksheet and Record Report](../images/worksheets-lx4.png)

## Export a worksheet

Choose **File ▸ Export ▸ Worksheet…**, **Export…** in the worksheet window, or **Export…** on
a worksheet in the Resource Manager. In **Export Worksheet**, choose:

- **File**: CSV, tab-separated text (`.tsv`), an Excel workbook (`.xlsx`) or a PDF. A PDF is always the whole sheet, over
  as many pages as it needs, with the first row at the top of each.
- **Cells**: the whole sheet, or the cells selected in the worksheet window. A selected
  database row brings every object it lists.
- **Formulas**: write their results as shown, or keep the formulas. Text files keep a formula
  only if a spreadsheet understands it; the others are written as results. A selection, and a
  sheet with database rows, are always written as results, because the formulas would point
  at other cells.

A workbook keeps numbers as numbers, with the cell formats (fonts, text sizes and turned text included), merged cells, column widths and row heights.
The text files are UTF-8 with a byte-order mark, so Excel reads accents. In them, text that
starts with `=`, `+`, `-` or `@` gets an apostrophe in front, so a spreadsheet doesn't run
it as a formula. Importing the file here shows the text as it was.

## Import a spreadsheet

You can import CSV, tab-separated text (`.tsv`, `.txt`), Excel (`.xlsx`, `.xls`), DIF
(`.dif`) and SYLK (`.slk`) files. Text files may be UTF-8, Excel's "Unicode Text" (UTF-16)
or Windows text. Their cells come in as text and numbers, never as formulas.

- **Into a new worksheet**: choose **File ▸ Import ▸ Worksheet…**, or click **Import…** under
  Worksheets in the Resource Manager. The new worksheet is named after the file.
- **Into the open worksheet**: click **Import…** in the worksheet window. The cells go in
  from the selected cell.

When you import an Excel workbook into a new worksheet, or into the open one from a workbook
of several sheets, **Excel Import Options** opens. Choose the **Sheet**. For a new
worksheet you can also turn on **Reference** and **Update automatically on file open** (see
below). Click **Import**.

Excel formulas come in as formulas when worksheets can work out everything in them:
references, ranges, arithmetic and functions from the list above. Any other formula comes in
as the value Excel last worked out. This happens when it uses another sheet or a function
worksheets don't have. The status line says how many formulas came in as values. SYLK
formulas follow the same rule.

## Keep a worksheet linked to an Excel workbook

A worksheet imported with **Reference** on follows its workbook sheet. Its window shows
**Referenced:** with the workbook and sheet. It adds **(changed)** in red once the workbook
has changed, or **(missing)** if the workbook can't be found. VectorCraft also looks for a
workbook of the same name beside the drawing, so you can move the two together.

| Control | What it does |
|---|---|
| **Update** | Reads the sheet from the workbook again, as one undo step. Edits made in the worksheet are replaced; formats and widths are kept |
| **Push Data to Excel File** | Writes the worksheet's cells into the workbook's sheet. Formulas go back as formulas. The workbook's other sheets, styles, widths and merges stay, and Excel works the formulas out again when it opens the file. This works only with `.xlsx` workbooks |
| **Update on open** | When the drawing opens, update the worksheet if the workbook has changed |
| **Break Reference** | Keeps the cells and stops following the workbook |

## Limits

- Formulas can't refer to other worksheets or to named ranges.
- Formulas in `.xls` workbooks come in as their last values, never as formulas.
- **Push Data to Excel File** needs an `.xlsx` workbook.
- Date fields in records read as text in worksheets, not as dates.
- Wall styles are the only styles `STYLENAME` reads.

## See also

- [Records](records.md): the record formats database rows list by
- [Paperwork](paperwork.md): the built-in reports and Place Report on Layer
- [Sheets](sheets.md): printing the sheet a worksheet is placed on
- [Data tags](data-tags.md)
