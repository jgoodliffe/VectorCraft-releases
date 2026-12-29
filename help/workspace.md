# The window

[← Guide](README.md)

What each part of the VectorCraft window is for, from the menu bar down to the status
bar. Use this page to find tools, palettes and commands.

![The VectorCraft window with the sample plot](../images/workspace-window.png)

From the top:

1. The **menu bar**, and below it the window's title strip with the drawing's name.
2. The **View bar**: groups of view, layer, class, snapping and zoom controls.
3. The **Tool bar**: Auto-Plane, the working plane, and the active tool's modes.
4. The **document tabs**, one for each open drawing.
5. In the middle, the **drawing area**, with rulers along its top and left, scroll bars
   along its right and bottom, and the navigation graphic in its bottom-left corner.
6. Down the left, the **Basic** and **Tool Sets** palettes. Down the right, **Object
   Info**, **Live Preview** and **Navigation**. The **Resource Manager** waits as a tab on the
   drawing's right edge, and **Attributes** as a tab at its bottom left. See
   [Palettes](palettes.md).
7. The **status bar** along the bottom.

## The menu bar

The menu bar includes **VectorCraft**, **File**, **Edit**, **View**,
**Modify**, **Model**, **Spotlight**, **Tools**, **Text**, **Window** and **Help**.

- **VectorCraft** holds About VectorCraft, Check for Updates…, **Settings…** (⌘,), the
  standard Hide and Services items, and Quit VectorCraft (⌘Q). Settings… opens
  **VectorCraft Preferences**, which **Tools ▸ Options ▸ VectorCraft Preferences…** also
  opens.
- **Help** holds VectorCraft Manual, Keyboard Shortcuts, What's New, Release Notes and
  Acknowledgements.
- Commands that can't run at the moment are greyed out. Commands that switch something
  on or off show a check mark when on.
- A workspace can hide menu commands and add menus of its own. See
  [Workspaces](workspaces.md).

![The View menu open](../images/workspace-menu-view.png)

Menus show keyboard shortcuts beside each command. See
[Keyboard shortcuts](shortcuts.md).

## The title strip

Above the View bar, the drawing's name sits in the middle of the strip, with "— Edited"
after it while there are unsaved changes. Drag the strip to move the window;
double-click it to zoom the window to fill the screen and back.

## The View bar

The View bar runs across the top in groups, each with a small label under it:

| Group | What it holds |
|---|---|
| **View** | **Previous View** and **Next View**; **Align Plane** (look square at the working plane, or the layer plane); **Saved Views**, a pop-up of the drawing's saved views. |
| Standard view | The view pop-up (Top/Plan, the standard 3D views and the saved views) and, in 3D, the projection (Orthogonal or Perspective). |
| **Layers/Classes** | **Layer Options** and the active layer pop-up (design layers, then sheet layers); **Class Options** and the active class pop-up. |
| **Visualization** | The render mode (3D views only; plan views draw in wireframe), with the sketch style beside it in Sketch mode; and the Data Visualization switcher. |
| **Plan Rotation** | **Rotate Plan…** and the angle the plan is shown turned. See [Plan rotation](plan-rotation.md). |
| **Text** | Font, size, bold, italic, underline and alignment. See [Text](text.md). |
| **Snapping** | A toggle for each snap: Snap to Grid, Snap to Object, Snap to Intersection, Snap to Distance, Smart Points, Snap Perpendicular and Snap Tangent. **Suspend** turns snapping off for now; **Settings** sets the snaps up. See [Snapping](snapping.md). |
| **Zoom** | The zoom percentage pop-up (25% to 800%, Zoom In, Zoom Out), **Fit to Objects** (⌘6) and **Fit to Page Area**. |
| **Scale** | The active design layer's scale. Click it to pick another. |
| **View Bar** | The bar's own **Settings**, always at the right end. |

Hover over any control for its name. Groups that don't fit the window's width move into
a pop-up button at the end of the bar (**More of the View bar**).

### Set the View bar up

Click **Settings** at the right end of the View bar to choose:

