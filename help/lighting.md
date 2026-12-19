# Lighting design

[← Guide](README.md)

VectorCraft's Spotlight features take a lighting plot from an empty venue to the
paperwork and the console. This page shows the usual order of work, with a link to the
page for each part, the layout of the **Spotlight** menu and what Spotlight Preferences
set.

## The order of work

You can work in any order, but a plot usually goes like this.

### 1. The venue and the set

Draw or import the room and stage: walls, a stage deck, seating, scenery. Import a
venue drawing from DWG, DXF, PDF or Vectorworks, or start from a template. See
[Opening files](opening-files.md), [Stage decks](stage-decks.md),
[Soft goods](soft-goods.md) (borders, legs, travellers, cycs) and
[Event design](event-design.md) (rooms, tables, seating, exits).

### 2. Hanging positions and rigging

Draw the pipes, trusses and booms, straight, curved or cornered, and give each a name
and trim height. Hang them from hoists and rigging points and check the loads. See
[Hanging positions](hanging-positions.md) and [Rigging](rigging.md).

![The Load Overview](../images/loads.png)

### 3. Lighting devices

Add fixture types from the library, GDTF files or GDTF Share, then hang devices on the
positions one at a time, along a whole position, or spread between two points. Fill in
their data in Object Info. See [Lighting devices](lighting-devices.md) and
[GDTF and MVR](gdtf-mvr.md).

### 4. Focus

Place focus points on stage and focus the devices on them, fan a group across the stage
or focus along a path. See [Focus](focus.md).

### 5. Numbers and patch

Number channels, units, dimmers and circuits with Spotlight Numbering, then patch DMX
addresses in the DMX Patch window and check for conflicts. See [Numbering](numbering.md)
and [DMX patch](dmx-patch.md).

![The DMX Patch dialog](../images/patch.png)

### 6. Labels and the look of the plot

Choose which data is written round each device with a label legend, and colour the plot
by any field with Data Visualization. See [Label legends](label-legends.md) and
[Data visualization](data-visualization.md).

![Devices coloured by purpose](../images/dataviz.png)

### 7. Power, cables, sound and video

Add distributors and dimmer racks, assign circuits and check the load on each phase; run
cables cut to stock lengths. Place loudspeakers, screens, projectors and LED walls. See
[Cables and power](cables-power.md), [Loudspeakers](loudspeakers.md) and
[Video](video.md).

![The Power Report](../images/power.png)

### 8. Check the light

Estimate light levels with photometers and photometric grids, and look at the rig in a
lit 3D view, following a console live over sACN or Art-Net. See
[Photometrics](photometrics.md) and [Showcase](showcase.md).

### 9. Paperwork and exchange

Make instrument schedules, hookups, colour and gobo pulls, focus charts and magic sheets,
place them on sheet layers, and send the rig to a console, Lightwright or Vision. See
[Paperwork](paperwork.md) and [GDTF and MVR](gdtf-mvr.md).

![Instrument Schedule and Instrument Summary](../images/schedule.png)

![Paperwork on a sheet](../images/paperwork.png)

## The Spotlight menu

![The Spotlight menu with its Lighting submenu](../images/lighting-menu.png)

