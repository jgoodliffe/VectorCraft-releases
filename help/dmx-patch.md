# DMX patch

[← Guide](README.md)

The DMX patch gives each lighting device a universe and a start address. Patch devices
one at a time in Object Info, in batches in the **DMX Patch** window, or by numbering, and
check for overlaps before the patch goes to the console.

## Where a device's patch lives

Each device has these fields in Object Info (see [Lighting devices](lighting-devices.md)):

| Field | What it holds |
|---|---|
| Address | Universe and address together: type `2.101`, or just `101` to keep the universe. Empty unpatches it. |
| Universe | The universe on its own. |
| DMX Address | The start address on its own (1–512). |
| DMX Footprint | How many addresses the device takes. A fixture type's DMX mode sets it. |

Multi-cell units and accessories can have addresses of their own too; they are checked
for overlaps with everything else.

### Fixtures with more than one start address

Some fixtures take two or more separate runs of DMX, such as a moving head with its pixels
patched apart from its pan, tilt and dimmer. If the fixture's GDTF mode has several DMX
breaks, Object Info shows **DMX 2**, **DMX 3** and so on. Type a universe and address, such as
`4.101`. Cells on that break follow it unless you have given them an address of their own.

In the DMX Patch window, each one is a row called **DMX 2** and so on, which you can tick,
patch in a batch or drag on the map. They use the unit's channel.

## Open the DMX Patch window

Choose **Production ▸ Lighting ▸ DMX Patch…**.

![The DMX Patch window](../images/dmx-patch-window.png)

At the top:

- **Show**: **All devices**, `<Unpatched>`, or one universe.
- **System** appears when the universes table names systems. It filters the source rows.
  With **All systems**, enter physical outputs in **U.Address**. After choosing a system,
  enter its local numbers in **Local U.Address**. The picker shows the corresponding output.
- The conflict count: "✔ No conflicts", or a warning with **Next Conflict**.

Each row represents a fixture, one cell or a DMX accessory. **Part** gives the
cell or accessory number on its fixture. For example, a scroller following a top
hat is **Acc. 2**. The top hat takes no DMX slots. The list is ordered by channel,
position and unit. Filters use each row's own address.

- Click **Part** to select the fixture in the drawing and choose which block to drag.
- Type a channel in **Channel**. In **U.Address**, enter `2.101` to start at address
  101 in universe 2. A single number keeps the current universe or uses 1 for an
  unpatched row. Clear the field or enter `0` to remove the address. Press Enter
  or move focus to commit. The entire footprint must fit.
- Use **Universe / system** to move a single part to a configured universe.
  It keeps its channel and start address. An unpatched part starts at 1.
  If the start does not fit, choose **All systems** and enter the physical
  output and address together in **U.Address**. The other parts stay where they are.
- A blank cell field can inherit the fixture value in a hookup. An independent
  address overrides it without moving the fixture.

## Patch a batch of rows

1. Tick the rows to change. The header box ticks every visible row. With no
   ticks, the dialog uses the main rows of fixtures selected in the drawing.
2. Choose **Address**, **Channel** or **Both**. For addresses, set the starting
   universe, address and gap in slots. For channels, set the first number and
   the increment. An increment of zero assigns the same number to every row.
3. Check the **After** column. It shows what each chosen row will get, and changes as
   you change the start, the gap or the ticks. Rows **In the way** have an address you
   are asking for. **Not enough room** means nothing would be patched.
4. Click **Patch** to assign values in list order or **Unpatch** to clear just
   the chosen fields. Each batch is one undo step.

![The After column in the DMX Patch window](../images/dmx-patch-after.png)

Addressing advances by footprint plus gap. A block that would exceed the usable
slots starts at 1 in the next universe with enough room. Ticks on hidden rows are
ignored until those rows become visible again.

**Destination** chooses where to patch the rows, independently of the **System** filter.
With **All systems**, patching advances by physical output, including unlisted outputs.
Choose a named destination and a **Local universe** to patch in local number order.
Free-address searches stay within that destination. If the whole batch cannot fit,
nothing changes. After the final slot, choose a new starting address.

If any requested slots are occupied, review the listed rows. **Cancel** leaves
everything in place. **Use next free addresses** skips occupied slots.
**Unpatch … and apply** clears the listed addresses, including any outside your
filter, then applies your changes. Displaced rows keep their channel numbers.

## Find and fix conflicts

Two devices conflict when their footprints overlap in the same universe.

1. Click **Next Conflict** to reveal the pair, tick the affected parts and show
   their universe. The status bar gives the shared address range.
2. Hover over a slot for details. Orange indicates a partial overlap. Pink marks
   equal starts without a matching channel. Purple means the starts and channel
   numbers match, which may be intentional. Red marks three or more fixtures.
3. Select **Part** on the row to move, then edit its address or drag the block.
   Click **Next Conflict** again to check the remaining pairs.

## The universe map

