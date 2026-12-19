# Viewports

[← Guide](README.md)

A viewport is a window onto the design layers. On a sheet it shows the drawing at a
chosen scale, with its own layers, class visibility, crop and notes, so one model gives
you the plot, the section and the rigging plan.

## Create a viewport

1. Make a design layer active and set up the view: the layers you want visible, and the
   3D view if you want one.
2. Choose **View ▸ Create Viewport…** (or **Create Viewport…** in **Navigation ▸ Sheet
   Layers**).
3. Leave **Sheet Layer Viewport** chosen and fill in:

   | Field | |
   |---|---|
   | Sheet layer | An existing sheet, or **New sheet layer…** (then **Sheet number**, **Sheet name** and **Paper**, with **Landscape**). |
   | Drawing title | Printed under the viewport with its scale. Empty: no label. |
   | Scale 1: | The viewport's scale. Starts at the active layer's. |
   | From view | Only when the drawing has saved views: **The drawing as it is**, or a saved view whose layers, classes, Data Visualization and 3D view the viewport takes. |

4. Click **Create**.

The viewport shows every visible design layer, framed to the drawing's extents, and fits
inside the space the title block leaves. VectorCraft switches to the sheet and selects it.
If you were in a 3D view, the viewport shows the same view.

## Design layer viewports

Choose **Design Layer Viewport (DLVP)** at the top of the Create Viewport dialog to place a
1:1 viewport on a design layer instead:

- **Create on layer**: an existing design layer, or **New design layer…**.
- **Source layers**: tick the layers it shows.
- **Title (optional)**.

A design layer viewport can be moved, rotated, cropped and given its own class overrides,
like a sheet viewport. Use it to show one layer's content again elsewhere in the model.

## Edit a viewport

Select the viewport (click its frame) and use **Object Info**:

![A viewport selected, with its Object Info](../images/viewports-oip.png)

| Field | What it does |
|---|---|
| Drawing title | The label under the viewport. |
| Scale 1: | The scale. |
| X, Y, Width, Height | Where the frame sits on the sheet, and its size. |
| View centre X, Y | The model point at the centre of the frame. |
| Border | Draws the frame. |
| View | **Top/Plan** or a standard 3D view. A 3D view adds **Projection**, **Rendering** (with **Sketch style** for Sketch) and **Light beams**. |
| Data Visualization | A visualization used only in this viewport, or None. **Key** prints its colour key in the viewport's top-left corner. |
| Layers | **All visible design layers**, or untick it and tick the layers to show. |
| View rotation | Turns the drawing inside the frame about its centre. |
| Line weight scale | Multiplies every line weight inside the viewport. |
| Crop | Rectangle, or the shape it is cropped to (with **Remove**). |
| Annotations | How many, and **Edit Annotations**. |
| Classes | Class visibility and overrides for this viewport. |
| Layer overrides | Graphic overrides per design layer. |
| Go to Design Layer | Shows the drawing behind the viewport (or double-click the viewport). |

You can also drag the frame's corner handles: the frame resizes and the drawing stays put,
so this crops without moving it.

**Navigation ▸ Viewports** lists every viewport with its sheet and scale; click one to go
to its sheet and select it. **Tools ▸ Organization… ▸ Viewports** renames and deletes them.

## Class visibility and overrides

Open **Classes** in Object Info ("As in the drawing" until you change something). It is
the class tree with three cells per class: visible, invisible and gray.

- Click a cell to set that class for this viewport only. On a branch it sets every class
  in it.
- Click **…** beside a class for graphic overrides in this viewport: **Pen**, **Fill**,
  **Opacity** and **Line Weight**. Tick one to override it.
- Overridden classes show in bold, with **Reset**. **Reset All** clears every class
  override.

Classes hidden in the drawing can show in a viewport, and the other way round.

**Layer overrides** works the same way for each design layer the viewport shows: **…**
for pen, fill, opacity and line weight, **Reset** to clear.

3D viewports take the class visibility and the class and layer overrides too.

## Crop a viewport

1. On the same sheet, draw a closed shape over the viewport: a rectangle, circle, oval,
   polygon or other closed shape.
2. Select the viewport and the shape together.
3. In Object Info click **Crop Viewport to Shape**.

The drawing is cut to the shape (fills too), the border follows it, and the shape becomes
the crop. **Remove** beside **Crop** goes back to the rectangle.

To reshape the crop, select the viewport and drag its crop handles:

- A rectangle's or polygon's corners move one at a time (a rectangle becomes a polygon).
- With the **Reshape** tool, **Add Vertex** adds a corner on a crop's edge and **Delete
  Vertex** removes one (a triangle is the least).
- A circle's handles set its radius, an oval's its half-width and half-height, and a
  rounded rectangle's corners resize it about the opposite corner.

Each change is one undo step. Resizing the frame stretches the crop with it.

## Annotations

Notes and dimensions that belong to a viewport are drawn in paper millimetres and move
with it.

1. Select the viewport and click **Edit Annotations** in Object Info.
2. The rest of the sheet greys out. Draw notes, dimensions and other 2D objects.
3. Click **Exit Annotations** (top right of the drawing) or press `Esc`.

The whole edit is one undo step.

## Detail, section and other viewports

All on the **View** menu, from a design layer:

| Command | Needs | Makes |
|---|---|---|
| Create Detail Viewport | One closed shape selected round the detail | The Create Viewport dialog framed on the shape, at a larger standard scale (a fifth of the layer's), titled "Detail n". |
| Create Section Viewport | A section line (or a plain line) selected | A section through the model along the line, looking the way the line points. From a section line, the viewport turns with the line and the line takes the sheet number. |
| Create Horizontal Section Viewport | Something in 3D | The plan seen from above with everything more than 1.2 m above the active layer cut away. |
| Create Multiple Viewports | Something on the design layers | A new A3 sheet with Top/Plan, Front, Right and Right Isometric viewports, two by two, at standard scales. |

Draw section lines with the Section Line tool: see
[Dimensions and notes](dimensions-notes.md).

![A section line and its viewport](../images/viewports-section.png)

![Create Multiple Viewports](../images/viewports-multiple.png)

## Update viewports

Viewports redraw as the model changes. **View ▸ Update Selected Viewports** and **View ▸
Update All Viewports** also turn section and elevation viewports to what their markers
show now, if you moved or turned the markers.

## Data tags through viewports

On a sheet, the Data Tag tool tags an object where a viewport shows it: the leader
follows the object through the viewport, and the tag goes if the object or the viewport
does. See [Data tags](data-tags.md).

## Limits

- The Create Viewport dialog has no layer or class choices of its own; set them in Object
  Info afterwards, or pick a saved view under **From view**.
- Detail, section, horizontal section and multiple viewports have no settings dialog
  (the horizontal section's cut height is fixed at 1.2 m above the layer).
- Viewport border styles and drawing label styles can't be chosen.

## See also

- [Sheets and printing](sheets.md)
- [Saved views](saved-views.md)
- [Data visualization](data-visualization.md)
- [3D](3d.md)
