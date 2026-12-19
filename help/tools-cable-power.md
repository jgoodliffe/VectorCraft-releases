# Cable/Power Planning tools

[← Guide](README.md)

The **Cable/Power Planning** tool set places power distributors and dimmer racks, and draws cables, cable paths and cable areas. Open it from the set switcher at the bottom of the **Tool Sets** palette. The full workflow (circuits, reports, the power and data schematic) is in [Cables and power](cables-power.md).

Neither tool has a default key; give them one in the Workspace Editor (see [Workspaces](workspaces.md)). `U` `I` `O` `P` `[` `]` step the Tool bar's mode groups; the button at the right of the Tool bar opens the tool's preferences. These tools work in Top/Plan.

## Power Distributor

Places a power distributor or a dimmer rack. On the Tool bar, the first mode group picks **Power Distributor** or **Dimmer Rack** (`U` steps it), the second **Single-phase** or **Three-phase** (`I`). Click to place it. It is named on from the others: PD-A, PD-B… (DIM-A… for dimmer racks).

No mode groups. Preferences:

| Field | Sets |
|---|---|
| Feed | The incoming supply, in amps |
| Outputs (Dimmers for a rack) | How many circuits it has, 1–96 |
| Each (racks) | Each dimmer's rating, 0.5–12 kW |

The dialog also shows the name the next one gets and, for a rack, the dimmer it numbers from (after the highest rack's last). Put devices on it with **Spotlight ▸ Cable/Power Planning ▸ Assign Selected Devices to Distributor Circuits**.

## Cable

![The Cable tool's modes on the Tool bar](../images/tools-cable-power-cable.png)

Draws a cable run, or a cable path or cable area for cables to follow.

| Group | Modes |
|---|---|
| 1 | Cable · Cable Path · Cable Area |
| 2 Kind (Cable only) | Auto · Feeder · Multi · Jumper · Data |

**Cable:** click where the cable starts (on a distributor, lighting device or loudspeaker to plug it in), then each corner of the route; double-click or press `Enter` at the far end. Its ends plug into what they are clicked on. Two clicks on the same cable path make the cable follow the path between them. A cable drawn from inside a cable area takes the area's slack and kind. The second group picks the sockets at each end:

| Mode | Plugs |
|---|---|
| Auto | The cable kind chosen in the preferences, into the sockets for its signal |
| Feeder | A source or distributor output to another distributor's feed input |
| Multi | A multi-circuit cable from a distributor's multi output |
| Jumper | A single circuit from an output to a device's power input |
| Data | DMX, audio or video from a device's thru (or a controller) to the next device's data input |

**Cable Path:** click each corner; double-click or press `Enter` to finish. **Cable Area:** click at least three corners of the area, then finish the same way.

Preferences:

- Cable: the cable kind (16 A power, 32 A power, 63 A three-phase, Multicore (6 circuits), DMX, Ethernet, Audio (XLR), Video (SDI); picking one by hand sets the mode to Auto), **Run Height**, **Slack** (%), and the label the next cable gets.
- Cable Path: **Height**.
- Cable Area: none.

## See also

[Cables and power](cables-power.md) · [Lighting devices](lighting-devices.md) · [Paperwork](paperwork.md) · [Audio/Video tools](tools-audio-video.md)
