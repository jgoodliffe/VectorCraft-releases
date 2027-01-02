# The Resource Manager

[← Guide](README.md)

Resources are the named things a drawing keeps and reuses: symbols, fixture types,
hatches, gradients, line types, materials, styles, record formats, worksheets and more.
The docked **Resource Manager** lists them compactly; the floating **Resource Browser**
shows them as thumbnails with a preview. Both also reach the built-in equipment
libraries and resources in other files.

## Open it

- **Window ▸ Palettes ▸ Resource Manager** shows the docked palette.
- **Window ▸ Palettes ▸ Resource Browser** (⌘R) opens the floating browser.

The Resource Manager has tabs across the top: **This File**, **Libraries**, **Other
Files** and, when Vectorworks is installed on this computer, **Vectorworks**.

## This File

The **This File** tab starts with four buttons:

| Button | What it does |
|---|---|
| **Create from Selection…** | Makes a symbol from the selected objects. See [Symbols](symbols.md). |
| **Add Fixture Library** | Adds VectorCraft's generic fixture symbols. |
| **Import GDTF…** | Adds fixture types from `.gdtf` files. |
| **GDTF Share…** | Signs in to GDTF Share with your own account and adds fixture types from there. See [GDTF and MVR](gdtf-mvr.md). |

Below them, each kind of resource has its own section, with a count. Click a heading to
expand it.

| Section | In it |
|---|---|
| **Fixture Types** | Click a type to draw lighting devices with it. **Edit…** changes its defaults (name, maker, wattage, weight, beam and field angle, outline, symbol, photometry); **Remove** removes it, and devices keep their data. |
| **Record Formats** | **New Record Format…**; click a name to edit it; **Duplicate**, **Delete** (detaches it from every object). See [Records](records.md). |
| **Tag Styles** | The data tag styles; **Delete** leaves the tags with their settings. See [Data tags](data-tags.md). |
| **Worksheets** | **New Worksheet…**, **Import…**, and the file's worksheets. See [Worksheets](worksheets.md). |
| **Report Layouts** | **Place** puts a new table laid out like this; **Delete** leaves tables with their settings. See [Paperwork](paperwork.md). |
| **Materials** | See [Materials](#materials). |
| **Text Styles** | **+ New Text Style…**, **Edit…**, **Dup** and **×** (objects using it become unstyled). See [Text](text.md). |
| **Wall Styles** | **+ New Wall Style…**; click one to draw with it. See [Walls](walls.md). |
| **Door & Window Styles** | The file's door and window styles, with **Duplicate**. |
| **Scripts & Plug-ins** | **Run** a command script, **Place** a plug-in object, **Edit…** either. See [Scripts](scripts.md). |
| **Hatches**, **Gradients**, **Line Types**, **Image Fills**, **Tiles** | See [Fills](fills.md) and [Line types](line-types.md). |

The file's symbols come last, each with a thumbnail and how many are placed (and how
many other symbols hold it), grouped by folder.

### Work with a symbol

Click a symbol to show its settings under the list:

- **Name**: type a new name and press Return.
- **Folder**: type a folder name to file it there (`Lighting/Movers` makes a folder
  inside a folder), or pick one from the menu beside it; **(top)** takes it out.
- **Page-based**: it keeps its printed size at any layer scale.
- **Convert to group when placed**: each placement becomes an ordinary group of its
  objects.
- **Place** (the Symbol Insertion tool), **Edit**, **Edit 3D**, **Duplicate** and
  **Delete**. Deleting also deletes its placed instances; the hover text says how many.
  Undo restores them.

See [Symbols](symbols.md) for making and editing symbols.

### Materials

**New…** opens the material editor; **Add Stage Presets** adds Matte Velour, Marley,
Aluminium Truss, Plywood, Cyc, Glass and LED Panel. Each material row has **Edit**,
**Apply** (to the selected objects), **Dup** and **×** (delete).

The editor sets **Name**, **Base Colour**, **Roughness** (glossy to matte),
**Metallic**, **Opacity**, **Emissive** (glow, for LED panels and practicals), an
**Albedo Map**, **Normal Map** and **Roughness Map** (each **Load PNG/JPEG…** or
**Clear**), the map's **Tile Size**, a **Default Mapping** (how the picture lies on objects that set none; see [Rendering](rendering.md#lay-a-texture-on-a-body)), and a **Data** section that worksheets read with
`MATERIAL(name, property)`. Click **Save**.

An object's material is also chosen in the Attributes palette's **3D Material** row. See
[Rendering](rendering.md).

![Materials in the Resource Browser](../images/resource-manager-materials.png)

## The Resource Browser

The Resource Browser (⌘R) is a resizable window with three parts.

- **The source tree** on the left:
  - **This File**: **All Resources**, then each kind with a count, and the folders
    inside each kind.
  - **Libraries**: **All Equipment**, then each built-in category: lights, truss, hoists,
    decks, loudspeakers, LED tiles, projectors, video and control, network devices and
    symbols.
  - **Other Files**: the library files listed under Other Files.
  - **Vectorworks**: the Vectorworks libraries, when Vectorworks is installed.
