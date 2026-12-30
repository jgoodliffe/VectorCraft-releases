# Lighting checks

[← Guide](README.md)

Checks that look over the lighting devices in a drawing before the paperwork goes out.

## Rig Check

Choose **Production ▸ Lighting ▸ Rig Check…**. Press **Check** to run the ticked checks
over every lighting device. Each problem is a row: a filled mark for an error, a hollow
one for a warning.

| Check | What it finds |
|---|---|
| DMX overlap | Two devices whose address ranges share slots of one universe. A device's range is its footprint. Cells and accessories with addresses of their own count, including a second break patched into another universe. A cell inside its own unit's range is not an overlap. |
| Past end of universe | A range that ends after the universe's last slot (512 unless the universes table sets another size), or starts at 0. A range that ends exactly on 512 is fine. |
| Unpatched | A device that takes DMX channels but has no address. |
| Duplicate unit number | The same unit number twice on one hanging position. |
| Duplicate channel | The same channel on more than one device. |
| Missing data | No type, mode, wattage or position. The mode is only expected once the device has a fixture type. |
| Stacked devices | Devices at the same place in plan and height, within the **Stacked within** distance (25 mm to start). A chain of close devices is one row. |

Click a row to select its devices. Double-click to zoom to them too. Fix the drawing and
press **Check** again; the list does not update by itself. **Copy as CSV** puts the list
on the clipboard for a spreadsheet.

## Copy unit numbers and channels

**Production ▸ Lighting ▸ Copy Unit Numbers to Channels** and **Copy Channels to Unit
Numbers** copy one field into the other for the selected devices, in one undo step. A
device whose source field is empty is left alone, so a blank never wipes a number.

## Swapping fixture types and the patch

**Production ▸ Lighting ▸ Replace Lighting Device…** changes the type of the selected
devices to the type chosen in the dialog (from the drawing, the library or a GDTF
profile). Unit numbers, channels, circuits, position and focus stay, and you can keep
colour, gobos, purpose and accessories. Choose what happens to the patch:

- **Keep patch**: each device keeps its universe and address. A bigger footprint can now
  overlap the next device; run Rig Check to see where.
- **Re-patch packed**: the replaced devices are patched again, one after another from the
  first of their old addresses, stepping past slots other devices use. A footprint is
  never split across the end of a universe; it starts in the next one.
- **Clear patch**: the addresses are taken away.

The whole swap is one undo step.

## New universe per position or type

In **Device Numbering**, a **DMX address** field with a start universe has a **New
universe** choice: **Only when full** (the default), **Each position** or **Each type**.
With a position or type choice the run starts a fresh universe, at the field's start
address, each time the hanging position (or the instrument type, compared with the device
before it) changes. A footprint is never split across the end of a universe: a device that
does not fit in what is left of one starts in the next. Preview shows the result before you
apply; a numbering run is one undo step.

## Revisions

The **Revisions** tab in the Rig Check window compares the lights, equipment and circuits now with an earlier state.

1. Type a name and press **Take Snapshot** when you issue the plot. The snapshot is saved
   in the drawing (taking one is an undo step); a second snapshot with the same name
   replaces the first.
2. Later, choose the snapshot and press **Compare**, or press **File…** to compare with an
   earlier copy of the drawing. Click a row to select what it is about; double-click to zoom
   to it.
3. **Place Clouds** draws a revision cloud, marked with the revision you type, round each
   change on the active layer. All the clouds are one undo step.

| Row | Means |
|---|---|
| Added, Removed | It is new, or gone |
| Replaced | It was deleted and another of its kind drawn in the same place |
| Moved, Turned, Resized | By more than 5 mm, or 0.1° |
| Re-patched | A light's universe or address |
| Type changed | A light's type, fixture type or mode |
| Edited | Any other setting, with what it was and is: channel, colour, circuit, load, the port a circuit goes to |

Truss, hoists, screens, loudspeakers, staging, scenery, power, cables and the signal flow
diagram are all compared. Plain linework, notes, dimensions and sheets aren't, nor is where
things are drawn on a signal diagram. A snapshot taken in 0.9.47 or earlier holds lights only.

The **Drawing Changes** [report](paperwork.md) lists the changes since the last snapshot on a
sheet, or as an Excel or CSV file.
