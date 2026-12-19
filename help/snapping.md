# Snapping

[← Guide](README.md)

Snapping pulls the cursor onto exact points (the end of a line, the centre of a circle,
the grid) so what you draw meets what is already there. This page covers every snap,
where to turn each one on and off, and how to suspend snapping for a moment.

## What the cursor snaps to

While you draw, move or reshape, the cursor jumps to the nearest point it finds inside
the snap box and shows a small label saying what it found.

| Label | Where it snaps | Turned on by |
| --- | --- | --- |
| Endpoint | The ends of lines, arcs and dimensions | Snap to Object (End points) |
| Midpoint | The middle of each straight edge and of arcs | Snap to Object (Midpoints) |
| Center | The centre of circles, arcs, ovals and rectangles (rounded too) | Snap to Object (Centres) |
| Quadrant | The top, bottom, left and right points of circles and ovals | Snap to Object (Quadrant points) |
| Vertex | Corners of rectangles, every point of polygons and polylines, and loci | Snap to Object (Vertices) |
| Insertion Point | Where a symbol, lighting device, plug-in object, camera or text is placed | Snap to Object (Insertion points) |
| Intersection | Where two edges cross | Snap to Intersection |
| Perpendicular | The foot of a square line from your last click onto an edge | Snap Perpendicular |
| Tangent | Where a line from your last click touches a circle or arc | Snap Tangent |
| Division Point | Equal divisions along an edge (quarter points by default) | Snap to Distance |
| Distance | A set distance along an edge from each end | Snap to Distance |
| Align Horizontal / Align Vertical | Level with, or plumb with, an acquired smart point | Smart Points |
| Extension | On the line carried on past an acquired line or arc end | Smart Points |
| Smart Point | Where two smart-point guides cross | Smart Points |
| Grid | The drawing grid | Snap to Grid |

When several snaps are in reach, points on objects (including perpendicular, tangent,
division and distance points) win, the nearest first. Intersections come next, then the
smart-point guides, and the grid last.

The snap box is set in **VectorCraft ▸ Preferences ▸ Interactive** (Snap box size, 4 to
40 pixels; it works best a little larger than the selection box).

## The View bar's Snapping group

The **Snapping** group on the View bar has a button for each main snap. A highlighted
button is on.

| Button | What it does |
| --- | --- |
| Snap to Grid | Snaps to the grid. When the grid is large on screen the cursor snaps to tenths of it. |
| Snap to Object | Snaps to points on objects (which points: see the Snapping palette). |
| Snap to Intersection | Snaps where edges cross. |
| Snap to Distance | Snaps to division and distance points along edges. Off until you first turn it on. |
| Smart Points | Acquires points the cursor rests on and snaps along their guides. |
| Snap Perpendicular | Snaps square onto edges from the last click. |
| Snap Tangent | Snaps onto circles and arcs where a line from the last click touches them. |
| **Suspend** | Turns all snapping off until you click it again. |
| **Settings** | A menu with the smart-point, perpendicular, tangent and distance settings, Release Acquired Points, Snapping Palette… and the Shift angle step. |

The snap buttons have no single-key shortcuts by default (`R` is
Repeat Last Command). You can give them keys in **Tools ▸ Workspaces ▸ Edit Current
Workspace…**, where they are listed under Other Commands. See
[Workspaces](workspaces.md).

![The Snapping palette beside the drawing](../images/snapping-palette.png)

## The Snapping palette

Choose **Window ▸ Palettes ▸ Snapping Palette** (or **Settings ▸ Snapping Palette…** on
the View bar) to see every snap and its settings in one place. Like the other palettes
it can float or dock (see [Palettes](palettes.md)).

- **Snap to Grid** and **Snap to Object**. Under Snap to Object, choose which kinds of
  point snap: End points, Midpoints, Quadrant points, Vertices, Centres and Insertion
  points.
- **Snap to Intersection**.
- **Smart Points and Extension Lines**.
- **Snap Perpendicular** and **Snap Tangent**.
- **Snap to Distance**, with **Divide edges into** (2 to 32 parts; 4 gives quarter
  points) and **Distance from ends** (a length in the drawing's units).
- **Shift constrains angles to steps of** (1° to 90°, 15° to start with).
- **Acquired points**: how many smart points are held, and **Release** to let them go.

Hold `` ` `` to snap to nothing for a moment.

## Smart points and guides

Smart points help you line things up with points you are not touching.

1. Make sure **Smart Points** is on.
2. Rest the cursor on an object point (an end, a midpoint, a centre, a vertex, an
   intersection or a distance point) for a quarter of a second. A small red cross marks
   it: the point is acquired.
3. Move away. When the cursor comes level with the point, plumb with it, or on the line
   carried on past a line's or arc's end, it snaps onto a red dashed guide.
4. Where two guides cross (level with one point and plumb with another, say) the cursor
   snaps to the crossing, labelled Smart Point.

Up to three points stay acquired; resting on a fourth lets the oldest go. They are also
released when you pick another tool, or with **Release Acquired Points** in the View
bar's Settings menu.

With Shift held, the cursor stays on the constrained angle and snaps only where that line
crosses a guide.

## Perpendicular and tangent

These snaps work from the last point you clicked:

- **Perpendicular**: move near an edge and the cursor snaps to the point where a line
  from your last click meets it square.
- **Tangent**: move near a circle or arc and the cursor snaps to the point where a line
  from your last click just touches it.
- If your last click is itself on a circle, arc or edge, dashed guides show the tangent
  and the square line from it, and the cursor snaps along them.
- With the Line tool, a line that starts on one circle or arc and ends on another becomes
  the line touching both (the common tangent nearest your clicks). Turn Snap Tangent off
  to keep the line where you clicked.

## Snap to distance

Turn on **Snap to Distance** to snap at equal divisions of an edge and at a set distance
from each of its ends. Set both in the View bar's **Settings** menu or the Snapping
palette. The middle of an edge still snaps as a Midpoint.

## Suspend snapping

- Hold `` ` `` (the key left of `1`) while you move or click to place a point without
  snapping. Let go and snapping comes back.
- Click **Suspend** on the View bar to keep snapping off until you click it again.

Shift still constrains the angle while snapping is suspended.

## Which objects snap

Objects on the active layer always snap. Objects on other design layers snap when
**View ▸ Layer Options** is Gray/Snap Others, Show/Snap Others or Show/Snap/Modify Others.
Likewise, objects in other classes snap when **View ▸ Class Options** is one of the
"Snap" options. See [Layers and classes](layers-classes.md).

## Settings are remembered

Which snaps are on, the object points, the distance settings and the Shift angle step
are kept in your preferences when you change them, and come back the next time you open
VectorCraft. Acquired smart points are not kept.

## Limits

- In 3D views the drawing tools put points on the working plane under the cursor without
  snapping. See [Working planes](working-planes.md).
- There is no snap to the edge of an object at any point along it (only to the points
  listed above).
- Smart-point guides run level and plumb with the drawing, not with the screen, when the
  plan is rotated (see [Plan rotation](plan-rotation.md)).

## See also

- [Drawing and editing](drawing.md)
- [The data bar](data-bar.md): typing exact lengths and angles
- [Preferences](preferences.md)