- **The grid** in the middle: a thumbnail of each resource drawn from the resource
  itself, with its name. Type in **Search** (it matches names and kinds), choose a kind
  in the **All Types** menu, and drag the slider at the top right to change the thumbnail
  size.
- **The preview** on the right: a larger picture, the name, the **Folder**, key facts
  (objects in a symbol, a fixture type's maker, modes, power and weight, a material's
  maps, a wall style's thickness and layers…) and buttons.

![The Resource Browser showing this file's resources](../images/resource-manager-browser.png)

### Search all equipment at once

Click **All Equipment** at the top of **Libraries** and type a maker or model. It looks
through every category together, so *Barco* lists its projectors and its screen processors together. Each one's kind is under its name. The
**All Types** menu narrows it to one kind. In the docked Resource Manager, choose **All
Equipment** in the category menu.

Double-click an item to use it: each one sets up the right tool. **Video and Control**
items (mixers, media servers, LED processors, converters) set up the
[Signal Device tool](tools-signal-flow.md).

![All equipment by one maker in the Resource Browser](../images/resource-manager-all.png)

### Use a resource

Double-click a thumbnail, or click the first button in the preview:

| Resource | Button | What happens |
|---|---|---|
| Symbol | **Place** | The Symbol Insertion tool, ready to place it |
| Fixture type | **Draw Devices** | The Lighting Device tool with this type |
| Material | **Apply to Selection** | Gives the selected objects this material (with nothing selected, opens the editor) |
| Text style, record format | **Edit…** | Opens its editor |
| Wall style | **Draw Walls** | The Wall tool with this style |
| Worksheet | **Open** | Opens the worksheet |
| Report layout | **Place Table** | A new table laid out like this |
| Tag style | **Use with Data Tag** | The Data Tag tool with this style |
| Script | **Run / Place** | Runs a command script, or places a plug-in object |
| Library symbol or fixture | **Add and Place** | Adds it to the file, then places it |
| Other library item | **Use** | Sets up its tool |
| Resource in another file | **Import** | Brings it into this file |

Hatches, gradients and line types have nothing to "use": select one and edit its fields
in the preview pane.

**Drag a symbol onto the drawing** to place it where you let go (in a plan view).

### Rename, duplicate, delete and file resources

Right-click a thumbnail for **Edit…**, **Rename**, **Duplicate**, **Move to Folder** and
**Delete**, as the kind allows. The preview pane has the same buttons, and its name
field renames the resource. Each change is one undo step.

| Kind | Edit | Rename | Duplicate | Delete |
|---|---|---|---|---|
| Symbol | ✓ | ✓ | ✓ | ✓ |
| Fixture type | ✓ | | | ✓ |
| Hatch, gradient, line type | (in the preview) | ✓ | ✓ | ✓ |
| Material, text style, wall style, record format, worksheet | ✓ | ✓ | ✓ | ✓ |
| Report layout | | | | ✓ |
| Tag style | | ✓ | | ✓ |
| Script | ✓ | | | ✓ |

**Folders for every kind.** Every kind of resource in this file can be filed in folders,
not just symbols:

1. Select the resource.
2. In the preview pane's **Folder** field, type a folder name (use `/` to nest, for
   example `Site/Paving`), or pick one from the **▾** menu. **(top)** takes it out of
   any folder.

Or right-click it and choose **Move to Folder**. The source tree lists each kind's
folders; click one to see what is in it and in the folders inside it. A resource keeps
its folder when renamed, and a duplicate goes in the same folder.

![Hatches filed in a Site ▸ Paving folder](../images/resource-manager-folders.png)

## Libraries: the built-in equipment

The **Libraries** tab (and the Libraries part of the Resource Browser) lists the
equipment that comes with VectorCraft:

| Category | Using an item |
|---|---|
| **Lighting Fixtures** | Adds it as a fixture type, with its DMX modes, and picks the Lighting Device tool |
| **Truss** | Sets the Truss tool to that model's profile and width |
| **Hoists** | Sets the Hoist tool to that model's rated load |
| **Stage Decks** | Sets the Stage Deck tool to build from that deck: its size, thickness, weight and rated load |
| **Loudspeakers** | Sets the Loudspeaker tool to that model |
| **LED Tiles** | Sets the Video Screen tool to an LED wall of that tile |
| **Network Devices** | Carries a maker's switch, DMX node or processing unit to the drawing: see [the Network Planner](network-planner.md) |
| **Projectors** | Sets the Video Screen tool to a projection screen with that projector's throw ratio |
| **Symbols** | Generic plan symbols (people, furniture, risers, consoles, backline…); adds it and places it |

Objects drawn with a library model carry its data: weight, rated load, coverage, tile
size, power, lumens and so on. The tools set up with a model are listed under **Tools set
up with**.

To find and use an item:

1. Pick the category from the menu at the top. For fixtures, pick a maker from **All
   makers**, a kind from **All types**, and a sort order (**By name**, **Brightest
   first**, **Lightest first**, **Least power first**).
2. Type in **Search**.
3. Click an item to see its details: for a fixture, its type, size, weight, power, light
   source, output, beam, pan and tilt, each DMX mode's channels and a link to the maker's
   specifications.
4. Double-click it, or click **Use**.

**Favourites and recent.** Click the star at the right of a row to add it to
**★ Favourites**; **Recent** lists the items you used last. Both are kept with your
preferences, not in the drawing.

The figures are for planning; check the maker's current figures before rigging or
powering anything.

The **Edit** menu beside a category adds equipment of your own: see [Your own equipment](video.md#your-own-equipment).

![Robe fixtures in the Libraries tab](../images/resource-manager-library.png)

## Other Files: resources from other drawings

The **Other Files** tab brings resources in from other VectorCraft files.

**Where the files come from.** Every `.vcd` file in your library folder (and its
subfolders) is listed, plus files you add by hand. The folder is
`~/Documents/VectorCraft/Libraries` unless you change it.

- Pick a file from the menu at the top.
- **Add File…** lists another file from anywhere; **Remove from List** takes an added
  file off again.
- **Change…** beside **Folder** picks another library folder.

**Import a resource.**

1. Choose what happens if a resource of the same name is already in this drawing, under
   **If the name is used**:
   - **Keep this file's**: the drawing's own is used.
   - **Replace**: the imported one replaces it in place; instances and devices follow.
   - **Keep both (rename)**: the imported one comes in under a new name ("Chair-2").
2. Type in **Search** to narrow the list.
3. Click a resource to import it. Or click **Import All** for everything except layers.

What can be imported:

- Symbols, with the symbols nested in them and the classes, record formats, fills, line
  types and materials they use.
- Fixture types, with their plan symbol.
- Hatches, gradients, line types, image fills, tiles and materials.
- Text styles, wall styles, and door and window styles.
- Classes (with their attributes), record formats, label legends, tag styles, title block
  styles, Data Visualizations, worksheets, report layouts and scripts.
- Design or sheet layers, as new layers with everything on them.

A row says when the resource is already in this file. An imported symbol is ready to
place; an imported fixture type is ready to draw devices with; an imported label legend
becomes the active one.

**Copy chosen resources to a library.** In the Resource Browser, right-click a resource of
this file (or several picked with ⌘-click), open **Copy to Library** and choose a library
file, or **New Library File…**. If the library already has one of that name, choose
**Replace** or **Keep Both**. Undo doesn't take it back out of the library.

**Make a library file from a whole drawing.** **Save This File's Resources to the Folder…** saves a new file
holding this drawing's resources (everything except its layers) in the library folder,
named after the drawing. It is then listed here in every drawing.

## Vectorworks

When Vectorworks is installed on this computer, the **Vectorworks** tab browses its
libraries and imports symbols, fills, line types and record formats from them. See
[Vectorworks libraries](vectorworks-libraries.md).

## Purge unused resources

**Tools ▸ Purge…** lists what nothing in the drawing uses, by kind. Tick a whole kind or
single items, then click **Purge**. Undo puts them back.

- **Classes**, **Symbol definitions**, **Record formats**, **Empty design layers** and
  **Fixture types** start ticked. A fixture type's own plan symbol goes with it when nothing
  else draws it.
- **Hatches**, **Gradients**, **Line types**, **Image fills**, **Tiles**, **Materials**,
  **Text styles**, **Wall styles** and **Door and window styles** start unticked, as a new
  drawing comes with some that you may still want.
- **Tag styles**, **Title block styles** and **Worksheets not on the drawing** start unticked
  too. A worksheet is left out of the list when it is placed, in a publish set, linked to an
  Excel workbook, or named by another worksheet or a script.

Something used only by an item you leave unticked is kept: a tile's picture, or an empty
class's hatch.

The None and Dimension classes, the active class and the classes the Spotlight objects
are set to use are never purged, nor the last design layer or a layer a viewport or
reference uses.

## Limits

- Purge doesn't list report layouts or scripts, as nothing in a drawing refers to them;
  delete those yourself.
- The symbol that draws a title block style's box is kept while the style is there. Purge the
  style first, then open Purge again for the symbol.
- Image fills, tiles and door and window styles are only in the docked Resource Manager,
  not the Resource Browser.
- Only symbols can be dragged out of the Resource Browser. Resources can't be dragged
  between open files; use Other Files or copy and paste.
- **Copy to Library** can't change a file that is open or a shared project.
- Fixture types, report layouts and scripts can't be renamed in the Resource Browser.

## See also

- [Symbols](symbols.md)
- [Fills](fills.md) and [Line types](line-types.md)
- [Vectorworks libraries](vectorworks-libraries.md)
- [GDTF and MVR](gdtf-mvr.md)
- [Lighting devices](lighting-devices.md)
- [Palettes](palettes.md)
