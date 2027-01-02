# Basic tools

[← Guide](README.md)

The **Basic** palette holds the everyday tools: selecting and viewing, text and symbols, 2D drawing, measuring and the 2D editing tools. This page lists every one in palette order, with its key, its modes and what its preferences dialog sets.

## How tools, modes and preferences work

- Click a tool in the **Basic** or **Tool Sets** palette, or press its key. Hover over a tool to see its name and key. To show names beside the icons, choose **Show as List with Names** from the palette's ☰ menu.
- The **Tool bar**, under the View bar, shows the active tool's modes. Each group of modes shows as a row of buttons, mostly icons (hover over one for the mode's name); a group too long for that is a pop-up. On/off modes are single toggles. The status bar names the first group's mode, for example "Rectangle Tool 1: Corner to corner Mode".
- `U` `I` `O` `P` `[` `]` step the first to sixth mode group on to its next mode. An on/off mode (a check box or toggle) counts as a group of its own.
- Sizes, counts and names go in the tool's preferences dialog. Open it with the preferences button at the right-hand end of the Tool bar; its title is "*Tool name* Tool Preferences". Changes apply as you make them. When a tool has nothing beyond its modes, the button is dimmed and its tip says so.
- Tools keep their settings when you quit. Names, numbers, library symbols and wall styles are
  not kept, as they belong to one drawing.
- **Presets**, in the tool's preferences dialog, keeps sets of a tool's settings. **Save As**
  saves the current ones under a name, picking a name uses them, and **Defaults** puts the tool
  back as it came. A tool with nothing worth saving has no **Presets**.
- At the left of the Tool bar are **Auto-Plane** and the working-plane pop-up (see [Working planes](working-planes.md)). Most tools draw in Top/Plan only; in a 3D view the Tool bar then says "This tool works in Top/Plan". Line, Rectangle, Rounded Rectangle, Circle, Oval, Arc, Polyline, Polygon and 2D Locus also draw on the working plane in 3D views.
- While drawing: `Tab` types a length and angle, `Shift` constrains the angle, `⌫` takes back the last click, `Enter` or a double-click finishes an open-ended tool, `K` closes a polygon or polyline, `Esc` cancels. See [Drawing](drawing.md).

The keys below are the defaults; change them in the Workspace Editor (see [Workspaces](workspaces.md)). On Windows and Linux, Connect/Combine is `;`.

## Selection (`X`)

Selects, moves and reshapes objects. Click to select, Shift-click to add or remove, drag on empty space to marquee, drag a selected object to move it, drag a handle to reshape. Press `X` again to deselect all. With `⌥` held, a marquee also picks objects that only reach into it. See [Selection](selection.md).

| Group | Modes |
|---|---|
| 1 Marquee | Rectangular Marquee · Lasso (drag freehand) · Polygon Marquee (click corners; double-click or click the first corner to close) |
| 2 Handles | Move and Reshape · Scale by Handles |

No preferences dialog.

### Scale by Handles

In this mode a box with eight handles stands round the selected objects, in place of their reshape handles. Drag a corner or side to scale about the opposite one. Hold `⇧` to keep the proportions, or `⌥` to scale about the centre. Nothing changes until you let go; until then the result is drawn in blue, and the whole drag is one undo step. `Esc` cancels it.

In a 3D view the box lies level at the foot of what is selected, and the handles change its width and depth. Heights stay as they are: change those in **Object Info**. The data bar shows the depth as **D**. Looking straight along the floor, as from the front, only the handles that go across the screen show, and only that way is scaled.

The [data bar](data-bar.md) shows the width, height and factors while you drag. Between drags, type a new **W** or **H**, or a factor in **X ×** or **Y ×**, and press `Return` (`Tab` moves to the first field). A factor wins over a size. The side opposite the handle you last pressed stays put, or else the centre. With `⇧` held as you press `Return`, the one figure you typed applies both ways.

Things with a real size are moved, never stretched, and the status line says how many: lighting devices, trusses, booms, spreader bars, hoists, stage decks and structures, screens, projectors, lasers and effects, seating, solids, building parts (walls aside), doors and windows standing alone, plug-in objects, viewports, schematic views, title blocks and schedules. What hangs on a moved truss goes with it.

A turned rectangle, ellipse, image or symbol gets a turned box, and scales along its own sides. If the selection holds objects turned differently, the two factors are always the same, so nothing is skewed. **Modify ▸ Scale Objects…** scales by typed factors or a known distance, with choices for text, line weights and symbols.

