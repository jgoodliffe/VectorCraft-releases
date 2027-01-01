# Open, save and back up drawings

[← Guide](README.md)

How to start, open, save and close drawings, keep templates, and let autosave keep
backups. For what each other format brings across, see [File formats](files.md).

![The File menu](../images/opening-files-menu.png)

## Start a drawing

| Command | Key | What it does |
|---|---|---|
| **File ▸ New** | ⌘N | A new, empty drawing in place of the current one. If the current one has unsaved changes, you are asked to save them first. |
| **File ▸ New Tab** | ⌥⌘N | A new, empty drawing in a tab of its own. The **+** at the end of the document tabs does the same. |
| **File ▸ Demo Projects ▸ Sample Lighting Plot** | | The sample studio-theatre plot, in place of the current drawing. |
| **Window ▸ Home Screen** | | A small window to start from: see below. |

A new drawing counts in millimetres, has two design layers (Stage and Lighting) at 1:50,
and the standard classes. Change the units in **File ▸ Document Settings ▸ Units…**.

Untitled drawings are named Untitled, Untitled 2 and so on until you save them.

### The Home Screen

![The Home Screen](../images/opening-files-home.png)

**Window ▸ Home Screen** offers:

- **New Drawing**: an empty drawing in a new tab.
- **Open…**: a file, in a new tab.
- **Sample Lighting Plot**: the sample, in place of the current drawing.
- **Templates**: each template you have saved. Click one for a new untitled drawing made
  from it, in a new tab.

### Templates

A template is a drawing you start others from: its layers, classes, resources, settings
and any objects all come across.

1. Set up a drawing the way you want new ones to start.
2. Choose **File ▸ Save as Template…**.
3. Type a name and click **Save**.

