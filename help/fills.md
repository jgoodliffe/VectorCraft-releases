# Fills: hatches, gradients, tiles and image fills

[← Guide](README.md)

Besides a plain colour, a closed shape can be filled with a hatch, a gradient, a vector
tile or a tiled picture. Each of these is a resource kept in the file, made and edited in
the Resource Manager and chosen in the **Attributes** palette.

## The four kinds

| Kind | What it is | Sized |
|---|---|---|
| **Hatch** | One or more families of parallel lines, clipped to the shape, over an optional background colour | In printed mm, or world-based (drawing mm) |
| **Gradient** | Linear or radial blend through two or more colour stops, fitted to each shape | To the shape |
| **Tile** | A small vector drawing repeated across the shape, over an optional background | In printed mm, or world-based |
| **Image** | A PNG or JPEG picture repeated across the shape | In printed mm, or world-based |

Page-based (printed) fills keep the same size on paper at any layer scale. World-based
ones are measured in the drawing, so they grow and shrink with the scale, as brick
coursing or paving should.

## Fill a shape

1. Select the shape (or nothing, to set the fill new shapes get).
2. In the **Attributes** palette, set **Fill** to **Hatch**, **Gradient**, **Image** or
   **Tile**. The first resource of that kind is used.
3. Pick another from the menu below it (**Hatch**, **Gradient**, **Image** or **Tile**).
4. Set **Fill Opacity** if you want it see-through.

A kind is greyed out in the Fill menu until the file has at least one resource of it.

For a hatch, **Background** sets the colour behind the lines; untick it for a clear
background. A tile uses its own background colour.

**Modify ▸ Hatch…** is a quick way to hatch the selection. Choose **A new hatch:** and set
its **Angle**, **Spacing** and **Crossed**, or pick one of the file's hatches, then click
**OK**. A new hatch is added to the file (named "Hatch" or "Crosshatch") and every
selected object gets it, keeping its other attributes.

![The Hatch dialog](../images/fills-hatch-dialog.png)

## Place a fill on an object

Each object's fill has its own placement, set under the fill in the Attributes palette:

| Fill | Fields |
|---|---|
| Hatch, Tile, Image | **Angle**, **Scale** and **Origin** (X and Y, in mm). The origin is the point in the drawing the pattern is anchored to. **Reset** puts it back at the drawing origin, unturned, full size. |
| Gradient | **Gradient Angle** (added to the gradient's own), **Gradient Scale** (its length over what fits the shape) and **Gradient Offset** (how far its middle is from the shape's). **Reset** fits it to the shape again. |

The labels name the kind, for example **Hatch Angle** or **Tile Origin**.

When you rotate or mirror an object, its fill turns or mirrors with it. A hatch, tile or
image fill that has a placement of its own also moves with the object; one still at its
default stays anchored to the drawing origin until you rotate it or give it a placement.

## Make and edit hatches

Open the **Resource Manager** on the **This File** tab and expand **Hatches**. Each row
shows a swatch, the name and how many classes and objects use it.

- **New Hatch** adds a 45° hatch to start from.
- Click a hatch to edit it below the list: **Name**, **Duplicate**, **Delete**, and its
  line families.

A hatch's fields:

| Field | Meaning |
|---|---|
| **World-based** | Off: lengths are printed mm. On: lengths are drawing mm and scale with the layer. |
| **Angle** | Direction of the lines, degrees anticlockwise from the X axis. |
| **Spacing** | Distance between neighbouring lines. |
| **Offset** | A point (x, y) the first line passes through. |
| **Stagger** | How far each line's dashes move along from the previous line's (for brick joints). |
| **Dashes** | On, off, on, off… lengths in mm, separated by spaces or commas (for example `1.5 1`). Empty is continuous. |
| **Colour** | Tick to give the lines their own colour; unticked they use the object's pen. |
| **Weight** | Line weight, 0.05–2 mm. |

Each family is headed **Lines 1**, **Lines 2** and so on. **Add Lines** adds another
family at right angles to the last; **Remove These Lines** takes one out.

The same fields show in the preview pane of the **Resource Browser** when a hatch is
selected there.

![Hatches in the Resource Browser](../images/fills-hatches.png)

## Make and edit gradients

In the Resource Manager, expand **Gradients** and click **New Gradient** (black to white),
or click a gradient to edit it:

- **Kind**: **Linear** or **Radial**. A linear gradient runs across the shape's full
  extent; a radial one runs from the middle of the shape's bounds to its farthest point.
- **Angle** (linear only): the direction from the first stop to the last.
- **Stop 1**, **Stop 2**…: each has a position (0–100 %) and a colour. Click **−** to
  remove a stop (a gradient keeps at least two).