## Pan (`H`)

Drag to move the view. No modes or preferences. You can also hold `Space` and drag, or drag with the middle button, with any tool.

## Zoom (`C`)

Drag a box to zoom in to it, or click to zoom in 2× about the click. Hold `Option` (`Alt`) and click to zoom out 2×. It works in Top/Plan and in 3D views. No modes or preferences. The mouse wheel and the zoom field in the View bar still work with any tool.

## Move Page

Slides the page area (the printable page drawn as a grey frame on a design layer) over the drawing: drag it. The frame turns blue while the tool is active. The move is one undo step and is saved with the drawing; View ▸ Zoom ▸ Fit to Page Area, the grid and the rulers follow the moved page. It works on design layers in Top/Plan; sheet layers have their own pages. No modes or preferences.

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

## Preset

Places a set-up you have kept: an LED wall, a stage with its equipment, a scaffold, a
flown bar with its lights, or anything else you use again.

1. Select what to keep and choose **Modify ▸ Presets…** (also on the right-click menu).
2. Type a name and click **Save Selection**. Saving under a name already in the list
   replaces it.
3. In any drawing, click the preset's name in that window, or pick the **Preset** tool
   and choose it on the **Tool bar**. Click in the drawing to place it, as often as you like.

What you place is ordinary objects, with their sizes, settings, classes and symbols, and
changing them doesn't change the preset. Heights stay as they were. Presets are kept on
this Mac as drawings in the folder the window names, so you can copy one to another Mac.
Presets hold nothing from sheet layers.

## Symbol Insertion (`⌥0`)

Click to place the active symbol. Pick the symbol in the pop-up on the Tool bar (or in the Resource Manager). No mode groups. Preferences: **Rotation** of the placed symbol. See [Symbols](symbols.md).

## Line (`2`)

Click the start, then the end.