- **Regular**: two rows of controls per group, with labels.
- **Auto-hide**: as Regular, but hidden until the pointer goes to the top of the window.
- **Compact**: one row, smaller, without labels.
- **Show Group Labels**: the labels under the groups, on or off.
- **View Bar Options…**: which groups show. **Window ▸ View Bar Options…** opens the
  same window.

The same mode and labels choices are in **VectorCraft ▸ Settings…**, **General** pane.

## The Tool bar

The Tool bar is the row under the View bar. From the left:

- **Auto-Plane**: in 3D views, drawing starts on the face of the object under the
  pointer. It does nothing in plan.
- **The working plane pop-up**: **Layer Plane**, the drawing's saved working planes, and
  **Working Planes…** to manage them. See [Working planes](working-planes.md).
- **The active tool's modes**: each group of modes is a row of icon buttons; hover for
  each mode's name. The keys `U`, `I`, `O`, `P`, `[` and `]` step through the first to
  sixth group.
- **The tool's preferences button**, at the right end: opens *Tool Name* **Tool
  Preferences** with the tool's settings (sizes, counts, names). It is greyed out for a
  tool with nothing beyond its modes. Picking another tool closes it.

See [Drawing](drawing.md) for how tools and their modes work.

## The drawing area

On design layers the drawing sits on a cream background, with the printable page drawn as
a grey frame and the grid drawn over the page only. The page is the smallest standard
sheet that holds the drawing at the active layer's scale (ISO sizes for metric drawings,
US sizes for imperial ones), unless **File ▸ Page Setup…** chose one.
**View ▸ Zoom ▸ Fit to Page Area** (⌘4) zooms to it.

For a dark drawing area, turn on **Black background** in **VectorCraft ▸ Settings…**,
**General** pane: black lines and text then show white and white fills black. Printing
and export are unchanged.

### Rulers and scroll bars

Rulers run along the top and left of the drawing, scroll bars along its right and bottom.

- The rulers count in the drawing's units and real sizes, so a 1:50 layer's ruler reads
  metres on the ground, not on the paper. They follow panning, zooming and plan rotation,
  and a mark follows the pointer.
- They count from the user origin if you have set one (**Tools ▸ Origin ▸ Set User
  Origin…**).
- Drag a scroll bar's thumb to move round the drawing and its page.
- **View ▸ Show ▸ Show Rulers** and **Show Scroll Bars** turn each on or off. So do the
  **Document Window** settings in the **General** pane of the preferences.

There are no rulers or scroll bars in 3D views.

### The navigation graphic

In the bottom-left corner of the drawing a small tile says **2D** or **3D** and names the
view, for example Top/Plan or Right Isometric. Beside it are the drawing's axes: X and Y
in plan (turned with a rotated plan), or X, Y and Z as the camera sees them in 3D.

Click the tile for a pop-up of Top/Plan and the standard views.

### The view cube

In 3D views a view cube sits in the drawing's top-right corner. Click a face, edge or
corner to turn to that view, or drag it to orbit. Turn it off with **Show the view cube in
3D views** in the **General** preferences. See [3D views](3d.md).

### The Exit Group button

While you edit a group or a symbol, an **Exit Group** (or **Exit Symbol**) button shows
in the drawing's top-right corner. Click it to go back to the drawing.
**Modify ▸ Exit Group** (⌘]) and a double-click outside the group do the same.

**Window ▸ Exit Group Options…** turns the button off or moves it to the top-left
corner.

## Document tabs

Each open drawing has a tab above the drawing area.

- Click a tab to switch to that drawing. **Window ▸ Next Tab** and **Previous Tab** step
  through them.
- A ● before the name means unsaved changes.
- Click the **×** on a tab, or click the tab with the middle mouse button, to close it.
- Click **+** at the end of the row for a new, empty drawing, as **File ▸ New Tab**
  (⌥⌘N) does.
- **View ▸ Show ▸ Show Document Tabs** (also **View ▸ Show ▸ Show Document Tabs**) hides or
  shows the row.
- **Window ▸ Undock Current Document** opens the current drawing in a second VectorCraft
  window of its own and closes its tab here. The drawing must be saved with no changes
  since, and another drawing must be open.

Copy and paste work between tabs. See [Open, save and back up drawings](opening-files.md)
for opening drawings in tabs.

## The status bar

