# Working planes

[← Guide](README.md)

A working plane is a flat surface in 3D that you draw on: upright across the front of the
stage for a banner, along a wall, or on the face of a set piece. Normally you draw on the
**layer plane**, the floor of the active design layer at its elevation.

![Drawing on the Front of Stage working plane, with the Working Planes window](../images/working-planes-plan.png)

## Where to find it

- The **Tool bar** has the working-plane pop-up at its left end, after the **Auto-Plane**
  button. It lists **Layer Plane**, the planes saved in the drawing, and **Working
  Planes…**. The pop-up shows the plane you are drawing on.
- **Modify ▸ Working Plane ▸** has **Layer Plane**, **Set Working Plane from a Face** and
  **Working Planes…**.
- **Window ▸ Palettes ▸ Working Planes** opens the same **Working Planes** window.
- **Edit ▸ Select Working Plane** and **View ▸ Look at Working Plane** are described
  below.

Sheet layers have no working planes; these commands are greyed there.

## Draw on a plane in Top/Plan

1. Open the **Working Planes** window.
2. Under **New plane**, click **Front** (upright, facing the front: X across, Z up) or
   **Right Side** (upright, facing right: Y across, Z up). To stand a plane along a line
   or wall, select it on the layer plane first and click **Along Selection**.
3. VectorCraft switches to Top/Plan seen square-on to the plane and zooms to fit. The
   rest of the model is drawn in grey behind, and "Working plane:" with the plane's name
   shows at the top left of the drawing.
4. Draw with the usual tools. Snapping and the data bar work as on the layer plane.
5. To move the plane, change its **Origin X**, **Origin Y**, **Origin Z**, **Rotation**
   and **Tilt** in the window.
6. To keep it, type a name and click **Save Plane**. Saved planes are kept in the drawing
   and listed in the window and the Tool bar pop-up. Saving with a name already used
   replaces that plane.

Click a saved plane's name to draw on it again, or **Delete** to remove it (one undo step).
Choose **Layer Plane** (in the window, the pop-up or **Modify ▸ Working Plane ▸ Layer
Plane**) to go back to drawing on the layer.

Choosing a plane clears the selection and stops any drawing under way.

## Draw on a plane in a 3D view

In a 3D view the 2D tools draw straight onto the active working plane (or the layer plane
if none is set), with a blue grid showing where it is:

| Tools that draw on the plane in 3D |
| --- |
| Line, Rectangle, Rounded Rectangle, Circle, Oval, Arc, Polyline, Polygon, 2D Locus |

Click the points as in plan; a preview of the shape follows the cursor on the plane.

![A banner on an upright working plane seen in a 3D view](../images/working-planes-3d.png)

## Set a plane from a face

1. Turn to a 3D view (see [3D views](3d.md)).
2. Choose **Modify ▸ Working Plane ▸ Set Working Plane from a Face** or **Edit ▸ Select
   Working Plane** (or click **Pick Face in 3D** in the Working Planes window).
3. Move over the model: a grid previews the plane on the face under the cursor.
4. Click a face of a wall, deck or solid. The working plane lies on it, and you stay in
   the 3D view to draw on it.

Press `Esc` to stop without picking a face.

**Square to View** in the Working Planes window (3D views only) makes a plane facing you,
square to the current view.

## Auto-Plane

Turn on **Auto-Plane** on the Tool bar (it works in 3D views). Then, with one of the tools
in the table above, pressing on a face to start drawing first puts the working plane on
that face, so the shape is drawn on the surface you clicked.

## Look at the working plane

**View ▸ Look at Working Plane** turns the 3D view to look square at the active plane.
On the layer plane it goes to Top/Plan. In the Working Planes window, **Look at Plane**
does the same in a 3D view.

## What goes on a plane

Flat objects take the active working plane: 2D shapes, groups, images, dimensions,
annotations and symbols. Walls, lighting devices, rigging and other objects with a
height of their own always stand on the layer.

## Lay objects flat again

Select objects drawn on a turned working plane and choose **Modify ▸ Unrotate 3D
Objects**. They are laid back flat on the layer plane, as one undo step. To raise or
lower objects without turning them, use **Modify ▸ Move ▸ Move 3D…** (see
[The Modify menu](modify.md)).

## Limits

- In 3D views the cursor does not snap; it goes where it meets the plane. Use Top/Plan
  square to the plane for snapped, measured drawing.
- Only the tools listed above draw in 3D views; the others work on a plane from Top/Plan.

## See also

- [3D views](3d.md)
- [Modelling](modelling.md): extrudes and solids
- [Drawing and editing](drawing.md)
