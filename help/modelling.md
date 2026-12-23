# Modelling

[← Guide](README.md)

Lighting devices, trusses, decks and walls already have height. When you need other 3D
shapes (a set piece, a riser, a canopy, a scenic arch) you make them from 2D shapes with
the **Model** menu, or draw them with the **3D Modeling** tools.

Solids stay editable: an extrusion keeps its profile and height, a fillet keeps its
radius, a boolean keeps its parts. Change them in Object Info, and take an operation off
again with **Modify ▸ Ungroup** (⌘U).

![A filleted box, a chamfered box and an open shell](../images/modelling-solid-edits.png)

![The Model menu](../images/modelling-menu.png)

## Work in 3D while you model

You draw profiles in Top/Plan, but it helps to see the result. Split the window with
**View ▸ Multiple View Panes ▸ Two Panes Side by Side** and keep one pane in Top/Plan and
the other in an isometric view ([3D views](3d.md)).

## Make solids from 2D shapes

### Extrude a shape

1. Select one or more closed shapes: rectangles, circles, ovals, polygons, closed
   polylines.
2. Choose **Model ▸ Extrude…** (⌘E).
3. In **Create Extrude**, type the **Extrusion** height and click **OK**.

Each shape becomes a solid standing on the layer, its height upwards. The height you
type is remembered for next time. In Object Info, change **Height** or **Base Z** (how
far above the layer it starts).

### Multiple Extrude…

**Model ▸ Multiple Extrude…** makes one solid that runs from one shape to the next, for
a plinth that steps in or a tapering column.

1. Select two or more closed shapes. Their stacking order (back to front) sets the order
   from bottom to top.
2. Choose **Model ▸ Multiple Extrude…**, type how far apart the shapes are, and click
   **OK**.

The shapes are replaced by the solid.

### Extrude Along Path

Select one closed shape (the profile) and one open path (a line, arc, polyline or NURBS
curve), then choose **Model ▸ Extrude Along Path**. The profile is swept along the path.
With a NURBS curve that rises and falls, the sweep follows it through 3D, which is how
you make a handrail or a curved pipe.

### Tapered Extrude

**Model ▸ Tapered Extrude** extrudes the selected closed shapes to the last extrusion
height, narrowing at 10°. Change **Height** and **Taper Angle** (−75° to 75°; negative
widens) in Object Info.

### Sweep

**Model ▸ Sweep** (⌥⌘W) turns a closed shape round an axis, for a column, a vase or a
round platform. The shape is a cross-section: its left edge is the axis and its bottom
edge the base. The solid stands where the shape's bottom-left corner was. It sweeps a
full 360° in 32 segments; change **Sweep angle**, **Start angle** and **Segments** in
Object Info.

## Combine solids

Select two or more solids, then choose:

| Command | Key | Result |
|---|---|---|
| **Model ▸ Add Solids** | ⌥⌘A | One solid made of all of them |
| **Model ▸ Subtract Solids** | ⌥⌘S | The back-most solid (the one drawn first), with the others cut out of it |
| **Model ▸ Intersect Solids** | ⌥⌘I | Only the part they all share |

The result keeps its parts. Object Info shows how many it is **Made from**, and the
**Operation** pop-up switches between addition, subtraction and intersection afterwards.
**Modify ▸ Ungroup** splits it back into its parts.

### Section Solids

**Model ▸ Section Solids** cuts the selected solids with a level plane, halfway up the
first one. In Object Info, set **Cut Plane Z** and **Keep Side** (**Below** or
**Above**). Ungroup puts the whole solid back.

## 3D Power Pack

### Loft

Select two or more closed shapes (or extrusions), then choose **Model ▸ 3D Power Pack ▸
Loft**. A smooth solid runs through them. Plain shapes are stacked one above the other,
spaced by the last extrusion height (at least 500 mm); extrusions stay at their own
heights. Object Info lists each **Section Z** to adjust.

### NURBS Surface from Sections

Select two or more lines, arcs or polylines (in the order you drew them), or a loft, and
choose **Model ▸ 3D Power Pack ▸ NURBS Surface from Sections**. You get a smooth surface
through them, the sections spaced in height as for a loft. Use it for canopies, sails and
curved soffits.

![A NURBS canopy through three sections](../images/modelling-nurbs.png)

### Trim NURBS Surface

Select a NURBS surface and a closed shape over it, then choose one of:

- **Model ▸ 3D Power Pack ▸ Trim NURBS Surface: Keep Inside Shape**
- **Model ▸ 3D Power Pack ▸ Trim NURBS Surface: Cut Away Inside Shape**

The shape is projected straight down onto the surface. It stays in the drawing, so you
can trim again. Object Info shows how many trim outlines the surface has.

### Shell Solid

**Model ▸ 3D Power Pack ▸ Shell Solid** hollows the selected solids to a 25 mm wall, open
at the top. In Object Info set **Wall Thickness**, and **Open Face**: **None (closed)**,
**Top**, **Bottom**, **Front**, **Back**, **Left** or **Right** (the outermost face
looking that way is removed).

### Fillet Edges and Chamfer Edges

**Model ▸ 3D Power Pack ▸ Fillet Edges** rounds every edge of the selected solids to a
25 mm radius; **Chamfer Edges** bevels them by 25 mm. In Object Info:

- **Radius** (or **Distance** for a chamfer)
- **Kind**: **Fillet** or **Chamfer**
- **Edges**: **All edges**, **Top edges**, **Bottom edges**, **Upright edges** or
  **Picked edges**

Where three filleted edges meet, the corner is rounded as a ball.

#### Pick the edges yourself

1. Set **Edges** to **Picked edges**. Object Info lists the solid's sharp edges by
   length, direction (upright, along X, along Y, slanting) and height.
2. Tick the edges to round. Pointing at one in the list lights it up in orange in the
   3D view.
3. Or click **Pick in 3D View** and click edges in a 3D view: the edge under the pointer
   lights up, a click rounds it (green), a second click leaves it sharp again. Each click
   is one undo step. Press `Esc` or click **Done Picking** to finish.

## Other Model menu commands

### Create Surface Array…

Copies objects over a surface on a grid, for seats on a floor or lights over a ceiling
shape.

1. Select the closed shape that is the surface, and the objects to copy. The largest
   closed shape in the selection is taken as the surface.
2. Choose **Model ▸ Create Surface Array…**, set **Columns** and **Rows**, and click
   **OK**.

A copy goes on every grid point that falls inside the shape.

### Create Contours…

Slices each selected solid at a regular height and draws the line where each cut meets
the surface, like the contour lines on a map: for a stage set piece, a hill or a dome,
the cut lines a shop cuts it from.

1. Select one or more solids.
2. Choose **Model ▸ Create Contours…**, set **Every** (the height between cuts) and choose
   **3D polylines at their height** or **Flat 2D polylines**, and click **OK**.

A cut is made at each multiple of the interval strictly between the solid's bottom and top,
so a 1 m box cut every 250 mm gets three. A solid with a hole through it gives a line round
the hole too. Each line is a closed polyline on the solid's own layer, named for its height
(for example *Contour 500 mm*); the whole command is one undo step. At most 500 cuts are
made at once.

### Project to 2D…

Draws the outline of the selected solids as seen from the **Top**, **Bottom**, **Front**,
**Back**, **Left** or **Right**, as closed 2D polylines: a plan, or an elevation to dimension
and print. Everything seen from that side is joined into one outline, with any hole as a
ring of its own. With **Draw it beside the model** ticked (the default) the drawing is set to
the right of the solids' plan, 1 m clear of it and level with its bottom edge; without it,
a Top view lies exactly on the model, and the other views are drawn with the view's right
and up as x and y. It is one undo step. This draws the silhouette, not the inner edges.

### Create Subdivision Primitive…

**Model ▸ Create Subdivision Primitive…** makes a smooth **Cube**, **Sphere**,
**Cylinder** or **Torus**, a **Size** across, at a **Subdivision level** from 1 to 5. A
higher level is smoother; the cube's edges round more. It is placed at the centre of the
selection, or the centre of the view with nothing selected.

![Create Subdivision Primitive dialog](../images/modelling-subdivision.png)

### Create Image Prop…

Select an imported image and choose **Model ▸ Create Image Prop…**. The picture stands
upright on its bottom edge as a flat panel, with the image as its material. Use it for
cut-out scenery, people or trees.

### Create Animation…

Makes a camera path that circles the model. See [walkthroughs](walkthroughs.md).

### Engineering Properties… and Volumetric Properties…

- **Model ▸ Engineering Properties…** opens a window listing, for each selected closed
  plan shape: **Area**, **Perimeter**, **Centroid**, and the second moments of area
  **Ix** and **Iy** (mm⁴) about its centroid.
