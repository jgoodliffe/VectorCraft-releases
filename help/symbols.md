# Symbols

[← Guide](README.md)

A symbol is a named piece of drawing you place many times: a seat, a chair, a road case,
a fixture outline. Each placement (an instance) points at one definition, so editing the
symbol once changes every instance.

## Make a symbol

1. Draw the objects that make up the symbol and select them.
2. Choose **Modify ▸ Create Symbol…** (also on the right-click menu, and as **Create from
   Selection…** in the **Resource Manager**).
3. In **Create Symbol**:
   - **Name**: a name not used by another symbol.
   - **Insertion point**: the point that lands on the cursor when you place it, and that
     it turns about. Choose **Center of selection**, **Bottom-left of selection** or
     **Drawing origin (0, 0)**.
   - **Replace selection with an instance**: leave it ticked to swap the objects for
     an instance of the new symbol, in the same place.
4. Click **Create**.

The new symbol appears in the Resource Manager, selected. Lighting devices, hanging
positions, focus points, hoists, rigging points, photometers, photometric grids,
viewports, title blocks and report tables can't go in a symbol; Create Symbol says so if
the selection has any.

## Place symbols

### With the Symbol Insertion tool

1. Pick the **Symbol Insertion** tool (⌥0, in the Basic palette).
2. Choose the symbol from the pop-up on the **Tool bar**, and set **Rotation** if it should
   go in turned.
3. Click in the drawing for each instance.

### From the Resource Manager

Select a symbol in the **Resource Manager** (**Window ▸ Palettes ▸ Resource Manager**,
**This File** tab) and click **Place**. This picks the Symbol Insertion tool with that
symbol active.

