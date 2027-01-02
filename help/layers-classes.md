# Layers and classes

[← Guide](README.md)

Design layers and classes are the two ways to organise a drawing. Layers stack the drawing
in levels, each with its own scale and height. Classes cut across the layers and group
objects by what they are, so you can show, hide or restyle them all at once.

A typical plot has a design layer for the venue, one for the stage and set, and one for
the rig, with classes such as `Lighting-Devices`, `Lighting-Positions` and `Rigging`.

## Where to work with them

- The **Navigation** palette (**Window ▸ Palettes ▸ Navigation**, ⇧⌘N) has a **Classes**
  tab and a **Design Layers** tab. **Window ▸ Palettes ▸ Classes** and **Window ▸
  Palettes ▸ Design Layers** open it on that tab.
- The **View bar** shows the active layer and active class, each with its Layer Options
  or Class Options button beside it.
- **Tools ▸ Organization…** lists everything in one dialog: see [Organization](organization.md).

![The Classes tab of the Navigation palette](../images/layers-classes-nav.png)

## Design layers

The Design Layers tab lists the layers top first. Each row has:

| Column | What it does |
|---|---|
| Act | Makes the layer the active one. New objects go on the active layer. |
| Vis | Shows or hides the layer. |
| Name | Click to rename. |
| Scale 1: | The layer's drawing scale. Type a number (50 for 1:50). |
| Elevation | The layer's height, used by 3D views, photometrics and IFC storeys. Greyed out when the layer is on a story. |
| Opacity | 0–100 %. Applies on screen, inside sheet viewports and in PDF, SVG and image export. 3D views and DXF/DWG draw the layer solid. |
| Story | The story the layer belongs to, or None. |

Each change is one undo step. The layer's scale is also on the View bar: click the scale
button (for example **1:50**) and pick a standard scale.

### Add, delete and reorder layers

- **New Layer** adds a layer named `Design Layer-n` at the active layer's scale and makes
  it active.
- **Delete** deletes the active layer **and everything on it**. You can't delete the last
  design layer. ⌘Z brings it back.
- **▲** and **▼** move the active layer up or down the stack.

### Switch the active layer

- Click the radio button in the Act column, or pick the layer from the View bar's
  **Active Layer** pop-up.
- ⌘↑ and ⌘↓ step to the layer above or below. On a sheet layer they step through the
  sheets instead.

### Right-click a layer

Right-click the Act or Vis cell of a row:

| Item | Does |
|---|---|
| Make Active | Makes it the active layer. |
| Show Only This Layer | Hides every other design layer. |
| Show All Layers | Shows every design layer. |
| Gray This Layer | Draws the layer grey (and **Show in Full** puts it back). Saved views remember which layers are grey. |
| Select Objects on Layer | Selects the layer's visible objects. |
| Delete Layer | Deletes the layer and its objects. |

### Stories

Under the layer list, the **Stories** section holds named levels, each with an
elevation and an optional height.

1. Click **New Story**. It goes on top of the highest story, one storey height (3 m by
   default) up.
2. Rename it and set its **Elevation** and **Height**.
3. In the layer list, set a layer's **Story**. The layer now takes its elevation from the
   story: move the story and its layers move with it.

Deleting a story (**x**) leaves its layers at the elevation they had. IFC export writes one
storey per story.

### Layer colours

**File ▸ Document Settings ▸ Document Preferences…** has **Use layer colours**. Turn it on
and a table of the design layers appears: tick **Pen** or **Fill** for a layer and pick a
colour, and that layer's objects draw in it instead of their own colours.
Sheet [viewports](viewports.md) follow this setting; each can also turn layer colours on or
off for itself.

### Page setup for design layers

Design layers are drawn on a cream page with the printable area as a grey frame. By
default the page is the smallest standard sheet that holds the drawing at the active
layer's scale (ISO sizes in metric units, US sizes in imperial).

To fix the page, make a design layer active and choose **File ▸ Page Setup…**. Pick a
paper (or **Automatic (smallest that fits)**) and **Landscape** or **Portrait**, then **OK**.
**View ▸ Zoom ▸ Fit to Page Area** (⌘4) zooms to the page. On a sheet layer the same
command sets the sheet's paper: see [Sheets and printing](sheets.md).

## Classes

### The class tree

Class names nest at `-`: `Lighting-Devices-Movers` sits under **Lighting ▸ Devices**. The
Classes tab shows them as a tree.

- Click a triangle to open or close a branch; **Expand All** and **Collapse All** do every
  branch.
- Click a class name to highlight its row. The checkmark stays on the **active class**,
  where new objects go. Double-click a name or click its checkmark column to make
  that class active. ⌘← and ⌘→ step to the previous or next class.
- **New Class** adds `Class n` and makes it active. Rename it to place it in the tree.
- The **Filter** pop-up shows `<All Classes>`, **Visible Classes**, **Invisible
  Classes**, **Gray Classes** or **Classes in Use** (classes some object is in). The
  search field below keeps classes whose name or description contains what you type.
  Branches stay to show where a match sits.
- Point at a class to read its full name and its description.

### Show, hide and grey classes

Under **Visibility**, click the left cell to show a class, the middle cell to hide
it or the right cell to grey it. Grey classes draw lighter on screen.
Printing and exporting the design layer preserve the original colours.

