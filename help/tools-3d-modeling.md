# 3D Modeling tools

[← Guide](README.md)

The **3D Modeling** tool set draws 3D primitives and NURBS curves straight into the drawing. Open it from the set switcher at the bottom of the **Tool Sets** palette. For extrudes, sweeps, lofts, solid booleans and the rest of the modelling commands, see [Modelling](modelling.md) and the **Model** menu.

These tools draw in Top/Plan (Push/Pull works in a 3D view): in a 3D view the Tool bar says the tool works in Top/Plan. None has a default key; give them one in the Workspace Editor (see [Workspaces](workspaces.md)). As everywhere, `U` `I` `O` `P` `[` `]` step the Tool bar's mode groups, and the button at the right of the Tool bar opens the tool's preferences.

## Sphere

Click the centre, then click to set the radius. The sphere is centred on the layer's plane, so half of it is below. No modes or preferences.

## Hemisphere

Click the centre of the base, then click to set the radius. The dome stands on the layer's plane. No modes or preferences.

## Cone

![Cone Tool Preferences](../images/tools-3d-modeling-cone-prefs.png)

Click the centre of the base, then click to set the radius. No mode groups. Preferences: **Height** of the cone.

## NURBS Curve

A smooth 3D curve. Click the first point, then each point after it; double-click or press `Enter` to finish. Give the points heights afterwards in the **Object Info** palette.

| Group | Modes |
|---|---|
| 1 | Through points (the curve passes through each click) · Control points (each click pulls the curve towards it) |

Preferences: **Degree** (1–5).

The curve can be the path for **Model ▸ Extrude Along Path**. See [Modelling](modelling.md).

## Push/Pull

Works in a 3D view. Move the pointer over a solid and a face lights up; press on it and drag along the face's normal to pull it out or push it in, then release. The whole drag is one undo step, and `Esc` while dragging cancels it. The mode bar's **Round to** sets the step the distance snaps to (0 leaves it free); the status line shows the distance.

- On an **extrusion** (a box is one) the top or bottom face changes its depth, and a side face moves that wall, meeting its neighbours at their angle. A push that would go right through leaves a thin sheet (the top or bottom) or is refused (a side).
- On any **other planar face** (a tapered extrude, a loft, a sweep, a combined solid, a mesh) pulling adds a prism standing on that face's piece and pushing cuts one away, as one combined solid.
- A single **3D polygon** is extruded into a closed solid.

Turn the view so the face's normal shows on screen; a face seen straight on cannot be dragged.

## 3D Locus

A reference point in 3D that snaps but never prints. In a **3D view** click a surface to put it there, or near a corner of a solid to put it on that corner; where nothing is under the pointer it goes on the working plane. In plan the click places it at the **Height** in the mode bar. It draws as a locus mark in plan and as three short axes in 3D; Object Info gives its X, Y and Z.

A 3D locus is a snap point. In plan the pointer snaps to it at its X and Y (as a vertex point). In a **3D view**, a drawing tool's pointer snaps to a locus when it is within the snap box of the locus *as it appears on screen*; an orange ring marks it, and the point is placed at the locus's position on the working plane (so a locus floating above the plane lands on the plane directly beneath it, measured square to the plane). It follows the usual rules: the **Objects** snap and the vertex point type must be on, **Suspend** or the `` ` `` key holds it off, and a locus on a layer that does not take snaps is ignored.

## Extract

Works in a 3D view. Click a face of a solid to copy something out of it; the solid is left as it is, and the copy sits exactly on it (move it away to see it). One undo step. The mode bar chooses what comes out:

- **Face Polygon**: the whole flat face as a single 3D polygon, however the solid's mesh splits it. A face with holes gives its outer loop.
- **Edge Line**: the edge of that face nearest the click, as a straight 3D line (it lights up as you move).
- **Face Outline**: the face's outline as a closed 3D polyline.

It works on solids (extrusions, sweeps, lofts, combined solids, meshes). The copy goes on the same layer as the solid.

## Limits

- The tools make a sphere, hemisphere or cone only. There are no Box, Cylinder or Torus tools in this set; extrude a rectangle or circle (**Model ▸ Extrude…**) instead.

## See also

[Modelling](modelling.md) · [3D](3d.md) · [Working planes](working-planes.md) · [Basic tools](tools-basic.md)