The status bar runs along the bottom of the window.

- **Left**: the active tool, its mode and what to do next, for example
  "Rectangle Tool 1: Corner to corner Mode. Click to set the first corner."
- **Right**: the last message (hover to read all of it); with a selection, how many
  objects are selected and the width (W) and height (H) of the selection; then the
  pointer's X and Y. With the plan rotated, the angle shows beside them.

X and Y count from the user origin if one is set.

While you draw, a floating **data bar** beside the pointer shows the position, then the
length and angle; press `Tab` to type exact values. **Window ▸ Data Bar Options…** turns
it off or sets its distance from the pointer. See [The data bar](data-bar.md).

## Right-click menus

Right-click in the drawing (plan views) for a menu of what applies there. Commands that
can't run are left out rather than greyed.

- **On an object**: Cut, Copy, Paste, Duplicate, Clear; Edit Group or Edit Symbol, Group,
  Ungroup, Create Symbol…; **Send** (to front, forward, backward, to back); the rotate and
  flip commands; Join Walls; Lock and Unlock. For lighting devices: a **Lighting Device**
  submenu (Select Lighting Devices of This Type, on This Position or with This Focus;
  Turn Lighting Devices On/Off), Change Trim Height of System…, Focus Lighting Devices…,
  Focus Lighting Devices Along Path…, Attach Selected Devices and Hoists to Positions and
  an instrument schedule to place. Last, Object Info. Right-clicking an object that isn't
  selected selects it first.
- **On empty space**: Paste, Paste in Place, Select All, Deselect All, Fit to Objects,
  Zoom In, Zoom Out, Save View…, Exit Group or Exit Symbol, and File Info….

Layers, classes and resources in the palettes have right-click menus of their own: see
[Palettes](palettes.md) and [Layers and classes](layers-classes.md).

## Quick Search

**Tools ▸ Quick Search…** finds any menu command or tool by name.

1. Choose **Tools ▸ Quick Search…**.
2. Type part of a name, for example "rect". Matches list as you type, each marked
   **Command** or **Tool**.
3. Use ↑ and ↓ to pick one and press `Return` to run it, or click it. `Esc` closes the
   search.

![Quick Search](../images/workspace-quick-search.png)

The **Quick Search** preferences pane chooses whether it searches commands, tools or
both, whether it lists commands that can't run now (greyed), and how many matches it
lists.

## The Smart Options ring

Hold `E` with the pointer over the drawing and a ring of the tools you used last opens
round the pointer. Move onto a tool and let go of `E` to pick it. The ring holds up to
eight tools, filled out with the first Basic tools.

The **Smart Options Display** preferences pane turns the ring off, changes its key (any
letter) and sets its size (Small, Medium or Large).

## Workspaces

A workspace is your palette layout, keyboard shortcuts and menu changes, saved under a
name. **Tools ▸ Workspaces ▸** saves, switches and edits them. See
[Workspaces](workspaces.md).

## The Resource Browser

The Resource Browser (**Window ▸ Palettes ▸ Resource Browser**, ⌘R) is described with the
Resource Manager: see [Resource Manager](resource-manager.md).

## Appearance and preferences

VectorCraft follows the Mac's Light or Dark appearance, and switches when the Mac does.
To fix it to one, open **VectorCraft ▸ Settings…**, **General** pane, and set
**Light/Dark theme** to Light or Dark (**Sync with system** is the default). The same
pane sets the size of controls and text (**Control Sizes**).

![The window in the dark appearance](../images/workspace-dark.png)

The preferences panes are General, Edit, Display, Session, 3D, Autosave and Backup,
Interactive, User Folders, Smart Options Display, Quick Search, Worksheet and Project
Sharing. See [Preferences](preferences.md).

## Limits

- The status bar has no notifications bell.
- There is no Phasing group in the View bar: VectorCraft has no construction phases.
- Right-clicking in a 3D view gives the object menu only when something is already
  selected.
- Rulers can't be dragged to make guides.

## See also

- [Palettes](palettes.md)
- [Drawing](drawing.md) · [Snapping](snapping.md) · [The data bar](data-bar.md)
- [3D views](3d.md)
- [Keyboard shortcuts](shortcuts.md)