- **Add Stop** puts a new stop halfway along the widest gap, in the colour already there.

![Gradients in the Resource Browser](../images/fills-gradients.png)

## Make a tile from a drawing

1. Draw the pattern for one repeat on the active layer: lines, shapes, fills.
2. Select it.
3. In the Resource Manager, expand **Tiles** and click **New Tile from Selection**.

The selected objects, as drawn, become a tile named "Tile 1", "Tile 2" and so on. The
repeat is the size of their extent, in printed mm at the layer's scale. Choose it with
**Fill ▸ Tile** in the Attributes palette.

Each tile in the list has:

- The repeat across and up, in mm (printed, or in the drawing for world-based tiles).
  Tiles from Vectorworks that repeat by steps of their own (staggered bonds, turned
  grids) keep those steps, and these fields are greyed out.
- A checkbox and colour for the background behind the tile's lines.
- **Delete**. Objects using it go back to a solid fill.

![Brick tiles filling an L-shaped outline and a circle](../images/fills-tile.png)

## Make an image fill

1. In the Resource Manager, expand **Image Fills** and click **New Image Fill…**.
2. Choose a PNG or JPEG file.

The picture is added under its file name, 50 mm wide as printed, its height in
proportion. Change the width and height in the row's two fields. Choose it with
**Fill ▸ Image** in the Attributes palette. Where a picture can't go, its average
colour stands in.

![A tiled picture filling a rectangle and a circle](../images/fills-image.png)

## Two-colour patterns

**File ▸ Document Settings ▸ Patterns…** keeps the drawing's 8 × 8 two-colour patterns.
The first time you open it, a starter set is added (Fine Dots, Dots,
Checks, Rows, Columns, Grid, Rising, Falling, Lattice, Bricks, Waves, Solid).

1. Click a pattern on the left, or click **New** for a blank one.
2. Type its **Name**, and click dots in the grid to turn them on or off.
3. Set the **Dots** colour, the **Background** colour (or tick **Clear**) and the
   **Size** of one repeat in printed mm.
4. Click **Make Fill**. The pattern becomes a tile named "Pattern" and the pattern's name,
   ready in the Attributes palette.

After a fill has been made, the button reads **Update Fill** and remakes the same tile, so
objects already using it change too. **Delete** removes a pattern (one must remain); its
tile stays.

![The Patterns window](../images/fills-patterns.png)

## Starter fills

New files come with a set of hatches (Diagonal, Diagonal Dense, Horizontal, Cross,
Diagonal Cross, Brick, Dashed Diagonal, Dot Grid), gradients (Black to White, Sky, Warm
Wash, Pool of Light) and line types. If a file lacks some of them (an older file, or you
deleted them), **Add Default Fills and Line Types** at the end of the fills sections in
the Resource Manager adds the missing ones by name.

## Rename, duplicate and delete

Hatches, gradients and line types can be renamed, duplicated and deleted in the Resource
Manager or the Resource Browser. Deleting one sends every class and object that used it
back to a solid fill (a line type: its nearest built-in style). Undo restores it.

Image fills and tiles are deleted from their rows in the Resource Manager; objects using
them go back to a solid fill.

Copying objects into another file brings the fills and line types they use; one of the
same name already there is used instead.

## How fills export

| Format | Hatch | Gradient | Tile | Image fill |
|---|---|---|---|---|
| PDF, image export | Vector lines | PDF shading | Vectors clipped to the shape | The picture, tile by tile |
| SVG | Vector lines | SVG gradient | Pieces cut to the shape | Image pattern |
| DXF, DWG | HATCH pattern lines over the background | Gradient hatch, with its end colours | Background colour | Average colour |
| VWX | Hatch | Gradient | Tile | Image fill |

DXF and DWG import bring pattern hatches back as hatches and gradient hatches as
gradients. Vectorworks files bring their hatches, gradients, tiles and image fills with
them. See [PDF and images](pdf-images.md), [DWG and DXF](dwg-dxf.md) and
[Vectorworks files](vwx.md).

## Limits

- Image fills and tiles are listed in the Resource Browser (with how many objects and
  classes use each) and can be renamed there, but not duplicated or deleted.
- Tiles made from a selection and new image fills are page-based. World-based tiles and
  image fills come only from Vectorworks files and libraries.
- Pictures inside Vectorworks tiles come in as a flat colour (tiles here are vector
  only).
- Gradient fills in DXF and DWG keep only their end colours.

## See also

- [Attributes](attributes.md)
- [Line types](line-types.md)
- [The Resource Manager](resource-manager.md)
- [Vectorworks libraries](vectorworks-libraries.md)
