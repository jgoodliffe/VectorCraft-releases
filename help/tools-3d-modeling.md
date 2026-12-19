# 3D Modeling tools

[← Guide](README.md)

The **3D Modeling** tool set draws 3D primitives and NURBS curves straight into the drawing. Open it from the set switcher at the bottom of the **Tool Sets** palette. For extrudes, sweeps, lofts, solid booleans and the rest of the modelling commands, see [Modelling](modelling.md) and the **Model** menu.

These tools draw in Top/Plan: in a 3D view the Tool bar says the tool works in Top/Plan. None has a default key; give them one in the Workspace Editor (see [Workspaces](workspaces.md)). As everywhere, `U` `I` `O` `P` `[` `]` step the Tool bar's mode groups, and the button at the right of the Tool bar opens the tool's preferences.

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

## Limits

- The tools make a sphere, hemisphere or cone only. There are no Box, Cylinder or Torus tools in this set; extrude a rectangle or circle (**Model ▸ Extrude…**) instead.

## See also

[Modelling](modelling.md) · [3D](3d.md) · [Working planes](working-planes.md) · [Basic tools](tools-basic.md)
