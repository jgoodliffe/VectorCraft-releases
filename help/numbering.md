# Numbering

[← Guide](README.md)

Spotlight Numbering gives lighting devices sequential values: channels, unit numbers,
dimmers, circuits, DMX addresses, inventory numbers or user fields. Number a selection in
one go from the dialog, or click devices in the order you want with the Spotlight
Numbering tool.

## Number the selected devices

1. Select the devices.
2. Choose **Spotlight ▸ Spotlight Numbering…** (⌥⇧⌘N). The **Spotlight Numbering**
   window shows how many devices are selected.
3. Set up the field to number (below).
4. Choose the **Order**:
   - **Left → Right** or **Right → Left**: position by position (in the order the
     positions were drawn), across each one. Loose devices come last, row by row from the
     bottom of the plan.
   - **Drawing order**: the order the devices were placed.
5. Click **Number Selected Devices**.

The whole run is one undo step. The status bar says how many devices (and accessories)
were numbered.

![The Spotlight Numbering window](../images/numbering-dialog.png)

## Field settings

Each field in the run has its own box:

| Setting | What it does |
|---|---|
| Field | Unit Number, Channel, Dimmer, Circuit Number, DMX Address, Inventory Number or User Field 1–10. |
| Start at | The first value. |
| Increment | How much each value goes up. |
| Prefix, Suffix | Text before and after each value (`FOH-1`, `12A`). |
| Sequence | **1, 2, 3** or **A, B, C** (letters run A … Z, then AA, AB…). |
| Skip devices that already have a value | Leaves devices with something in this field alone; the count doesn't move on for them. |
| Limit: Up to | Highest value. Then **Wrap to start** goes back to the start value, or **Stop numbering** stops this field for the rest of the run. |

Under the box, "Gives 1, 2, 3, …" shows the first values the field will give.

### DMX addresses

DMX Address is numbered as plain numbers: Prefix, Suffix, Sequence and Limit are off.

- Each address steps on by the device's **footprint** (or by the Increment, if that is
  larger), so devices don't overlap.
- Tick **Universe: Set, from** and choose a universe to write each device's universe too.
  The tool shows the next possible slot as universe/address, up to universe 32,768.
  When a device would exceed the usable slots set in Spotlight Preferences,
  its preview and placement use address 1 of the next universe with room.
  The tool shows **stopped** when it runs out of slots.
- Skip values don't apply to DMX addresses.

For patching with more control (gaps, conflicts, the universe map) use the
[DMX patch](dmx-patch.md).

## Number several fields at once

Click **Add Field** to number another field in the same pass: for example Channel from
101 and Unit Number from 1 together. Each field has its own start, increment, prefix,
suffix and sequence. **Remove** takes a field out (there is always at least one).

## Options for the whole run

- **Skip values**: numbers the run never gives out, as a list such as `13, 100-110`
  (every field except DMX addresses).
- **Start again on each position**: each hanging position starts again from the start
  values (for unit numbers per pipe).
- **Number accessories with their own patch**: accessories that have their own channel,
  dimmer, circuit or address are numbered straight after their device. See
  [Lighting devices](lighting-devices.md).

## Save a numbering scheme

A scheme is a named set of these settings kept in the drawing.

1. Type a name in the box beside **Scheme** and click **Save**.
2. Later, pick it from the **Scheme** menu (in the window or in the Spotlight Numbering tool's preferences) to
   use it again. "Custom" shows when the settings match no saved scheme.
3. With a scheme picked, **Rename** gives it the typed name and **Delete** removes it.

## Number by clicking

1. Pick the **Spotlight Numbering** tool (Lighting tool set), or click **Number by
   Clicking** in the window.
2. On the Tool bar, check each field and its **Next** value and **Increment** (and
   **Letters**). An arrow shows the value as it will be written, with prefix and suffix.
3. Click devices one by one in the order you want. Or drag a line across a row: every
   device the line passes is numbered in order along it.
4. Before you click, the device under the cursor (or each device under the line) shows
   the value it will get.

Each click or drag is one undo step, and the count carries on between clicks. The status
bar shows what was numbered and the next value. **Start Over** goes back to the start
values; **Restart per position** starts again on each new position; **Options…** opens
the Spotlight Numbering window for prefixes, limits, skip values and schemes.

![The Spotlight Numbering tool numbering along a row](../images/numbering-tool.png)

## Other numbering

- **Unit numbers on a position**: each hanging position has **Auto Number from … by …**
  and **Auto Number** in Object Info; **Spotlight ▸ Lighting ▸ Auto Number Positions**
  (⌥⇧⌘O) numbers the selected positions (or all of them). See
  [Hanging positions](hanging-positions.md).
- **Units as you hang devices**: **Number units on hanging positions** in Spotlight
  Preferences gives each newly hung device the next unit number on its position.
- **Cells**: a multi-cell unit's cells are numbered with **Number Cells** in its Object
  Info, not by Spotlight Numbering. See [Lighting devices](lighting-devices.md).
- **Rigging IDs**: **Spotlight ▸ Rigging/Braceworks ▸ Reset Braceworks IDs** renumbers
  the rigging in plan order (from the top of the plan down, then left to right): each
  truss run's Position ID becomes T1, T2…, other positions P1, P2…, hoists M1, M2…, and
  rigging points take their kind's letters. See [Rigging](rigging.md).

## Limits

- Skip values and limits don't apply to DMX address fields.
- Spotlight Numbering doesn't number a multi-cell unit's cells; use Number Cells.

## See also

[Lighting design overview](lighting.md) · [DMX patch](dmx-patch.md) ·
[Lighting tools](tools-lighting.md) · [Paperwork](paperwork.md)
