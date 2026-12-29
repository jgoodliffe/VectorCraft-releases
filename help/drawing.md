# Drawing and editing

[← Guide](README.md)

How the drawing tools work, how to change your mind (undo, redo, repeat), and how to
copy and paste. Each tool set has its own reference page with every tool and mode.

## Pick a tool

Click a tool in the **Basic** palette or a tool set, or press its key: `X` Selection,
`2` Line, `4` Rectangle, `5` Polyline, `6` Circle, `8` Polygon and so on.
The tool's name, its mode and a hint for the next click show on the left of
the status bar, for example "Rectangle Tool 1: Corner to corner Mode. Click to set the
first corner."

Every tool is described on its tool set's page:

- [Basic tools](tools-basic.md) · [Dims/Notes](tools-dims-notes.md) ·
  [3D Modeling](tools-3d-modeling.md) · [Visualization](tools-visualization.md) ·
  [Building Shell](tools-building-shell.md)
- [Lighting](tools-lighting.md) · [Rigging](tools-rigging.md) · [Event](tools-event.md) ·
  [Audio/Video](tools-audio-video.md) · [Cable/Power](tools-cable-power.md) ·
  [Signal Flow](tools-signal-flow.md) ·
  [Furn/Fixtures](tools-furn-fixtures.md)

## Draw a shape

1. Click where the shape starts.
2. Move the cursor. A preview follows it, and the data bar beside the cursor shows the
   length and angle.
3. Click again to place the next point.

Two-point tools (Line, Rectangle, Circle and the like) finish on the second click. You
can also press, drag and let go to place both points.

Tools that take many points (Polyline, Polygon, Double Line, walls, cables and so on)
keep going until you finish:

