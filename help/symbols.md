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
     it turns about. Choose **Center of selection**, **Bottom-left of selection**,
     **Drawing origin (0, 0)** or **Next click in the drawing**. With the last, click
     **Create** and then click the point in a plan view; it snaps like any other. Esc goes
     back to the dialog.
   - **Folder**: the Resource Manager folder to file it in. Type a new name to make one, or
     pick one from the ▾ beside it.
   - **Class when placed**: the class each new instance goes in. **Active class** uses
     whichever is active at the time.
   - **Page-based** and **Convert to group when placed**: see [the symbol's
     options](#symbol-options-in-the-resource-manager), where you can change them later. A
     symbol placed as a group leaves the objects you made it from as they are.
   - **Goes in walls**: see [Symbols that go in walls](#symbols-that-go-in-walls).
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

**Replace several at once.** Select the symbols and choose another under **Symbol**. It reads **Various** when they
differ. Each one keeps its place, turn and scale, and one undo puts them all back. Type a **Z**, **Rotation** or
**Scale** to set it on all of them.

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
| **Class when placed** | The class each new instance goes in: the active class, or one you choose |
| **Goes in walls** | See [Symbols that go in walls](#symbols-that-go-in-walls) |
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

## Symbols that go in walls

A vent, a dimmer panel or a wall plate can be made part of the wall you put it on. Tick
**Goes in walls** in **Create Symbol**, or later in the symbol's options in the Resource
Manager, and set:

| Setting | What it does |
| --- | --- |
| **Sits on** | The line of the wall the insertion point sits on: **Centre line**, **Left face** or **Right face** (left and right as seen from the wall's start to its end) |
| **Wall opening** | **None** leaves the wall whole. **Cut** breaks it as wide as the symbol, in plan and in 3D |
| **Sill height**, **Head height** | The foot and top of the cut, above the foot of the wall |

Draw such a symbol with the wall running left to right through the insertion point and its
front toward the bottom of the drawing. On a face symbol the insertion point is at its back.

![A wall with two vents and two dimmer panels cut into it, one panel flipped, and a wall plate on its face](../images/symbols-walls.png)

- **Placing**: put it within 250 mm of a wall. It snaps on, turns along the wall and becomes
  part of it. A face symbol goes to its face whichever side you click; a
  centre-line one faces the side you click.
- **Walls on other layers**: a wall on the active layer comes first. Failing that, a wall on
  another design layer is found when **View ▸ Layer Options** lets you snap to it (**Gray/Snap**,
  **Show/Snap** or **Show/Snap/Modify Others**). The symbol is then put on the wall's layer,
  not the active one, because an opening only cuts a wall on its own layer; the status line
  names the layer. It is left selected only if that layer can be changed. Dragging, nudging or
  moving a symbol already placed does the same. Taken out of the wall again, it stays on the
  wall's layer. In a shared project, only walls on layers you have checked out are found.
- **Moving**: drag or move it along the wall and it slides. Move it more than 250 mm clear of
  the wall and it comes out, leaving the wall whole. Move it up to a wall and it goes in.
- **The wall**: it follows when the wall is moved, turned or curved. As with doors and windows,
  dragging one end of a wall leaves it where it is in the drawing.
- **Flip** and **Mirror** turn it over. Flipped across the wall, a face symbol goes to the
  other face.
- **Deleting**, cutting or copying the wall, or sending it to another layer, takes the symbols
  in it along. Deleting a symbol closes the wall.
- A cut stops short of a wall joined at the corner.

A symbol in a wall is still an instance of its symbol: it is counted and reported, Edit
Symbol and Replace work on it, and it keeps its own class. Doors and Windows
schedules and exit widths leave it out. DXF, DWG and MVR write the symbol and a wall with a
gap; IFC also records the gap as an opening in the wall.

Symbols from older drawings, and symbols with **Goes in walls** off, lie on top of walls as
before. Turning it on takes the instances already near a wall into it.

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

- Lighting devices and other Spotlight objects can't go inside a symbol. If you draw
  one while editing, it is removed when you exit (the status bar says how many).

## See also

- [Resource Manager](resource-manager.md)
- [Selection](selection.md)
- [Modify menu](modify.md)
- [Modelling](modelling.md)
