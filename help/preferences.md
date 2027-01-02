# Preferences and Document Settings

[← Guide](README.md)

VectorCraft keeps two kinds of settings: **VectorCraft Preferences**, which are yours and
apply to every drawing, and **Document Settings**, which are saved in the drawing and
travel with it. This page covers both, and the Tools commands that look after a file:
Origin, Purge, Optimise Models, Check File Health and Compress Images.

## VectorCraft Preferences

![VectorCraft Preferences on the General page](../images/preferences-general.png)

Open them with **VectorCraft ▸ Settings…** (`⌘,`) or **Tools ▸ Options ▸ VectorCraft
Preferences…**.

Pick a page on the left. Changes show at once; **OK** keeps them, **Cancel** puts back
what you had when the window opened, and **Reset** returns the page you are looking at to
VectorCraft's own settings. Point at a setting to see more about it.

### General

| Setting | Does |
|---|---|
| **Light/Dark theme** | Sync with system, Light or Dark |
| **Show the splash screen at launch** | |
| **View Bar ▸ Mode** | Regular, Auto-hide or Compact |
| **Show group labels** | The small label under each View bar group (not in Compact) |
| **Show rulers** / **Show scroll bars** | Along the drawing's edges |
| **Show document tabs** | The row of tabs over the drawing (also **View ▸ Show ▸ Show Document Tabs**) |
| **Black background** | Plan and sheets on black: black lines and text show white, white fills black. Printing and export are unchanged |
| **Show the view cube in 3D views** | |
| **Control Sizes** | Small, Medium or Large controls and text throughout the window |

#### Undo and updates

| Setting | Does |
|---|---|
| **Maximum number of undos** | 1 to 100 |
| **Check for updates** | Never, Daily, Weekly or Monthly. Only in the installed Mac app |

### Display

| Setting | Does |
|---|---|
| **Show the origin in plan** | Marks the drawing's origin in Top/Plan. It isn't printed |
| **Curve resolution** | Low, Medium, High or Very High: how smoothly circles, arcs and ovals are drawn on screen. Higher is smoother and slower. Exports keep their own |
| **Show linked text** | Colours text filled in from records, data tags and title blocks. See [Records](records.md) |

#### 3D views

**Remember render mode and projection for 3D views**: the next session starts 3D views the
way the last one left them.

**Light detail**: Full, Medium or Low. In a big show nearly everything a 3D view has to draw is the
lights' bodies. Medium leaves out screws, feet and vents and draws curves with fewer facets: about 40% of
the faces. Low is about 20%, and still has each light's shape, size and lens. It changes the drawing's 3D
views on this computer only. Renders, exports and the plan keep full detail.

### Editing

| Setting | Does |
|---|---|
| **Offset duplications** | **Edit ▸ Duplicate** places the copy a grid step to the right and down, rather than on top |
| **Mouse wheel zooms** | A mouse wheel zooms about the cursor; trackpad scrolling still pans |

#### Mouse and selection

| Setting | Does |
|---|---|
| **Use full screen cursor** | Crosshair lines across the whole drawing (not in 3D views) |
| **Highlight what a click would pick** | |
| **Selection box size** | How near, in screen pixels, a click picks an object (2–20 px) |
| **Snap box size** | How near the cursor snaps (4–40 px). Works best a little larger than the selection box |
| **Two-finger trackpad rotation turns the plan** | See [Plan rotation](plan-rotation.md) |
| **Arrows pan** | How far the arrow keys pan, as a share of the view |
| **⇧ arrows nudge by** | **Pixels** (on screen) or **Distance** (in the drawing, mm) |

`⇧⌘` + arrows nudge a grid step; `⌘↑` `⌘↓` change the active layer and `⌘←` `⌘→` the
active class.

### Files

| Setting | Does |
|---|---|
| **Autosave every** … **minutes** / **operations** | On by default, every 15 minutes |
| **Confirm before save** | Ask ("Save … now?") each time |
| **Overwrite original file** | Save over the drawing itself |
| **Save a backup copy to** | Keep dated copies instead (the default): in a "VC Backup" folder beside the file, or a **Folder** you choose |
| **Number of backups to save** | 1 to 99 (3 by default); older ones are deleted |

