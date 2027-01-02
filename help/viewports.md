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
   | Drawing number | Printed before the title, and shown by detail callouts and reference markers that point at the viewport. Empty: the next free number on the sheet. Clear it in Object Info for none. |
   | Scale 1: | The viewport's scale. Starts at the active layer's. |
   | From view | Only when the drawing has saved views: **The drawing as it is**, or a saved view whose layers, classes, Data Visualization and 3D view the viewport takes. |
   | View | **Top/Plan** or a standard 3D view. Starts as the view the drawing is in. A 3D view adds **Projection**, **Rendering** and **Light beams**. A section or elevation keeps its own view, and a detail stays a plan. |
   | Layers | **All visible design layers**, or untick it and tick the ones to show. |
   | Classes | **As in the drawing**, or open it to hide, gray or restyle classes in this viewport only. |

4. Click **Create**. A viewport whose rendering is **Lit** then needs its picture rendered: see
   [Rendered viewports](#rendered-viewports).

The viewport is framed to everything it shows, or to the detail if you made it from one, and fits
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
| Drawing number | Printed before the title, and shown by detail callouts and reference markers linked to this viewport. |
| Scale 1: | The scale. |
| X, Y, Width, Height | Where the frame sits on the sheet, and its size. |
| View centre X, Y | The model point at the centre of the frame. |
| Border | Draws the frame. |
| View | **Top/Plan** or a standard 3D view. A 3D view adds **Projection**, **Rendering** (with **Sketch style** for Sketch) and **Light beams**. **Lit** adds the [rendered picture](#rendered-viewports). |
| Data Visualization | A visualization used only in this viewport, or None. **Key** prints its colour key in the viewport's top-left corner. |
| Layers | **All visible design layers**, or untick it and tick the layers to show. |
| View rotation | Turns the drawing inside the frame about its centre. |
| Line weight scale | Multiplies every line weight inside the viewport. |
| Outlines | On a 3D view drawn in lines. The weight of the line round each object: see [Heavier outlines](#heavier-outlines). |
| Cut edges | On a section or a Clip Cube view drawn in lines. The weight of the line round each face that is cut. |
| Fixtures | On a level 3D view drawn in lines (elevations and sections). **Draw as outlines**: see [Fixtures from the side](#fixtures-from-the-side). |
| Drop shadows | Untick **Show** to leave out the plan [shadows](attributes.md#drop-shadows) of what the viewport shows and of its annotations. |
| Cut faces | On a section or a Clip Cube view. **Fill by class** gives each cut object its own or its class's fill and hatch, or the viewport's class or layer fill where one is set; off, every cut is solid gray. An object with no fill cuts white. Lit viewports keep their rendered picture. |
| Layer colours | **As in the drawing**, **On** or **Off**: whether each [layer's colours](layers-classes.md#layer-colours) show in this viewport. |
| Crop | Rectangle, or the shape it is cropped to (with **Remove**). |
| Annotations | How many, and **Edit Annotations**. |
| Classes | Class visibility and overrides for this viewport. |
| Layer overrides | Graphic overrides per design layer. |
| Go to Design Layer | Shows the drawing behind the viewport (or double-click the viewport). |

You can also drag the frame's corner handles: the frame resizes and the drawing stays put,
so this crops without moving it.

**Navigation ▸ Viewports** lists every viewport with its sheet and scale; click one to go
to its sheet and select it. **Tools ▸ Organization… ▸ Viewports** renames and deletes them.

## Line up viewports

To put the same place in the model on the same place on the paper, select a viewport and choose
another from **Line Up With** in **Object Info**. The other can be on any sheet, so a set of plans
can be flicked through without the drawing jumping.

- Two plans line up both ways. A front view lines up **across** with a plan, and a front and a side
  view line up **up and down**. The list shows only viewports that can line up.
- **Take its frame too** matches the frame as well, and moves the drawing inside it. Off, the whole
  viewport moves.
- At different scales they meet at the middle of the other viewport.
- Perspective views can't line up, nor can viewports turned to different angles.

To mark places on several sheets, draw [guides](modify.md#working-planes-guides-and-drafting-aids)
on one and choose **Modify ▸ Guides ▸ Copy Guides to Other Sheets**.

## Class visibility and overrides

Open **Classes** in Object Info ("As in the drawing" until you change something). It is
the class tree with three cells per class: visible, invisible and gray.

- Click a cell to set that class for this viewport only. On a branch it sets every class
  in it.
- Click **…** beside a class for graphic overrides in this viewport: **Pen**, **Fill**,
  **Opacity**, **Line Weight** and **Line Type**. Tick one to override it; an unticked one
  stays as in the drawing. The sample above them shows how the lines will look.
- Overridden classes show in bold, with **Reset**. **Reset All** clears every class
  override.

Classes hidden in the drawing can show in a viewport, and the other way round.

**Layer overrides** works the same way for each design layer the viewport shows: **…**
for pen, fill, opacity, line weight and line type, **Reset** to clear. Where a class and a
layer both set something, the class wins.

3D viewports take the class visibility and the class and layer overrides too. There a line
type that is made of shapes draws them along each edge separately, so it suits dashes better.

To give other viewports the same settings, click this one with the
[Eyedropper](tools-basic.md#eyedropper), then click the others (**Viewport Overrides** on):
class and layer settings, line weight scale, layer colours and fixture detail go across.

## Fixtures from the side

In a level 3D view drawn in Hidden Line, Dashed Hidden Line, Wireframe or Sketch (front,
back and side elevations and sections), each lighting device is drawn as its silhouette and
main edges. Fins, screws, guard wires and other parts too small to read at the viewport's
scale are left out. A larger scale shows more.

Round lenses and barrels print round. Where a lamp has several lenses, each one shows while
there is paper between it and the next at the viewport's scale. Smaller lenses show as even
dots, or as the area they cover where dots would run together.

Printing, PDF, DXF and DWG match the sheet. Untick **Draw as outlines** to draw every edge of
the body instead.


## Heavier outlines

An elevation, section or other 3D view drawn in lines reads better when the outside of each object is heavier than the
edges within it. Select the viewport and choose a weight for **Outlines**, such as 0.35 mm. For a section, choose a
heavier one for **Cut edges**, such as 0.7 mm.

![The same view with every edge alike, and with 0.35 mm outlines](../images/outline-weights.png)

Gaps within an object, as in a truss or a window in a wall, keep thin lines. A class's or layer's own weight changes the
outline only where it is heavier. On screen, lines stay thin unless **Zoom line thickness** is on; prints and exports
have the weights. DWG live 3D views can't hold them, so such a viewport is exported as lines.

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
| New Plot and Model Sheet… | Something on the design layers | The plot and a 3D view of it, each as large as the paper allows. See below. |

A floor, ground cloth or other filled flat shape shows in a section as a line where the cut
passes through it. A flat shape with no fill shows only its outline beyond the cut.

Draw section lines with the Section Line tool: see
[Dimensions and notes](dimensions-notes.md).

![A section line and its viewport](../images/viewports-section.png)

![Create Multiple Viewports](../images/viewports-multiple.png)

## A plot sheet and a model sheet

**View ▸ New Plot and Model Sheet…** makes a finished sheet from the visible design layers: a
plan of the plot and a 3D view of the same layers.

1. Pick the **Paper**. It starts as the paper your sheets already use.
2. Under **Sheets**, choose **Both on one sheet** or **A sheet for each**.
3. **Model from** is the 3D view on screen if you are in one, otherwise Right Isometric. Pick
   another standard view, its projection and its rendering if you like.
4. **Scales** shows what you will get. Click **OK**.

Each drawing takes the largest usual scale at which all of it fits inside the border and clear
of the title block: 1:50, 1:75, 1:100 and so on, or 1:24, 1:48, 1:96 and so on when the drawing
is in feet or inches. On a shared sheet the plot has at least half the space and its scale comes
first. The status bar says which scales were chosen.

The sheets take the next free numbers and a copy of the title block your other sheets have. If
your sheets have none, neither do these. The new sheet opens with its viewports selected, and
one Undo removes it all.

## Update viewports

Viewports redraw as the model changes. In a big drawing that takes a moment, and you can carry on
meanwhile: a viewport marked **Updating…** still shows what it did before. Prints and exports always
wait for the finished drawing. Work on the sheet itself, such as moving a note, leaves
them as they are drawn, so the sheet of a big rig stays quick. **View ▸ Update Selected
Viewports** and **View ▸ Update All Viewports** draw them all again. They also turn section and
elevation viewports to what their markers show now, if you moved or turned the markers, and
render again any [rendered viewport](#rendered-viewports) whose drawing has changed.

## Rendered viewports

Set a 3D viewport's **Rendering** to **Lit** to show a rendered picture on the sheet, in its
PDF and in print. Until you render it, the viewport shows flat colours.

| Field | What it does |
| --- | --- |
| Lit by | **Stage lighting** uses the rig at its levels and the drawing's own lights. **Even light** is soft light from beside the viewer on white, for showing the set and the equipment on paper. |
| Ambient light, Exposure, Haze, Shadows | As in File ▸ Export ▸ Render. Only for stage lighting. |
| Background | The colour behind the model. |
| Resolution | Pixels per printed inch, from 50 to 600. The longest side stops at 8,000 pixels. |
| Picture | **Render** makes the picture, and **Update** makes it again. You can go on working while it renders, or press **Stop**. The line below says whether it is up to date. |

![A sheet with a viewport in stage light, one in even light and one cropped to an oval](../images/viewports-rendered.png)

The picture is kept in the drawing. It stays as it is when the model changes, and **Picture**
then says so. If you change the view itself, the viewport goes back to flat colours until you
update it. The viewport's own layers, classes and data visualization apply to the picture and
to what lights it.

## Choose a viewport's labels

With a viewport selected, Object Info has:

- **Device labels**: **Each device's own**, **(No Labels)**, or one [label legend](label-legends.md) for every lighting device in this viewport, in plan and in 3D. A device set to no labels stays without.
- **Labels**: **As in the drawing** follows [View ▸ Labels](label-legends.md#show-and-hide-labels). Tick or untick a kind to choose for this viewport alone, such as screens without their names, or data tags shown on one sheet only. Labels placed on the sheet always show.

## Data tags through viewports

On a sheet, the Data Tag tool tags an object where a viewport shows it: the leader
follows the object through the viewport, and the tag goes if the object or the viewport
does. See [Data tags](data-tags.md).

## Limits

- Detail, section, horizontal section and multiple viewports have no settings dialog
  (the horizontal section's cut height is fixed at 1.2 m above the layer).
- Viewport border styles and drawing label styles can't be chosen.

## See also

- [Sheets and printing](sheets.md)
- [Saved views](saved-views.md)
- [Data visualization](data-visualization.md)
- [3D](3d.md)
