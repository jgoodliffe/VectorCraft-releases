# Lighting devices

[← Guide](README.md)

A lighting device is one fixture in the rig: a plan symbol, a 3D body and a set of data
fields (channel, address, colour, purpose and so on) that labels, reports and the patch
all read. This page covers placing devices, choosing their type and editing their data.

## Choose a fixture type

Every device is either **Generic** (drawn from one of eight built-in outlines) or made
from a **fixture type** kept in the drawing.

- **Resource Manager ▸ Libraries**: search the fixture library by maker or name and
  click a fixture. It is added to the drawing as a fixture type and the **Lighting
  Device** tool is set up to place it. See [Resource Manager](resource-manager.md).
- **File ▸ Import ▸ GDTF Fixture Types…** (or **Import GDTF…** in the Resource Manager)
  reads `.gdtf` files you already have, with their DMX modes, wheels, plan view and 3D
  model.
- **Spotlight ▸ GDTF ▸ From GDTF Share…** fetches types from gdtf-share.com with your own
  account. See [GDTF and MVR](gdtf-mvr.md).

The drawing's types are listed under **Fixture Types** in the Resource Manager. Click
one to use it with the Lighting Device tool; **Edit…** beside it changes the type's
defaults (name, wattage, weight, angles, outline, symbol) for every device of it.

**Add Fixture Library** in the Resource Manager adds VectorCraft's generic fixture
outlines as ordinary symbols you can edit and use as device symbols.

## Place devices

Pick the **Lighting Device** tool (Lighting tool set). Its Tool bar has three groups:

- **Insertion mode**: Single Click, Rotational or Distributed (below).
- **Type** (Generic or one of the drawing's fixture types). For a fixture type, also
  its **Mode** (each DMX mode with its channel count). For Generic, the **outline**
  (Ellipsoidal, Fresnel, PAR, Flood / Cyc, LED Wash, Moving Spot, Moving Wash,
  Followspot) and an optional **Symbol** to draw with instead.
- **Along Position**, with its own options.

| Mode | What you do |
|---|---|
| Single Click | Click to place a device. Near a hanging position it hangs on it. The beam points down the page. |
| Rotational | Click where the device goes, then click where its beam points. |
| Distributed | Click where the first device goes and where the last goes. The number of **Devices to insert** (2–200, set in the tool's preferences) are spread evenly between, as one undo step. |
| Along Position | Click a hanging position: a row of devices hangs along it (see below). |

A device placed near a hanging position hangs on it: it takes the position's name and
trim height and moves with it. The reach is about 8 printed millimetres (at least 14
screen pixels). If **Number units on hanging positions** is on in Spotlight
Preferences, each one also takes the next unit number on that position. See
[Hanging positions](hanging-positions.md).

### Hang a row of devices

1. Pick the Lighting Device tool and choose the type.
2. Turn on **Along Position** on the Tool bar.
3. Choose **Number** (a count of devices) or **Every** (one every so far).
4. Open the tool's preferences (the button at the right end of the Tool bar) and type
   the count or the spacing, and **Units from**: the first unit number (0 leaves unit
   numbers alone).
5. Move over a position: a preview of the row shows. Click to hang it.

With Number, each device sits centred in an equal share of the run. The devices face
square off the run and are numbered along it. The whole row is one undo step.

To tidy devices that are already hung, select them and choose **Spotlight ▸ Lighting ▸
Space Devices Evenly** (the end ones stay, the rest are spaced between) or **Spread
Devices Along Position** (spread over the whole run).

## Edit a device in Object Info

Select a device and open **Object Info** (⌘I).

![Object Info for a selected lighting device](../images/lighting-devices-oip.png)

The top rows set how it is drawn and behaves:

| Row | What it does |
|---|---|
| Parameters | Choose a saved layout or **All Fields**. **Edit…** opens the [layout editor](#organise-device-fields). |
| Fixture Type | Generic or one of the drawing's types. Choosing a type sets the device's type name, wattage, weight, footprint and symbol. |
| DMX Mode | The type's modes, with their channel counts. Changing mode changes the footprint (and the cells, for a type whose mode has several emitters). |
| Edit GDTF Data… | Opens the type's GDTF for editing (see below). Shown only for a device with a fixture type. |
| Symbol / Outline | A symbol in the drawing to draw with, or **Built-in outline** and the outline to use. |
| X, Y, Rotation | Where it is and which way it faces. |
| Label Legend | The **Drawing's legend**, another legend, or **No labels**. See [Label legends](label-legends.md). |
| Draw Beam | Draws in plan where the beam (solid) and field (dashed) meet the focus point's height. |
| Focus Line | With a focus set: draws this device's focus line even while Show Focus Lines is off. |
| Light On | Off: the device gives no light in 3D views and renders. |
| Invert Pan / Tilt | For live DMX, MVR and console exchange when the fixture is hung so its pan or tilt runs the other way. |
| Labels: Reset Labels | Shown after you have dragged labels. Puts them back where the legend draws them. |

Then come the data fields:

| Group | Fields |
|---|---|
| Identity | Inst Type, Unit Number, Position (read only: it comes from the hanging position), Purpose, Mode, Notes |
| Control | Channel, Dimmer, Address (universe.address), Universe, DMX Address, DMX Footprint, System |
| Power | Circuit Name, Circuit Number, Wattage, Lamp |
| Look | Color, Gobo 1, Gobo 2, Gobo Rotation, Color Temperature, Frame Size, Accessories |
| Aim | Focus, Pan, Tilt, Z, Level (%) |
| Stock | Weight (kg), Inventory Number, Purchase Price, Rental Price |
| User | User Field 1 to User Field 10 |

Notes on some fields:

- **Address** takes `1.101` (universe 1, address 101) or just an address. **Universe**
  and **DMX Address** are the same data split in two. See [DMX patch](dmx-patch.md).
- **Color**: type a gel name. For a type whose GDTF has a colour wheel, **Wheel** picks
  one of its slots instead.
- **Gobo 1** and **Gobo 2**: type a name, or **Image** picks one of the type's gobo wheel
  slots, a picture already loaded, or **Load Image/SVG…** to load a PNG, JPEG or SVG
  (white passes light, black blocks it).
- **Focus**: a menu of the drawing's focus points. See [Focus](focus.md).
- **Pan** and **Tilt** aim a device that has no focus point: pan turns from the
  device's front, tilt rises from straight down (0° is down, 90° is level). With a focus
  point they read "Aimed at its focus point".
- **Throw Distance** (shown under Tilt when it can be worked out) is the distance from
  the lens to the focus point, or along the pan and tilt to the floor.
- **Level (%)** is the dimmer level used in photometric estimates. See
  [Photometrics](photometrics.md).

A value that a numeric field can't take (for example letters in DMX Address) is refused
and the status bar says so.

### Organise device fields

Choose **Edit…** beside **Parameters** in Object Info, or open **Spotlight ▸
Spotlight Settings ▸ Spotlight Preferences… ▸ Lighting Device Parameters**.

1. Select **All Fields** and click **New Layout**. Give it a name, such as
   *Electrician*. Use **Duplicate** to start from an existing layout.
2. Choose **Add Group** and name it *Control*. Use **Move to…** beside Channel,
   Universe and DMX Address to put those fields in Control.
3. Use the arrows to move Control above General and put the fields in order.
   Clear **Show** for fields or groups you want to hide.
4. Switch layouts in Object Info. The choice applies to lighting devices in
   this drawing. Choose **All Fields** to restore the original list.

Removing a group moves its fields to the first remaining group. Deleting a
layout removes only its display settings. Hidden values remain available to
schedules, CSV and Lightwright. You can undo layout changes.

### Add custom lighting parameters

In **Spotlight Preferences ▸ Lighting Device Parameters**, choose **New Parameter
Group…**. Name the group *Rental*, add a *Daily rate* number and a *Returned*
Boolean, and set their defaults. Text, integer, dimension, pop-up and date fields
are also available. You can also edit an existing record format and select
**Show on all lighting devices**.

The group appears in Object Info for existing and new devices. Select one or
more devices to set their values. In a named layout, clear a field's checkbox
under **Custom parameters** to hide it. **Edit…** lets you rename a field without
losing its values. Clearing **Show on all lighting devices** keeps the attached
records on the Data tab and stops attaching the group to new devices.

Use a record report for *Rental*, a worksheet reference such as `='Rental'.'Daily rate'`
or a data tag such as `#Rental.Daily rate#`. Device CSV uses `Rental.Daily rate`
as the column name and stores dimensions in millimetres. MVR carries the definitions
and values in VectorCraft metadata. For Lightwright, [map a custom parameter to
an unused User field](paperwork.md#map-custom-parameters).

### Share a layout between drawings

1. In **Spotlight Preferences ▸ Lighting Device Parameters**, select a named
   layout and choose **Export Layout…**. To start from **All Fields**, choose
   **New Layout** first.
2. In the other drawing, choose **Import Layout…** and open the `.vclayout`
   file. The imported layout becomes active. If *Crew* already exists, the
   new layout is called *Crew 2*.

The file includes field order, headings, visibility and all custom lighting
parameter definitions, including defaults and hidden fields. Individual device
values stay in their drawing. New groups attach to existing and future devices.

VectorCraft matches custom groups by name and fields by current or previous
name. Compatible fields keep the receiving drawing’s names and values. If a
group name belongs to an ordinary record format, names are ambiguous, or field
types, choices, defaults or number formats differ, the status bar identifies
the conflict and import leaves the drawing unchanged. Resolve the conflict in
**Edit…** or rename the group before trying again. **Undo** removes the entire
import in one step.

### Edit several devices at once

Select several devices. Object Info shows "*n* lighting devices — edits apply to all",
using the same layout. If any selected device derives a value, the field is
read-only for the selection. A field shows its value when the selected devices agree
and is blank when they differ. Type a value and press Return to give it to all of them
(one undo step). The **Instrument Schedule** is another way to edit many devices: see
[Paperwork](paperwork.md).

## Accessories

Add top hats, half hats, barn doors, irises, gobo rotators and colour scrollers to a
device:

- click **+** beside **Accessories** in Object Info and pick one (its typical weight is
  shown), or
- type names into the Accessories field, separated by commas (`Top Hat, Scroller`).

Known accessories are drawn on the device in plan, add their weight to the rigging
loads, and are counted (with weight and DMX channels) in the Accessory Summary report.
Other names are kept and counted but not drawn.

Once a device has accessories, Object Info shows **Accessory Data**: each accessory's
own channel, colour and address. An accessory with a channel or address lists as its
own line in channel and dimmer hookups and is checked for patch overlaps. With the
device selected each accessory has a diamond handle: drag it to move the accessory
apart from the device. **⟲** in Accessory Data puts it back.

## Multi-cell units

LED battens, strip lights, pixel bars, cyc lights and multi-circuit borders are one
device with several **cells**, each with its own channel, dimmer, circuit, colour and
address.

1. Select the device and set **Cells** in Object Info to the number of cells.
2. Set the **Footprint** of each cell.
3. Fill in the device's own Channel, Circuit Number and Address, then click **Number
   Cells**: channels and circuits count on from the unit's, and addresses follow on from
   the unit's, one footprint apart. Cells that exceed a universe’s usable slots
   start at address 1 of the next universe with room. If there is no room for
   the entire run, the existing cell numbers and patch stay in place.
4. Change any cell in the table (Chan, Dim, Circ, Colour, Addr) by hand if needed.

Cells divide the drawn body. In hookups they list as their own lines (unit 3.1, 3.2…),
and they are checked for patch overlaps. A GDTF type whose DMX mode has several beam
emitters gives its devices that many cells automatically, left to right; changing to a
mode without them clears the cells.

With **Fill devices with their colour** on in Spotlight Preferences, each cell fills its
part of the body with its own gel colour.

## Replace, convert and tidy

- **Spotlight ▸ Lighting ▸ Replace Lighting Device…** (⌥⇧⌘R): makes the selected devices
  another type. Choose the type and mode (or outline and symbol) in the dialog. Unit
  numbers, channels, patch, circuits, position and focus stay; tick **Colour**,
  **Gobos**, **Purpose** and **Accessories** to keep those too.
- **Spotlight ▸ Lighting ▸ Convert to Lighting Device**: each selected symbol becomes a
  device drawn by that symbol, hung on a position in reach. Record fields named like
  device fields (Channel, Unit Number and so on) fill the device's data. If you select
  loose drawing instead of symbols, it becomes one device drawn by a new symbol (the
  symbol goes in the Resource Manager).
- **Spotlight ▸ Lighting ▸ Lighting Symbol Maintenance…**: a window listing each type of
  device in the drawing, how many there are, the symbols they draw with and what they
  disagree on (symbol, weight, wattage, DMX footprint). **Make Consistent** brings every
  device of that type into line with the most common value (a blank never wins over a
  set value).
- **Spotlight ▸ Lighting ▸ Attach Selected Devices and Hoists to Positions** hangs
  selected loose devices on the position in reach.

![Lighting Symbol Maintenance](../images/lighting-devices-maintenance.png)

### Select devices

From **Spotlight ▸ Lighting** (all but the first are also in the **Lighting Device**
submenu of a device's right-click menu):

- **Select All Lighting Devices**
- **Select Lighting Devices of This Type**, **on This Position** or **with This Focus**:
  every device that shares that with a selected one.
- **Turn Lighting Devices On/Off**: switches the selected devices off, or on again if
  they are all off.

### Create Labels…

**Spotlight ▸ Lighting ▸ Create Labels…** puts a plain text object under each selected
object, showing its Name, Object type, Class or Layer, or a device's Channel, Unit
Number, Position, Purpose, Color or Address. Set the text height in printed millimetres.
These labels are ordinary text and don't update. For labels that follow the data, use a
label legend.

## Edit GDTF data

For a device whose type came from GDTF (or that VectorCraft made), **Edit GDTF Data…** in
Object Info opens the type in an editor:

- **Fixture Type**: Name, ShortName, LongName, Manufacturer, Description.
- **Physical**: weight, power, beam and field angles, luminous flux, colour temperature.
- **DMX Modes**: pick a mode, **Duplicate** or **Delete** it, rename it, edit each
  channel's offsets, remove channels or add one (attribute, 16-bit).
- **Wheels**: slot names and colours.

Errors are listed as you edit, and **Save** stays off until there are none. Saving asks
whether to update the type and every device of it; it is one undo step. This is a local
edit: GDTF Share isn't changed.

## Symbols and 3D bodies

In plan a device draws with its symbol, its GDTF plan view (from the file's top view
SVG, else an outline sized from its model) or its built-in outline. Labels keep clear of
the symbol.

In 3D views a device hangs under its position and aims at its focus point (or along its
pan and tilt):

- A GDTF type shows the body the file describes, with moving heads panning and tilting
  to their focus.
- A device drawn from a hybrid symbol with 3D uses the symbol's 3D part. Parts marked
  base, yoke, body or light emitter (by a `Parts` record or by name) move apart as
  Spotlight's do.
- Any other device gets a body drawn from its outline and size: an ellipsoidal, fresnel,
  PAR can, LED wash, flood, followspot or moving head.

In a 3D view, **View ▸ Show ▸ Show Light Beams** draws beams sized from each type's beam angle. See
[3D](3d.md) and [Rendering](rendering.md).

![Devices in a shaded 3D view with beams](../images/lighting-devices-3d.png)

## Inventory and Equipment List

**Spotlight ▸ Lighting Reports ▸ Inventory and Equipment List…** counts everything the
drawing uses (devices by type, accessories, truss, hoists, rigging points, cables and
more) against what you own. Type how many you own in **Owned**; **Short** shows in red
what you need to hire in. **Copy as CSV** copies the list. For other reports see
[Paperwork](paperwork.md).

## Limits

- Devices have about 40 data fields; Vectorworks keeps more (shutter cuts, template,
  dimmer law and others). Record formats can stand in for missing ones. See
  [Records](records.md).
- Cells on a second DMX break get no address, and devices drawn from a symbol aren't
  filled per cell.
- The Lighting Device tool has no hanging-hardware option, no pick-radius setting and
  no automatic-numbering toggle of its own (use Spotlight Preferences).
- The fixture library's types draw from the eight built-in outlines unless they come
  from GDTF.
- There is no Device Edit dialog or Locate Symbol command.

## See also

[Lighting design overview](lighting.md) · [Hanging positions](hanging-positions.md) ·
[Focus](focus.md) · [Numbering](numbering.md) · [DMX patch](dmx-patch.md) ·
[Label legends](label-legends.md) · [Lighting tools](tools-lighting.md) ·
[GDTF and MVR](gdtf-mvr.md)