| Group | Modes |
|---|---|
| 1 | From one end · From the middle (click the middle, then one end: a length typed is half the line's) |

No preferences dialog.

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

## Quarter Arc

A 90° arc in two clicks: click the centre, then click where the arc starts (that sets the radius and the first end). The arc turns a quarter of a circle from there. The mode bar's one group chooses the direction:

| Group | Modes |
|---|---|
| 1 | Counter-clockwise · Clockwise |

It is an ordinary arc, so Reshape and Object Info edit it like one. Quarter arcs are circular; for an elliptical quarter, draw an Oval and trim it.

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

### Inside a boundary

The Polygon tool's first mode group chooses **Click vertices** or **Inside boundary**
(`U` steps it). In **Inside boundary**, click inside an area closed off by any mix of
lines, arcs, curves, shapes, walls and columns, and the area's outline is made into a
polygon. The lines may cross and run on past each other. Whatever stands free inside the
area becomes a hole in the polygon, and arcs stay true arcs round the outline (holes are
traced in short straight sides). Walls close an area by their faces, doorways and windows
included.

**Close gaps up to** (in the tool's preferences) closes small gaps where a line stops
short, so a corner that doesn't quite meet still counts; it starts at 5 mm. If the area
isn't closed, nothing is made: red rings and a line mark the gap that would have to be
closed, or the nearest loose ends.

Only what you can see counts: objects on visible layers and classes. Text, dimensions,
symbols and lighting equipment don't close an area. The tool picks areas in Top/Plan.

## Double-Line Polygon

A closed polygon drawn as two parallel outlines a set distance apart. Click each corner; click the first corner, double-click or press `Enter` to close it. The mode bar sets the **Separation**, which **side** of the path the band lies on (centred, left or right as you draw), and **Fill between**, which fills the band. It makes three objects as one undo step: the band (a fill with no outline of its own) and the outer and inner outlines (no fill); turn Fill between off for just the two outlines. Corners are mitred. For an open double line, or one with end caps, use the Double Line tool.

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

Constrained is horizontal or vertical, depending on where you place the line. **Settings…** opens the markers, text size and standard, which are kept in [Document Preferences](preferences.md#document-preferences). See [Dimensions and notes](dimensions-notes.md).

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
| 6 | Viewport Overrides (from one viewport to others) |

No preferences dialog.

## Fill

Click to paint an area with the fill that new shapes get: choose it (solid, hatch, tile,
gradient or image) and its opacity in the **Attributes** palette with nothing selected.
The Tool bar shows the fill in hand, and **Attributes…** opens the palette.

- Inside one closed shape with nothing else crossing it, the shape itself takes the fill.
  Its pen and line weight stay as they are.
- Anywhere else that line work closes off, a new polygon with the fill and no outline is
  made behind the other objects on the active layer.

Areas are found as in the Polygon tool's **Inside boundary** mode, with the same **Close
gaps up to** setting. Each click is one undo step.

## Attribute Mapping

Moves, turns and scales the fill of an object: a hatch, a tile, a picture or a gradient. Click the object, or select it first. Three handles show: the **square** is the fill's origin (a hatch's anchor; a gradient's middle), the **circle** turns it about the origin (hold `Shift` to snap to 15°), and the **diamond** scales it (twice as far out is twice the size). One drag is one undo step. An object that takes its fill from its class gets its own attributes when it is mapped, so the class is unchanged. These are the same Origin, Angle and Scale that Object Info ▸ Attributes edits. 

**Textured bodies.** An object with a textured material (an extrusion, wall, slab, solid, deck…) shows the same three handles on its surface. In a **3D view**, click a face: the **square** stands where you clicked, and dragging it slides the picture so the part under the pointer stays under it. The **circle** turns the picture about the square (`Shift` snaps 15°) and the **diamond** scales it about the square. In **Top/Plan** the handles stand on the top of the body. Each drag is one undo step and edits the object's own texture mapping; the same fields (projection, offset, rotation, scale, flip, origin) are on **Object Info ▸ Render ▸ Texture Mapping**. See [Rendering](rendering.md#lay-a-texture-on-a-body).

## Reshape (`-`)

Edits the vertices and edges of the selected object.

| Group | Modes |
|---|---|
| 1 | Move Vertex · Marquee Vertices · Add Vertex · Delete Vertex · Change Vertex · Move Edge |
| 2 Vertex kind (Add Vertex and Change Vertex only) | Corner · Bézier · Cubic · Arc |

It also reshapes what is laid along a path: LED tape, festoons, lighting tracks, fences and barriers, rope lines, railings, cable ramps, cable trays and ground protection.

- Drag a point to move it. The Selection tool does this too.
- **Add Vertex** puts a point where you click on the path, and **Delete Vertex** takes one out. Two points are the least, or three when the path is closed.
- Heights stay with their points. Gates, openings and track feeds stay where they stand on the line, or as near as they still fit.
- On a track or fence that bends smoothly round its points, gates and feeds keep their share of the length instead.
- An arc of track has its radius and sweep in Object Info, not points to drag.

A drape has a handle at each end, and one at its middle to bow it. One hung on a pipe or truss stays on it.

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

Click a line, arc or outline where it should be split.

| Group | Modes |
|---|---|
| 1 | At a point · Along a line (click the two ends of a cutting line) |

**Along a line** cuts the selected shapes the line crosses, or any on the active layer when nothing is selected. A
rectangle, circle or other closed shape comes apart into closed pieces: the cut is carried on right through it, even
where the line stops inside. One undo puts them all back.

No preferences dialog.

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

## Clip

![The Clip tool cutting a circle out of a stage plan](../images/tools-basic-clip.png)

Cuts the selected lines and drawn shapes with an outline. Select them first, then draw the outline.

| Group | Modes |
|---|---|
| 1 | Cut away inside · Cut away outside · Split along the edge (keeps both parts) |
| 2 | Rectangle (two corners) · Polygon (click each corner; click the first point, double-click or press `Enter` to cut) · Circle (centre, then radius) |

Circles and rounded corners stay true arcs, and a shape cut out of the middle of another leaves a hole. Symbols, lights,
text and other objects are left as they are. No preferences dialog. **Modify ▸ Clip Surface** does the same with a shape
already drawn.

## Fillet (`7`)

Rounds a corner. Click a polyline's corner, or the first line or arc on the part to keep, then the second.

| Group | Modes |
|---|---|
| 1 | Trim the lines to the corner · Split the lines (keeps the ends as pieces of their own) · Leave the lines |

Preferences: **Radius**.

## Chamfer (`⌥7`)

Cuts a corner off straight, clicked as for Fillet and with the same modes. Preferences: **Distance**, and **Second
Distance** to cut further back along the second line (0 uses the first distance). On a polyline or rectangle, the first
distance is along the side you click.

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
