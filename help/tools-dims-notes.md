# Dims/Notes tools

[← Guide](README.md)

The **Dims/Notes** tool set holds the tools that annotate a drawing: angular dimensions, data tags, keynotes, general notes, graphic legends, revision clouds, grid and section lines, elevation markers, north arrows, scale bars and drawing labels. Open it from the set switcher at the bottom of the **Tool Sets** palette. The Dimension and Callout tools are in the Basic palette (see [Basic tools](tools-basic.md)).

## How the Tool bar works for these tools

Most of these tools keep all their settings on the Tool bar itself: the text fields (label, number, title) sit beside the mode groups, and the preferences button stays dimmed. `U` `I` `O` `P` `[` `]` step the first to sixth mode group. Every tool except Angular Dimension and Data Tag also has a **Text** size field, in mm on paper, at the end of the Tool bar.

Apart from Angular Dimension (`.`) and Radial Dimension (`,`), these tools have no default key; give them one in the Workspace Editor (see [Workspaces](workspaces.md)).

## Angular Dimension

Measures an angle. Click the corner (vertex), a point on the first line, a point on the second line, then where the arc goes, on the side of the angle to measure. It makes the same dimension as the Dimension tool's Angular mode. No mode groups; the preferences dialog only repeats the click order. See [Dimensions and notes](dimensions-notes.md).

## Radial Dimension

Measures the radius of a circle, an arc, a polyline's rounded corner or a curved wall. Click the round part, then where the text goes. It makes the same dimension as the Dimension tool's Radial mode. The dimension is **associative**: reshape or move the circle or arc and the radius, the centre and the text follow, through Undo and after the drawing is saved and reopened. See [Dimensions and notes](dimensions-notes.md).

## Diameter Dimension

As Radial Dimension, but it shows the diameter (with the Ø sign) across the whole circle. It follows its circle or arc in the same way.

## Ordinate Dimension

Measures points from a datum along one axis, as a row of values on leaders. Click the datum (the zero point), then where the text goes: above or below it to measure across (x), to one side to measure up (y). Then click each point to measure; double-click or press **Return** to finish. Each value is its own dimension, all made in one undo step, and the first (0) marks the datum. A point you place on another object's snap point stays tied to that object: move or reshape the object and its value follows. It makes the same dimensions as the Dimension tool's Ordinate mode. See [Dimensions and notes](dimensions-notes.md).

## Arc Length Dimension

Measures the length along an arc, a polyline's rounded corner or a curved wall (its centre line or either face). Click the arc, then where the dimension arc goes. It makes the same dimension as the Dimension tool's Arc Length mode and stays linked to the arc: reshape it and the length follows. See [Dimensions and notes](dimensions-notes.md).

## Data Tag

A label that reads its text from the object it tags, and keeps up when the object changes. Click the object to tag (on a sheet, through a viewport), then where the tag goes. Or select objects and click **Tag Selection** on the Tool bar to put a tag beside each one.

**Style** on the Tool bar picks a data tag style. With a style, the tag takes all its settings from it, and the Tool bar has no modes. Without one:

| Group | Modes |
|---|---|
| 1 | Leader (on/off) |
| 2 Arrowhead (with a leader) | None · Arrow · Dot |
| 3 (with a leader) | Shoulder (on/off) |

Preferences (no style): **Shows** (a preset, or the text template with field names), the tag's box shape (None, Box, Rounded Box, Circle) and **Text** size in mm. See [Data tags](data-tags.md).

## Keynote

