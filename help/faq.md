# FAQ

[← Guide](README.md)

Answers to common questions about setting up VectorCraft and working with existing drawings.

## About VectorCraft

### What is VectorCraft?

A CAD app for entertainment and lighting design: light plots, rigging, scenery, sound,
power and video, with the paperwork that goes with them. It is an
independent project, not made or endorsed by Vectorworks, Inc., and uses no Vectorworks
code or assets.

### Does it cost anything?

No. Download it from the
[releases page](https://github.com/jgoodliffe/VectorCraft-releases/releases/latest);
there is no licence key or account.

### Is it open source?

It has an open-source licence, the GNU Affero General Public License, version 3. You can
use, change and share it. If you share it, pass on the same licence and the source code.
The source code is not published online yet; you can ask about it on the
[issues page](https://github.com/jgoodliffe/VectorCraft-releases/issues). The drawings and
exports you make are yours and are not covered by it. See [Licence and terms](terms.md).

### Which computers does it run on?

Macs with macOS 11 or later, Apple silicon or Intel: the download is one universal
build. VectorCraft builds on Windows, but its menus, dialogs and installer haven't been
checked on a real system yet, so there is no Windows download.

### Is it finished?

No. It is under heavy development: a lot works, and some things are rough or missing.
Each page of this guide ends with its limits. Keep copies of anything that matters.

## Coming from Vectorworks

### Can I open my Vectorworks files?

Yes, files saved by Vectorworks 2024 or later: open them from Finder or with
**File ▸ Import ▸ Vectorworks…**. Older files are refused with a message naming the
release that saved them; open and save them in Vectorworks 2024 or later first. Most of a
drawing comes across, including walls, hatches, symbols, lighting devices and label
legends, but some things don't yet. Check an imported drawing before relying on it. See
[Vectorworks files](vwx.md).

### Can I send my drawing to someone using Vectorworks?

Yes. **File ▸ Export ▸ Vectorworks (.vwx)…** writes a file that Vectorworks 2027 opens;
earlier Vectorworks releases can't open it, so for them use **MVR**, **DWG** or **IFC**.
See [File formats at a glance](files.md).

### Will my keyboard shortcuts work?

The numeric keypad switches between standard views. To customise shortcuts,
open **Tools ▸ Workspaces ▸ Edit Current Workspace…**. See [Keyboard shortcuts](shortcuts.md).

### Where are the menus I know?

The menu bar includes File, Edit, View, Modify, Model, Spotlight, Tools,
Text, Window, Help. The differences you'll notice:

- **No Cloud menu.**
- **No Phasing**: VectorCraft has no construction phases, so there is no Phasing on the
  View bar or in Object Info.
- **No AI Visualizer** (it needs an outside image-generation service) and **no Point
  Clouds** on the Model menu.
- **No Marionette commands.** VectorCraft has its own node scripts instead
  (**Tools ▸ Plug-ins ▸ Scripts…**); see [Scripts and node scripts](scripts.md).
- **Preferences** are under **VectorCraft ▸ Settings…** on the Mac, and also
  **Tools ▸ Options ▸ VectorCraft Preferences…** (`⌘,`).
- **References…** is at **Tools ▸ References…**, and also opens from the Navigation
  palette's References tab and the Organization dialog. See [References](references.md).

**Tools ▸ Quick Search…** finds any command or tool by name.

### Can I use my Vectorworks libraries?

Yes, if Vectorworks is installed on the same computer. The Resource Manager then has a
Vectorworks side where you can browse and search the libraries that came with it
(symbols, hatches, line types, gradients, tiles and record formats) and bring items into
your drawing. They are read from your own installation; none of them ship with
VectorCraft. See [Vectorworks libraries](vectorworks-libraries.md). VectorCraft also has
its own equipment library: see [The Resource Manager](resource-manager.md).

### Does it replace Braceworks or ConnectCAD?

Not yet. VectorCraft works out joined trusses, towers and hoists as one structure and
checks truss against its maker's load table, for planning only; see
[Structural analysis](rigging.md#structural-analysis). It isn't certified, and most of the
library's trusses have no load table yet. Signal flow diagrams have devices, the
circuits between them, racks and a cable list with lengths from the plan. See
[Signal Flow tools](tools-signal-flow.md).

### Are the photometric, load and power figures certified?

No. Photometric, load, power and SPL figures are planning estimates, not measurements or
engineering calculations. Fixture and equipment data in the library is for planning, and
each entry links to where it came from. Have rigging and power checked by a qualified
person.

### Can it preview a show from my console?

Yes, as a visualiser, over sACN or Art-Net: see [Live DMX](live-dmx.md) and
[Consoles](consoles.md). It does not speak grandMA's MA-Net3 protocol (MA doesn't publish it);
use sACN for the picture and MVR for the rig. It receives only and never sends DMX.

### Is the laser preview a safety check?

No. It is a picture only. It does no maximum permissible exposure or hazard-distance
calculation. See [Lasers](lasers.md).

### Does it need special hardware for timecode, capture cards or NDI?

Timecode (MIDI or audio LTC), capture devices and NDI are supported but have been tested
with generated signals only, not real hardware. The signed download can't load NDI. See
[Cue stack](cue-stack.md) and [Video and media](media-video.md).

### Can several people work on one drawing?

Yes, with [Project Sharing](project-sharing.md): a project folder on a shared or synced
drive, with each person checking out the layers they change. No server is needed.

## Settings and help

### Where are my settings?

In `~/Library/Application Support/VectorCraft/` on the Mac (`%APPDATA%\VectorCraft` on
Windows): preferences, workspaces and shortcuts in `Preferences.json`, and backups of
untitled drawings in `Backups`. **VectorCraft Preferences ▸ Files** shows the folder.
Document Settings (units, grid, dimension standards and so on) are saved in each drawing.
See [Preferences](preferences.md).

### Where are my backups?

In a "VC Backup" folder next to each drawing, as dated copies, unless you chose another
folder in **VectorCraft Preferences ▸ Files**. See
[Troubleshooting](troubleshooting.md#i-lost-work).

### How do I report a bug or ask for a feature?

[Open an issue](https://github.com/jgoodliffe/VectorCraft-releases/issues). Say what you
did, what happened and what you expected, and give the version from **VectorCraft ▸ About
VectorCraft**. Only attach drawings you are free to share publicly. More in
[Troubleshooting](troubleshooting.md#reporting-a-problem).

### Is there help inside the app?

**Help ▸ VectorCraft Manual** (⇧⌘/) opens this manual inside the app, with search, **Help ▸ Keyboard Shortcuts** lists every
key, **Help ▸ What's New** shows what this version added, and **Help ▸ Release Notes** opens the notes for each version.

## See also

- [Getting started](getting-started.md)
- [Troubleshooting](troubleshooting.md)
