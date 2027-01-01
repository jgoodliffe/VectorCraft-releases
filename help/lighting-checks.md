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
| Missing data | No type, mode, wattage, position or weight. The mode is only expected once the device has a fixture type, and position and weight only for a hung one. |
| No circuit | Devices that take mains power and have no circuit name or number, one row for each position. A light set to run on its battery needs none. |
| Not on its position | A light that names a position in the drawing but doesn't hang on it, so the position's loads leave it out. Drag it onto the pipe or truss. |
| Missing colour | A light with one DMX channel or none and nothing in its Colour field. Off to begin with; type N/C for open white. |
| Wrong stand | A light on a stand that isn't for it: a moving head or laser on any stand, or a light too heavy or too long for the one it has. Often left behind when lights are replaced. |
| Stacked devices | Devices at the same place in plan and height, within the **Stacked within** distance (25 mm to start). A chain of close devices is one row. |

Click a row to select its devices. Double-click to zoom to them too. As you fix the drawing,
the list follows. **Show all** picks one kind of problem to list, and **By check** changes
the order: errors first, a position at a time to walk the rig, or by channel. **Copy as CSV** puts the
listed rows on the clipboard in that order.

## Clashes

![A line array that runs into a wall, in the list and in 3D](../images/new-clashes.png)

The **Clashes** tab in the Rig Check window looks for equipment, scenery and structure that
run into each other in 3D: a light in a truss it doesn't hang on, a line array in a wall, a
floor light inside the stage. Press **Check** to go through everything on the visible design
layers.

- **Clearance** also lists things that are apart but nearer than this, with the gap. Leave it
  at 0 to list only what runs into something.
- **May touch by** is how far one thing may go into another and still only touch it, so that
  decks side by side and cases on a floor aren't listed.
- **Include** chooses the departments. Cables start off, as they lie on everything.

A moving light is also listed when its head *can swing into* something as it pans and tilts, such
as the next light or a truss beside it. That goes by its own body and tilt range, with any pan. To
check lights only as they stand, turn off **Swing** under **Include**.

A jib or telescopic crane is checked the same way once its **Pan and Tilt Limits** are on in Object
Info. **Pan** is how far its arm swings each way, and **Lowest Lens** and **Highest Lens** are how
high it takes the camera. The weights behind its pivot count, and a crane's arm is run out to its
longest.

Things that move in a straight line are run through their travel, and what they meet on the way is
listed too:

- a batten with a lineset, and all that hangs on it, from its trim to its **Out Trim**
- a truss on hoists, and all that hangs on it, from the floor up to its trim. Only what is fixed
  in the air already is listed, such as a house bar or a balcony. Other trusses and what stands
  below can go in afterwards.
- a stage lift, and what stands on it, between its lowest and highest
- what a kinetic array's winches carry
- a camera on a track or robotic rail

Two of them that pass each other are checked with each at any point of its way. To leave this out,
turn off **Travel** under **Include**.

What stands in front of a lens is listed as well:

- anything between a projector and its picture, with about how much of the picture it blocks. A
  screen drawn with its projector counts too.
- anything in the middle of a video camera's shot, between it and what it looks at. The stage in
  the foreground and things at the edges of the shot aren't listed.

Things at the picture, or right behind it, are what it lands on. To leave this out, turn off
**Blocked Pictures and Shots** under **Include**.

### Seats that can't see the stage

![A camera and its operator in front of some seats, with those that can't see marked in red](../images/new-seats.png)

The list also has what hides the stage from seats: a camera and its operator, a mixing desk, a column, a
speaker stack. Each row says how many seats it costs, and they are marked in red in plan. Rest the pointer
on the row for their names. **Copy as CSV** includes them.

- A seat counts when it loses at least half of a performer 1.7 m tall at the layout's point of focus. Set
  **Stage Distance** and **Stage Height** in the seating layout's Object Info to put that at your stage.
- A camera's operator counts when **Operator Space** is ticked in the camera's Object Info. They are taken
  as 1.75 m tall, in the middle of that space.
- Other people in the audience aren't counted here: use
  [the seating layout's sightlines](event-design.md#check-sightlines-and-set-the-rake) for those.

To leave this out, turn off **Seats' View** under **Include**.

### Openings, doors and steps

![A case in front of a door, one at the foot of some steps and one over a hole in a stage](../images/clash-room.png)

- **Stage Openings** under **Include** lists what stands over a hole in a stage, on a section that
  lifts out, or across the edge of a lift.
- **Keep clear** is the room to leave on both sides of a door and past both ends of steps and ramps,
  up to 2 m high. It starts at 900 mm, which is only a planning figure: set it to your venue's rule.
  0 leaves these out. Anything under 50 mm high can be walked over and isn't listed.

Click a row to select both objects. Double-click to zoom to the place, in plan or in 3D.
**Ignore** stops listing the selected pair. That is kept with the drawing, and **List Ignored
Again** brings all such pairs back.

Things that belong together are never listed: a light, screen, drape or speaker and what it
hangs on, equipment attached to a stage, trusses that meet at one height, hoists and the steel
above, drapes against drapes, and walls and models against each other. Things inside a room,
tent or cabin aren't clashes either.

The check goes by the shapes the 3D view draws. A symbol with no 3D part can't clash. A head's swing
leaves out a scanner's mirror and lights that only tilt. Travel leaves out the swing of a moving batten.
Room for steps that turn is only checked at their foot, and power distributors have no front marked,
so the room to work at one isn't checked. What blocks a lens is looked for only where things
are drawn. Check anything close on site.

## Copy unit numbers and channels

**Production ▸ Lighting ▸ Copy Unit Numbers to Channels** and **Copy Channels to Unit
Numbers** copy one field into the other for the selected devices, in one undo step. A
device whose source field is empty is left alone, so a blank never wipes a number.

## Swapping fixture types and the patch

**Production ▸ Lighting ▸ Replace Lighting Device…** changes the type of the selected
devices to the type chosen in the dialog (from the drawing, the library or a GDTF
profile). Unit numbers, channels, circuits, position and focus stay, and you can keep
colour, gobos, purpose and accessories. Choose what happens to the patch:

- **Keep patch**: each device keeps its universe and address. A bigger footprint can then
  overlap the next device: the dialog says where before you click OK, and Rig Check lists it after.
- **Re-patch packed**: the replaced devices are patched again, one after another from the
  first of their old addresses, stepping past slots other devices use. A footprint is
  never split across the end of a universe; it starts in the next one.
- **Clear patch**: the addresses are taken away.

**Several types at once**: when the selection holds more than one type or mode, click
**Type by Type**. Each has a row; pick what it becomes, or leave it as **No Change**. Lights
re-patched packed stay in the order they were patched in, whatever their types.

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
