# VectorCraft

VectorCraft is a native CAD app for entertainment and lighting design. Draw light plots,
plan rigging, scenery, sound, power and video, and generate paperwork from the drawing.
Exchange files in `.vwx`, DWG, MVR and GDTF formats.

![A light plot in Top/Plan](images/plan.png)

**[Download the latest version](https://github.com/jgoodliffe/VectorCraft-releases/releases/latest)** ·
**[Read the guide](help/README.md)** ·
[Release notes](https://github.com/jgoodliffe/VectorCraft-releases/releases) ·
[Report a problem](https://github.com/jgoodliffe/VectorCraft-releases/issues)

> **Status: 0.9.51, early and under heavy development.** A lot works, and a lot is still
> rough or missing ([Known limits](#known-limits)). Keep copies of anything that matters.

## Install

VectorCraft runs on Macs with Apple silicon or an Intel processor, macOS 11 or later.
The download is one universal build for both.

1. Download `VectorCraft-vX.Y.Z-macOS.zip` from the
   [latest release](https://github.com/jgoodliffe/VectorCraft-releases/releases/latest) and unzip it.
2. Drag **VectorCraft** into your Applications folder.
3. Open it. The app is signed and notarised by Apple, so macOS only asks you
   to confirm opening an app downloaded from the internet.

After that the app keeps itself up to date (**VectorCraft ▸ Check for Updates…**).
More in [Install and update](help/install.md).

To look around, choose **File ▸ Demo Projects ▸ Sample Lighting Plot**.

## What it does

### A workspace you already know

Tool sets on the left, Object Info, Attributes, Navigation and the Resource Manager on the
right, the View bar on top. Palettes float, dock and collapse, and a workspace saves the
layout together with your keyboard shortcuts.

![Floating Attributes and Snapping palettes, tools shown as a list](images/palettes.png)

The Resource Browser shows everything in the file and in the libraries as thumbnails:
symbols, hatches, gradients, line types, materials, text styles, wall styles and more.
The built-in libraries have more than 2,800 lighting fixtures, 1,148 colour filters, 103 truss types,
74 chain hoists, stage decks, 227 loudspeakers, 108 LED tiles and 59 projectors.

![The Resource Browser](images/resource-browser.png)

![The lighting fixture library](images/library.png)

### Lighting design

- **Lighting devices on hanging positions** (pipe, truss, boom). Devices take the
  position's name and trim height and travel with it.
- **Focus points**, label legends, and numbering of channels, units, dimmers, circuits
  and DMX addresses. The **DMX Patch** dialog patches in batches, shows conflicts and
  maps each universe.
- **GDTF Share** built in: sign in, search and add manufacturers' fixture types.
- **Paperwork**: instrument schedule, channel and dimmer hookups, colour and gobo pulls,
  key to instrumentation and focus chart. Reports can be placed on a sheet and follow the
  plot as it changes.
- **Photometrics** in lux or footcandles, from IES or EULUMDAT files or a beam estimate.
- **Data Visualization**: colour the plot by purpose, class, layer or any data field.

![Data Visualization colouring devices by purpose](images/dataviz.png)

![The Instrument Schedule and Instrument Summary](images/schedule.png)

![The DMX Patch dialog with its universe map](images/patch.png)

### Rigging, scenery, sound, power and video

- **Truss and rigging**: box, triangle and ladder truss, chain hoists with load
  estimates, fly-system linesets, a Rigging Report and a Truss Inventory. The **Load
  Overview** sums every flown load by position.
- **Scenery and audience**: soft goods, stage decks with stairs and ramps, seating
  layouts with sightline checks.
- **Sound**: point sources, line arrays, subs and wedges, with SPL coverage maps.
- **Power and cables**: distributors and dimmer racks with phase balancing, cable runs
  with stock lengths, and Power and Cable reports.
- **Video**: projection screens with their projectors, LED walls and monitors. An LED
  wall works out its pixel map, data runs and power chains, and draws a rear view.
- **Lasers**: place and aim a laser, play ILDA files and preview it in haze. A visual
  preview, not a laser safety calculation.

![The Load Overview](images/loads.png)

![The Power Report: the rig across a three-phase distributor](images/power.png)

### 3D

A GPU 3D view with wireframe, hidden line, shaded and lit modes, a view cube, a clip cube
and section viewports. The drawing splits into two or four panes, each with its own view
and render mode.

![Four view panes: plan, front, and two isometrics](images/panes.png)

![Perspective, shaded with edges, with the ground grid](images/view3d.png)

In **Lit (Live Preview)** mode every lighting device is a live spotlight with its colour,
level, beam and gobo. Cues set levels, live DMX over sACN or Art-Net drives the rig
from a console, and **DMX Recording** records the console and plays the show back.

The **Visualiser** (**Production ▸ Live Preview ▸ Visualiser**) is a rehearsal room of its own:
an audience camera with saved shots and shot paths, haze, gobos and exposure, up to 1,024
lights, and a cue stack with fades, follows, camera moves and timecode triggers. It can chase
MIDI or audio timecode, record DMX onto the stack as clips, put image sequences and live
video on screens, LED walls and projectors, and preview lasers in haze.

![The Visualiser, lit](images/visualiser-lit.png)

![Lit (Live Preview) mode](images/showcase.png)

![Dark appearance](images/dark.png)

### Sheets and printing

Sheet layers at paper size hold viewports at any scale, title blocks and paperwork.
Section viewports cut the model along a section line. Print, or export one vector PDF
page per sheet.

![A sheet layer with a 1:50 viewport and title block](images/sheet.png)

![Hookup, colour pull, key and cable inventory on a sheet](images/paperwork.png)

![A section viewport](images/section.png)

### File formats

| Format | Open / import | Save / export | Notes |
|---|---|---|---|
| VectorCraft `.vcd` | ✅ | ✅ | The app's own format; older files keep opening |
| Vectorworks `.vwx` | ✅ | ✅ | Layers, classes, symbols, 2D and 3D geometry, records, sheets, viewports, Spotlight objects. Not yet: walls, hatches, label legends |
| DWG | ✅ | ✅ | Reads AutoCAD 2000 to current; writes AutoCAD 2004 |
| DXF | ✅ | ✅ | |
| MVR | ✅ | ✅ | Fixtures, focus points, positions, hoists, screens; MVR-xchange on the local network |
| GDTF | ✅ | in MVR | Fixture types with DMX modes, wheels and 3D geometry |
| Lightwright XML | ✅ | ✅ | Two-way data exchange |
| Console patch | ✅ | ✅ | ETC Eos CSV, USITT ASCII, grandMA CSV; reports conflicts before changing the drawing |
| CSV | ✅ | ✅ | Instrument data and worksheets |
| OBJ, STL | ✅ | ✅ | |
| glTF | | ✅ | |
| PDF, PNG, JPEG | ✅ | ✅ | |
| SVG | | ✅ | |
| IFC4 | | ✅ | |
| Excel `.xlsx` | | ✅ | Worksheets |

![Export options for DWG](images/export.png)

## Known limits

- **Mac only for now.** The download is a universal build for Apple silicon and Intel Macs.
  There is no Windows download yet.
- **Vectorworks files**: walls, hatches and label legends do not come across yet, and
  complex files may open with pieces missing. Check an imported drawing before relying on it.
- **Not yet checked with real hardware:** timecode (MIDI and audio), live DMX from physical
  consoles, capture cards and NDI, and lasers have been tested with generated signals only.
  The signed download can't load NDI. The grandMA3 MA-Net3 protocol isn't supported.
- **Photometric, load, power and SPL figures are planning estimates**, not measurements
  or engineering calculations.
- **With several view panes, tools draw in the active pane** (the one outlined in blue);
  click another pane to make it active.
- Not here yet: mixed styles within one text object, text along a path, menu editing in
  workspaces, and plenty more. Each release's notes say what changed.

## Help and feedback

- **[The guide](help/README.md)** covers installing, the workspace, drawing, lighting,
  the Visualiser and live DMX, sheets, 3D, file formats and shortcuts.
- In the app: **Help ▸ VectorCraft Manual** and **Help ▸ Keyboard Shortcuts**.
- Found a bug or missing something?
  [Open an issue](https://github.com/jgoodliffe/VectorCraft-releases/issues). It helps to
  say what you did, what you expected, and the version from **VectorCraft ▸ About**.
  Please don't attach drawings you aren't free to share.

## About this repository

This repository holds the builds (on the
[Releases page](https://github.com/jgoodliffe/VectorCraft-releases/releases)), this
guide, and `appcast.xml`, the feed the app reads to update itself.

VectorCraft is an independent project. It is not affiliated with or endorsed by
Vectorworks, Inc.
"Vectorworks", "Spotlight", "Braceworks", "Renderworks", "Vision" and "Showcase" are
trademarks of Vectorworks, Inc. or its affiliates. "Capture", "Depence", "grandMA3",
"Lightwright" and "Stream Deck" are trademarks of their respective owners. All are used here
only to describe compatibility. VectorCraft is not affiliated with or endorsed by any of them. No Vectorworks code or assets are used.
