# Palettes

[← Guide](README.md)

The palettes round the drawing hold the tools, the selection's details, the drawing's
layers and classes, and its resources. This page covers what each one is for and how to
arrange them: docked, floating, stacked as tabs or folded away to an edge tab.

![The default palette layout](../images/workspace-window.png)

## The default layout

- **Left**: **Basic** at the top, **Tool Sets** under it.
- **Right**: **Object Info**, **Live Preview** and **Navigation**, one above the other.
- **Edge tabs**: the **Resource Manager** as a vertical tab on the drawing's right edge,
  and **Attributes** as a tab at the drawing's bottom left.
- **Snapping** is a floating palette, hidden until you open it.

**Window ▸ Palettes** shows and hides each palette (a check mark means showing).

## Basic and Tool Sets

**Basic** holds the core drawing and editing tools in a grid five icons across: Selection,
Pan, Text, Line, Rectangle, Circle, Arc, Polyline, Dimension, Reshape, Rotate, Mirror,
Trim, Fillet, Offset and the rest.

**Tool Sets** shows one tool set at a time. The row of icons along its bottom edge
switches between the sets: Dims/Notes, 3D Modeling, Visualization, Building Shell,
Lighting, Rigging, Event, Audio/Video, Cable/Power Planning and Furn/Fixtures. Hover over
an icon for the set's name. Picking a tool by its key or from a menu brings its set
forward.

- Hover over a tool for its name and key. Click it to make it active.
- To see the tools as a list with their names and keys, choose **Show as List with
  Names** from the palette's ☰ menu, or **Window ▸ Palette Options…** ▸ **Show tools as a
  list with names**. **Show as Icons** goes back.

The tools are described set by set in [Basic tools](tools-basic.md),
[Dims/Notes](tools-dims-notes.md), [3D Modeling](tools-3d-modeling.md),
[Visualization](tools-visualization.md), [Building Shell](tools-building-shell.md),
[Lighting](tools-lighting.md), [Rigging](tools-rigging.md), [Event](tools-event.md),
[Audio/Video](tools-audio-video.md), [Cable/Power Planning](tools-cable-power.md),
[Signal Flow](tools-signal-flow.md) and
[Furn/Fixtures](tools-furn-fixtures.md).

## Object Info

**Object Info** (⌘I) shows the selection and lets you change it. It has three tabs:

| Tab | What it shows |
|---|---|
| **Shape** | The object's type as a heading; **Class** and **Layer** pop-ups (choosing a layer moves the object there); X, Y (and Z for objects that stand at a height) beside a 3 × 3 grid that picks which point of the object they refer to; the rotation; then the object's own parameters, its text style, end markers, a viewport's crop, its pen and fill in brief and whether it is locked. For a single object, a **Name** field stays at the bottom. |
| **Data** | The records attached to the selection and their values. See [Records](records.md). |
| **Render** | The selection's 3D material, its colour, roughness, metallic, opacity and glow, and its textures; **Edit Material…** opens the material. Materials are added in the Resource Manager. |

![Object Info for a lighting device](../images/palettes-object-info.png)

With several objects selected, Shape offers a **Class** pop-up that changes them all,
and for lighting devices the device fields, where an edit applies to every selected
device. When they are all the same kind, such as symbols, LED walls, projectors, decks, drapes, stands,
trusses, loudspeakers, cables, rigging points or dimensions, Shape shows the first one's rows, and what you change is set on all
of them in one undo step. Each keeps its own place, name, number and address, and what it is joined to, so those rows
change nothing here, and a button in the rows acts on the first object alone. With nothing
selected, Shape says **No selection** and counts the drawing's
objects and lighting devices.

**Window ▸ Palettes ▸ Shape**, **Data** and **Render** open Object Info at that tab.

## Navigation

**Navigation** (⇧⌘N) lists the drawing's organisation. A strip of icon tabs at the top
switches between:

| Tab | What it lists |
|---|---|
| **Classes** | The class tree, folded by the parts of the names ("Lighting ▸ Devices"), with visibility. A toolbar with **Class Options**, a **Filter** pop-up (all, visible, invisible, gray, or classes in use) and a **Search** field. |
| **Design Layers** | The design layers, with **Layer Options** above them. Each row has the active-layer button (**Act**), visibility (**Vis**), name, scale and elevation; below are **New Layer**, **Delete**, buttons to move a layer up or down, and **Stories**. |
| **Sheet Layers** | The sheet layers with their number, name and paper. Click a sheet's **Act** button to make it the active layer. Below are **New Sheet**, **Delete** and **Create Viewport…** (from a design layer). |
| **Viewports** | Every viewport on the sheet layers, with its sheet and scale. Click one to go to its sheet and select it. |
| **Saved Views** | The saved views. Double-click one to restore it. |
| **References** | The files whose design layers this drawing references, and a **References…** button. |

**Organization…**, beside the tabs, opens the **Organization** dialog with all of these
in one place. Right-click a layer or class for its commands (make it active, show only
this one, select its objects and so on).

**Window ▸ Palettes ▸ Classes**, **Design Layers**, **Sheet Layers**, **Viewports**,
**Saved Views** and **References** open Navigation at that tab.

See [Layers and classes](layers-classes.md), [Organization](organization.md),
[Saved views](saved-views.md) and [References](references.md).

## Attributes

**Attributes** sets the pen, fill, opacity, line weight, line type and end markers.

- With objects selected it changes them. **By class** takes the attributes from each
  object's class instead.
- With nothing selected it sets the attributes new shapes start with.

It starts as a tab at the bottom left of the drawing: click the tab to slide the palette
up over the drawing, and click the tab again, its close box or anywhere else to slide it
back. Object Info's **Edit in Attributes palette** slides it out too.

