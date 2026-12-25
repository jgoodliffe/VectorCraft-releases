# Attributes

[← Guide](README.md)

Attributes are how an object is drawn: its pen colour, fill, line weight, line style and
line-end markers. This page covers the **Attributes** palette, attributes taken from a
class, and the commands that copy attributes from one object to another.

## Open the Attributes palette

Choose **Modify ▸ Attributes ▸ Attributes**. In
**Object Info**, a selected shape also shows a one-line summary (pen and fill swatches,
weight and style); click **Edit in Attributes palette** to open the palette.

The palette works on what is selected:

- **With objects selected** it shows and changes their attributes. The top line says
  "Selected object" or how many are selected.
- **With nothing selected** it sets the attributes new shapes are drawn with (see
  [Set the attributes for new shapes](#set-the-attributes-for-new-shapes)).

Viewports, title blocks and pictures have no attributes of their own and are ignored.

![The Attributes palette with a line selected](../images/attributes-selection.png)

## The fields

| Field | What it does |
|---|---|
| **Pen** | The colour of lines and outlines. Click the swatch to pick a colour. |
| **Pen Opacity** | 0–100 %; 100 % is opaque. |
| **Fill** | **None**, **Solid**, **Hatch**, **Gradient**, **Image** or **Tile**. With Solid, a colour swatch sits beside it. The other kinds need at least one resource of that kind in the file; until then they are greyed out. See [Fills](fills.md). |
| **Fill Opacity** | 0–100 %. Shown whenever there is a fill, including hatches and gradients. |
| **Line Weight** | 0.05–2 mm, as printed. The **▾** beside it lists the drawing's standard thicknesses. |
| **Line Style** | **Solid**, **Dashed**, **Dotted** or **Dash-Dot**, then the file's own line types. See [Line types](line-types.md). |
| **3D Material** | Shown only when the file has materials. The material the object shows in rendered 3D views. |
| **Start Marker**, **End Marker** | Under **Markers**, for lines, arcs and open polylines only. **Marker Size** appears once either end has one. |

With a hatch, gradient, image or tile fill, extra rows appear for choosing which one and
where it sits; they are described in [Fills](fills.md#place-a-fill-on-an-object).

New files start with black pen, white solid fill, 0.18 mm and solid lines.

### Change several objects at once

Select the objects and change one field. Only that field changes on each object; their
other attributes stay as they were, even if they differ. The palette shows the first
object's values.

## Attributes by class

Every object either takes its attributes from its class or has its own:

- Tick **By class** at the top of the palette to make the selected objects follow their
  class. Change the class's attributes and every object set this way follows.
- Change any field in the palette and the object gets attributes of its own (its class
  no longer controls it). The values it had are kept as the starting point.
- **Modify ▸ Attributes ▸ Make Attributes By Class** sets every selected object back to
  its class's attributes in one step.

To set a class's attributes, right-click the class in the **Navigation** palette's class
list and open **Attributes**, or select it in **Tools ▸ Organization…** on the Classes
tab. A class can also have start and end markers; they go on the class's lines, arcs and
open polylines that take the class's attributes and have no markers of their own. See
[Layers and classes](layers-classes.md).

## Set the attributes for new shapes

1. Click an empty part of the drawing so nothing is selected.
2. In the Attributes palette, untick **New shapes take their class's attributes**. (A class
   set to [Use at creation](layers-classes.md#use-at-creation) overrides this.)
3. Set the pen, fill, weight and style. Every shape you draw from now on starts with them.

While the box is ticked (the default), new shapes take the active class's attributes; the
palette shows those values greyed out. Text always takes its class's attributes.

Below the attributes, **Markers on new lines** sets the start and end markers new lines,
arcs and open polylines get. These settings are saved with the drawing.

![The Attributes palette with nothing selected](../images/attributes-defaults.png)

## Line weight and Line Thickness

The **▾** beside Line Weight offers the drawing's list of thicknesses. To change the list,
choose **Tools ▸ Options ▸ Line Thickness…**:

- Each weight is shown with a sample line. Click **Remove** to take one out.
- Type a weight in the field and click **Add**.
- **Standard** puts back the standard list (0.05, 0.1, 0.13, 0.18, 0.25, 0.35, 0.5 and
  0.7 mm).

The list is saved with the drawing.

![The Line Thickness window](../images/attributes-line-thickness.png)

## Drop shadows

A shape or text can have a shadow in plan. In the Attributes palette, tick **Drop shadow** and
set how far it falls, its angle, blur, colour and opacity. With **Page units** ticked the
lengths are in printed millimetres; otherwise they are in the drawing's own size.

- Objects in a **group**, and the parts of a **symbol**, share one shadow where theirs have the
  same settings. It lies under all of them and is no darker where they overlap. Objects that
  aren't grouped each cast their own, so to join two shadows, group the objects.
- A text's shadow is left out when it lies wholly within the group's.
- To leave shadows out of one viewport, untick **Drop shadows** in its Object Info
  (see [Viewports](viewports.md)). To leave them out of the whole drawing, untick **Show drop
  shadows** in **Document Preferences…**.

Shadows are drawn on screen, in print, and in PDF, SVG and picture files. DXF, DWG, Vectorworks
files and 3D views have none.

## Line markers

Lines, arcs and open polylines can have a marker at either end: **Filled arrow**,
**Open arrow**, **Slash** or **Dot**. The size is the printed length in mm, so markers
keep their printed size at any layer scale.

**Use a symbol as a marker.** Any symbol in the file can be a marker: it is listed below
the built-in markers. The symbol's +X direction points along the line and its insertion
point sits on the line's end; it is scaled to the marker size.

### Edit Marker List

**Tools ▸ Options ▸ Edit Marker List…** keeps a list of named markers with sizes (a new
drawing has Arrow 3 mm, Arrow 5 mm, Open Arrow 3 mm, Tick 2.5 mm and Dot 1.5 mm).

- With objects selected, click **Start**, **End** or **Both** on a row to put that marker
  and its size on them.
- Change a size in its field, or click **Remove**.
- **Add:** with **Arrow**, **Open Arrow**, **Tick** or **Dot** adds a new entry.

![The Edit Marker List window](../images/attributes-marker-list.png)

## Copy attributes from one object to others

**Copy and paste:**

1. Select the object whose look you want and choose **Modify ▸ Attributes ▸ Copy
   Attributes**. (With several selected, the oldest object's attributes are copied.)
2. Select the objects to change and choose **Modify ▸ Attributes ▸ Paste Attributes**.

Paste gives the objects their own attributes (pen, fill, opacities, weight, style, line
type, fill placement and material). Markers are not copied.

**The Eyedropper tool** (Basic tool set) does the same by clicking, and can carry more
than attributes:

1. Choose the Eyedropper. In the Tool bar, **Pick Up** is on.
2. Click the object to copy from. The tool switches to **Put Down**.
3. Click each object to give the settings to. Or select the objects first and click
   **Put on Selection** in the Tool bar.
4. Click **Pick Up** to take settings from another object.

The Tool bar checkboxes choose what goes across:

| Option | What it copies |
|---|---|
| **Attributes** | Pen, fill, line weight, style and type, opacity, or By class (on by default) |
| **Class** | The object's class |
| **Text Style** | The typeface and style, from text to text (on by default) |
| **Device Type** | A lighting device's type data: instrument type, fixture type, colour, gobos, wattage, purpose, mode, weight and so on. Channel, address and circuit stay. (On by default.) |
| **Records** | Attached records and their values |

Each put-down is one undo step.

## Black and white, and layer colours

Two display settings in **File ▸ Document Settings ▸ Document Preferences…** change how
attributes are drawn without changing the objects:

- **Black and white only**: lines and text in black, fills in white, on screen and in PDF
  and SVG. Hatch lines go black; gradients and image fills become white; tiles become
  black lines on white. Opacity is kept. DXF and DWG keep their colours.
- **Use layer colours**: each design layer's objects are drawn in that layer's own pen
  and fill colours. When the box is ticked, a table lists the design layers; tick Pen or
  Fill for a layer and pick its colour. A layer without a colour leaves its objects as
  they are.

See [Preferences](preferences.md).

## Limits

- The Line Weight field accepts 0.05–2 mm. A thickness added in Line Thickness outside
  that range may not be kept when chosen from the ▾ list.
- Paste Attributes and the Eyedropper do not copy line markers.
- The marker menu in the palette lists the four built-in markers and the file's symbols;
  the Edit Marker List entries are applied from that window only.

## See also

- [Fills: hatches, gradients, tiles and image fills](fills.md)
- [Line types](line-types.md)
- [Layers and classes](layers-classes.md)
- [Palettes](palettes.md)
- [The Resource Manager](resource-manager.md)