- **Model ▸ Volumetric Properties…** lists each selected solid's **Volume**, **Surface**
  area, **Centroid** (X, Y, Z) and **Weight**, from a **Density** you type (1000 kg/m³ to
  start; steel is about 7850, aluminium 2700, plywood about 600).

Both windows follow the selection while they are open. Object Info also shows a solid's
**Volume** and **Top Z**.

## 3D Modeling tools

The **3D Modeling** tool set has four tools. See [3D Modeling tools](tools-3d-modeling.md)
for the full reference.

| Tool | How to use it |
|---|---|
| **Sphere** | Click the centre, then click to set the radius. The sphere is centred on the layer's plane. |
| **Hemisphere** | Click the centre of its base, then the radius. |
| **Cone** | Click the centre of its base, then the radius. Set **Height** on the Tool bar first. |
| **NURBS Curve** | Click points; double-click or press `Enter` to finish. |

Spheres, hemispheres and cones keep their **Radius** (and a cone its **Height**) in
Object Info.

## NURBS curves

A NURBS curve is a smooth curve through 3D. On the Tool bar, choose **Through points**
(the curve passes through each click) or **Control points** (it is pulled towards them),
and the **Degree** (1 to 5; 1 gives straight segments, 3 a smooth curve).

You draw it flat; then give it heights:

- **Object Info** lists every point's **X**, **Y** and **Z**. Remove a point with ✕
  (a curve keeps at least two), or click **Add Point** to add one beyond the last. It
  also shows the curve's **Length**, and lets you change the degree and point type.
- **In a 3D view**, select the curve with the Selection tool: its points show as small
  squares. Drag one up or down to change its height. Each drag is one undo step.
- **In Top/Plan**, the Reshape tool moves the points across the plan.

Plan views draw the curve flattened; 3D views draw it at its heights.

![A NURBS curve rising through 3D, and a tube swept along it](../images/modelling-curve3d.png)

### NURBS surfaces

A NURBS surface keeps its control points exactly. Object Info shows its **Degree** and
number of **Control Points**, and under **Heights and weights** each point's height and
weight (more weight pulls the surface towards that point; the first 96 points are
listed). In a 3D view, select the surface and drag its control points up and down, as
for a curve.

## Convert shapes

**Modify ▸ Convert** has two commands for 3D work:

- **Convert to 3D Polys** turns a shape's outline into a straight-segment curve in 3D at
  the layer's ground.
- **Convert to NURBS** turns lines and polylines into degree-1 curves, circles and arcs
  into exact curves, and other curves into smooth curves through their outline.

The result is a NURBS curve, so you can then lift its points as above or sweep a profile
along it. See [the Modify menu](modify.md).

## Give a solid a material

Materials decide how a solid looks in Shaded, Shaded with Edges and Lit (Live Preview) views
and in rendered images. To give one:

- Select the objects, open **Object Info ▸ Render** and pick a **3D Material**, or
- In the **Resource Manager**, under **Materials**, click **Apply** beside a material.

The Render tab shows the material's colour, roughness, metallic, opacity, glow and maps,
and **Edit Material…** opens it. Making and editing materials (colour, roughness,
metallic, image textures, normal and roughness maps) is in [rendering](rendering.md).

## Take an operation off again

**Modify ▸ Ungroup** (⌘U) on:

- an added, subtracted or intersected solid gives back its parts;
- a sectioned, shelled, filleted or chamfered solid gives back the solid before it.

An extrusion, sweep or loft does not ungroup back to 2D: use **Edit ▸ Undo**, or change
it in Object Info.

## Limits

- Subdivision primitives come in as fixed meshes: there is no cage to push and pull
  afterwards. Change the size or level by making a new one.
- Tapered Extrude always starts at 10°; change it in Object Info.
- A NURBS surface lists at most 96 control points in Object Info; drag the rest in a 3D
  view.
- NURBS curves in Vectorworks files come in as polylines.
- Solids cannot be dragged or moved in a 3D view; move them in Top/Plan.

## See also

- [3D views](3d.md)
- [Rendering](rendering.md): materials and lit images
- [3D Modeling tools](tools-3d-modeling.md)
- [3D formats](3d-formats.md): import and export OBJ, STL, glTF, FBX, 3DS
- [Working planes](working-planes.md): drawing on a plane in 3D