Backups are named like "Plot Backup 2026-12-06 143005.vcd". Untitled drawings are backed
up to a separate subfolder per tab under `Backups` in VectorCraft's settings
folder. A custom folder keeps [separate histories](opening-files.md#recover-a-drawing)
for same-named drawings at different paths.

#### New worksheets

**Rows** and **Columns** a new worksheet starts with (6 and 4 by default). See
[Worksheets](worksheets.md).

#### Project Sharing

**Your name in projects**: shown beside the layers you check out of a shared project.
Empty means the computer's login name. See [Project Sharing](project-sharing.md).

#### Settings folder

Shows the folder VectorCraft keeps your settings, workspaces and shortcuts in, with
**Show in Finder**:

- Mac: `~/Library/Application Support/VectorCraft`
- Windows: `%APPDATA%\VectorCraft`

Preferences are saved there as `Preferences.json`. Backups of untitled drawings go in its
`Backups` folder.

### Quick Search

What **Tools ▸ Quick Search…** looks through:

| Setting | Does |
|---|---|
| **Search menu commands** | |
| **Search tools** | |
| **List commands that can't run now (greyed)** | Off by default |
| **Matches listed** | 3 to 40 (12 by default) |

#### Smart Options

The Smart Options ring opens round the cursor while you hold its key over the drawing,
holding the tools you used last; let go over one to pick it.

| Setting | Does |
|---|---|
| **Show the Smart Options ring while its key is held** | On by default |
| **Key** | A letter; `E` by default |
| **Size** | Small, Medium or Large |

### Remote Control

**Allow a button controller to drive VectorCraft** (off by default) and its **Port** (9760 by
default, on 127.0.0.1 only). **Command list…** shows every command. See
[Stream Deck and button controllers](stream-deck.md).

## Document Settings

![Document Preferences](../images/preferences-document.png)

These are under **File ▸ Document Settings ▸** and are saved in the drawing. Each change
is one undo step.

### Document Preferences…

**Display**:

| Setting | Does |
|---|---|
| **Grid spacing** | The grid drawn on design layers, and its snap |
| **Black and white only** | Lines and text in black, fills in white, on screen and in PDF and SVG. DXF and DWG keep their colours |
| **Zoom line thickness** | Line weights get thicker as you zoom in, as they will print |
| **Adjust flipped text** | Text that would read upside down, on rotated symbols and labels, is turned to read |
| **Show drop shadows** | The [shadows](attributes.md#drop-shadows) given to plan shapes and text, on screen and in print |
| **Use layer colours** | Each design layer's objects in the layer's own pen and fill colours. When on, a table lists the design layers: tick **Pen** or **Fill** and pick the colour |

**Dimensions** sets how dimensions look, and **Settings…** on the Dimension tool's bar opens it too. Sizes are as printed; the layer scale enlarges
them on the drawing.

| Setting | Does |
|---|---|
| **Standard** | ASME, ISO, Arch, DIN, JIS, or one you saved; "Custom" when the settings below match none |
| **Markers** | Filled arrow, Open arrow, Slash or Dot |
| **Text height**, **Marker length**, **Extension line gap**, **Extension past line**, **Baseline spacing** | In mm |
| **Dual dimensions** | Off, or a second unit shown beside the first |
| **Save standard** | Type a name and click **Save** to keep the current settings as a standard of your own. Delete one with **×** beside its name |

### Production Preferences…

Also on **File ▸ Document Settings ▸ Production Preferences…**. It sets the classes
new lighting objects go in, whether hanging positions number their units, the label
legend new devices show, whether devices are filled with their colour, how devices follow
their focus points (turn to them, show focus lines), and the table of DMX universes. See
[Lighting design overview](lighting.md).

### Units…

![The Units dialog](../images/preferences-units.png)

**Length**: Millimeters, Centimeters, Meters, Inches or Feet & Inches. Lengths are shown
and typed in these units; the dialog shows how a 12.5 m span will read. Dual dimensions
are set in Document Preferences.

### Geolocation…

Where the venue is: **Latitude** and **Longitude** (north and east positive), **Height
above sea level**, and **True north**, turned anticlockwise from the drawing's up. IFC
exports carry the site's position. **Clear Location** removes it.

### Patterns…

Eight-by-eight dot patterns kept in the drawing. A drawing with none of its own shows a
starting set, which is saved with it once you change or use one (just opening the
dialog doesn't change the file). Click a pattern to edit it, click dots to turn them on or
off, and use **New** and **Delete**. **Make Fill** (or **Update Fill**) turns the pattern
into a tile fill for the Attributes palette's Fill, in the **Dots** and **Background**
colours (or a clear background) at the printed **Size** you set. See
[Fills](fills.md).

## File Info…

**File ▸ File Info…** holds the **Show name**, **Venue**, **Designer** and **Date** that
title blocks and paperwork show. Below them it lists the file's path and size and how many
objects, design and sheet layers, classes, symbols and lighting devices it has.

## Tools that look after a file

![Check File Health](../images/preferences-health.png)

### Origin

- **Tools ▸ Origin ▸ Center Drawing on Internal Origin** moves everything on the design
  layers (locked objects too) so the middle of the drawing is at the origin. Sheet
  viewports keep showing the same part of the drawing. Useful after importing a DWG drawn
  far from its origin.
- **Tools ▸ Origin ▸ Set User Origin…**: type the **X** and **Y** of a point, or click
  **Selection's centre** or **Internal origin**. The rulers and the X / Y in the status
  bar then count from it. Nothing in the drawing moves. It is kept with the drawing; set
  it back to the internal origin to clear it.

### Purge…

**Tools ▸ Purge…** lists what nothing in the drawing uses: classes, symbol definitions,
record formats, empty design layers, fixture types, fills, line types, materials and styles. Tick
what should go, then click **Purge**. One undo step. See
[Resource Manager](resource-manager.md#purge-unused-resources).

### Optimise Models

**Tools ▸ Optimise Models…** makes heavy imported models lighter, in the whole drawing or in
the selection. It shows the meshes, faces and points now and after before you click
**Optimise**, with pictures of the model that changes most. One undo step.

| Level | What goes |
|---|---|
| Conservative | Only what can't be seen: objects and faces that are there twice, and faces with no area |
| Standard | Also parts up to 10 mm across, meshes named bolt, screw, nut, washer or rivet, and text, dimensions and construction lines inside models. Points within 1 mm become one |
| Aggressive | The same with parts up to 50 mm and points within 10 mm, and meshes that look alike joined. For scenery seen from far off |
| Boxes | A plain box for each symbol, and for each mesh outside one |

Change any of the numbers and words to suit. A part is a piece of a mesh that touches nothing
else in it.

- **Keep the originals** holds the models as they were in the drawing, so **Restore Originals**
  in the same window can put them back later, even after saving. They return to where they were,
  with changes made to them since lost. **Discard Originals** makes the file smaller.
- Only imported meshes change. Equipment, walls and solids drawn here, locked objects and
  objects with records stay as they are.
- A mesh with a picture mapped on it keeps its points, so the picture stays in place.
- A model made of nothing but small parts keeps them.
- Construction lines are unfilled lines in a class with Construction, Defpoints or Guide in its name. Lines
  drawn straight on a layer stay: [**Modify ▸ Guides ▸ Clear Guides**](modify.md) removes your own.
- There is no picture of a model with more than 1.5 million faces.

### Check File Health

**Tools ▸ Check File Health** opens a window that counts problems, with a tick where there
are none:

| Check | Fixed by **Fix** |
|---|---|
| Objects with broken coordinates | Removed |
| Lines with no length | Removed |
| Empty groups | Removed |
| Devices hung on missing positions | Unhung |
| Hoists linked to missing objects | Unlinked |
| Objects sharing an id | Reported only |
| Unused classes | Reported only: use **Tools ▸ Purge…** |

The counts update as you work while the window is open. **Fix** is one undo step.

### Compress Images…

**Tools ▸ Compress Images…** makes the pictures in the drawing smaller. Pictures larger
than the **largest side** you set (1600 px by default) are shrunk, and opaque ones are
stored as JPEG at the **JPEG quality** you set (80 by default) where that is smaller. A
picture is only replaced if the result is smaller. The status bar reports the size before
and after. Greyed when the drawing has no pictures.

## Limits

- There is one length unit per drawing (no separate area or volume units).
- Check for updates works only in the installed Mac app.

## See also

- [Workspaces](workspaces.md): palette layout, menus and keys
- [Keyboard shortcuts](shortcuts.md)
- [Opening and saving files](opening-files.md): autosave and backups
- [Troubleshooting](troubleshooting.md)
