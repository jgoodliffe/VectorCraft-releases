# Dimensions and notes

[← Guide](README.md)

Measure and annotate the drawing: dimensions, callouts, revision clouds, grid lines,
north arrows, scale bars, drawing labels, section and elevation markers and keynotes,
plus the Tape Measure and Protractor for checking sizes without drawing anything.

The **Dimension** (`N`), **Callout**, **Tape Measure** and **Protractor** tools are in the
Basic palette. The rest are in the **Dims/Notes** tool set.

## Dimension an object

1. Pick the **Dimension** tool (`N`).
2. Choose a mode from the mode buttons on the **Tool bar**.
3. Click the points to measure, then click where the dimension line goes. The Tool bar
   tells you what each click is for.

| Mode | Clicks |
| --- | --- |
| **Constrained** | Two points, then place the line: above or below for a horizontal dimension, to one side for a vertical one |
| **Unconstrained** | Two points, then the line: measures the true distance, aligned with the points |
| **Chain** | Two points, place the line, then more points: each is measured from the last. Double-click or **Return** to finish |
| **Baseline** | As Chain, but each point is measured from the first, stacked |
| **Ordinate** | The datum (zero point), then where the text goes (above or below to measure across, to one side to measure up), then the points. Double-click or **Return** to finish |
| **Angular** | The corner, a point on each line, then place the arc on the side to measure |
| **Radial** | Click a circle or arc, then place the text |
| **Diameter** | As Radial, showing the diameter |
| **Arc Length** | Click an arc, a polyline's rounded corner or a curved wall, then place the arc |

Snap to object points as you click (see [Snapping](snapping.md)). For a curved wall, Arc
Length measures its centre line or either face.

The **Angular Dimension** tool (`.`, Dims/Notes) makes the same angular dimensions
without changing the Dimension tool's mode.

The **Radial Dimension** and **Diameter Dimension** tools (Dims/Notes) are the Radial and
Diameter modes as tools of their own.

The **Ordinate Dimension** tool (Dims/Notes) is the Ordinate mode as a tool of its own: the datum, where
the values go, then the points. Points placed on objects' snap points stay tied, so the values follow the objects.

The **Arc Length Dimension** tool (Dims/Notes) is the Arc Length mode as a tool of its own.