![The Resource Manager's This File tab, with the symbols listed below the other resources](../images/symbols-resource-manager.png)

### From the Resource Browser

Open the **Resource Browser** (**Window ▸ Palettes ▸ Resource Browser**, ⌘R) and either:

- drag a symbol's thumbnail onto a plan view and let go where it should go; or
- select it and click **Place**, or double-click it.

Dropping works in plan views only; in a 3D view the status bar asks you to switch to a
plan view. Library symbols show **Add and Place**, which copies the symbol into the file
first. See [Resource Manager](resource-manager.md).

![The Resource Browser showing this file's symbols](../images/symbols-resource-browser.png)

### Move, turn and change instances

An instance moves, rotates, scales and mirrors like any object. In **Object Info** it
shows:

| Field | What it does |
| --- | --- |
| **Symbol** | The symbol it shows. Pick another to replace this instance with it |
| X, Y, **Z** | Where it is. Z is its height above the layer, where its 3D parts stand |
| **Rotation** | Its angle |
| **Scale X**, **Scale Y** | Its scale each way (negative mirrors it) |
| **Edit Symbol** | Opens the definition for editing |

## Edit a symbol

Open the definition in any of these ways:

- double-click an instance with the Selection tool;
- select an instance and press ⌘[ (**Edit Symbol** on the right-click menu);
- click **Edit Symbol** in Object Info;
- select the symbol in the Resource Manager and click **Edit**;
- double-click it in the Resource Browser, or right-click it and choose **Edit…**.

The drawing is replaced by the symbol's own objects, framed in orange, with the
insertion point at the origin. A bar at the top left names the symbol and counts its 2D
and 3D parts. Draw, move and delete as usual.

To finish, press ⌘] (**Exit Symbol Editing**), click **Exit Symbol** on the bar, or press
**Esc** with nothing selected. You return to the drawing with the same view and
selection. Every instance updates, and the whole edit is one undo step.

**Window ▸ Exit Group Options…** can also show an Exit button over the drawing while you
edit, top right or top left.

![Editing the Seat symbol: the orange frame and the symbol editing bar](../images/symbols-edit.png)

## Hybrid 2D/3D symbols

A symbol can hold both 2D parts and 3D parts (solids). Top/Plan draws its 2D parts; 3D
views draw its 3D parts instead. This is how a chair can be a simple outline on the plan
and a solid model in a render.

While editing a symbol, the bar at the top has:

| Control | What it does |
| --- | --- |
| **2D Plan** | Shows the symbol in Top/Plan |
| **3D Model** | Shows it in a 3D isometric view, to build and check its 3D parts |
| **Copy 2D → 3D Extrude** | Copies the selected closed 2D shapes and extrudes the copies into solids, keeping the 2D shapes for the plan |

**Edit 3D** in the Resource Manager opens the symbol straight in the 3D view. There you
have the view cube, Flyover, working planes and the 3D Modeling tools. The extrusion
height for Copy 2D → 3D Extrude is the height last set in **Model ▸ Extrude**. See
[Modelling](modelling.md).

![A symbol open in the 3D Model view, with the symbol editing bar](../images/symbols-edit-3d.png)

## Symbol options in the Resource Manager

Select a symbol in the Resource Manager's **This File** tab to see its options:

| Option | What it does |
| --- | --- |
| **Name** | Renames the symbol |
| **Folder** | Files it in a folder; type a new name to make one. `Lighting/Movers` nests Movers inside Lighting |
| **Page-based** | Keeps its printed size at any layer scale (see below) |
| **Convert to group when placed** | Each placement becomes a group instead of an instance (see below) |
| **Records on new instances** | Records attached to every new instance (shown when the file has record formats) |
| **Place**, **Edit**, **Edit 3D** | Place it, or open it for editing in plan or 3D |
| **Duplicate** | Makes a copy with a new name |
| **Delete** | Deletes the symbol, its instances, and its uses inside other symbols. Undo restores them |

The list shows each symbol's thumbnail and how many times it is used.

### Page-based symbols

Most symbols are drawn in real-world size. A **page-based** symbol is drawn in paper
millimetres and keeps the same printed size whatever the layer scale: right for north
arrows, labels and keys. It keeps that size on screen, in 3D, for snapping and in
DXF/DWG blocks. Turning Page-based on or off converts the symbol's drawing so it looks
the same on the active layer.

### Folders

Symbols in folders are grouped by folder in the list. The Resource Browser shows the
folders in its source tree, and lets you file any resource with **Move to Folder** on
its right-click menu or the ▾ beside **Folder** in its preview. Copies and imports keep
their folder.

### Convert on placement

Tick **Convert to group when placed** and each placement becomes an ordinary group of
the symbol's objects, placed as the instance would have been (turned, scaled, mirrored).
Edit it on its own without changing the symbol. This is what Vectorworks shows as a blue
symbol. It also applies when dragging from the Resource Browser.

A symbol of just one object, such as a plug-in object, lands as that object itself (as
Vectorworks' red symbols do).

To turn an instance that is already placed into a group, select it and choose
**Modify ▸ Convert ▸ Convert to Group**.

## Nested symbols

A symbol can contain instances of other symbols. Place them while editing the outer
symbol, or include instances in the selection when you create it. Editing the inner
symbol updates it everywhere, including inside the outer one. A symbol can't contain
itself: while you edit a symbol, the symbols that contain it aren't offered for placing.

## Symbols as line markers

Any symbol can be the marker at the end of a line, arc or open polyline. In Object Info
(or the **Attributes** palette, or a class's attributes) set **Start Marker** or **End
Marker** to the symbol. Its +X axis points along the line, with its insertion point at
the end. **Marker Size** sets the printed length. See [Attributes](attributes.md).

## Lighting devices and symbols

Lighting devices draw from library symbols. **Add Fixture Library** in the Resource
Manager adds VectorCraft's generic fixture outlines as editable symbols. See
[Lighting devices](lighting-devices.md).

## Limits

- Instances are replaced one at a time, with **Symbol** in Object Info. With several
  objects selected, Object Info shows only their class, and there is no Replace Symbol
  command for a whole selection.
- Lighting devices and other Spotlight objects can't go inside a symbol. If you draw
  one while editing, it is removed when you exit (the status bar says how many).

## See also

- [Resource Manager](resource-manager.md)
- [Selection](selection.md)
- [Modify menu](modify.md)
- [Modelling](modelling.md)