| To | Do |
| --- | --- |
| Finish the shape | `Enter`, or double-click on the last point |
| Close a polyline or polygon | `K`, or click on its first point |
| Take back the last point | `⌫` |
| Give up the shape | `Esc` |
| Constrain the angle | Hold Shift (steps of 15° to start with) |
| Type an exact length and angle | `Tab` (see [The data bar](data-bar.md)) |
| Place a point without snapping | Hold `` ` `` (see [Snapping](snapping.md)) |

The Shift angle step is set in the Snapping palette or the View bar's snapping
**Settings** (1° to 90°). Shift steps are square to the screen, also on a rotated plan.

The new object is drawn in the active class and on the active layer, with the attributes
set for new objects (see [Attributes](attributes.md)). Shapes you draw are selected when
they are finished, ready to adjust in Object Info.

## The Tool bar

The **Tool bar** runs under the View bar. It belongs to the active tool:

- **Modes**: groups of icons for the ways the tool works (Rectangle: corner to corner,
  by centre, rotated; Circle: by radius, by diameter, three points and so on). The
  highlighted icon in each group is on. `U`, `I`, `O`, `P`, `[` and `]` step through the
  first to sixth group without moving the mouse.
- **Tool preferences**: the button at the right end opens the tool's **Tool
  Preferences** dialog with its settings (sizes, counts, names, the Fillet radius and so
  on). Changes apply at once; **OK** closes it. The button is greyed for tools that have
  nothing beyond their modes.
- At the left end, **Auto-Plane** and the working-plane pop-up (see
  [Working planes](working-planes.md)).

The tool remembers its modes and preferences until you change them.

## Snapping and typed values

The cursor snaps to points on objects and the grid as you draw; a label says what it
found. See [Snapping](snapping.md) for every snap and how to turn them on and off.

For exact sizes, press `Tab` after the first click and type a length and angle in the
floating data bar. See [The data bar](data-bar.md).

## Undo, redo and repeat

| Command | Key | What it does |
| --- | --- | --- |
| **Edit ▸ Undo** | ⌘Z | Takes back the last change. The menu names it ("Undo Move"). |
| **Edit ▸ Redo** | ⌘Y or ⇧⌘Z | Puts it back. |
| **Edit ▸ Repeat Last Command** | `R` | Runs the last editing command (duplicate, move, rotate, align, group, send and the like) again on the current selection. The menu names it ("Repeat Duplicate"). |
| **Edit ▸ Recent Commands ▸** | | The last ten commands you ran from the menus or their keys, to run one again. |

Each drag, typed edit or command is one undo step. While you are drawing, undo also drops
the points placed so far. How many steps are kept is set in **VectorCraft ▸ Preferences
▸ Session** (Maximum number of undos, up to 100). Plan rotation is not an undo step
(see [Plan rotation](plan-rotation.md)).

## Cut, copy and paste

| Command | Key | What it does |
| --- | --- | --- |
| **Edit ▸ Cut** | ⌘X | Copies the selection and removes it. |
| **Edit ▸ Copy** | ⌘C | Copies the selection. |
| **Edit ▸ Paste** | ⌘V | Pastes onto the active layer, in the middle of the view. |
| **Edit ▸ Paste in Place** | ⌥⌘V | Pastes onto the active layer where the objects were copied from. |
| **Edit ▸ Paste as Bitmap** | | Places the picture on the system clipboard as an image; with no picture there, the objects you copied last drawn as a picture. |
| **Edit ▸ Copy as Picture** | | Copies the design-layer selection as a 200 dpi image at layer scale. On macOS it includes PDF and SVG too. |
| **Edit ▸ Clear** | `⌫` | Deletes the selection. While you are drawing, `⌫` takes back the last point instead. |

Pasted objects are selected, so you can move them straight away.

Copy and paste work between drawings in different tabs: pasting into another drawing
brings along the classes, symbols, fills and other resources the objects use.

On macOS and Windows, **Copy** and **Cut** also offer a vector PDF and SVG to
other apps. The drawing keeps the active design layer's scale. On a sheet, the
selection copies at its printed size, including the drawing inside a selected viewport.

When you paste from another app, VectorCraft reads these formats.

- **Text** copied in another app is pasted as a text object in the middle of the view.
- **A PDF** copied in another app pastes on macOS and Windows as a group of drawing
  objects at its printed size on the layer's scale.
- **An SVG drawing** copied in another app pastes the same way, with its colours, gradients,
  holes and text. See [Import an SVG](pdf-images.md#import-an-svg).

To copy a selection several times in a pattern, see **Edit ▸ Duplicate** and **Duplicate
Array…** on [The Modify menu](modify.md#duplicate-edit-menu).

## Guides and drafting aids

To draw construction lines that you can hide, lock or clear in one go, draw them as usual
and choose **Modify ▸ Guides ▸ Make Guide**. **Modify ▸ Drafting Aids ▸** puts loci at a
selection's centre or corners and centre marks on circles and arcs. See
[The Modify menu](modify.md#working-planes-guides-and-drafting-aids).

## Constraints

**Modify ▸ Edit Constraints…** fixes a line's length, or keeps two lines' ends joined,
through later edits. See [The Modify menu](modify.md#constraints).

## Drawing in 3D views

In a 3D view, the Line, Rectangle, Rounded Rectangle, Circle, Oval, Arc, Polyline,
Polygon and 2D Locus tools draw straight onto the working plane: the layer plane, or a
plane you set on a face of the model. See [Working planes](working-planes.md).

## Changing what you have drawn

- Select objects and change their size, place and data in **Object Info** (see
  [Palettes](palettes.md)).
- Drag handles with the Selection tool, or use the Reshape tool (see
  [Selecting objects](selection.md) and [Basic tools](tools-basic.md)).
- Move, turn, align, scale, combine and convert from [The Modify menu](modify.md).

## Elsewhere in this guide

- Pen, fill, line weight and style: [Attributes](attributes.md), [Fills](fills.md),
  [Line types](line-types.md)
- Text and text styles: [Text](text.md)
- Dimensions, callouts and other notes: [Dimensions and notes](dimensions-notes.md)
- Symbols: [Symbols](symbols.md)
- Walls, doors and windows: [Walls](walls.md)
- Record formats and data on objects: [Records](records.md), [Data tags](data-tags.md),
  [Worksheets](worksheets.md)

## Limits

- No snapping while drawing in 3D views.
- The data bar can't take a typed starting point; click the first point.

## See also

- [The workspace](workspace.md): View bar, Tool bar and status bar
- [Keyboard shortcuts](shortcuts.md)