![The Attributes palette slid out from its tab](../images/palettes-attributes.png)

See [Attributes](attributes.md).

## Resource Manager

The **Resource Manager** holds the symbols, fixture types, hatches, gradients, line types,
materials and other resources of this drawing, the built-in libraries and other files.
It starts as a vertical tab on the right edge of the drawing: click the tab to slide it
out. See [Resource Manager](resource-manager.md), which also covers the larger
**Resource Browser** (**Window ▸ Palettes ▸ Resource Browser**, ⌘R).

## Live Preview

The **Live Preview** palette drives DMX in the drawing: where it comes from (the console live,
or a recording), a timeline, and buttons for live DMX, rewind, play and pause, stop,
loop, record, and a lit 3D view. See [Live Preview](showcase.md).

## Visualization, Lights and Cameras

**Window ▸ Palettes ▸ Visualization** opens the **Visualization** window. Its **Lights**
tab lists every lighting device (on or off, colour, level, cue, select and focus); its
**Cameras** tab lists the cameras, to look through or select. **Window ▸ Palettes ▸
Lights** and **Cameras** open it at those tabs.

**Window ▸ Palettes ▸ Walkthrough & Camera Paths** opens the **Walkthrough & Camera Paths**
window. See [Live Preview](showcase.md) and [Walkthroughs](walkthroughs.md).

## Working Planes

**Window ▸ Palettes ▸ Working Planes** opens the **Working Planes** window, to save,
pick and manage the planes you draw on in 3D. See [Working planes](working-planes.md).

## Snapping

**Window ▸ Palettes ▸ Snapping Palette** shows the **Snapping** palette: every snap with
its settings (which points Snap to Object takes, how Snap to Distance divides edges, the
angle step Shift constrains to). It floats by default. The View bar's Snapping group has
the same switches. See [Snapping](snapping.md).

## Script Palette

**Window ▸ Palettes ▸ Script Palette** shows a button for each command in **Tools ▸ Script
Commands**, with its shortcut if it has one. Click a button to run the command. One that
needs clicks in the drawing stays highlighted until it has them.

To add a command, tick **On the menu** beside it in the **Scripts** window and save it;
**Scripts…** at the foot of the palette opens that window. The palette always floats. Drag
it by its title; its place is kept, and is saved with a workspace. See
[Scripts](scripts.md#commands-on-the-menu).

For a palette with only the scripts you choose, pick **Palettes ▾ ▸ New Palette** at the
foot. Its **Edit ▾** menu has its name, a tick for each script, and **Delete Palette**. The
buttons are in the order you tick them. To show or hide one, tick it under **Palettes ▾**
or in **Window ▸ Palette Options…**. Your palettes are in every drawing; one shows only the
scripts the drawing or your library has. Workspaces save them too.

## Arrange the palettes

Every palette has a title bar with a close box on the left, its name, and a ☰ menu on the
right.

### Collapse and expand

Click a docked palette's title bar to fold it to just the title; click again to open it.
The ☰ menu's **Collapse** and **Expand** do the same.

### Float a palette

- Drag a docked palette's title bar out of the dock, or choose **Float** from its ☰ menu.
  It becomes a window of its own that you can move and resize.
- To put it back, drag its title to the window's edge (the left edge for Basic and Tool
  Sets, the right edge for the others) and let go, or choose **Dock** from its ☰ menu.

![Attributes and Snapping floating](../images/palettes-floating.png)

### Order and stack docked palettes

From a docked palette's ☰ menu:

- **Move Up** and **Move Down** change its place in the dock.
- **Stack as a Tab with the Palette Above** (right-hand palettes) puts it in the same
  space as the palette above, with a row of tabs to switch between them. **Unstack**
  gives it its own space again.

### Fold a palette to an edge tab

Choose **Collapse to Edge Tab** from a right-hand palette's ☰ menu. It becomes a vertical
tab on the drawing's right edge (Attributes goes to the bottom-left corner). Click the tab
to slide the palette out over the drawing; click the tab again, the close box, or
anywhere else to slide it back. From a slid-out palette, **Dock** puts it back in the dock
and **Float** floats it.

### Hide and show

- Click a palette's close box, or choose **Close** from its ☰ menu, to hide it.
- **Window ▸ Palettes ▸ Hide Enabled Palettes** hides every palette at once; choose it
  again to bring them back.

### Palette Options

**Window ▸ Palette Options…** lists every palette with a checkbox to show or hide it and
where it is (Docked, Floating or Edge tab), chooses icons or a list for the tool
palettes, and has **Reset to Default** and **Reset to Workspace**.

![Palette Options](../images/palettes-options.png)

### Save and reset positions

The layout (which palettes show, where, their sizes and whether they are collapsed) is
kept between sessions by itself. To keep it with a workspace:

- **Window ▸ Save Palette Positions to Workspace** saves the layout in the current
  workspace. The built-in Default workspace can't be changed, so VectorCraft asks you to
  name a new workspace instead.
- **Window ▸ Reset Palette Positions to Workspace** goes back to the current workspace's
  saved layout.
- **Window ▸ Reset Palette Positions to Default** goes back to the default layout.

See [Workspaces](workspaces.md).

## Limits

- Palettes dock only to the left or right side of the window; there is no docking along
  the top or bottom.
- Stacking as tabs works from the ☰ menu only, not by dragging one palette onto another.
- Visualization, Working Planes and Walkthrough & Camera Paths are windows, not palettes:
  they can't be docked or folded to an edge tab.

## See also

- [The window](workspace.md)
- [Workspaces](workspaces.md)
- [Resource Manager](resource-manager.md)