| Item | What is in it |
|---|---|
| **Spotlight Settings ▸ Spotlight Preferences…** | Settings for the whole drawing (below). |
| **Spotlight Numbering…** (⌥⇧⌘N) | Number devices: [Numbering](numbering.md). |
| **Find and Modify…** | Find objects by their data and change them: [Selection](selection.md). |
| **Lighting ▸** | DMX Patch…, Auto Number Positions (⌥⇧⌘O), Focus Lighting Devices… (⌥⇧⌘F), Focus Lighting Devices Along Path…, Replace Lighting Device… (⌥⇧⌘R), Convert to Lighting Device, Convert to Hanging Position, Label Legend Manager… (⌥⇧⌘L), Create Label Legend from Lighting Device…, Assign Legend to Lighting Devices…, Create Labels…, Lighting Symbol Maintenance…; then Attach Selected Devices and Hoists to Positions, Create Pipe from Shape, Space Devices Evenly, Spread Devices Along Position, Turn Devices to Their Focus Points, Show Focus Lines; then the Select … Lighting Devices commands and Turn Lighting Devices On/Off. |
| **Lighting Reports ▸** | Generate Paperwork…, Instrument Schedule…, Instrument Summary & Patch Check…, Place Report on Layer ▸ (every report), Lightwright Data Exchange…, Inventory and Equipment List…, Create Report…: [Paperwork](paperwork.md). |
| **Showcase ▸** | DMX Recording: [Showcase](showcase.md). |
| **Cable/Power Planning ▸** | Power Report…, Cable Report…, circuit assignment, running and bundling cables, Power & Data Schematic: [Cables and power](cables-power.md). |
| **Rigging/Braceworks ▸** | Change Trim Height of System…, truss, house points, drops, bridles, loads, Reset Braceworks IDs: [Rigging](rigging.md). |
| **Rigging/Braceworks Reports ▸** | Load Overview, Rigging Report…, Hoist Report: [Rigging](rigging.md). |
| **Event ▸** | Create Room…, Stage…, Stair…, Screen…, Lectern…, Views…, decks from shapes, Event Capacity and Exits, Import Guest List…: [Event design](event-design.md). |
| **Visualization ▸** | Create Schematic View… ([Hanging positions](hanging-positions.md)) and Cues… ([Showcase](showcase.md)). |
| **GDTF ▸** | From GDTF Share…: [GDTF and MVR](gdtf-mvr.md). |
| **MVR-xchange ▸** | MVR-xchange…: [GDTF and MVR](gdtf-mvr.md). |

The Spotlight tools are in the **Lighting** tool set (Lighting Device, Focus Point,
Spotlight Numbering, Photometer, Photometric Grid) and the **Rigging** tool set (Straight
Truss, Lighting Pipe, Hoist, Rigging Point, Insert Load). See
[Lighting tools](tools-lighting.md) and [Rigging tools](tools-rigging.md).

## Spotlight Preferences

**Spotlight ▸ Spotlight Settings ▸ Spotlight Preferences…** holds settings that are saved
in the drawing, so everyone who opens it gets the same.

![Spotlight Preferences](../images/lighting-prefs.png)

| Section | Setting |
|---|---|
| Classes | The class new **lighting devices**, **hanging positions**, **focus points** and **data tags** go in, whatever class is active. **Standard** uses VectorCraft's own class for each. |
| Placing devices | **Number units on hanging positions**: a device hung on a position takes the next unit number there. **Label legend**: the drawing's legend ([Label legends](label-legends.md)). **Fill devices with their colour**: in plan, print and export each device's body takes the colour of the gel in its Color field. |
| Focus | **Turn devices to their focus points** (auto-focus) and **Show focus lines**: see [Focus](focus.md). |
| Universes | A name, system, protocol and notes for each DMX universe: see [DMX patch](dmx-patch.md). |
| Lighting Device Parameters | Save [Object Info layouts](lighting-devices.md#organise-device-fields) with named groups, field order and visibility for lighting devices. |

Changes take effect straight away and can be undone.

## Limits

- Spotlight Preferences can't set a class by field value, and devices drawn from a
  custom symbol aren't filled with their colour.
- Load and light-level figures are planning estimates. They don't replace a rigger's or
  engineer's calculation, or a light meter.

## See also

[Lighting devices](lighting-devices.md) · [Hanging positions](hanging-positions.md) ·
[Focus](focus.md) · [Numbering](numbering.md) · [DMX patch](dmx-patch.md) ·
[Label legends](label-legends.md) · [Paperwork](paperwork.md) ·
[Data visualization](data-visualization.md) · [Photometrics](photometrics.md) ·
[Rigging](rigging.md) · [Soft goods](soft-goods.md) · [Stage decks](stage-decks.md) ·
[Loudspeakers](loudspeakers.md) · [Video](video.md) · [Cables and power](cables-power.md) ·
[Event design](event-design.md) · [Showcase](showcase.md) · [GDTF and MVR](gdtf-mvr.md)