The same controls on a branch set every class in it. A branch with mixed visibility
shows three empty cells.

### Right-click a class

| Item | Does |
|---|---|
| Make Active | Makes it the active class. |
| Show Only This Class | Hides every other class. |
| Show All Classes | Shows every class. |
| Select Objects in Class | Selects its visible objects on the design layers. |
| Name | Renames the last level of the name. Typing `Fixtures-Movers` adds a level. |
| Attributes ▸ | The class's description, **Use at creation**, graphic attributes, line markers and text style (below). |

To delete a class, use **Tools ▸ Organization…**: its objects move to the **None** class.

### Class attributes

A class carries graphic attributes (fill, pen, line type, weight and opacity). Set them
from the class's right-click **Attributes ▸** menu, or **Edit…** in the Organization dialog.

- An object set **By class** takes its class's attributes and changes when the class does.
  Tick **By class** in the **Attributes** palette with objects selected, or choose
  **Modify ▸ Attributes ▸ Make Attributes By Class**.
- With nothing selected, the Attributes palette's **New shapes take their class's
  attributes** decides what new shapes start with: ticked, they are drawn by class; off,
  they take the palette's own defaults. Text, symbols and plug-in objects always start by
  class. See [Attributes](attributes.md).

### Class description

A description says what a class is for, in your own words: "Flats, from the workshop". Type
it in the class's right-click **Attributes ▸** menu, or in **Edit…** in **Tools ▸
Organization…**. It shows when you point at the class in the Navigation palette and in the
class menus, and in its own column in Organization. The search fields in both look
through descriptions too.

### Use at creation

Tick **Use at creation**, under the description, to have everything you make in the class
look like the class. A new object there is drawn **By class** (pen, fill, weight, line type,
opacity, texture and markers), whatever the Attributes palette holds. If the class has a text
style, new text takes that as well. With nothing selected, the Attributes palette says so
while such a class is active.

- It counts for every way of making an object: drawing tools, plug-in objects, scripts,
  lighting devices placed on positions, **Create Similar**, and text pasted from another
  program.
- A copy looks like what it was copied from: pasted, duplicated, arrayed, mirrored and offset
  objects keep any look of their own.
- It is applied once, when the object is made. You can still give the object its own look
  afterwards, and moving an existing object into the class changes nothing about it.
- Pieces keep the look of the object they come from when you split, trim, clip, convert or
  extrude it. So do copies of a whole layer made in Organization.
- Imported files, imported resources and references keep the look they come with.
- Drawings whose colours carry a meaning keep them: the rear view of an LED wall, magic
  sheets, and the picture on an image prop.
- The shapes inside a plug-in object keep any colours its script gives them.
- A class that arrives with something you paste or reference brings its description, but
  isn't used at creation until you tick it. A class you import by itself keeps the setting.

### Class markers and text styles

The same **Attributes ▸** menu has:

- **Markers**: arrowheads or other marks for the ends of the class's lines, arcs and open
  polylines that have none of their own.
- **Text Style**: the text style for the class's text, notes, dimensions and tags that
  have no text style of their own. Object Info then shows **Class Style (name)** as their
  text style. See [Text](text.md).

### Class tags

Tags are words that group classes across the name tree, such as `print` or `FOH`. Give a
class tags in **Tools ▸ Organization…** (select it, **Edit…**, **Tags**, separated by
commas). Use them in the Organization dialog's saved filters, and rename or delete a tag
everywhere with **Class Tags List…**. See [Organization](organization.md).

## Layer Options and Class Options

These decide what you see and can touch outside the active layer or class. Choose them
from **View ▸ Layer Options** and **View ▸ Class Options**, from the buttons beside the
active layer and class on the View bar, or from the pop-ups at the top of the Navigation
palette.

| Mode | Others are | Snap to others | Edit others |
|---|---|---|---|
| Active Only | hidden | no | no |
| Gray Others | grey | no | no |
| Gray/Snap Others | grey | yes | no |
| Show Others | shown | no | no |
| Show/Snap Others | shown | yes | no |
| Show/Snap/Modify Others | shown | yes | yes |

Keys for Layer Options:

| Key | Mode |
|---|---|
| ⌥⌘3 | Active Only |
| ⌥⌘4 | Gray Others |
| ⌥⌘9 | Show/Snap/Modify Others |
| ⌥⌘6 | Show Others |

Class Options is saved with the drawing. Switching it to a mode that can't edit other
classes takes their objects out of the selection.

## Tidy up

- **Tools ▸ Purge…** lists classes, symbol definitions, record formats, empty design
  layers, fixture types, fills and styles that nothing uses. Tick what should go and click **Purge** (one undo step).
- **Tools ▸ Batch Rename…** renames classes, design layers, sheet layers, symbol
  definitions or saved views in one go: find and replace, change case, add a prefix or
  suffix, and number them (`#` in the prefix or suffix numbers the names in order, from
  **Number from**). The list below shows each name before and after.

## Limits

- Layer Options isn't saved with the drawing; Class Options is.
- Deleting a layer from the Navigation palette doesn't ask first (⌘Z undoes it).
- The Navigation palette can't delete a class; use the Organization dialog.

## See also

- [Organization](organization.md)
- [Saved views](saved-views.md)
- [Viewports](viewports.md) (layer and class visibility per viewport)
- [Attributes](attributes.md)