![The Dimension tool's modes on the Tool bar](../images/dimensions-notes-dimension-tool.png)

### Change a dimension

A dimension is an object: it moves, rotates and mirrors, snaps, and reshapes by its
handles. In **Object Info**:

| Field | What it does |
| --- | --- |
| **Value** | The measurement |
| **Standard** | **Document Default**, a built-in standard, or one you saved |
| **Associated** | The measured curve or number of linked points. **Let Go** releases the link |
| **Measures** | Constrained dimensions: **Horizontally** or **Vertically** |
| **Offset** | How far the dimension line stands off the measured points |
| **Arc radius** / **Radius** / **Show diameter** | For angular, radial and diameter dimensions |
| **Tolerance** | Tick to add a tolerance, with **+** and **−** values |
| **Tol. Format** | **Inline (±)**, **Stacked (+/−)** or **Limits (Max/Min)** |
| **Text** | Your own text in place of the measurement. Leave it empty to show the measurement; `<>` stands for it, so `<> TYP` reads "3000 TYP" |

Angular dimensions take their tolerance in degrees.

### Associative dimensions

Place a dimension's points on objects' snap points and they stay tied: the dimension
follows as the objects move or are reshaped. Object Info's **Associated** shows how many
points are tied. **Let Go** frees them.

You can group a dimension separately from its source. Editing other
objects inside that group keeps the measurement linked. Moving the
dimension itself without the source can release the link.

For **Arc Length**, **Associated** names the measured arc, polyline
corner, wall centre line or wall face. Reshape the source to update
the length. Drag the dimension handle to change the spacing. The
spacing follows later changes in radius.

Straightening the curve leaves the last measurement in place. Changing
the number of polyline vertices or switching between open and closed
also releases the link. Use **Let Go** to freeze a measurement yourself.

**Radial** and **Diameter** dimensions are tied to their circle, arc, polyline corner or
curved wall the same way: edit the source and the radius, centre and text position follow,
through Undo and after reopening the drawing.

### Dimension standards and settings

Click **Settings…** on the Dimension tool's bar, or choose **File ▸ Document Settings ▸
Document Preferences…** and its **Dimensions** tab:

| Setting | What it does |
| --- | --- |
| **Standard** | ASME, ISO, Arch, DIN, JIS, or one you saved. "Custom" when the settings match none |
| **Markers** | **Filled arrow**, **Open arrow**, **Slash** or **Dot** |
| **Text height** | Printed size of the text, in mm |
| **Marker length** | Printed size of the markers |
| **Extension line gap** | The gap between the object and the extension line |
| **Extension past line** | How far extension lines run past the dimension line |
| **Baseline spacing** | The step between stacked baseline dimensions |
| **Dual dimensions** | **Off**, or a second unit shown with each measurement |
| **Save standard** | Type a name and click **Save** to keep these settings as a standard |

![Document Preferences with the dimension settings](../images/dimensions-notes-docprefs.png)

Sizes are as printed: the layer scale enlarges them on the drawing. Saved standards are
listed under **Custom**, with **×** to delete one. A dimension follows the document's
settings unless its own **Standard** is set in Object Info. See
[Preferences](preferences.md).

## Add a callout

1. Pick the **Callout** tool (Basic palette).
2. On the Tool bar, type the **Text**, or pick a saved note from **Notes ▾**. Choose the
   box (**None**, **Box**, **Rounded Box** or **Circle**), the leader end (**None**,
   **Arrow** or **Dot**) and **Shoulder** for a short level line where the leader meets
   the note. **Text** sets the printed size in mm.
3. Click what the note is about (the leader's tip).
4. Click where the note goes.

Object Info has the same settings for a placed callout.

### The notes database

Notes you use again and again (such as "Fire exit, keep clear") can be kept in the file.
**Notes ▾**, on the Tool bar or in a callout's Object Info, lists the saved notes: click
one to use it, **✕** removes it, and **Save This Text as a Note** saves the current text.

## Mark a revision

### Revision clouds

1. Pick the **Revision Cloud** tool.
2. On the Tool bar, set the **Arc size** (the printed size of each scallop, in mm) and the
   **Revision** it belongs to. **Latest** fills in the newest revision's number.
3. Click round the change. Double-click, press **Return**, or click the first corner to
   close the cloud.

The scallops bulge outward whichever way you drew, and the cloud is marked with the
revision number in a triangle. Object Info shows its **Arc size (mm)** and **Revision**,
with that revision's date and description.

### The revision history

**Tools ▸ Utilities ▸ Revisions…** keeps the drawing's issue history: **No.**, **Date**
and **Description** for each issue. **Add Revision** adds the next one, counting on from
the last (A, B, C… or 1, 2, 3…), dated with the document's date. **✕** removes one.

Every title block lists the revisions in a table above its information box. See
[Title blocks](title-blocks.md).

## Lay out a structural grid

1. Pick the **Grid Line** tool.
2. On the Tool bar set the **Label** of the first line, and tick **Bubbles at both ends**
   if you want them.
3. For a set of lines at once, set **Lines** to more than 1 and give the **Spacing**. The
   lines are laid to the left of the line you draw.
4. Click where the grid line starts, then click its end, where the bubble goes.

Labels count on as you draw: A, B … Z, AA, or 1, 2, 3. A set of lines is labelled in
sequence.

In Object Info, **Label**, **Length**, **Bow** (how far the middle bows to the left; 0 is
straight) and **Bubbles at both ends**. Curved grid lines carry their bubbles along the
curve.

## North arrow, scale bar and drawing label

Each places with one click.

| Tool | Tool bar | Object Info |
| --- | --- | --- |
| **North Arrow** | **Angle** | **Angle**. The arrow turns with the plan when it is rotated or mirrored |
| **Scale Bar** | **Length**, **Divisions**. Click where its left end goes | **Length**, **Divisions**. End labels in the document's units |
| **Drawing Label** | **Title**, **Number**. Click under the drawing | **Title**, **Number**, **Scale** (empty: the layer's scale) |

## Text size of annotations

Callouts, clouds, grid bubbles, markers and labels have a printed text size (**Text** on
the Tool bar, **Text size (mm)** in Object Info), so they read the same at any layer
scale. They can also take a text style; see [Text](text.md).

All of them move, rotate, mirror, scale, snap and reshape by their handles, and print and
export (PDF, images, DXF/DWG, SVG) as their lines and text.

## Section lines and elevation markers

### Section Line

1. Pick the **Section Line** tool and set its **Label** on the Tool bar.
2. Click where the cut starts, then its end. It looks to the left of the line.

Both ends carry a bubble with the label over the sheet number, with arrows the way it
looks. In Object Info: **Label**, **Sheet**, **Look the other way**, **Depth** (0 draws
everything beyond the cut) and **Create Section Viewport…**, which puts the section on a
sheet and writes the sheet number back into the bubbles.

### Elevation Marker

1. Pick the **Elevation Marker** tool and set its **Label**.
2. Click where the marker goes, then click the way it looks.

In Object Info: **Label**, **Sheet**, **Looks** (its direction) and **Create Elevation
Viewport…**, which shows everything that way, uncut, on a sheet.

### Detail Callout and Reference Marker

The **Detail Callout** circles an area (click its centre, a point on its edge, then where the
bubble goes). The **Reference Marker** is a bubble with a leader and no boundary (click the
tip, then the bubble). Both show a drawing number over a sheet number. In Object Info, choose
the **Viewport** they refer to and the number and sheet follow that viewport's **Drawing
number** and sheet, so they stay right when either changes. **Create Detail Viewport…**
(Detail Callout) makes a viewport of the circled area and links it.

### Hyperlink

The **Hyperlink** tool places text that opens a web address, a file, a sheet or a saved view
when you double-click it with the Selection tool. See [Dims/Notes tools](tools-dims-notes.md).

### Break Line

The **Break Line** tool draws a break symbol (single or double zig-zag, or a curve for round sections) across
an object that is shown cut short, optionally masking what is behind it. See [Dims/Notes tools](tools-dims-notes.md).

See [Viewports](viewports.md) for the viewports these make.

## Keynotes

A keynote is a callout that shows a number instead of a note. The numbers stand for
lines of text kept in the drawing's keynote list, and a keynote legend lists them.

### Edit the keynote list

Choose **Tools ▸ Utilities ▸ Keynotes…**. Each row has a **No.**, its **Text**, and
**Used** ("yes" when that number is placed in the drawing). **Add Keynote** adds the next
number, **Add Numbers in Use** lists numbers placed in the drawing that have no entry
yet, and **✕** removes a row.

### Place keynotes

1. Pick the **Keynote** tool.
2. Type the **Number** on the Tool bar, or pick one from **Keynotes ▾** (which also has
   **Edit Keynote List…**). Choose the box, leader end and **Shoulder** as for callouts.
3. Click what the keynote is about, then where its number goes.

Object Info shows the number's text from the list, or "Not in the keynote list".

### Keynote legend

1. Pick the **Keynote Legend** tool.
2. Set its **Title**, and tick **Every layer** to list the keynotes of the whole drawing
   (otherwise only its own layer's).
3. Click where its top left goes.

The legend lists the numbers in use with their text and keeps up to date as keynotes are
added, changed or removed. Object Info has **Title**, **Keynotes of every layer** and
**Keynote List…**.

## General notes

![Keynotes and general notes under a plan](../images/new-notes.png)

1. Pick the **General Notes** tool, and set its **Title** on the Tool bar.
2. Click where its top left goes.
3. In Object Info, click **Add Note** and type, or pick a saved note from **Notes ▾**.
   **▲** moves a note up and **✕** removes it.

Long notes wrap to the **Width**. **Numbering** is numbers, letters, bullets or none.
**Columns** sets a long list side by side, each column the **Width** you gave. A note is
never split between two columns.

General notes with the same title share their notes: place them on every sheet, change
one, and the rest follow. To write different notes, give the block another title.

### Keep notes for every drawing

- **Lists ▾ ▸ Save This List for Every Drawing** keeps the whole list under its title. In
  another drawing, pick it from **Your Lists ▾** on the Tool bar before you place the
  notes, or from **Lists ▾** in Object Info to add the notes that aren't there yet.
- **Notes ▾ ▸ Save This Text for Every Drawing** keeps the last note alone. **Save This
  Text in This Drawing** keeps it with the drawing, for everyone who opens it.

Your lists are kept on this computer. To take them to another, choose **Lists ▾ ▸ Save to
File…** here and **Add from File…** on the other. A list or note of the same name
replaces the one already there.

Changing a list doesn't alter notes already placed.

## Graphic legend

![A graphic legend beside a plan](../images/new-legend.png)

1. Pick the **Graphic Legend** tool, and set its **Title** and **Columns** on the Tool bar.
2. Click where its top left goes, on the plan or a sheet.

It lists the lights, truss, hoists, symbols, scenery and other equipment on the design
layers, hidden ones included, and follows them as they change. In Object Info:

- **Shows** picks the types to list. **Equipment** is all but cables and walls;
  **Everything** has those too. Tick **Cable** alone for a cable key. **Layer** and **Class** narrow it further. If you
  rename that layer or class, pick it again.
- **Picture** is the printed size of each picture. **Same scale** makes bigger things look
  bigger; otherwise each picture fills its square.
- **Counts** shows how many there are of each, and the length of cables and walls. A
  cable's length is what to allow, slack included.

Truss and pipe are pictured as a short piece and counted by the run, not by the section.
For lights alone, with their wattage and other fields, use the
[Key to Instrumentation](paperwork.md).

## Measure without drawing

### Tape Measure

1. Pick the **Tape Measure** tool (Basic palette).
2. Choose **Single** or **Cumulative** on the Tool bar.
3. Click where to measure from, then where to measure to.

The reading shows by the cursor and stays on screen and in the status bar: a leg's
length, ΔX, ΔY and angle. In **Cumulative** mode keep clicking: it gives the running total
over all the legs. Double-click or press **Return** to finish.

### Protractor

1. Pick the **Protractor** tool.
2. Click the corner of the angle, a point along the first arm, then a point along the
   second.

The angle between the arms shows by the cursor and in the status bar.

Neither tool adds anything to the drawing.

## Limits

- Older arc dimensions retain their original point links. Place a new Arc Length dimension to follow changes in radius and sweep.
- Only aligned dimensions export to DXF/DWG as dimension objects; the other kinds export
  as their lines and text.

## See also

- [Tool set: Dims/Notes](tools-dims-notes.md)
- [Data tags](data-tags.md)
- [Text](text.md)
- [Viewports](viewports.md)
- [Title blocks](title-blocks.md)