Templates are `.vcd` files in the `Templates` folder of VectorCraft's settings folder
(see [Install and update](install.md#your-settings-folder)). To rename or remove one,
rename or delete its file there. A `.vcd` you copy into that folder shows up as a
template too.

## Open a drawing

| Command | Key | What it does |
|---|---|---|
| **File ▸ Open…** | ⌘O | Opens a file in place of the current drawing (asking to save changes first). |
| **File ▸ Open in New Tab…** | | Opens a file in a tab of its own. If the file is already open, VectorCraft switches to its tab. An empty, untouched untitled drawing is replaced rather than kept. |

Both list every kind of file VectorCraft opens: **All Readable Files**, or one kind at a
time (VectorCraft Document, MVR, Vectorworks, DWG or DXF, IFC, GDTF).

| File | What happens |
|---|---|
| `.vcd` (VectorCraft) | Opens as it was saved, with its view panes. |
| `.vwx` (Vectorworks) | Read in the background, then the **Import Vectorworks** dialog. |
| `.mvr` (My Virtual Rig) | Read in the background, then the **Import MVR** dialog. |
| `.dwg`, `.dxf` | Read in the background, then the **Import DWG** or **Import DXF** dialog. |
| `.ifc` | Imported straight away. |
| `.gdtf` | Added to the open drawing as a fixture type. The Lighting Device tool then places it. |

### Links to a drawing

A link that begins with `vectorcraft://open` opens a drawing on this computer and selects objects in it.
**Show in VectorCraft** in the Visualiser app makes them.

- If the drawing isn't open yet, VectorCraft shows where it is and asks first. Open it only if you know it.
- If it is open, VectorCraft goes to its tab, and changes you haven't saved stay as they are.
- A link only opens and shows. It can't save, change, import or print anything.
- A link that comes while a dialog is open or DMX is being recorded waits until that is done.

### What happens with another app's file

A Vectorworks, MVR, DWG, DXF or IFC file never replaces itself on disk. It becomes a new,
untitled VectorCraft drawing named after the file, as **File ▸ Import** would bring it in.

The import dialogs let you choose what comes in:

- **Import Vectorworks**: whether to bring the sheet layers and their viewports, whether
  to bring objects in classes the file hides, and whether to keep the file's coordinates
  or centre the drawing on the origin.
- **Import MVR**: the import mode (data and geometry, data only, or geometry only),
  whether to update existing objects only, which kinds of object to bring (lighting
  devices; positions, truss, hoists and rigging points; other scene objects), and the
  position.
- **Import DWG / Import DXF**: how the file's layers, units and blocks come across. See
  [DWG and DXF](dwg-dxf.md).

When you save the result, VectorCraft asks where, and offers the original file's name
with `.vcd`.

## Open files from the Finder

VectorCraft tells macOS which files it opens, so you can open them from outside the app:

- **Double-click** a `.vcd` file. VectorCraft is the owner of `.vcd` files.
- **Open With**: right-click an `.mvr`, `.vwx`, `.dwg`, `.dxf`, `.ifc` or `.gdtf` file
  and choose **Open With ▸ VectorCraft**. For these VectorCraft is offered as an
  alternative, so another app may stay the default. To make VectorCraft the default, use
  the Finder's **Get Info ▸ Open with ▸ Change All…**.
- **Drop files on VectorCraft's Dock icon**.
- From Terminal: `open -a VectorCraft plot.mvr`, or run the program inside the app with
  the file's path:

  ```
  /Applications/VectorCraft.app/Contents/MacOS/VectorCraft ~/Shows/plot.vcd
  ```

  `--sample` in place of the path opens the sample plot.

Files opened this way go to their own tabs, exactly as **File ▸ Open in New Tab…**. If you
drop several files at once they open one after the other; a file waits while an import
dialog or a save question is open.

Where LibreOffice is installed it claims `.dxf` files under its own type, so a DXF may not
list VectorCraft. Use **File ▸ Open…** in VectorCraft instead.

## Close drawings

- **File ▸ Close** (⌘W) closes the current drawing's tab, asking to save changes. Closing
  the last tab leaves an empty untitled drawing.
- **File ▸ Close All** closes every tab. Drawings without changes close at once; for each
  one with changes you are asked **Save**, **Don't Save** or **Cancel**. Cancel stops
  there.
- Clicking the **×** on a document tab, or clicking a tab with the middle mouse button,
  closes that tab.
- **VectorCraft ▸ Quit VectorCraft** (⌘Q) asks about each drawing with changes. With more
  than one, **Don't Save Any** discards them all.

## Save

| Command | Key | What it does |
|---|---|---|
| **File ▸ Save** | ⌘S | Saves the drawing. The first time, it asks for a name and place. |
| **File ▸ Save As…** | ⇧⌘S | Saves under a new name; you go on working in the new file. |
| **File ▸ Save a Copy As…** | | Writes a copy (named "… copy.vcd" to begin with); you go on working in the original. |
| **File ▸ Save a Copy for Earlier Version…** | | Writes a copy that an earlier VectorCraft can open. See [below](#a-copy-for-an-earlier-version). |
| **File ▸ Save All** | | Saves every open drawing with changes. Drawings never saved ask where to go. |
| **File ▸ Revert to Last Saved Version** | | Throws away the changes since the last save, after asking. This can't be undone. It is available only for a saved drawing with changes. |

The window's title shows the drawing's name, with "— Edited" while it has unsaved
changes. Its document tab shows a ● before the name.

### A copy for an earlier version

A drawing that uses nothing new opens in earlier versions as it is: **File ▸ File Info** says from which. For one that does, choose
**File ▸ Save a Copy for Earlier Version…** and the version, 0.9.48 or 0.9.49. Before you save, it lists the objects that version doesn't
have, which are left out, and those that stay but lose newer settings. Your own drawing isn't changed.

![What an earlier version would lose, before the copy is saved](../images/older-copy.png)

### The .vcd format

VectorCraft saves drawings as `.vcd` files: plain text (JSON) that holds everything,
including the GDTF files of the fixture types used and the view panes as you left them.
A save writes a temporary file beside the drawing first and then swaps it in, so a crash
during a save never leaves a half-written file.

VectorCraft opens files from every earlier version. It also saves each drawing in the
oldest format that holds everything in it, so a drawing that uses nothing new still opens in
VectorCraft 0.9.48. When something in it needs a later version, the status bar says which as
you save, and **File Info** shows it at any time. Taking the new thing out again lets earlier
versions open the drawing. A file saved by a newer VectorCraft than yours is refused with
a message that names both versions: update VectorCraft
([Install and update](install.md#updates)) to open it.

To give a drawing to someone without VectorCraft, export it: see [File formats](files.md).

## File Info

**File ▸ File Info…** holds the show name, venue, designer and date. Title blocks and
paperwork show these. Below them it lists where the file is, its size, which versions open it, and how many
objects, layers, classes, symbols and lighting devices the drawing has.

![File Info for the sample plot](../images/opening-files-file-info.png)

Right-click an empty part of the drawing for **File Info…** as well.

## Autosave and backups

Autosave saves your work for you as you go. Set it in **VectorCraft ▸ Settings…** (⌘,),
**Autosave and Backup** pane:

| Setting | What it does |
|---|---|
| **Autosave every** | On by default: every 15 minutes. Choose **minutes** or **operations** (changes you make). |
| **Confirm before save** | Asks "Save now?" each time, with **Save** and **Not Now**. |
| **Overwrite original file** | Saves over the drawing itself. A drawing that has never been saved gets a backup copy instead. |
| **Save a backup copy to:** | The default. Leaves the drawing alone and writes a copy, either to **A "VC Backup" folder beside the file** or to a **Folder** you choose. |
| **Number of backups to save** | How many copies to keep of each drawing (3 by default). The oldest go first. |

Backups are named after the drawing with the date and time, for example
`Plot Backup 2026-12-06 143005.vcd`. With the "beside the file" choice, backups of
drawings that have never been saved go in the `Backups` folder of VectorCraft's settings
folder. The status bar says where each backup went.

A custom backup folder now has a separate subfolder for each drawing
path. Two files called Plot.vcd in different venues keep separate
histories even with retention set to one. Moving or renaming a drawing
starts a new history. Older copies remain accessible via **File ▸ Open…**.
Unsaved tabs also have separate subfolders, including under **Backups**.

### Recover a drawing

With a saved drawing open, choose **File ▸ Open Recovery Copy…**.
If the original won’t open, VectorCraft also offers this list when
it finds copies. Check the folder and date before choosing one.
The list includes dated backups and temporary files left beside the
drawing after an interrupted save. Some temporary files may be incomplete.
**Older backups with the same name** are listed separately because earlier
versions did not record which drawing they belonged to. Check these
before saving. Automatic retention leaves them alone.

Opening a readable copy creates a separate, unsaved **Recovered** tab.
Check the drawing and use **Save As…** with a new name. A failed attempt
leaves the list open so you can try another copy. Escape cancels.
The original stays in place. A recovered project copy is independent of
the shared project.

You can still use **File ▸ Open…** directly on a dated backup. Two
backups made in the same second have distinct names such as
`Plot Backup 2026-12-06 143005_001.vcd`.

Autosave waits while you are editing a symbol, and only runs when the drawing has
changes.

## Batch Convert

**File ▸ Batch Convert…** saves every drawing in a folder in another format, in one go.

1. Choose **File ▸ Batch Convert…**.
2. Pick the format to write: VectorCraft (.vcd), PDF, DXF, DWG, SVG or Vectorworks (.vwx).
3. Click **Folder…** and choose the folder.
4. Click **Convert**.

![Batch Convert](../images/opening-files-batch-convert.png)

It reads every VectorCraft, Vectorworks, DWG, DXF, MVR and IFC file in that folder (not
in folders inside it), each with the default import settings, and writes the new files
into a `Converted` folder inside it. The originals are untouched. The status bar says how
many were written and names any that failed.

## Page Setup

**File ▸ Page Setup…** sets the paper:

- **On a sheet layer**: the sheet's paper size (or a custom width and height in
  millimetres) and orientation. Its title block is laid out again for the new paper.
- **On a design layer**: the page the design layers are drawn on, shown as the grey frame
  in the drawing area. **Automatic (smallest that fits)** picks the smallest standard size
  that holds the drawing; or choose a size and **Landscape** or **Portrait**. The choice
  is saved with the drawing. ISO sizes are offered for metric drawings.

For printing and PDFs see [Sheets](sheets.md).

## Limits

- Dragging a file onto the open VectorCraft window doesn't open it; drop it on the Dock
  icon instead.
- **File ▸ New** and **File ▸ Open…** replace the current drawing rather than opening a
  window; use **New Tab** or **Open in New Tab…** to keep it open.
- There is no list of recently opened files.
- Templates are managed in the Finder; there is no template manager.
- Batch Convert doesn't look in folders inside the one you pick, and uses the default
  import settings for every file.

## See also

- [The window](workspace.md): document tabs
- [File formats](files.md)
- [Vectorworks files](vwx.md) · [DWG and DXF](dwg-dxf.md) · [IFC](ifc.md) ·
  [GDTF and MVR](gdtf-mvr.md)
- [Preferences](preferences.md)