A numbered marker with a leader, keyed to a list. Click what the keynote is about (the leader's tip), then where the number goes. On the Tool bar: **Number**, and the **Keynotes ▾** menu to pick a number from the keynote list or choose **Edit Keynote List…**.

| Group | Modes |
|---|---|
| 1 Shape | None · Box · Rounded Box · Circle |
| 2 Arrowhead | None · Arrow · Dot |
| 3 | Shoulder (on/off) |

No preferences dialog.

## Keynote Legend

A list of the keynotes in use, which follows them as they change. Click where its top-left corner goes. On the Tool bar: **Title**.

| Group | Mode |
|---|---|
| 1 | Every layer (on/off): list keynotes from the whole drawing, not just this layer |

No preferences dialog.

## General Notes

A titled list of standing notes, such as "All dimensions are in millimetres". Click where its top-left corner goes, then write the notes in Object Info. On the Tool bar: **Title**, **In Use ▾** (once the drawing has some, to place the same notes again), **Your Lists ▾** (lists you keep for every drawing), **Width** of a column in mm on paper, and **Columns**.

| Group | Modes |
|---|---|
| 1 Numbering | Numbered · Lettered · Bullets · None |

No preferences dialog. See [Dimensions and notes](dimensions-notes.md#general-notes).

## Graphic Legend

A legend with a picture, a name and a count for each kind of thing in the drawing. Click where its top-left corner goes. On the Tool bar: **Title**, **Columns** and **Picture**, the printed size of each picture in mm.

| Group | Mode |
|---|---|
| 1 | Counts (on/off): how many of each the drawing holds |

No preferences dialog. See [Dimensions and notes](dimensions-notes.md#graphic-legend).

## Revision Cloud

A scalloped outline round a change. Click the first corner, then click round the change; double-click, press `Enter` or click the first corner to close it. On the Tool bar: **Arc size** (mm), **Revision** (the revision it belongs to) and, once the document has revisions, a **Latest** button that fills in the newest. No mode groups or preferences dialog. Revisions are listed in **Tools ▸ Utilities ▸ Revisions…**.

## Grid Line

![The Grid Line tool's settings on the Tool bar](../images/tools-dims-notes-grid.png)

A structural grid line with a lettered or numbered bubble. Click where it starts, then its end, where the bubble goes. The label counts on with each line (A, B, C… or 1, 2, 3…). On the Tool bar: **Label**, **Lines** (lay several at once, to the left of the line you draw) and, for more than one, **Spacing**.

| Group | Mode |
|---|---|
| 1 | Bubbles at both ends (on/off) |

No preferences dialog.

## Section Line

Marks where a section cuts. Click where the cut starts, then its end; it looks to the left of the line (flip it in Object Info). On the Tool bar: **Label**. No mode groups or preferences dialog. **Create Section Viewport…** in Object Info shows the cut on a sheet. See [Viewports](viewports.md).

## Elevation Marker

Click where the marker goes, then the way it looks. On the Tool bar: **Label**. No mode groups or preferences dialog. **Create Elevation Viewport…** in Object Info shows everything in that direction on a sheet. See [Viewports](viewports.md).

## Detail Callout

Click the centre of the area to detail, a point on the edge of its boundary circle, then where the bubble goes. A bubble with a leader to the boundary shows the drawing number over the sheet number. On the Tool bar: **Number** (it counts on for the next one). In Object Info, pick the **Viewport** the callout refers to: its number and sheet then come from that viewport, so renumbering the drawing or moving it to another sheet updates the bubble at once. **Create Detail Viewport…** makes a viewport of the area inside the boundary, gives it the callout's number and links the two. See [Viewports](viewports.md).

## Reference Marker

As the Detail Callout, but with no boundary: click what the reference is about, then where the bubble goes. Use it to point at a detail, section or elevation drawn elsewhere. Link it to a viewport in Object Info and it follows that viewport's drawing number and sheet.

## Hyperlink

Click where a link goes. It shows underlined text with a small chain mark. On the Tool bar: **Text**, what it **Opens** (a web address, a file, a sheet or a saved view) and the target. Double-click the link with the Selection tool to follow it; **Open Link** in Object Info does the same.

- **Web address**: opens in your system browser. Only `http`, `https` and `mailto` addresses open. VectorCraft itself makes no network request.
- **File**: opens the file or folder with the system's default app. A relative path is from the folder the drawing is saved in. Programs and scripts (apps, `.command`, `.exe`, `.sh` and similar) never open from a link.
- **Sheet**: jumps to the sheet with that number.
- **Saved view**: restores the saved view with that name.

The text prints and exports (PDF, SVG, DXF, DWG) like any other annotation.

## Break Line

Click one end of the line, then the other, across the object that is cut short. It draws a break symbol: a straight line with a zig-zag in the middle, which runs on past both ends by the **Extension** (in mm on paper). On the Tool bar:

- **Style**: *Single break*, *Double break* (two parallel marks a **Gap** apart, the part between them left out) or *Curved break* (an S-curve, for round bars and tubes).
- **Mask** (hides what is behind): fills the band the symbol covers (between the two marks of a double break) with the sheet's paper colour, so the linework under it is hidden. Turn it off to see through.

Object Info shows the same settings and the length. The mark's size follows the **Text** size and prints at that size at any scale. It moves, rotates, mirrors and exports (PDF, SVG, DXF, DWG) like any other annotation.

## North Arrow

Click to place it. On the Tool bar: **Angle**. No mode groups or preferences dialog.

## Scale Bar

Click where its left end goes. On the Tool bar: **Length** and **Divisions** (1–20). No mode groups or preferences dialog.

## Drawing Label

Labels a drawing with its title, number and scale. Click under the drawing. On the Tool bar: **Title** and **Number**. No mode groups or preferences dialog. See [Sheets](sheets.md).

## Limits

- Apart from Data Tag, these tools have no preferences dialog: their text fields stay on the Tool bar, so on a narrow window the Tool bar can run out of room.

## See also

[Dimensions and notes](dimensions-notes.md) · [Data tags](data-tags.md) · [Sheets](sheets.md) · [Viewports](viewports.md) · [Basic tools](tools-basic.md)
