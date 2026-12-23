# Lighting tools

[← Guide](README.md)

The **Lighting** tool set places lighting devices and focus points, places lasers, numbers devices by clicking, and measures light with photometers and photometric grids. Open it from the set switcher at the bottom of the **Tool Sets** palette. Pipes and truss are in the [Rigging tools](tools-rigging.md).

None of these tools has a default key; give them one in the Workspace Editor (see [Workspaces](workspaces.md)). `U` `I` `O` `P` `[` `]` step the Tool bar's mode groups; the button at the right of the Tool bar opens the tool's preferences. These tools work in Top/Plan, except Focus Point, which also works in 3D views.

## Lighting Device

![The Lighting Device tool's modes, type and symbol on the Tool bar](../images/tools-lighting-device.png)

Places lighting devices. A device clicked near a hanging position hangs on it, and gets the next unit number if automatic unit numbers are on.

| Group | Modes |
|---|---|
| 1 Insertion | Single Click · Rotational (click to place, then click where the beam points) · Distributed (click the first and last device; the count goes evenly between) |
| 2 | Along Position (on/off): click a hanging position to hang a row of devices along it |
| 3 Along Position spacing (with Along Position on) | Number (a set count along the position) · Every (one every set distance) |

Turning Along Position on sets the insertion mode back to Single Click, and choosing Rotational or Distributed turns Along Position off.

On the Tool bar beside the modes:

- **Type:** **Generic**, or a fixture type in the document (from GDTF, MVR or the library). For a fixture type, **Mode** picks its DMX mode (shown with its channel count).
- For a Generic device: the instrument style (Ellipsoidal, Fresnel, PAR, Flood / Cyc, LED Wash, Moving Spot, Moving Wash, Followspot…) and **Symbol** (the **Built-in outline** or a symbol in the document).

Preferences:

- Distributed mode: **Devices to insert** (2–200).
- Along Position: the count (Number) or the spacing (Every), and **Units from**: the first unit number along the position (0 leaves unit numbers as they are).

The first mode group sets how the device is mounted: **Hung** (the default: it hangs on the position under it) or **Floor** (it stands on the floor or deck, base down and yoke up, and hangs on nothing; it stands on a deck, platform or site model under the click, with Z the height above it). Change it later in Object Info ▸ Mounting, as one undo step; a floor device carries no rig load. See [Lighting devices](lighting-devices.md#floor-mounting) and [Hanging positions](hanging-positions.md).

## Lighting Accessory

Hangs an accessory on a lighting device. Pick **Top Hat**, **Half Hat**, **Barn Doors**, **Iris**, **Gobo Rotator** or **Colour Scroller** in the Tool bar's mode group (`U` steps it), then click a device. The accessory is added to the device's Accessories field in one undo step: it is drawn on the device in plan, adds its weight to the rigging load (a typical figure, an estimate, not a maker's rating), and is counted in the Accessory Summary. A scroller or gobo rotator takes two DMX channels of its own, listed as its own patch line; set its channel and address in Object Info ▸ Accessory Data. No preferences beyond the mode group. See [Accessories](lighting-devices.md#accessories).

## Multi-Circuit Object

Places a multicore **circuit bar** or a compact **drop box**: one cable (a socapex-style multicore, say) that splits into several numbered circuits. Pick **Circuit Bar** or **Drop Box** in the Tool bar's mode group (`U` steps it); the preferences are the number of **Circuits** (1–96), the **Connector** and **Put the position's devices on it**. It is named CB1, CB2…

Click to place it. Click on a pipe or truss instead and it hangs under that position, along it, and (with the option on) every lighting device hung on that position that has no circuit goes on its circuits in order along the position, wrapping round when there are more devices than circuits, all as one undo step. See [Multi-circuit bars](cables-power.md#multi-circuit-bars-and-drop-boxes).

## Laser

Places a laser: click where it stands, then click (or drag from that click) toward where it points. Press `⌥⇧J` to choose it. It is a visual preview only, not a laser safety calculation. Power, scan angle, figure or ILDA show, and DMX patch are set in Object Info. See [Lasers](lasers.md).

## Water Jet, Flame Projector and Pyro

Place special-effect devices for the [Visualiser](effects.md). Click where the device stands, then click toward the way it leans, or click within 5 cm of the first click to stand it upright. The keys are `⌥⇧F` (Water Jet), `⌥⇧G` (Flame Projector) and `⌥⇧P` (Pyro). Height, spray, burn time, colour and DMX are in Object Info. See [Water, flame and pyro effects](effects.md).

## Focus Point

Click to place a focus point. In a 3D view, click the floor or a stage deck: the point goes the set height above it. No mode groups. Preferences: **Height** above the floor (in a 3D view, above the deck clicked). See [Focus](focus.md).

## Device Numbering

![Device Numbering Tool Preferences](../images/tools-lighting-numbering-prefs.png)

Numbers lighting devices in the order you click them. Click devices one by one, or drag a line across a row to number every device it passes. The Tool bar shows the run:

- For each field being numbered: its name and **next** value (the value the next device gets; "stopped" when a limit is reached) and, for every field but DMX Address, **Letters** (on/off).
- **Restart per position** (on/off): start each field again on each new hanging position.
- **Start Over** numbers the next device from each start value again.
- **Options…** opens the **Device Numbering** window, for more fields, prefix and suffix, limits, exclusions and saved schemes.

The Letters and Restart per position toggles are the tool's mode groups, counted in order. Preferences: **Scheme**, to load a numbering scheme saved in the document, and for each field what it numbers (Unit Number, Channel, Dimmer, Circuit Number, DMX Address, Inventory Number or User Field 1–10) and its **Increment**. See [Numbering](numbering.md).

## Photometer

Click to place a photometer: it reads the light from every device at that point, from each device's wattage, beam, aim and level. No mode groups. Preferences:

| Field | Sets |
|---|---|
| Height | How high the reading is taken |
| Surface | Horizontal, Vertical or Direct (facing the light) |
| Units | Lux (lx) or Footcandles (fc) |
| Levels | **Device levels**, or a cue's levels; **Cues…** opens the Cues window |

See [Photometrics](photometrics.md).

## Photometric Grid

A grid of light readings over an area, coloured by level. The clicks depend on **Placement**:

- **Corners:** click one corner of the area, then the opposite corner.
- **Center-line:** click where the grid's centre line starts, where it ends, then click to set the width.
- **Edge:** click where one edge starts, where it ends, then click to set the width.

No mode groups. Preferences: the Photometer's **Height**, **Surface**, **Units** and **Levels**, plus **Placement** and **Spacing** between readings (at least 50 mm).

## Limits

- The Photometric Grid's placement is set in its preferences dialog, not on the Tool bar, so `U` doesn't step it.
- Photometric readings are estimates from each device's data, not a full lighting calculation.

## See also

[Lighting](lighting.md) · [Lasers](lasers.md) · [Lighting devices](lighting-devices.md) · [Focus](focus.md) · [Numbering](numbering.md) · [Photometrics](photometrics.md) · [Hanging positions](hanging-positions.md) · [Rigging tools](tools-rigging.md)
