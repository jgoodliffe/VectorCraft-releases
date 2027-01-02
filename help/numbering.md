# Numbering

[← Guide](README.md)

Device Numbering gives lighting devices sequential values: channels, unit numbers,
dimmers, circuits, DMX addresses, inventory numbers or user fields. Number a selection in
one go from the dialog, or click devices in the order you want with the Spotlight
Numbering tool.

## Number the selected devices

1. Select the devices.
2. Choose **Production ▸ Device Numbering…** (⌥⇧⌘N). The **Device Numbering**
   window shows how many devices are selected.
3. Set up the field to number (below).
4. Choose the **Order**:
   - **Left → Right** or **Right → Left**: position by position (in the order the
     positions were drawn), across each one. Loose devices come last, row by row from the
     bottom of the plan.
   - **Upstage → Downstage** or **Downstage → Upstage**: the same, but up and down the plan,
     for booms, ladders and side pipes.
   - **Drawing order**: the order the devices were placed.

   When a [stage](stage-assembly.md) is turned from the plan, **Follow the turned stage** takes left, right,
   upstage and downstage from the nearest one.
5. Click **Number Selected Devices**.

The whole run is one undo step. The status bar says how many devices (and accessories)
were numbered.

![The Device Numbering window](../images/numbering-dialog.png)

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
| Skip values already in use | Steps past values that lights outside the run have. A unit number only counts on the same position, and a circuit number under the same circuit name. The preview says who holds each one. DMX addresses always do this, unless you allow overlaps. |
| Range by type | Pick a type to give it numbers of its own, such as 101 to 199 for spots and 201 to 299 for washes. Each range counts apart, and a device past the end of its range keeps what it had. Types not listed start at **Start at**. Not for DMX addresses. |
| Limit: Up to | Highest value. Then **Wrap to start** goes back to the start value, or **Stop numbering** stops this field for the rest of the run. |

Under the box, "Gives 1, 2, 3, …" shows the first values the field will give.

### DMX addresses

DMX Address is numbered as plain numbers: Prefix, Suffix, Sequence and Limit are off.

- Each address steps on by the device's **footprint** (or by the Increment, if that is
  larger). A device never runs past the end of a universe or the usable slots set in
  Production Preferences.
- The run steps past addresses that other devices, cells, accessories and DMX objects
  already hold. The devices being renumbered don't count, so you can renumber them in
  place. Tick **Allow addresses already in use** to number over the others.
- Tick **Universe: Set, from** and choose a universe to write each device's universe too.
  A device that would not fit goes to the next universe with room. Without it, a device
  that would not fit gets no address and keeps what it had.
- **Last universe: Stop after** is the last universe the run may use.
- **Addresses: Only … to …** is the first and last address the run may use in every
  universe. A new universe starts at the first of these.
- **Leave out** lists addresses the run never uses: `100-120` in every universe,
  `2/1-16` in universe 2 only.
- Skip values don't apply to DMX addresses.

With devices selected, **Preview** in the window lists what each one will get, what was
stepped past and why, and which get no address. The Device Numbering tool shows the next
possible slot as universe/address, and **stopped** when the run is out of universes.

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
- **Number each cell of multi-cell devices**: after the device itself, each of its cells
  takes its own channel, dimmer or circuit. With **12, 13, 14…** they are the run's next
  numbers; with **12.1, 12.2…** or **12A, 12B…** they are named after their device, which
  then counts on by one however many cells there are. A cell with a DMX address of its own, outside
  the device's block, is patched too; one inside the block keeps following the device.

## Save a numbering scheme

A scheme is a named set of these settings kept in the drawing.

1. Type a name in the box beside **Scheme** and click **Save**.
2. Later, pick it from the **Scheme** menu (in the window or in the Device Numbering tool's preferences) to
   use it again. "Custom" shows when the settings match no saved scheme.
3. With a scheme picked, **Rename** gives it the typed name and **Delete** removes it.

## Number by clicking

1. Pick the **Device Numbering** tool (Lighting tool set), or click **Number by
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
the Device Numbering window for prefixes, limits, skip values and schemes.

![The Device Numbering tool numbering along a row](../images/numbering-tool.png)

## Other numbering

- **Unit numbers on a position**: each hanging position has **Auto Number from … by …**
  and **Auto Number** in Object Info; **Production ▸ Lighting ▸ Auto Number Positions**
  (⌥⇧⌘O) numbers the selected positions (or all of them). See
  [Hanging positions](hanging-positions.md).
- **Units as you hang devices**: **Number units on hanging positions** in Spotlight
  Preferences gives each newly hung device the next unit number on its position.
- **Cells**: **Number Cells** in a multi-cell unit's Object Info counts its cells on from
  the unit's own numbers. See [Lighting devices](lighting-devices.md).
- **Rigging IDs**: **Production ▸ Rigging ▸ Reset Rigging IDs** renumbers
  the rigging in plan order (from the top of the plan down, then left to right): each
  truss run's Position ID becomes T1, T2…, other positions P1, P2…, hoists M1, M2…, and
  rigging points take their kind's letters. See [Rigging](rigging.md).

## Limits

- Skip values and limits don't apply to DMX address fields; they have **Leave out**,
  **Addresses** and **Last universe** instead.

## See also

[Lighting design overview](lighting.md) · [DMX patch](dmx-patch.md) ·
[Lighting tools](tools-lighting.md) · [Paperwork](paperwork.md)
