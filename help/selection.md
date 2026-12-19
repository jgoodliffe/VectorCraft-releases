# Selecting objects

[← Guide](README.md)

Select objects before you change them: with the Selection tool by clicking or dragging
round them, or with commands that find objects by what they are rather than where they
are.

## The Selection tool

Press `X` (or click the arrow in the Basic palette) for the **Selection** tool. Press `X`
twice quickly to deselect everything.

- **Click** an object to select it alone. The object on top is picked.
- **Shift-click** to add an object to the selection, or take it out again.
- **Click empty space** to deselect everything (with Shift held, the selection stays).
- **Drag a selected object** to move the selection. Snapping works as you drag (see
  [Snapping](snapping.md)). Devices dragged onto a hanging position hang on it.
- **Drag a handle** of a selected object to reshape it. For more ways to reshape, use the
  Reshape tool (see [Basic tools](tools-basic.md)).

Double-click to go inside an object:

| Double-click on | Does |
| --- | --- |
| A group | Edits the group (see [The Modify menu](modify.md)) |
| A symbol | Edits the symbol definition (see [Symbols](symbols.md)) |
| Text | Types into the text |
| A selected polyline or polygon | On a vertex, takes it out; on an edge, adds one |
| A viewport | Goes to the view it shows |
| A worksheet on the drawing | Opens the worksheet |

How near the cursor must be to pick an object is the **Selection box size** in
**VectorCraft ▸ Preferences ▸ Interactive**.

## Pre-selection highlight

As you move the Selection tool over the drawing, the object a click would pick glows
blue. Turn this off with **Highlight objects under the Selection tool before they are
picked** in **VectorCraft ▸ Preferences ▸ Interactive**.

Selected lighting devices and symbols get an orange halo and handles at the corners of
their bounding box.

![A lighting device highlighted before it is picked](../images/selection-preselect.png)

## Marquee modes

The Selection tool's modes on the Tool bar choose the shape you drag round objects:

| Mode | How |
| --- | --- |
| **Rectangular Marquee** | Drag a box. |
| **Lasso** | Drag a freehand outline. |
| **Polygon Marquee** | Click the corners; double-click, or click the first corner again, to close it. `Esc` gives up. |

Objects wholly inside are selected. Hold `⌥` (Option) as you finish to select every
object the shape touches as well. Hold Shift to add to the selection instead of
replacing it.

On a rotated plan the rectangle is square to the screen (see
[Plan rotation](plan-rotation.md)).

## What you can select

Objects on the active layer can always be selected. Objects on other design layers can
be selected when **View ▸ Layer Options** is **Show/Snap/Modify Others** (as in a new
drawing). In the same way, objects in classes other than the active one can be selected
when **View ▸ Class Options** is **Show/Snap/Modify Others**. Hidden objects, and objects
on hidden layers or in hidden classes, can't be selected. See
[Layers and classes](layers-classes.md).

## Select from the Edit menu

| Command | Key | What it does |
| --- | --- | --- |
| **Select All** | ⌘A | Everything you can select now. |
| **Deselect All** | `Esc` | Nothing selected. |
| **Invert Selection** | | Selects what wasn't selected, and deselects what was. |
| **Previous Selection** | | Goes back to the selection before the current one. |
| **Select Connected Objects** | | Adds every object that shares an end or corner with the selection, and so on outwards. Lighting devices come with the position they hang on, and a position brings its devices. |

## Select Similar

Select one object, then choose **Tools ▸ Select Similar**: everything like it is
selected.

What "like it" means is set in **Tools ▸ Select Similar Settings…**. Tick what must be
the same: Object type, Class, Layer, Symbol, Instrument and fixture type, Pen colour,
Fill, Line weight and style. To start with, object type, class, symbol and instrument
and fixture type are ticked. **OK** selects the similar objects at once, and Select
Similar uses these settings from then on.

## Custom Selection

**Tools ▸ Custom Selection…** finds objects that meet conditions you set.

1. Each condition is a row: a criterion, a test and a value. Criteria are **Class**,
   **Layer**, **Object Type**, every **Lighting Device** field, and every field of the
   drawing's record formats. Tests are **is**, **is not** and **contains**, ignoring
   capitals.
2. **Add Condition** adds a row; **Remove** takes one out. With more than one row choose
   whether **all are true** or **any is true**. With no rows, every object meets them.
3. The dialog shows how many objects meet the conditions now.
4. Choose **Select them**, **Add them to the selection** or **Take them out of the
   selection**, and click **OK**.

Only objects you could select by clicking are found (see above).

![The Custom Selection dialog](../images/selection-custom.png)

## Find and Modify

**Spotlight ▸ Find and Modify…** finds objects with the same conditions as Custom
Selection and changes them all at once.

1. Set the conditions.
2. Under **Set … to …** choose what to change (a class, a layer, a lighting device field
   or a record field) and type the new value. Give a class or layer by its name; it must
   exist.
3. Click **OK**. The objects found are changed as one undo step and selected. Lighting
   device fields change on lighting devices only.

## Custom Modification

**Tools ▸ Custom Modification…** changes every object of a type, class or layer in one
go, without selecting them first.

1. Choose **Objects of type**, **In class** and **On layer** (each can be **Any**).
2. Choose **Put them in class** (type a class name; a new one is made if needed), **Lock
   them**, **Unlock them** or **Name them** (type the name).
3. Click **OK**. It is one undo step, and the status bar says how many objects changed.

Custom Modification works on every top-level object that matches (not objects inside
groups), on any layer, whether or not you could select it.

## Hide objects for a while

To work on part of a busy drawing, hide the rest for the session:

- **View ▸ Hide Selected Objects** hides the selection.
- **View ▸ Show Selected Objects Only** hides everything else.
- **View ▸ Object Visibility…** lists every kind of object with a count; untick a kind
  to hide all of them. **Show All** brings them all back.
- **View ▸ Unhide Objects** shows everything you hid.

Hidden objects aren't drawn, picked or snapped to. Hiding isn't saved with the drawing
and isn't an undo step.

## Lock objects

Select objects and choose **Modify ▸ Lock**. Locked objects can still be selected (their
handles turn grey) but don't move or reshape when you drag them, nudge them or move them
with the Move commands. **Modify ▸ Unlock** frees them. Custom Modification can lock or
unlock many objects at once.

## Nudge with the arrow keys

| Keys | What they do |
| --- | --- |
| Arrow keys | Pan the view (half a window to start with) |
| ⇧ + arrow keys | Nudge the selection a small step |
| ⇧⌘ + arrow keys | Move the selection one grid step |
| ⌘↑ / ⌘↓ | Make the next design layer up or down active |
| ⌘← / ⌘→ | Make the previous or next class active |

Set the nudge step in **VectorCraft ▸ Preferences ▸ Interactive**: a number of pixels on
screen (1 to start with) or a distance in the drawing. The same preference sets how far
the arrows pan. **Modify ▸ Move ▸ Nudge Left**, **Nudge Right**, **Nudge Up** and
**Nudge Down** nudge by the same step from the menu.

The arrows point on screen, so on a rotated plan they move along the screen.

## Limits

- Select Similar compares only the properties listed in its settings; it can't compare
  record fields.
- Custom Selection's criteria are class, layer, object type, lighting device fields and
  record fields; it can't test sizes, positions or attributes.
- Hiding objects is for the session only.

## See also

- [The Modify menu](modify.md)
- [Drawing and editing](drawing.md)
- [Records](records.md)
- [Organization](organization.md)
