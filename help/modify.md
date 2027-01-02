# The Modify menu

[← Guide](README.md)

The **Modify** menu changes the objects you have selected: their stacking, grouping,
position, angle and size, and their shape. This page goes through it item by item,
grouped by task, together with the duplicate commands in the Edit menu. Almost every
command works on the selection, is one undo step, and is greyed when nothing suitable is
selected.

![The Modify menu](../images/modify-menu.png)

## Stack objects: Send

Objects drawn later sit on top of earlier ones on the same layer. **Modify ▸ Send ▸**
changes that:

| Command | Key |
| --- | --- |
| **Send to Front** | ⌘F |
| **Send Forward** (one step) | ⌥⌘F |
| **Send Backward** (one step) | ⌥⌘B |
| **Send to Back** | ⌘B |

## Group and ungroup

| Command | Key | What it does |
| --- | --- | --- |
| **Group** | ⌘G | Makes the selection one group. |
| **Ungroup** | ⌘U | Breaks the selected groups back into their objects. |
| **Edit Group** | ⌘[ | Opens the selected group to work on its members (double-clicking a group does the same). |
| **Exit Group** | ⌘] | Closes the group and goes back to the drawing. |
| **Top Level** | | Leaves every group and symbol you are inside, however deep. |

Members keep their places, classes and attributes. Groups can be nested; editing a group
inside a group steps one level deeper, and Exit Group steps one level back out. Pressing
`Esc` with nothing selected also exits, as does double-clicking empty space outside the group.

**Window ▸ Exit Group Options…** puts an **Exit Group** (or **Exit Symbol**) button over
the top right or top left of the drawing while you edit a group or symbol.

## Create Similar Object

Select one object and choose **Modify ▸ Create Similar Object**, or the same command in
its right-click menu. VectorCraft takes up the tool that draws that kind of object, set up
like it: its sizes and type on the Tool bar (and the mode, where the object shows it), and
on everything you then draw its class, attributes and the other settings the Tool bar
doesn't show, such as a truss model, a fabric or a fixture's colour and purpose. Numbers,
channels, addresses and patching are not copied.

The settings stay until you take up another tool. Change a setting on the Tool bar and your
choice wins; choose another type there (another fixture type, say, or wall style) and the
old type's own settings are left behind.

The command is greyed out with more than one object selected, and for things no tool draws:
groups, pictures, viewports, title blocks, schedules and scaffold or other structures. A
double line, spiral or regular polygon is stored as a polyline or polygon, so it gives the
Polyline or Polygon tool.

## Lock and unlock

**Modify ▸ Lock** protects the selection from changes to its position and
shape. Locked objects still show grey handles. **Modify ▸ Unlock** frees them.

In a mixed selection, **Send** changes the order of the unlocked objects
on each layer. An unlocked object can cross a locked neighbour. **Flip**,
**Rotate** and **Scale** about the selection use the centre of the unlocked
objects. Nudging a locked pipe leaves the lights attached to it in place.
A selected, unlocked group moves as a unit. **Duplicate** copies
the whole selection and keeps the lock on each copy. You can unlock the
copies without changing the originals. See [Selecting objects](selection.md).

## Move

| Command | Key | What it does |
| --- | --- | --- |
| **Move ▸ Move…** | ⌘M | Moves the selection by a typed **X Offset** and **Y Offset** (Cartesian), or a **Distance** and **Angle** (Polar). |
| **Move ▸ Move 3D…** | | Moves by an **X**, **Y** and **Z offset**, so objects with a height rise or fall too: lighting devices, hanging positions, symbols, solids, walls, soft goods, screens, speakers, cables, cameras and the like, and objects on a working plane. A group rises with everything in it. Flat work, stage decks and seating stay on the layer, and a cable that follows a cable path moves with the path. |
| **Move ▸ Nudge Left / Right / Up / Down** | | Nudges by the step set in **VectorCraft ▸ Preferences ▸ Editing**, like ⇧ + arrow keys. |

