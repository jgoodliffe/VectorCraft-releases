# Title blocks

[← Guide](README.md)

Every sheet layer has a title block: a border round the paper and an information box in
the bottom-right corner that fills itself in from the drawing. This page covers what it
shows, how to change its layout, and how to manage the data for every sheet at once.

## What the standard title block shows

A new sheet comes with the standard title block. It fills in:

| Field | Comes from |
|---|---|
| Production, venue, designer, date | **File ▸ File Info…** (Show name, Venue, Designer, Date) |
| Drawing title | The sheet layer's name |
| Sheet number | The sheet layer's number |
| Scale | The viewports' scale, or "As noted" when they differ |
| Revisions | **Tools ▸ Utilities ▸ Revisions…**, as a table above the box |

Change the sheet's paper (**File ▸ Page Setup…**) and the title block is laid out again
to fit.

![A sheet with its title block](../images/title-blocks-sheet.png)

## Title block settings

Select the title block (click its border) and use **Object Info**:

| Field | What it does |
|---|---|
| Paper | The paper it is laid out for (set with Page Setup…). |
| Style / New Style | Link the border to a saved style, detach it or save a new style. |
| Margin | How far the border sits in from the paper edge. |
| File Info… | Opens File Info for the production, venue, designer and date. |
| Title Block Manager… | Opens the Title Block Manager (below). |
| Zones | Sheet zones round the border (below). |
| Layout | **Standard**, or a layout symbol from the **Title Blocks** folder. |
| New Layout / Edit Layout | Make or edit a layout (below). |

## Share a border across sheets

1. Set the margin, zones and layout on one title block. Click **New Style** in
   Object Info. You can also choose one sheet in **File ▸ Title Block Manager…**
   and use **New Style** to save its first title block.
2. Expand **Title Block Styles** in the manager and give the style a name.
3. Choose **All sheets (Multiple Edit)** or one sheet. Pick the saved **Border
   style**. An assignment changes every title block in that selection in one
   undo step. A sheet without a title block stays empty.
4. Edit the style under **Title Block Styles** to update every linked border.
   The paper size, position, sheet number, project fields and individual sheet
   values stay in place. On smaller sheets the margin is limited to one quarter
   of the shorter edge.

Choose **Unstyled** to keep the current appearance and stop following future
changes. Editing a border's own margin, zones or layout in Object Info detaches
it too. Editing a layout symbol changes every block using that symbol.

**Resource Manager** lists title block styles. Select one to preview or edit
it, or apply it to the current sheet. Duplicate makes an independent style.
Deleting a style leaves the blocks unstyled and keeps their settings. A style
imported from **Other Files** brings its layout symbol with it.

## Make your own layout

1. Select a title block and click **New Layout** in Object Info.
2. VectorCraft turns the standard box into a symbol named `Title Block Layout` in the
   Resource Manager's **Title Blocks** folder and sets this title block to use it.
3. Click **Edit Layout** to open the symbol. Move, restyle or add lines, logos and text.
4. Leave the symbol with ⌘] (or **Exit Symbol Editing** in the Resource Manager).

Text in a layout can hold `#Field#` tokens that each sheet fills in:

| Token | Value |
|---|---|
| `#Show#`, `#Venue#`, `#Designer#`, `#Date#` | File Info (the Title Block Manager's Project Name, Project Address, Designer, Project Date) |
| `#Sheet Title#`, `#Sheet Number#` | The sheet's name and number |
| `#Scale#` | The viewports' scale |
| `#Revision#`, `#Revision Date#`, `#Revision Note#` | The latest revision |
| `#Client#`, `#Project Number#`… | Project data fields from the Title Block Manager |
| `#Drawn By#`, `#Checked By#`, `#Approved By#`, `#Sheet Date#`… | That sheet's data from the Title Block Manager |
| `#Sheet Count#` | How many sheets have an active title block |
| `#Page Number#` | This sheet's place among them |

Fields you add in the Title Block Manager work the same way (a field named `Status` is
`#Status#`). Object Info lists the fields under **Layout** once a layout is chosen.

Pick the layout per title block in the **Layout** pop-up, so different sheets can use
different layouts. **Standard** goes back to the built-in box.

## The Title Block Manager

**File ▸ Title Block Manager…** (or the button in a title block's Object Info) edits the
title block data of every sheet in one window. Each change is one undo step.

![The Title Block Manager](../images/title-blocks-manager.png)

**Editing sheet** at the top chooses one sheet, or **All sheets (Multiple Edit)**.

### Project data

Data shared by every sheet: **Project Name**, **Project Address**, **Designer** and
**Project Date** (the same as File Info), then **Client**, **Project Number** and any
fields of your own.

- Type a name in **New field** and click **Add Field** to add one.
- **×** removes a field and its value.

Worksheets can read project data with
`RECORDFIELD("Title Block Project Data", "Client")`. See [Worksheets](worksheets.md).

### Sheet data

Data held per sheet: **Sheet Number**, **Sheet Title** (the sheet layer's name), **Drawn
By**, **Checked By**, **Approved By**, **Sheet Date** and fields of your own.

- With one sheet chosen, edit its fields in a list.
- In **Multiple Edit**, every sheet is a row of a table. The **All sheets** row at the top
  sets a field on every sheet at once; it shows a value only when all sheets agree.
- **Add Field** adds a sheet field to every sheet; **×** removes it from every sheet.

### Inactive sheets

Untick **Active** for a sheet whose title block shouldn't count, such as a spare or
working sheet. It is left out of `#Sheet Count#` and `#Page Number#`, and the other sheets
renumber. In Multiple Edit the tick in the All sheets row sets every sheet.

## Sheet zones

Zones divide the border into a grid, numbered along the top and bottom and lettered down
the sides, so you can say "the boom is at C4".

1. Select the title block.
2. In Object Info set **Zones**: **across** (numbered, up to 40) and **down** (lettered, up
   to 26). 0 means none.
3. Tick **Numbers from right** or **Letters from bottom** to run them the other way.

The numbers and letters sit in the margin, with marks between zones, on screen and in the
PDF. The margin must be at least 1 mm for them to show.

![Sheet zones round the border](../images/title-blocks-zones.png)

## Revisions

**Tools ▸ Utilities ▸ Revisions…** holds the drawing's revision history.

1. Click **Add Revision**. It takes the next letter (A, B, C…) and File Info's date.
2. Fill in its **Date** and **Description**. **✕** removes one.
3. Click **Close**.

The standard title block lists every revision in a table above its box. A layout shows the
latest one through `#Revision#`, `#Revision Date#` and `#Revision Note#`. Revision clouds
are marked with a revision's number: see [Dimensions and notes](dimensions-notes.md).

## Sheet Transmittal report

**Production ▸ Lighting Reports ▸ Place Report on Layer ▸ Sheet Transmittal** places a
table listing every sheet: **Sheet** (number), **Name**, **Drawings** (its viewports'
titles), **Size**, and the latest revision's **Rev** and **Date**. It stays up to date as
sheets change. See [Paperwork](paperwork.md).

## Limits

- Title block borders can't be saved as styles to share between sheets or files.
- Zones draw on the sheet, but nothing yet reports an object's zone reference.
- A layout shows only the latest revision; the full revision table is on the standard box.

## See also

- [Sheets and printing](sheets.md)
- [Viewports](viewports.md)
- [Symbols](symbols.md)
- [Paperwork](paperwork.md)
