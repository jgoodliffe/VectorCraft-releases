# Lighting design

[← Guide](README.md)

## Hanging positions

Draw the positions first: pipes, trusses and booms, straight, curved or cornered. Give
each a name and a trim height in Object Info.

Devices hung on a position take its name and height, and move with it when it moves.

## Lighting devices

1. Choose a fixture type: **Resource Manager ▸ Libraries**, or the Resource Browser,
   lists 2,426 fixtures. Search by name or maker.
2. Click on a position to hang a device. A whole row can be placed along a position in
   one step.
3. Fill in its data in Object Info: channel, address, dimmer, circuit, purpose, colour,
   gobo and so on.

For a fixture that isn't in the library, **GDTF Share…** in the Resource Manager signs in
to gdtf-share.com with your own account and adds fixture types from there, and
**File ▸ Import ▸ GDTF** reads a GDTF file you already have, with its DMX modes, wheels
and 3D shape.

The Lighting Device tool also has Rotational and Distributed modes, for a ring of devices
or a row spread evenly.

Any symbol can become a device with **Convert to Lighting Device**, and **Replace**
swaps one fixture type for another while keeping the data.

## Focus

Place **focus points** on the stage and assign devices to them
(**Spotlight ▸ Focus Selected Devices…**, ⇧⌥⌘F). Devices turn to aim at their point in plan
and in 3D, and the Focus Chart lists them.

## Numbering

**Spotlight ▸ Spotlight Numbering…** (⇧⌥⌘N) numbers channels, units, dimmers, circuits or
DMX addresses, either from a dialog or by clicking devices in order. DMX numbering
respects each fixture's footprint.

Hanging positions can number their own units (**Auto Number Positions**).

## Patching

The **DMX Patch** dialog lists every device with its universe and address. Tick some
devices and patch them in one go from a start address, or unpatch them. Overlaps show in
red, and the map shows what each universe holds.

![The DMX Patch dialog](../images/patch.png)

The **Instrument Summary** also checks the patch and flags overlapping addresses.

## Labels

The **Label Legend Manager** (⇧⌥⌘L) decides which fields are drawn around each device:
channel circles, address boxes, colour, purpose. Labels can be dragged where they read best.

## Seeing the data

**Data Visualization** on the View bar colours the plot by any field, with a key.

![Devices coloured by purpose](../images/dataviz.png)

## Paperwork

![Instrument Schedule and Instrument Summary](../images/schedule.png)

From the **Spotlight** menu:

- **Instrument Schedule**: every device, editable in place like a spreadsheet.
- **Instrument Summary**: counts by type, connected load, weight and the patch check.
- **Channel and dimmer hookups**, **colour and gobo pulls**, **key to
  instrumentation** and the **focus chart**.

Any of these can be placed on a sheet layer. They follow the plot as it changes and
print with the sheet.

![Paperwork on a sheet](../images/paperwork.png)

## Photometrics

The Photometer and Photometric Grid tools show light levels in lux or footcandles, from
IES or EULUMDAT files or a beam and field estimate, taking gel and dimmer level into
account. These are planning estimates, not measurements.

## Rigging

- **Truss**: box, triangle and ladder, counted in stock sections with corner blocks.
- **Chain hoists** with load estimates, and fly-system linesets with arbor balance.
- **Rigging Report** and **Truss Inventory**.
- **Load Overview**: every flown load, summed by position or listed one by one, with
  the ones that need attention flagged. Insert Load adds a load to a pipe or truss, and
  it counts on the hoists.
- **Change Trim Height of System** moves a truss and everything on it.
- **Schematic views** draw a boom, tower or raked truss flat in 2D while staying linked
  to the 3D rig.

![The Load Overview](../images/loads.png)

Load figures are estimates for planning. They don't replace a rigger's or an engineer's
calculation.

## Power and cables

![The Power Report](../images/power.png)

- **Distributors and dimmer racks** with their outputs. Assign a device to a circuit
  and the **Power Report** shows the load on each phase.
- The **Cable** tool runs cables between objects, cut to stock lengths with breakouts.
  The **Cable Report** lists what to pull.
- **Place Power & Data Schematic** draws the system as a diagram.

## Scenery, sound and video

- **Scenery**: borders, legs, travellers and cycs; stage decks with stairs, ramps, rakes
  and handrails; seating layouts with sightline checks.
- **Sound**: point sources, line arrays, subs and wedges, with listening planes that map
  SPL coverage.
- **Video**: projection screens with their projectors, LED walls (flat or curved) and
  monitors.

## Working with a console

- **MVR** exchanges the rig with consoles and visualisers, including over the local
  network with MVR-xchange.
- Patch files: ETC Eos CSV, USITT ASCII and grandMA CSV.
- **Lightwright**: two-way data exchange.
- **Live DMX**: in Lit (Showcase) mode the 3D view follows a console over sACN or
  Art-Net ([3D](3d.md)). **DMX Recording** records what the console sends and plays the
  show back.
