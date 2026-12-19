# Basic tools

[← Guide](README.md)

The **Basic** palette holds the everyday tools: selecting and viewing, text and symbols, 2D drawing, measuring and the 2D editing tools. This page lists every one in palette order, with its key, its modes and what its preferences dialog sets.

## How tools, modes and preferences work

- Click a tool in the **Basic** or **Tool Sets** palette, or press its key. Hover over a tool to see its name and key. To show names beside the icons, choose **Show as List with Names** from the palette's ☰ menu.
- The **Tool bar**, under the View bar, shows the active tool's modes. Each group of modes shows as a row of buttons, mostly icons (hover over one for the mode's name); a group too long for that is a pop-up. On/off modes are single toggles. The status bar names the first group's mode, for example "Rectangle Tool 1: Corner to corner Mode".
- `U` `I` `O` `P` `[` `]` step the first to sixth mode group on to its next mode. An on/off mode (a check box or toggle) counts as a group of its own.
- Sizes, counts and names go in the tool's preferences dialog. Open it with the preferences button at the right-hand end of the Tool bar; its title is "*Tool name* Tool Preferences". Changes apply as you make them. When a tool has nothing beyond its modes, the button is dimmed and its tip says so.
- At the left of the Tool bar are **Auto-Plane** and the working-plane pop-up (see [Working planes](working-planes.md)). Most tools draw in Top/Plan only; in a 3D view the Tool bar then says "This tool works in Top/Plan". Line, Rectangle, Rounded Rectangle, Circle, Oval, Arc, Polyline, Polygon and 2D Locus also draw on the working plane in 3D views.
- While drawing: `Tab` types a length and angle, `Shift` constrains the angle, `⌫` takes back the last click, `Enter` or a double-click finishes an open-ended tool, `K` closes a polygon or polyline, `Esc` cancels. See [Drawing](drawing.md).

The keys below are the defaults; change them in the Workspace Editor (see [Workspaces](workspaces.md)). On Windows and Linux, Connect/Combine is `;`.

## Selection (`X`)

Selects, moves and reshapes objects. Click to select, Shift-click to add or remove, drag on empty space to marquee, drag a selected object to move it, drag a handle to reshape. Press `X` again to deselect all. With `⌥` held, a marquee also picks objects that only reach into it. See [Selection](selection.md).

| Group | Modes |
|---|---|
| 1 Marquee | Rectangular Marquee · Lasso (drag freehand) · Polygon Marquee (click corners; double-click or click the first corner to close) |

No preferences dialog.

## Pan (`H`)

Drag to move the view. No modes or preferences. You can also hold `Space` and drag, or drag with the middle button, with any tool.

## Flyover (`⇧C`)

Drag to turn the 3D view; Shift-drag to walk in or out. Dragging from Top/Plan starts a 3D view. No modes or preferences. See [3D](3d.md).

## Text (`1`)