**All universes** shows every configured or patched universe, even with a list
filter active. Check usage, free slots and slots shared by different fixtures.
**Outside** counts parts extending beyond the usable slots. Reducing a limit
preserves those addresses. Select the universe number to review the rows and
their map. Correct the flagged rows or increase the limit.

Each full row contains 32 slots. The number on the left is its first address. The map
shows used slots, the conflict colours and the selection outline.
Hover over a slot to see the devices using it. Click to select and tick them.

### Move a device to another universe

1. Turn on **Compare two universes**. Enter the physical **Output** numbers above
   the maps. Each map shows its configured universe label. The destination can be empty.
2. Drag the device's block from one map to the other. Grab its first slot to
   position the start address directly. Grabbing another slot keeps that slot
   under the pointer. Check the proposed address range below the maps.
3. Release over a free range to apply the change. Undo restores the previous
   universe and address in one step.

Press `Esc` or release outside the maps to cancel. A block that overlaps another
row or extends outside the usable slots stays where it was. Dragging a cell or
accessory moves only its own block.

## See whether the console is enough

Choose **Console** above the map. It counts **fixtures**, **addresses**, **universes** and
**parameters** apart, because consoles are limited by different ones.

1. Pick your **Console**. MA Lighting's are limited by parameters and ETC's by addresses; the
   figures are from their own pages, which show when you point at one. For any other, type its
   capacity and choose what it counts.
2. Set **Spare** to the room you want to keep free.
3. Pick what to **Add if needed**, such as a processing unit, to be told how many.

The line below says whether the show fits. A shared address counts once, and lights that aren't
patched yet count too.

**Parameters** come from the mode's channel chart, a fine channel counting with its coarse one, and
are marked **estimated**: a console may count a fixture differently, for example with a virtual
dimmer. A type with no chart says **Not known** and is left out of the total, with a warning.
Type the count your console shows to settle either.

For a table to print or send, use the **Console Capacity** report in [Paperwork](paperwork.md).

## Name your universes

**File ▸ Document Settings ▸ Production Preferences…** keeps a **Universes** table:

| Column | What it is |
|---|---|
| Output | A unique physical universe number (1–32768) for the network and console. |
| Local | Its number within the named system (1–32768). Leave it matching Output to use physical numbering. |
| Slots | Usable addresses, starting at 1. Set a limit from 1 to 512. The default is 512. |
| Name | A name such as "FOH" or "Stage left movers". |
| System | Which console or network it belongs to ("Main console"). |
| Protocol | sACN, Art-Net or Other. |
| Notes | Anything else. |

**Add Universe** adds a row. **Add Patched Universes** adds rows for the outputs
already in use. **Remove** deletes a row. These settings are saved in the drawing.
Changing the system or local number relabels every part on that output without
repatching it. Older drawings keep their existing physical numbering.

### Use two desks with universe 1

Enter the **System** first to enable **Local**. For example, configure these rows.

| System | Local | Output |
|---|---:|---:|
| Stage | 1 | 9 |
| Stage | 3 | 6 |
| Media | 1 | 12 |

In DMX Patch, choose **Stage** under **Destination**. Local universe 1 starts on
output 9. When it fills, the next run goes to local 3 on output 6. Choose **Media**
to use local 1 on output 12. Both desks can have an address `1.5` without a conflict.
The console receives `9.5` and `12.5`. Object Info and the maps use physical outputs.

Each physical output can belong to only one system. If an output repeats, its first
row sets its capacity and system. If two outputs share a local number within the same
system, named patching skips that ambiguous number until you fix the table. You can
still use **All systems** to patch either physical output.

## Number addresses in order

**Production ▸ Device Numbering…** can number the DMX Address field: each device steps
on by its footprint, and with **Universe: Set, from** ticked it rolls into the next
universe with room, in numeric order. See [Numbering](numbering.md).

## Check the patch

**Production ▸ Lighting Reports ▸ Instrument Summary & Patch Check…** lists up to
100 overlapping pairs and counts unpatched devices. Click **Select** to locate a
pair. For larger lists, use **Next Conflict** in DMX Patch to reach the rest.

## Send the patch to a console

From **File ▸ Export**:

- **ETC Eos Patch (CSV)…**
- **USITT ASCII Showfile (.asc)…**
- **grandMA Patch (CSV)…**
- **MVR…**, which carries each device's patch (and its cells' second addresses) to
  consoles and visualisers.

See [Paperwork](paperwork.md) and [GDTF and MVR](gdtf-mvr.md). In Lit (Live Preview) views,
patched devices can follow a console over sACN or Art-Net: see [Live Preview](showcase.md).

## Limits

- Reserving slots changes the patching limit in the drawing. Absolute addresses,
  console files and network packets still use 512 slots per universe.
- The universes table has no network settings (IP address, subnet, priority).
- **Number Cells** in Object Info counts from the unit's own address, even where the cells are on
  a second DMX break. Patch that break instead and its cells follow.

## See also

[Lighting design overview](lighting.md) · [Lighting devices](lighting-devices.md) ·
[Numbering](numbering.md) · [Paperwork](paperwork.md)
