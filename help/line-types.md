# Line types

[← Guide](README.md)

A line type is a file resource that draws a line in a pattern: either a dash pattern of
your own, or shapes and text repeated along the line (Vectorworks' complex line types).
You choose one in the **Line Style** menu, like the built-in styles.

## Built-in styles and line types

The **Line Style** menu in the **Attributes** palette (and in a class's attributes) lists:

1. The four built-in styles: **Solid**, **Dashed**, **Dotted** and **Dash-Dot**.
2. Below a separator, every line type in the file, by name.

New files start with five dash line types: Long Dash, Fine Dash, Centre, Dash Dot Dot
and Phantom. If a file lacks them, **Add Default Fills and Line Types** in the Resource
Manager adds them back (see [Fills](fills.md#starter-fills)).

## Use a line type

1. Select the objects (or nothing, to set it for new shapes).
2. In the **Attributes** palette, open **Line Style** and pick the line type.

Each line type also stands for its nearest built-in style, which DXF and DWG export use;
this is set for you when you choose it.

## Make a dash line type

1. Open the **Resource Manager** on the **This File** tab and expand **Line Types**.
2. Click **New Line Type**. A dashed line type named "Line Type" is added and opened
   below the list.
3. Type a **Name**.
4. In **Dashes**, type the lengths in mm, on, off, on, off…, separated by spaces or
   commas, and press Return. For example `6 2` is a long dash, `8 1.5 1.5 1.5` a centre
   line.

Dash lengths are as printed: a dashed line looks the same on paper at any layer scale.
An odd number of lengths repeats twice so on and off keep alternating; zeros and empty
patterns give a solid line.

Under the field, "DXF and DWG export:" shows which built-in style the pattern becomes in
those formats. Change the dashes later and every object using the line type follows.

![Line types in the Resource Browser](../images/line-types-browser.png)

## Line types of geometry

Vectorworks files can hold line types made of drawn shapes and text: a fence, a wall
symbol, a cable run marked with letters. These come in when you open or import a `.vwx`
file, or import one from the [Vectorworks libraries](vectorworks-libraries.md).

They draw:

- Along lines, polylines, arcs and the outlines of shapes, starting at the line's start,
  bent round corners and cut at the end.
- In the line's pen colour and weight, unless a part has its own. Closed parts keep their
  own fill; the object's own fill stays inside it.
- Page-based (in printed mm) or world-based (in drawing mm, keeping their size in the
  drawing at any scale), as they were made.

A very long line that would take more than 20,000 repeats is drawn plain.

In the Resource Manager, a line type of geometry shows how many shapes and texts it has
and how far apart it repeats. Its geometry can't be edited here; it can be renamed,
duplicated and deleted.

## Rename, duplicate and delete

In the Resource Manager, click a line type, then:

- Edit its **Name**. Names must be unique among line types.
- **Duplicate** makes a copy under a new name.
- **Delete** removes it. Classes and objects that used it go back to their nearest
  built-in style. The hover text says how many use it. Undo restores it.

The **Resource Browser** does the same: select the line type to see its swatch and fields
in the preview pane, and right-click it for **Rename**, **Duplicate**, **Move to Folder**
and **Delete**.

## How line types export

| Format | Dash line types | Line types of geometry |
|---|---|---|
| Screen, PDF, image export | Drawn dashed | Drawn as the shapes and text |
| SVG | `stroke-dasharray` | Drawn as the shapes and text |
| DXF, DWG | The nearest built-in style (DASHED, DOT or DASHDOT) | Solid |
| VWX | Written as Vectorworks line types | Written as Vectorworks line types |

On DXF and DWG import, a linetype is read as the built-in style its name suggests
(names with DASH, HIDDEN, CENTER, PHANTOM, DOT and so on). Copying objects into another
file brings the line types they use.

## Limits

- You can make dash line types only; line types of geometry come from Vectorworks files
  and libraries and can't be edited.
- Dash line types are always page-based (printed mm).
- DXF and DWG don't carry your own dash patterns, only the nearest built-in style.

## See also

- [Attributes](attributes.md)
- [Fills](fills.md)
- [The Resource Manager](resource-manager.md)
- [Vectorworks files](vwx.md)
- [DWG and DXF](dwg-dxf.md)