Click to place text, or click existing text to change it, and type. Click elsewhere or press `Esc` to finish. The Tool bar shows the text format instead of modes: **Font**, **Size**, **B** (bold), **I** (italic), **U** (underline), and, when text is selected or being typed, its colour (× clears it back to the text's own colour). These apply to the selected characters, the selected text, or the next text you place. No preferences dialog. See [Text](text.md).

## Callout

A note with a leader. Click what the note is about (the leader's tip), then where the note goes. On the Tool bar: **Text** (type it, or pick from the notes menu beside it) and **Text** size in mm, and these modes:

| Group | Modes |
|---|---|
| 1 Box | None · Box · Rounded Box · Circle |
| 2 Arrowhead | None · Arrow · Dot |
| 3 | Shoulder (on/off) |

No preferences dialog. See [Dimensions and notes](dimensions-notes.md).

## 2D Locus (`0`)

Click to place a locus: a reference point that snaps but doesn't print. No modes or preferences. **Modify ▸ Drafting Aids** places loci at a selection's centre or vertices.

## Symbol Insertion (`⌥0`)

Click to place the active symbol. Pick the symbol in the pop-up on the Tool bar (or in the Resource Manager). No mode groups. Preferences: **Rotation** of the placed symbol. See [Symbols](symbols.md).

## Line (`2`)

Click the start, then the end. No modes or preferences.

## Double Line (`⌥2`)

![The Double Line tool's mode groups on the Tool bar](../images/tools-basic-doubleline.png)

Two parallel lines a set distance apart. Click the start, then the end; in Polyline mode click each corner and double-click, press `Enter` or click the first point to finish.

| Group | Modes |
|---|---|
| 1 Alignment | Centred · Left of the line · Right of the line |
| 2 End caps | No end caps · Cap at the start · Cap at the end · Caps at both ends |
| 3 | Polyline (on/off): keep clicking corners |
| 4 | Create polygon (on/off) |

Preferences: **Separation** between the lines.

## Rectangle (`4`)

| Group | Modes |
|---|---|
| 1 | Corner to corner · From centre · Rotated (edge, then height) |

Corner to corner: click two opposite corners. From centre: click the centre, then a corner. Rotated: click the start and end of one edge (which sets the angle), then click to set the height. No preferences dialog.

## Rounded Rectangle (`⌥4`)

Drawn like the Rectangle, with the same mode group (Corner to corner · From centre · Rotated). Preferences: **Corner radius** and **Vertical** radius (0 makes the corners round, the same both ways).

## Circle (`6`)

| Group | Modes |
|---|---|
| 1 | Centre and radius · Diameter (two points) · Three points · Tangent to line (tangent, direction, point) |

No preferences dialog.

## Oval (`⌥6`)

Click one corner of the box the oval fills, then the opposite corner. Same mode group as the Rectangle (Corner to corner · From centre · Rotated). No preferences dialog.

## Arc (`3`)

| Group | Modes |
|---|---|
| 1 | Centre, start, end · Start, point on arc, end · Tangent (start, tangent direction, end) |

In the first mode, click the centre, then the radius and start angle, then the end angle (counter-clockwise). No preferences dialog.

## Freehand (`⌥5`)

Drag to draw; end where you started to close the shape.

| Group | Modes |
|---|---|
| 1 | Smoothing: off · Smoothing: low · Smoothing: high |

No preferences dialog.

## Polyline (`5`) and Polygon (`8`)

Click each vertex; double-click, press `Enter` or click the first vertex to finish (`K` closes). The mode sets the kind of vertex the next clicks make, so one shape can mix straight corners and curves.

| Group | Modes |
|---|---|
| 1 Vertex | Corner · Bézier · Cubic · Arc |

Preferences: in Arc mode only, the arc vertex's **Radius** (0 makes the largest arc that fits). Double-click a selected polyline's vertex with the Selection tool to take it out, or an edge to add one.

## Regular Polygon (`⌥⇧R`)

Click the centre, then a vertex (or an edge's middle).

| Group | Modes |
|---|---|
| 1 | Inside the circle (click a vertex) · Around the circle (click an edge's middle) |

Preferences: **Sides** (3–64).

## Spiral (`⌥⇧S`)

Click the centre, then where the spiral ends (its outer radius and final angle). No mode groups. Preferences: **Turns**.

## Dimension (`N`)

Measures between points. Click the first point, the second, then where the dimension line goes; chain, baseline and ordinate modes go on until you double-click or press `Enter`.

| Group | Modes |
|---|---|
| 1 | Constrained · Unconstrained · Chain · Baseline · Ordinate · Angular · Radial · Diameter · Arc Length |

Constrained is horizontal or vertical, depending on where you place the line. The preferences dialog only reminds you that markers and text size are set in **File ▸ Document Settings ▸ Document Preferences**. See [Dimensions and notes](dimensions-notes.md).

## Tape Measure

Measures without drawing anything; the reading shows by the cursor and in the status bar. Click where to measure from, then to.

| Group | Modes |
|---|---|
| 1 | Single · Cumulative (click on; double-click or `Enter` gives the total) |

No preferences dialog.

## Protractor

Click the corner of the angle, a point on the first arm, then a point on the second arm. It reads the angle and the other side's angle. No modes or preferences.

## Eyedropper

Click an object to pick up its settings, then click other objects to put them on. **Pick Up** and **Put Down**, the Tool bar's first mode group (`U` steps it), switch between the two; **Put on Selection** gives the settings to every selected object. What goes across is set by these on/off modes:

| Group | Mode |
|---|---|
| 1 | Attributes (pen, fill, line weight, style and type, opacity) |
| 2 | Class |
| 3 | Text Style |
| 4 | Device Type (instrument type, colour, gobos, wattage and other type data; numbers, addresses and circuits stay) |
| 5 | Records |

No preferences dialog.

## Reshape (`-`)

Edits the vertices and edges of the selected object.

| Group | Modes |
|---|---|
| 1 | Move Vertex · Marquee Vertices · Add Vertex · Delete Vertex · Change Vertex · Move Edge |
| 2 Vertex kind (Add Vertex and Change Vertex only) | Corner · Bézier · Cubic · Arc |

No preferences dialog. See [Modify](modify.md).

## Rotate (`⌥=`)

Select the objects first. Click the centre of rotation, then a reference point (its direction is the start angle), then the new angle, or press `Tab` and type it. The Tool bar shows the angle as you turn. No mode groups. Preferences: **Copies** (0 rotates the selection; more leaves the originals and makes that many copies, each a further step on).

## Mirror (`=`)

Select the objects first, then click the two ends of the mirror line.

| Group | Mode |
|---|---|
| 1 | Keep Original (on/off): mirror a copy and leave the selection where it is |

No preferences dialog.

## Split (`L`)

Click a line, arc or outline where it should be split. No modes or preferences.

## Connect/Combine (`⌥L`)

Click the line or arc to change, on the part to keep, then the object it should meet.

| Group | Modes |
|---|---|
| 1 | Extend or trim the first to the second · Extend or trim both to meet · Meet and join into one polyline |

No preferences dialog.

## Trim (`⌥⇧L`)

Click the part of a line, arc, circle or outline to cut away; other objects must cross it.

| Group | Mode |
|---|---|
| 1 | Trim to one object (on/off): click the object to cut back to first, then each part to cut away |

No preferences dialog. **Modify ▸ Trim** does the same from the menu.

## Fillet (`7`)

Rounds a corner. Click a polyline's corner, or the first line or arc on the part to keep, then the second. No mode groups. Preferences: **Radius**.

## Chamfer (`⌥7`)

Cuts a corner off square, clicked as for Fillet. No mode groups. Preferences: **Distance**.

## Offset (`⇧-`)

Click an object, then click the side to put the offset copy on.

| Group | Modes |
|---|---|
| 1 | By distance · Through a point (click the point the copy passes through) |

Preferences: **Distance** (By distance mode).

## Move by Points (`⇧M`)

Select the objects first. Click the point to move from, then the point to move to. No mode groups. Preferences: **Copies** (0 moves the selection; more makes that many copies, each a further step on).

## Limits

- Double-clicking a tool icon doesn't open its preferences; use the button at the right of the Tool bar.

## See also

[Drawing](drawing.md) · [Selection](selection.md) · [Modify](modify.md) · [Text](text.md) · [Symbols](symbols.md) · [Dimensions and notes](dimensions-notes.md) · [Snapping](snapping.md) · [Shortcuts](shortcuts.md)