To move by dragging, or between two clicked points, use the Selection tool or the Move
by Points tool (see [Basic tools](tools-basic.md)). The arrow keys are on
[Selecting objects](selection.md#nudge-with-the-arrow-keys).

![The Move 3D dialog](../images/modify-move3d.png)

## Rotate and flip

| Command | Key | What it does |
| --- | --- | --- |
| **Rotate ▸ Rotate…** | | Turns the selection by a typed **Angle**, counter-clockwise, about the centre of the selection. |
| **Rotate ▸ Rotate Left 90°** | ⌘L | A quarter turn counter-clockwise about the centre of the selection. |
| **Rotate ▸ Rotate Right 90°** | ⇧⌘R | A quarter turn clockwise. |
| **Rotate ▸ Flip Horizontal** | ⇧⌘H | Mirrors left to right about the centre of the selection. |
| **Rotate ▸ Flip Vertical** | ⇧⌘V | Mirrors top to bottom. |

To turn about a point you click, use the Rotate tool; to mirror across a line, the
Mirror tool (see [Basic tools](tools-basic.md)). Lighting devices and hoists hung on a
moved, turned or mirrored position go with it.

**Modify ▸ Unrotate 3D Objects** lays objects drawn on a turned working plane back flat
on the layer plane (see [Working planes](working-planes.md)).

## Align and distribute

**Modify ▸ Align ▸ Align and Distribute…** (⌘=) arranges both directions at once. For
**Horizontal** and for **Vertical** choose one of:

- **Leave as is**.
- **Align** by left or right (top or bottom) edges, or by centres.
- **Distribute** evenly by centres, evenly by edges (equal space between neighbours), or
  with a **Set gap** you type. The outermost two stay put when spreading evenly; with a set
  gap the leftmost or lowest one stays.

**Align to** picks what aligning lines up with: the selection, the first object you clicked
into the selection (which stays put), or the page (the paper on a sheet layer). The picture
shows each object's box where it is now in grey, and where it will go in blue. **OK** is one
undo step.

The one-step commands below do a single thing at once.

**Modify ▸ Align ▸** lines up two or more selected objects:

- **Align Left**, **Align Center**, **Align Right** line up their left edges, centres
  or right edges.
- **Align Top**, **Align Middle**, **Align Bottom** do the same up and down.
- **Distribute Horizontally** and **Distribute Vertically** space the centres of three or
  more objects evenly between the outermost two.
- **Space Evenly Horizontally** and **Space Evenly Vertically** make the gaps between
  three or more objects equal.

The last three items choose what the objects line up with (the chosen one has a check
mark):

| Choice | Lines up with |
| --- | --- |
| **Align to Selection Bounds** | The box round all the selected objects. |
| **Align to Key Object (Last Clicked)** | The object you clicked into the selection last, which stays put. |
| **Align to Grid** | Each object's nearest grid line (one object is enough). |

## Scale Objects

**Modify ▸ Scale Objects…** makes the selection bigger or smaller.

1. Choose how to give the size:
   - **Symmetric**: one **Factor** across and up (2 doubles, 0.5 halves).
   - **X and Y**: an **X Factor** and a **Y Factor**.
   - **By distance**: a **Current distance** and the **New distance** it should become.
     Click **Pick in Drawing…** to measure the current distance by clicking two points
     (with the Tape Measure); the dialog comes back with it filled in.
2. Choose what to scale **About**: the **Centre of the selection**, the **Centre of each
   object**, or the **Drawing origin**.
3. Tick **Scale text**, **Scale line weights** and **Scale symbols (symmetric only)** as
   needed.
4. Click **OK**.

Lighting devices, hoists and other fixed-size equipment move with the scaling but keep
their size, and devices stay on scaled positions. Rectangles and ovals square to the
axes stay rectangles and ovals (a circle scaled unevenly becomes an oval).

![The Scale Objects dialog](../images/modify-scale.png)

## Duplicate (Edit menu)

| Command | Key | What it does |
| --- | --- | --- |
| **Edit ▸ Duplicate** | ⌘D | A copy of the selection, which becomes the selection. With **Offset duplications** on (**VectorCraft ▸ Preferences ▸ Editing**) the copy is moved one grid step to the right and down; otherwise it sits on the original. |
| **Edit ▸ Duplicate Array…** | ⌥⇧⌘D | Many copies at once (below). |
| **Edit ▸ Duplicate Along Path…** | | The Duplicate Array dialog set to **Along a Path**. |

The **Duplicate Array** dialog has four kinds:

| Kind | Settings |
| --- | --- |
| **Linear** | **Number of copies**, **X Offset**, **Y Offset** and **Z Offset** (up) from one copy to the next, and **Rotate each copy** by an angle. |
| **Circular** | **Number of copies**, **Centre X** and **Centre Y** (**Use Selection Centre** fills them in), **Angle between copies**, **Each copy higher by** for a spiral, and **Rotate copies** (or keep them as they are). **Standing on edge** makes an upright circle instead, with the selection at the bottom: set its **Radius** and how far it is **Turned on plan**. |
| **Rows × Columns** | **Columns**, **Rows**, **Column spacing (X)** and **Row spacing (Y)**, **Each row higher by**, and how far the grid is **Turned on plan**. A row spacing of 0 with each row higher makes an upright wall of lights; both together make a rake. |
| **Along a Path** | Select the objects and a line, arc, polyline, outline or 3D curve, clicking the path last. Along a 3D curve, lights go to its height and other objects rise and fall with it. Then **By number** (Number of copies, spread from end to end) or **By spacing** (Distance between copies), and how much to leave clear at the start and end. **Copies face** along the path, inward, outward (a light's beam side to or from the middle) or the same way as the original. **Stagger** sets every other copy that far to the left of the path. **Climb** raises the last copy that far above the first, the rest in a straight line between; lights hung on a position keep its height. **One object at each stop, in turn** repeats a pattern: two lights give A, B, A, B. The copies are centred on the path; the path itself isn't copied. |

![Lights up a spiral, round an upright circle and in an upright grid](../images/arrays-upright.png)

With lights selected and [focus points](focus.md#place-focus-points) in the drawing, **Focus lights on** puts the whole
array on one of them.

The copies become the selection. Copied lighting devices hang on copied positions. A light
copied to another height without its position comes off it, so it stays at that height.

## Combine shapes

| Command | Key | What it does |
| --- | --- | --- |
| **Add Surface** | ⌥⇧⌘A | Merges two or more overlapping closed shapes into one (the bottom-most keeps its attributes). |
| **Clip Surface** | ⌥⇧⌘C | Cuts the top-most selected shape out of the others, leaving holes where it was inside them. The [Clip tool](tools-basic.md#clip) cuts with an outline you draw. |
| **Intersect Surface** | ⌥⇧⌘I | Makes a new shape where all the selected shapes overlap. |
| **Combine Into Surface** | | Makes a polygon from the region that three or more selected lines close off. |
| **Compose** | ⌥⇧⌘P | Joins selected lines, arcs and open polylines whose ends touch into polylines (closed when they come back to the start). |
| **Decompose** | | Breaks polygons, polylines, rectangles and rounded rectangles into separate lines (curves into short lines). |
| **Join** | ⌘J | With two walls selected, joins them. With two lines, carries them on or cuts them back to meet at a corner. With a line, arc or open polyline and another path, joins them into one polyline. |
| **Component Join** | | Joins building parts where they meet so their layers connect: two walls (an L or T, then their matching layers connect), two slabs at one level (united into one slab), or a roof with the walls under it (their tops clipped to its underside). One undo step. See [Walls](tools-building-shell.md#component-join). |
| **Trim** | ⌘T | Picks the Trim tool: click the parts of objects to cut away at their crossings. |

## Change what objects are

**Modify ▸ Poly Smoothing ▸** turns every vertex of the selected polylines and polygons
into one kind: **No Smoothing** (corners), **Bézier Spline**, **Cubic Spline** or **Arc
Smoothing**.

**Modify ▸ Convert ▸** changes the selected objects in place:

| Command | What it makes |
| --- | --- |
| **Convert to Polygons** | Each shape's outline as a polygon. |
| **Convert to Lines** | Each shape's edges as separate lines. |
| **Convert to Group** | Any object (a plug-in object, a lighting device, a placed symbol) as a group of the shapes it is drawn with. |
| **Convert to Polylines** | Polylines, keeping the arcs of circles, arcs and rounded corners as arc vertices. |
| **Convert to 3D Polys** | Each outline as a straight-segment 3D curve at the layer's ground. |
| **Convert to NURBS** | NURBS curves: exact for lines, polylines, circles and arcs. |

**Modify ▸ Create Objects from Shapes…** builds real objects along the selected lines,
polylines, rectangles and arcs: **Walls** (with a **Thickness** and **Height**), **Soft
goods (borders)** (with a **Height**), **Truss** or **Lighting pipes**. **Band risers** makes
[risers of the stage](stage-assembly.md#band-risers) from closed shapes drawn on it.

**Modify ▸ Simplify Mesh…** merges the points of the selected meshes that are closer
than a distance you set. To lighten whole models, with their small parts and doubles, use
[**Tools ▸ Optimise Models…**](preferences.md#optimise-models).

**Modify ▸ Trace Bitmap…** draws closed polylines round the parts of the selected
pictures that are darker than a **brightness** you set (1 to 254).

## Attributes, hatches and linked text

- **Modify ▸ Attributes ▸ Copy Attributes** remembers the pen, fill, line weight and
  style of a selected object (the first drawn, if several are selected); **Paste
  Attributes** puts them on the selection; **Make Attributes By Class** makes the
  selection take its look from its class; **Attributes** shows the Attributes palette.
  See [Attributes](attributes.md).
- **Modify ▸ Hatch…** fills the selection with a hatch: **A new hatch** with an
  **Angle**, a **Spacing** and **Crossed** if you like, or one of the drawing's hatches.
  See [Fills](fills.md).
- **Modify ▸ Link Text to Record…**: select a text and one other object, choose a record
  format and field, and click **OK**. The text shows that field of the object's record
  and changes when the field does. See [Records](records.md).

## Constraints

**Modify ▸ Edit Constraints…** opens the **Edit Constraints** window. Constraints keep
lines in shape after every edit you make.

1. To fix a line's length, select one line, type the length and click **Fix Length**.
   The line keeps its start and its direction and its end moves to make the length.
2. To keep two lines joined, select two lines and click **Coincident Ends**. Their
   nearest ends are joined, and stay joined when you move the first line.
3. The window lists the selected objects' constraints (every constraint, with nothing
   selected). Click **Remove** to take one away.

A constraint is dropped when its line is deleted. Adding and removing constraints are
undo steps.

![The Edit Constraints window](../images/modify-constraints.png)

## Working planes, guides and drafting aids

- **Modify ▸ Working Plane ▸** **Layer Plane**, **Set Working Plane from a Face** and
  **Working Planes…**. See [Working planes](working-planes.md).
- **Modify ▸ Guides ▸** puts construction lines in a **Guides** class, drawn in a light
  blue dashed pen:
  - **Make Guide** moves the selection into the Guides class.
  - **Release Guide** moves selected guides back to the active class.
  - **Lock Guides** and **Unlock Guides** lock or unlock every guide.
  - **Show Guides** shows or hides the Guides class (also in **View ▸ Show ▸**).
  - **Print Guides** puts guides on paper too. It is off to begin with, so PDFs, prints and
    sheet pictures leave them out. A drawing that already had guides keeps printing them until
    you turn it off.
  - **Copy Guides to Other Sheets** puts this sheet's guides, or only the selected ones, on
    every other sheet with the same paper size. Guides already there aren't doubled.
  - **Clear Guides** deletes every guide.
- **Modify ▸ Drafting Aids ▸** adds reference marks:
  - **Locus at Selection Centre** puts a 2D locus at the middle of the selection.
  - **Loci at Vertices** puts a locus on every corner and end of the selected shapes.
  - **Centre Marks on Circles and Arcs** draws a cross through each selected circle's
    and arc's centre.

## Symbols and shared projects

- **Modify ▸ Create Symbol…** makes a symbol from the selection. See
  [Symbols](symbols.md).
- **Modify ▸ Check Out…** and **Release…** check the selected objects out of a shared
  project and give them back. They work while a shared project is open. See
  [Project sharing](project-sharing.md).

## Repeat a command

**Edit ▸ Repeat Last Command** (`R`) runs the last Duplicate, Duplicate Array, Move,
Rotate, Flip, Align, Scale Objects, Group, Ungroup, Lock, Unlock, Send, surface,
Compose, solid, Extrude or Clear command again on the current selection. Commands with a dialog open it again with the values you used last. See
[Drawing and editing](drawing.md#undo-redo-and-repeat).

## Limits

- The Move 3D…, Create Objects from Shapes…, Simplify Mesh… and Edit Constraints…
  dialogs take millimetres whatever the drawing's units.
- Constraints are limited to fixed line lengths and joined line ends; there are no angle,
  parallel or dimension constraints.
- Trace Bitmap works on a reduced copy of the picture (at most 400 pixels across), so fine
  detail is lost.

## See also

- [Selecting objects](selection.md)
- [Drawing and editing](drawing.md)
- [Basic tools](tools-basic.md)
- [Modelling](modelling.md): the Model menu
