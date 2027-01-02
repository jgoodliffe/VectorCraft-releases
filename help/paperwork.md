# Paperwork and reports

[← Guide](README.md)

Schedules, hookups, pull lists, magic sheets and console patch files, all made from the
lighting devices in the drawing. Reports placed in the drawing follow the plot as it
changes and print with their sheet.

Everything here is under **Production ▸ Lighting Reports**, except the file exchanges,
which are in **File ▸ Import** and **File ▸ Export**.

## The Instrument Schedule window

**Production ▸ Lighting Reports ▸ Instrument Schedule…** opens a spreadsheet of every
lighting device: Position, Unit Number, Inst Type, Wattage, Purpose, Channel, Address,
Dimmer, Color, Gobo 1, Focus and Notes.

- Type in **Filter** to show only the rows that contain that text in any column.
- Click a column heading to sort by it; click it again to reverse the order. Numbers sort
  naturally (2 before 10).
- Click in a cell and type to change the device. A value that doesn't fit the field (a
  letter in a number field) is refused and the status bar says why.
- Click ⊙ at the start of a row to select that device in the drawing.

Each change is one undo step.

![The Instrument Schedule and Instrument Summary windows](../images/schedule.png)

## The Instrument Summary

![The Instrument Summary & Patch Check window over the Instrument Schedule](../images/paperwork-windows.png)

**Production ▸ Lighting Reports ▸ Instrument Summary & Patch Check…** counts the devices by
type and wattage, with a total, and shows:

- **Connected load** in kW (from each type's wattage) and the total device weight.
- **DMX patch check**: every pair of devices whose addresses overlap in a universe, with
  **Select** to pick them in the drawing, and how many devices have no DMX address.

For the full patch, see [DMX patch](dmx-patch.md).

## Place a report in the drawing

1. Make the sheet or design layer you want it on the active layer.
2. Choose **Production ▸ Lighting Reports ▸ Place Report on Layer ▸** and a report.

On a sheet layer the table goes inside the top-left corner of the border; on a design
layer it goes in the middle of the view. It is selected, so you can set it up straight
away in Object Info. Drag it like any other object.

| Report | What it lists |
|---|---|
| Sheet Transmittal | Every sheet: number, name, drawings, paper size and the issue it goes out at. |
| Key to Instrumentation | One row per kind of device, with its plan symbol drawn beside it and a count. |
| Cut Sheets | Each fixture type in the plot with its maker, power, weight, beam and field, output, size, movement, DMX modes and how many there are. |
| Instrument Schedule | Every device, by position and unit. |
| Channel Hookup | Every device by channel; each channel is printed once for its group. |
| Dimmer Hookup | Every device by dimmer and circuit; each dimmer is printed once. |
| DMX Patch | Every address in use, in order: lights, their cells and accessories, LED tape and moving scenery. What is not patched comes last, then how full each universe is and the totals. |
| Console Capacity | Fixtures of each type and mode with their addresses and parameters, the totals, and whether the console chosen in the DMX Patch window is enough. |
| Color Pull | Each gel to cut, with how many. Doubled gels such as `R02+L201` count each gel. |
| Gobo Pull | The gobos in Gobo 1 and Gobo 2 of every device, counted. |
| Cable Inventory | Every cable as stock lengths, with each kind's total length and weight. |
| Power & Data Schematic | A block diagram of distributors, phase loads, circuits, cables and DMX universes. |
| Line-Set Schedule | Fly-system line sets: plaster distance, use, trims, batten load, arbor weight, balance. |
| Hoist Report | One row per hoist: ID, function, position, model, rating, load, use, heights, chain out, power. |
| Boom Check | Every side arm's clamp, and every boom's bending and base, against the ratings typed in for them. |
| Truss Inventory | Truss sections, corner blocks and connecting hardware to pull. |
| Event Seating | Tables by kind with their seats, plus theatre seating capacity. |
| Seating Report | Every row of the seating layouts, with its seats and their numbers. |
| Video Report | Every video screen: image size, projector, brightness, LED tiles and power. |
| Projector Schedule | Every projector: model, lens, position, throw, image, lens shift, what it lands on, lux and what it hangs on. |
| Piece Schedule | Every section, deck or cabinet of the trusses, stages and LED walls whose [pieces](pieces.md) have IDs or notes: size, weight, ID and note. |
| LED Wall Schedule | Every LED wall: tiles, spares, size, resolution, weight, power and runs, then the tiles of each kind to send. |
| LED Data Ports | Every LED wall's data runs by processor and port: tiles, first and last tile, pixels, load, backup port, and any clash. |
| LED Processors | Every LED processor with its model, walls, ports and pixels used, and how they compare with its maker's limits. |
| Camera Schedule | Every video camera: type, support, sensor, lens, focal length, view, where its support stands from the user origin, lens height, distance, shot, arm or rails, and the circuits of the signal device linked to it, then how many of each to send. Cameras that only set a view are left out. |
| Deck Schedule | Every deck, ramp and stair, and each piece of a stage assembly, with its units, legs, clamps, braces, guardrail, area, weight, maker's model and rated load, then what to send in all. |
| Stage Lift Schedule | Every lift in a stage and every stage lift: type, platform, lowest, highest, travel, capacity, load and own weight |
| Automation Schedule | Every winch, lifting column and tower of the [kinetic arrays](kinetic-arrays.md#reports-and-worksheets), then every stage lift: lowest and highest trim, travel, how far its moves take it, capacity, load, DMX address and what is wrong with it |
| Attachment Schedule | What is fixed to each truss, pipe, stand, scaffold and stage: item, unit, how far from its start and from its centre, how far across, height and weight. A stage, deck or scaffold is measured from its front left corner, a stand from its post. |
| Riser Schedule | Every band riser: shape, size, height, what it stands on, how it is built, deck units, legs, casters, steps, skirt and light strip, with totals. |
| Drape Schedule | Every drape: cloth, size, fullness, stock drapes, finished size, cloth area, cuts, length of cloth and weight, then totals for each cloth and height. |
| Video Signal Flow | Each media source and the screen it feeds, with resolution, position and circuit. |
| Site Equipment | Every site object (marquees, cabins, mats, fencing, cable ramps) with count, length and weight, and totals by type. |
| Site Order Sheet | What the site equipment comes to by kind and size, with [spares and hire prices](site-objects.md#order-and-price-the-site). |
| Space Report | Every room (from the [Space tool](tools-building-shell.md#space)) by number, with name, use, ceiling height, area, perimeter and volume, then a total for each use and for all spaces. Flags a number used twice or missing, a very small room and a low ceiling. |
| Mic Patch | Each microphone, the stage-box input it is on and its console channel, in box and input order, with clashes flagged; then how full each stage box is. See [Audio/Video tools](tools-audio-video.md#microphone). |
| Signal Devices | Each device in the [signal flow diagram](tools-signal-flow.md) by location, with its ports and how many are used; then how many of each to supply |
| Signal Circuits | The cable list of the signal flow diagram: number, signal, both ends with their connectors, cable, length and anything to check |
| Signal Checks | What to look at in the signal flow diagram, worst first |
| IP Schedule | Every network port that has an address, by VLAN |
| Switch Port Schedule | Every port of every switch: medium, speed, VLANs, what is plugged in and its PoE load |
| Network Cable Schedule | Every network cable: medium, both ends, speed and length |
| Multicore Schedule | Each way of every [breakout](cables-power.md): the light it feeds, with any looped to it on the same circuit, its channel and circuit, and tails that don't reach |
| Electrical Kit List | Distributors, breakouts, mains cables and feeders to send, with what is owned and what is short |
| Network Universes | Every universe with its address, and the node ports it comes out of |
| Reference Distribution | Each reference generator, and what it feeds in turn |
| Reference Diagram | The same drawn as a [diagram](tools-signal-flow.md#reference-genlock), generator first |
| Router Matrix | Each router as a grid: inputs and their sources across, outputs and where they go down |
| Video Outputs | Every output that makes a picture, what it sends and where the picture ends up |
| Port Use | The ports of every device, used and free |
| Network Video | Every [picture on the network](tools-signal-flow.md#network-video), who takes it, its rate and its way there |
| Drawing Changes | What was added, removed, moved or edited since the last [snapshot](lighting-checks.md#revisions) |
| Rack List | What is at each unit of each [rack](tools-signal-flow.md#rack-elevation), with weight and power, and totals |
| Rack Wiring | Every circuit and network cable of each [rack](tools-signal-flow.md#rack-elevation), and where its other end is |
| Door and Window Schedule | Every door and window in the walls (D1…, W1…) with its size. |
| Accessory Summary | Every accessory hung on the devices, counted, with weight; then the clamps and hangers (with any weights you entered) and safety bonds recorded on them. |
| Shop Order | Devices by type, accessories, gel and gobos to order, each with spares added. |
| Equipment List | The [equipment list](#inventory-and-equipment-list): what is needed, spare, owned and short, and who supplies it. |
| Tour Equipment | What this drawing and each of its [venues](#tour-venues) needs, and the most of each item. |
| Venue Differences | What is missing, substituted or added at each [venue](#tour-venues), and where. |
| Channel Map | A row per position with its channels in order along the run. |
| Focus Chart | Devices grouped by focus point, for the focus session. |
| Record Report | Every object with a chosen record format attached, a column per field. |
| Worksheet | One of the file's worksheets (see [Worksheets](worksheets.md)). |

Power & Data Schematic is also in **Production ▸ Cable/Power Planning**, and Hoist Report in
**Production ▸ Rigging Reports**.

![A channel hookup, colour pull, key and cable inventory placed on sheet LX-3](../images/paperwork.png)

## Set up a placed report

![A placed Instrument Schedule selected on sheet LX-2, with its Object Info](../images/paperwork-sheet-lx2.png)

Select the table and use Object Info. What it offers depends on the report.

| Field | What it does |
|---|---|
| Report | Switches the table to another report. |
| Worksheet / Record | For a Worksheet or Record Report: which one it shows. |
| Layout | A saved report layout it follows (see below), or None. "(changed)" means it now differs from the layout. |
| Title | The table's title. |
| Header | A line above the title. `{show}`, `{venue}`, `{designer}` and `{date}` fill in from the file's information. |
| X, Y | Where its top-left corner is. |
| Text Size (mm) | Printed text height, 0.5 to 50 mm. |
| Spares (%) | Shop Order only: how many extra to order. |
| Max Rows | How many rows this table shows (0: all). The line below shows which rows it holds out of how many. |
| Continue on ▾ | Puts the rows that don't fit on a new table on the sheet you choose. |
| Rows per Column | Splits a long table into side-by-side columns of that many rows, each with the heading (0: one column). |
| Group Headings | Instrument Schedule and hookups: a heading line before each group of the first sort key. |
| Subtotals | Instrument Schedule and hookups: after each group of the first sort key, a line counting its devices and adding up their wattage, and a total at the end. |
| Sort By, Then By, And By | Three sort keys, from any device field. Not shown for pull lists. |
| Hide Empty Columns | Leaves out columns with nothing in them. |
| Columns | Which device fields are columns. For Color Pull and Gobo Pull this is **Count By**: what the count is broken down by (frame size and type by default). For the Key to Instrumentation it is **Group By**. |

The schedule-style reports (Cable Inventory, Power & Data Schematic, Line-Set Schedule,
Hoist Report, Truss Inventory, the seating and video reports, Door and Window Schedule,
Reference Diagram, Accessory Summary, Sheet Transmittal, Focus Chart, Record Report and Worksheet), Shop
Order, Channel Map, Cut Sheets, Site Equipment, Site Order Sheet, Space Report, Mic Patch, Video Signal Flow, LED Data Ports, LED Processors, Signal Devices, Signal Circuits, Signal Checks, Reference Distribution, IP Schedule, Switch Port Schedule, Network Cable Schedule, Network Universes, Electrical Kit List, Router Matrix, Video Outputs, Port Use, Network Video, Drawing Changes, Rack List, Rack Wiring, DMX Patch, Console Capacity, Camera Schedule, Deck Schedule, Riser Schedule, Stage Lift Schedule, Automation Schedule, Attachment Schedule, Drape Schedule, Piece Schedule, Equipment List, Tour Equipment and Venue Differences have fixed columns and show only
their row count.

### Split a long report over sheets

1. Set **Max Rows** to the number of rows you want on the first sheet. If you leave it at
   0, the first table is cut to the rows that fit on its sheet.
2. Click **Continue on ▾** and pick the next sheet. A second table, its title followed by
   "(continued)", takes all the rows after those, with the heading repeated. That sheet
   becomes the active layer.
3. If the new table is still too long, set its Max Rows and continue it in turn.

### Narrow a placed report

**Only Layer** and **Only Class** in Object Info narrow a report to one layer or class: the device reports, hoists, line
sets, loudspeakers, LED walls, video, cameras, drapes, decks, structures, effects, doors and windows, and signal devices.
Totals follow. Loads still come from the whole drawing.

Where the report lists things that hang, **Only Position** narrows it to one position. An array counts where its
hoist is.

### Save a placed report as Excel or CSV

**Save As…** in its Object Info writes the table as it is placed, with its columns, order and narrowing. Rows that
continue on other tables are included.

### Edit a device from a placed report

Double-click a cell of a placed Instrument Schedule or hookup. A small field opens over
it; type the new value and press `Return` (or click away). The change goes to the device
itself, as one undo step. `Esc` cancels. Cells that aren't a device's own data (counts,
subtotals) can't be edited.

Double-clicking any other row about an object, such as a hoist or an LED wall, selects it and zooms to it. Double-clicking a placed Worksheet opens the worksheet.

### Save a report layout

1. Set up a placed report the way you want it.
2. In Object Info, click **Save…** beside **Layout**, type a name and click
   **Save Layout**. If the name is already used the button reads **Replace and Update Its
   Tables**, and every table following that layout changes to match.

The layout keeps the report kind, columns, sort, grouping, header and text size. Saved
layouts are listed in the Resource Manager under **Report Layouts**, with **Place** (a new
table laid out like it) and **Delete** (its tables keep the settings as their own). Pick a
layout in the **Layout** pop-up to apply it to the selected table.

## Generate Paperwork

**Production ▸ Lighting Reports ▸ Generate Paperwork…** makes several reports at once, each
on a sheet layer of its own. It needs at least one lighting device in the drawing.

1. Tick the reports under **Schedules and reports**: Instrument Schedule, Channel Hookup,
   Dimmer Hookup, Color Pull, Gobo Pull, Focus Chart, Key to Instrumentation, Channel Map,
   Accessory Summary and Shop Order.
2. Choose the **Paper** (A4, A3, Letter or Tabloid) and **Landscape** if you want it.
3. Click OK.

Each report goes on a new sheet named "Paperwork - *report*". A report too long for one
sheet carries on over more sheets, "Paperwork - *report* (2)" and so on. Generating
again adds new sheets; delete the old ones if you don't want them.

### Magic sheets

In the same dialog, tick **Magic sheets** and choose:

- **Area: a block per focus point**: every device focused on a point is in that point's
  block.
- **Color: a block per colour**: every device with a gel is in that gel's block.

Inside a block each device is its channel number (or position and unit when it has no
channel), placed round the centre from the direction its light comes from in plan: front
light below, back light above, side light to the sides, top light in the middle.
**Show color name in color** draws the channel numbers (Area) or the block titles (Color)
in the gel's colour.

Magic sheets go on a design layer of their own, "Magic Sheet-Area" or "Magic Sheet-Color".
They don't follow later changes to the plot: generate again to bring them up to date
(this replaces that layer's contents). Show the layer in a viewport on a sheet to print it.

## Inventory and Equipment List

![The equipment list grouped by maker](../images/new-equipment.png)

**Production ▸ Lighting Reports ▸ Inventory and Equipment List…** lists what the drawing
uses, by category (lighting devices, accessories, truss, hoists, rigging points, cables,
audio, power, video, signal devices, cameras, LED tape, scenery, structures and grip, site), against what you
own. LED walls count their cabinets with spares, loudspeakers with a model their boxes, and
decks their units and legs. A device of a signal flow diagram counts once it has a model, unless
it is linked to equipment on the plan, which is counted already.

- **Group By** puts the list in order of category, maker or supplier.
- **Maker** comes from the fixture type or the library. Type one where it is empty or wrong.
- Type how many you own in **Owned**. **Short** shows, in red, how many to hire in.
- **Spare** is a percentage for a whole category, rounded up for each item. Spares count towards what is short. Set it with the list grouped by category.
- **Supplier** says who an item comes from. **Export by Supplier…** writes a CSV file for each, with only its items and
  how many to order: what is short, or all of them where no owned count is set.
- **Keep as My Stock** keeps the owned counts on this Mac. **Use My Stock** fills them in for another drawing.
- **Copy as CSV** puts the whole list on the clipboard for a spreadsheet.

What you own is saved with the drawing. The **Equipment List** report puts the same list on a
sheet, and **File ▸ Export ▸ Report…** writes it to Excel.

## Tour Venues

![Three venues of one drawing and the equipment they need between them](../images/new-tour.png)

**Production ▸ Lighting Reports ▸ Tour Venues…** keeps a list of the venues one design goes to, the
most equipment any of them needs, and how each differs from this drawing.

1. Open the master design and press **New Venue…**. It saves a copy of the drawing under the name you
   give it and lists it. Press **Open** to change that copy to suit the venue.
2. Venues already drawn come in with **Add Drawing…**.
3. After a venue's file is saved it shows as **Out of date**. **Read Again** reads the ones that have changed.

- **Equipment** has a column for each venue. **Most** is the most of each item any one of them needs,
  so it is what to send out. Spares and what you own come from the [equipment list](#inventory-and-equipment-list),
  and **Short** is what to hire.
- **Differences** lists what a venue is **Missing**, what it has **Substituted**, and what is **Added**,
  with where each is. A light moved or renumbered is still the same light. Taking one from one place
  and adding another like it elsewhere is no difference.
- Clear the tick beside a venue to leave it out. Clear the one beside **This drawing** when it is only
  a master and never goes on.

What was last read of each venue is saved with the drawing, so its reports work without the files. They
are **Tour Equipment** and **Venue Differences** in **Place Report on Layer**.

A change to the master doesn't change the venues' copies. In a drawing added with **Add Drawing…**,
things are matched by unit number, name or place. Cables, accessories and other small parts
are counted under Equipment, but not listed under Differences.

## Create Report

**Tools ▸ Create Report…** builds a worksheet that lists and totals the objects you choose,
such as a count of fixtures by type. See
[Make a report with Create Report](worksheets.md#make-a-report-with-create-report).

## Exchange device data as CSV or Excel

**File ▸ Export ▸ Instrument Data (Excel, CSV)…** writes one row per lighting device: a `__UID`
column, then every device field, then every field of each record format attached to a
device (headed `Record.Field`).

**File ▸ Import ▸ Instrument Data (CSV, Excel)…** updates devices from that file once you have
edited it, or from any other table: an Excel workbook (`.xlsx`, `.xls`) or comma- or
tab-separated text. **Review Instrument Data** opens and shows what would change. Nothing
changes until you click **Apply**, which is one undo step.

| Setting | Does |
|---|---|
| **Sheet** | Which sheet of the workbook to read |
| **Headings in row** | The row with the column headings. The devices are in the rows below it |
| **Match devices by** | **__UID** for a table that Export wrote, or **Channel**, or **Position and unit number** |
| **Empty cells** | Ticked, an empty cell clears the field. Otherwise it leaves the field alone |
| **Columns** | The field each column goes to, or **Not used**. The first value under each heading is beside it |

The headings Export writes, and common ones such as *Ch*, *DMX* or *Colour*, are recognised.
Check the rest: a *Weight* or *Height* column isn't set for you, since it may not be in
kilograms or millimetres.

The list below the settings names each change, and what is left out:

- **Rows not matched** have no device, or fit several (two units on one channel). No devices
  are added or deleted.
- **Not brought in** lists cells a field can't take. Excel turns an address typed as `2/1` into
  a date, and `2.100` into 2.1. These are left out because the address you meant can't be told.
  Format the column as Text before typing, or use separate Universe and DMX Address columns.

Formulas give the values Excel last worked out. If you open the exported CSV in Excel, it can
turn the Address column into dates; the Universe and DMX Address columns still come in.

## Lightwright

**Production ▸ Lighting Reports ▸ Lightwright Data Exchange…** keeps the drawing and a
Lightwright show in step through Lightwright's Automated Actions XML file. Devices are
matched by their UID, including multi-cell rows and accessory rows.

1. Click **Choose Existing XML…** to use an exchange file Lightwright already writes, or
   **Create New Exchange XML…** to write one from the drawing.
2. Use **Fill blanks only** to protect populated fields and report differences.
   Choose **Lightwright overwrites differing fields** to accept non-empty
   incoming values.
3. Click **Two-Way Sync Now**. Matched changes apply to the drawing. If a row
   cannot be matched or a conflict remains, the XML stays unchanged. Check
   the table at the bottom before trying again. If the combined address
   disagrees with the separate universe or slot, correct the source file
   first. Neither policy guesses which representation is current.

A successful sync keeps other fields and notes in the XML. **Push VectorCraft
→ XML** replaces the file with a fresh export from the drawing. Undo affects
the drawing only. Keep a copy of the exchange file if you need its previous
contents. For a shared project, check out the devices you want to change,
including any that still need identifiers.

You can also bring a file in once with **File ▸ Import ▸ Lightwright XML…** (Lightwright's
values win) or write one with **File ▸ Export ▸ Lightwright XML…**.

### Map custom parameters

By default, Lightwright exchanges the six built-in User fields. To send a
[custom parameter](lighting-devices.md#add-custom-lighting-parameters), expand
**Custom parameters** in **Lightwright Data Exchange…**. Pick an unused User
field, then choose a parameter such as *Rental.Daily rate*. This assignment
applies to all devices in this drawing, including one-off XML imports and
exports. Choose **Built-in field** to remove it. You can undo assignments.
Each open drawing keeps its own XML path, sync mode and last report until closed.

Use matching User fields on the other end. XML contains the values only.
A slot must be empty on every device before you can assign it, and each
parameter can use one slot. If a mapped User field gains a built-in value,
or the parameter is removed or changes type, resolve the warning before
exchanging data.

### Review individual changes

With at least one parameter mapped, choose **Review parameters…**. Compare
the drawing and incoming values for each device. **Blanks only** checks
rows where the drawing value is empty. You can also select or clear any
row independently. **Import checked** applies the selection in one undo
step and leaves the patch, other fields and XML untouched. If the file
or mapping changes, review the current differences before applying them.

In mapped exchanges, a supplied UID must match. A row with no UID can use
its position and unit number if they identify exactly one device. Ambiguous
matches and repeated rows for one device cancel the import.

Send dimensions in millimetres, dates as `YYYY-MM-DD`, whole counts as
integers, Booleans as `True` or `False` and pop-up values as listed. Invalid
values cancel the import. **Fill blanks only** treats a non-empty default as
a value. It protects existing device, cell and accessory patches and reports
changes to populated weights and DMX footprints. A two-way sync
also checks the identities of rows without custom parameters.

## Console patch files

From **File ▸ Export**:

| Item | What it writes |
|---|---|
| **ETC Eos Patch (CSV)…** | A patch table Eos, Nomad, Gio and Apex import: channel, address (universe/address, or the Dimmer field when there is none), maker, type, mode, label (purpose, else position and unit), position, unit, focus, gel and notes. |
| **USITT ASCII Showfile (.asc)…** | A USITT ASCII patch with channel text (purpose, position and colour). Only devices whose channel is a whole number go in. |
| **grandMA Patch (CSV)…** | A grandMA2/grandMA3 patch table: fixture and channel ID, name, maker, type, mode, patch, universe, address, footprint, position, unit, colour, purpose and position in metres. |

Devices on sheet layers are left out. Rows are in channel order.

## Limits

- Cut sheets carry no product photos.
- Magic sheets are drawn once and must be generated again after the plot changes.
- Generate Paperwork doesn't replace the sheets it made before.

## See also

- [DMX patch](dmx-patch.md)
- [Numbering](numbering.md)
- [Sheets](sheets.md) for printing and PDF
- [Worksheets](worksheets.md) and [Records](records.md)
- [Data visualization](data-visualization.md)
