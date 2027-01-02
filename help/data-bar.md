# The data bar

[← Guide](README.md)

The floating data bar sits beside the cursor while you draw. It shows where the cursor
is, and lets you type an exact length and angle for the next point instead of clicking.

## What it shows

The data bar appears next to the cursor when a drawing or editing tool is active in
Top/Plan and the cursor is over the drawing. It does not appear with the Selection,
Pan, Flyover, Reshape or Eyedropper tools, or in 3D views, except for the sizes of
[Scale by Handles](tools-basic.md#scale-by-handles).

- **Before the first click** it shows the cursor's **X** and **Y**.
- **After the first click** it shows **L** (the length from the last point to the
  cursor) and **A** (the angle of that line). The current values show greyed in the
  fields until you type.
- **With the Rotate tool**, once the centre is clicked, it shows **Rotation**: the angle
  the selection would turn.

The bar follows the cursor, below and to the right of it, and moves to the other side
near the edge of the drawing. While you type in it, it stays where it is.

The status bar along the bottom of the window shows the cursor's X and Y all the time,
counted from the user origin if one is set (**Tools ▸ Origin ▸ Set User Origin…**), as the data bar's X and Y are.

## Type a length and angle

1. Pick a tool and click the first point.
2. Press `Tab`. The keyboard goes to the **L** field.
3. Type the length, for example `2400` or `3m` or `8'`.
4. Press `Tab` to go to **A** and type the angle in degrees, for example `90`.
5. Press `Enter`. The next point is placed that far from the last one, at that angle,
   just as if you had clicked there.

Leave a field empty to keep what the cursor shows: type only a length and the angle
follows the cursor, or only an angle and the length does.

Keep going for the next point of a polyline, polygon, wall or cable: click, or press
`Tab` again and type. Finish the shape as usual (`Enter` or double-click; see
[Drawing and editing](drawing.md)).

Typed points work the same with the editing tools. With **Move by Points**, for example,
click the start point, then type the distance and direction to move the selection.

With **Rotate**, click the centre, press `Tab`, type the angle (counter-clockwise is
positive) and press `Enter` to turn the selection.

## Angles

Angles are in degrees, counter-clockwise, with 0° pointing right across the screen and
90° straight up. You may type a `°` after the number. A negative angle goes clockwise.

## Lengths and units

A plain number is in the drawing's units, set in **File ▸ Document Settings ▸
Units…**. You can also type the unit after the number:

| You type | Means |
| --- | --- |
| `1500` | 1500 in the drawing's units |
| `1500mm` | 1500 millimetres |
| `150cm` | 150 centimetres |
| `1.5m` | 1.5 metres |
| `12in` or `12"` | 12 inches |
| `4ft` | 4 feet |
| `3'6"`, `3'-6"` or `3' 6` | 3 feet 6 inches |
| `3'` | 3 feet |
| `1m 200mm` or `3ft 6in` | A larger unit, then a smaller one |
| `6 1/2"` or `3'6 1/2"` | Inches with a fraction |
| `3m/4`, `1.5+0.3` or `2*(1.2+300mm)` | A sum |

In a drawing set to Feet & Inches, a plain number is in inches. With no spaces, a dash joins feet
to inches; put spaces round it to take away: `10' - 2"`. Size fields in Object Info and the
dialogs take the same.

If VectorCraft can't read what you typed, no point is placed and the fields are cleared; type
it again.

## Data Bar Options

Choose **Window ▸ Data Bar Options…** to:

- turn **Show the floating data bar while drawing** on or off, and
- set its **Distance from the cursor** (8 to 60 pixels).

These are kept in your preferences. With the floating data bar off, `Tab` has no fields
to go to; the status bar still shows X and Y.

![The Data Bar Options window](../images/data-bar-options.png)

## On a rotated plan

When the plan is rotated (**View ▸ Plan Rotation**), the data bar works as the screen
looks: an angle of 0° points right across the screen, not along the drawing's X axis,
both in the greyed value and in what you type. The status bar shows the rotation
(⟲ and the angle) beside X and Y. See [Plan rotation](plan-rotation.md).

## Limits

- The X and Y fields before the first click only show the position; you can't type a
  starting point there. Click the first point (snapping helps; see
  [Snapping](snapping.md)).
- No data bar in 3D views, other than for Scale by Handles.

## See also

- [Drawing and editing](drawing.md)
- [Snapping](snapping.md)
- [The workspace](workspace.md): the status bar and Tool bar
