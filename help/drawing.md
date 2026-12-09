# Drawing and editing

[← Guide](README.md)

## Drawing

Pick a tool, click to start a shape and click again to finish it. Polylines, polygons,
walls and cables go on until **Enter** or a double-click; **K** closes a polygon.

- **Shift** constrains the angle.
- **Tab** moves to the Data bar so you can type an exact length and angle.
- **⌫** takes back the last click. **Esc** cancels.
- Most tools have modes on the Mode bar (Rectangle: by corner, by centre, rotated).
  `U` `I` `O` `P` `[` `]` step through the mode groups.

The 2D tools: line, double line, rectangle, rounded rectangle, circle, oval, arc,
polyline, polygon, regular polygon, spiral, freehand, locus, text, and walls with doors
and windows.

## Snapping

The cursor snaps to what it is near and says what it found: endpoint, midpoint, centre,
quadrant, vertex, intersection, grid, perpendicular, tangent, smart points, or a set
distance along an edge.

Turn the main snaps on and off with the **Snap** buttons on the View bar (Grid, Object,
Intersect, Smart). The **Snapping** palette (**Window ▸ Palettes**) has every option,
including which object points snap.

Hold `` ` `` to draw without snapping for a moment.

## Selecting and moving

- **X** is the Selection tool; press it again to deselect everything.
- Click to select, Shift-click to add, drag a marquee around several objects.
- Drag an object to move it, or its handles to reshape it.
- Arrow keys pan the view, **⇧** arrows nudge the selection one pixel, **⇧⌘** arrows
  move it one grid step.
- **⌘M** moves by typed distances. **⌘D** duplicates.

**Edit ▸ Select Similar** and **Custom Selection** pick objects by type, class, layer or
data. **R** repeats the last editing command.

## Editing tools

Offset, Trim, Split, Fillet, Chamfer, Connect/Combine, Rotate, Mirror, Move by Points,
Reshape, and the Eyedropper to copy attributes from one object to another.

The **Modify** menu groups (⌘G, ⌘U), sends forward and back (⌘F, ⌘B), rotates and flips,
aligns and distributes, duplicates in an array, joins walls, and adds, clips or
intersects surfaces.

## Attributes

The **Attributes** palette sets pen and fill colour, opacity, line weight, line style
and end markers. Fills can be solid, a hatch or a gradient. Objects can take their
attributes from their class instead, so changing the class restyles everything in it.

## Text

The Text tool (`1`) types on the drawing. The **Text** menu sets the font, size, style
(plain, bold, italic, underline) and alignment of the selected text, and text styles are
resources you can reuse.

## Dimensions and notes

The Dims/Notes tool set has linear, chain, baseline, angular, radial, diameter, ordinate
and arc-length dimensions, plus callouts, revision clouds, grid lines, north arrows,
scale bars, drawing labels and section lines.

Dimensions follow the layer scale and print at a fixed size on paper.

## Symbols

A symbol is a drawing you reuse: edit the definition and every copy changes.

- Select some objects and choose **Create from Selection…** in the Resource Manager.
- Place symbols with the Symbol Insertion tool (`⌥0`), from the Resource Manager, or by
  dragging from the Resource Browser.
- Double-click a symbol to edit it in place.

## Data

- **Record formats** attach your own fields to objects.
- **Data tags** show any field next to an object.
- **Worksheets** list and count objects, with formulas, and can be placed on a sheet.

## Copy and paste

Cut, Copy, Paste and **Paste in Place** (⌥⌘V) work within and between drawings. Pasting
into another file brings along the classes, symbols and other resources the objects use.

## Undo

**⌘Z** undoes and **⌘Y** (or ⇧⌘Z) redoes. The number of steps kept is set in
**VectorCraft ▸ Preferences ▸ Session**.
