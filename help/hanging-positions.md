# Hanging positions

[← Guide](README.md)

A hanging position is a pipe, truss or boom that devices hang on. Devices on it take its
name and trim height, move when it moves, and add to its load. Draw the positions first,
then hang the rig on them.

## Draw a pipe

Pick the **Lighting Pipe** tool (Rigging tool set). On the Tool bar choose:

| Group | Options |
|---|---|
| Kind | **Pipe** or **Boom** |
| Run (pipes only) | **Straight**, **Cornered** or **Arc** |
| Tool preferences (the button at the right end of the Tool bar) | **Diameter** (pipes) and **Z**, the trim height |

- **Straight**: click the start, then the end. ⇧ constrains the angle; `Tab` lets you
  type the length and angle in the data bar.
- **Cornered**: click the start and each corner; double-click or press Return at the
  end. The run is one position, drawn as one mitred band.
- **Arc**: click where the run starts, where it ends, then how far its middle bows out
  (to either side).

New pipes are named Electric 1, Electric 2 and so on; rename them in Object Info.

Truss is drawn with the **Straight Truss** tool, which has the same Straight, Cornered
and Arc runs plus towers, profiles and widths: see [Rigging](rigging.md) and
[Rigging tools](tools-rigging.md). Everything below applies to truss positions too.

## Make positions from existing drawing

- **Production ▸ Lighting ▸ Create Pipe from Shape**: each selected line or open polyline
  becomes a pipe (a polyline's middle points become corners). The shapes are replaced.
- **Production ▸ Lighting ▸ Convert to Hanging Position**: selected lines, arcs and open
  polylines become positions in place. An arc becomes a bowed run, a polyline a cornered
  one. Loose devices in reach then hang on them.

Both use the kind, diameter and Z set in the Lighting Pipe tool.
**Production ▸ Rigging ▸ Convert to Truss** turns selected lines, arcs and open
polylines into box truss instead.

## Set up a position in Object Info

Select the position and open **Object Info** (⌘I).

| Row | What it does |
|---|---|
| Position Name | The name its devices show in their Position field. |
| Position ID | A rigger's ID, separate from the name. |
| Total Weight | Its own weight, its devices and their accessories, and loads put on it. |
| Draw 3D Only | Leaves the position out of plan and 2D output (its devices still draw). |
| Type | Pipe, a truss profile, or Boom. |
| Lies | Which way up a level triangle or ladder truss is: see [Rigging](rigging.md#tower-hardware-and-connectors). |
| Diameter / Truss Width | The pipe's or truss's size. |
| Weight (kg/m) | Self weight. Shows "estimate" until you type one; **Default** goes back to the estimate. |
| Loads | Loads besides its devices (banners, cable picks): see [Rigging](rigging.md). |
| Upright | Stands or hangs upright (see below). |
| Trim Height (Z) | Height of a level run. |
| Start X/Y, End X/Y | The ends of a level run. |
| Bow | How far a level run bows into an arc (runs without corners). |
| Corners | How many corners; **Add** puts one in the longest piece, **Remove** takes one out. |
| Bow, piece N | For a cornered run: a bow for each piece. |
| Start End, Finish End | Plain, Capped, Flanged or Clamp. For an upright pipe or truss use **Bottom End** and **Top End**. |
| Length | The run's length (Height for an upright position). |
| Show Name | Draws the name beside the position. |
| Position Summary | Lists the devices hung on it (below). |
| Auto Number from … by …, Numbering Direction, Auto Number | Unit numbers for its devices (below). |
| Change Trim Height of System… | Raises or lowers the joined rig (below). |
| Fly-System Lineset | Tracks the batten in the Line-Set Schedule: see [Rigging](rigging.md). |

When a pipe stands upright, its start fitting goes to the bottom and
its finish fitting to the top. Switch to a shaded isometric view to see
both. IFC and MVR exports include the geometry. The fittings are
schematic. Booms and junctions have no end controls.

### Curves and corners

A level pipe or truss bows into an arc when you set **Bow** or drag its middle handle
sideways. To turn corners, click **Add** beside **Corners** and drag the new corner's
handle. Any piece of a cornered run can bow too (**Bow, piece N**, or drag that piece's
middle handle), so one run can mix straight and curved pieces.

Devices and hoists hang anywhere along a curved or cornered run, and stay on it when you
drag an end, bow it or add corners. The run is drawn curved in plan and 3D, and goes out
curved in IFC and MVR.

### Upright positions

Tick **Upright** for a truss tower, a drop pipe or a boom. Object Info then shows **Top
Height (Z)**, **Bottom Height** and the centre's X and Y. A truss tower shows its
cross-section in plan and stands on a base plate in 3D when it reaches the floor; a drop
pipe or boom hangs from the grid. Devices on an upright position keep their own heights
along it.

### Side arms and pipe ladders

The **Side Arm** and **Pipe Ladder** tools are in the Rigging set (see [Rigging tools](tools-rigging.md#side-arm)).
Lights hang on both as on any other position, and each has its own name in paperwork.

![A boom with side arms and two pipe ladders, with lights](../images/new-side-arms.png)

A **side arm** stays clamped to its boom. Move, turn or mirror the boom and its arms and their lights go
with it; an arm dragged away goes back. Drag the handle at its free end to change its length and
direction. In Object Info, **Clamped To** moves it to another boom, **Height (Z)** slides it up or down (as far as the
boom goes), and **Load on Clamp** and **Moment at Clamp** estimate what the arm and its lights put on the clamp.

**Check a boom.** Type the clamp maker's figures in the arm's two **Clamp Rating** boxes, and the pipe maker's in the boom's
**Bending Rating**. Each figure then shows how much of its rating it uses, in red when it is over or a light has no weight.
Without a rating it says "not rated". **Bending** is the most the arms and lights bend the boom (point at the word to see how high up): arms that
balance across the boom at one height don't bend it. **Production ▸ Rigging Reports ▸ Boom Check** places a table of every clamp,
every boom's bending and its **Tip Check**, where the rating is what the base holds and the pull includes the safety factor.
VectorCraft supplies no ratings of its own.

A **pipe ladder** is an upright position with rungs, and a light on it hangs on one of them. Object Info sets the **Width**, the number of **Rungs**, how
far the **Lowest Rung** is above the foot and how far the top one is below the top (**Top Rung Down**). Its weight is estimated from
all its tube. One standing on the floor can have a base under **Stands On**, with ballast and a **Tip Check**, as a boom can.

Arms over one another, and a ladder's rungs, look like one pipe in plan. Place several lights at the same spot and each
takes a free arm or rung. To move a light to another, type a height near it in the light's Object Info. On a ladder
you can also drag it in a [schematic view](#schematic-views).

A boom's schematic view shows its side arms and what hangs on them. Dragging a light there slides its arm. MVR keeps both for
VectorCraft; other programs get their 3D shape. In a `.vwx` file a side arm is a Lighting Pipe, and a ladder is one for each rung and upright.

## Hang devices

A device placed with the Lighting Device tool near a position hangs on it. The
tool's **Along Position** mode hangs a whole row in one click. See
[Lighting devices](lighting-devices.md).

If devices were placed first, or have come loose, select them and choose **Production ▸
Lighting ▸ Attach Selected Devices and Hoists to Positions**. To even them out choose
**Space Devices Evenly** (between the two end devices) or **Spread Devices Along
Position** (over the whole run).

A hung device follows its position when the position moves, is reshaped or changes
height. **Select Lighting Devices on This Position** (Production ▸ Lighting, or the
right-click menu) selects everything on the same position.

## Tie tape, lasers and effects to it

Lights, screens, projectors, racks and hoists hang on a position by themselves. For anything else at it, select the pipe or
truss and choose **Attach** beside **Equipment** in Object Info. LED tape along it, and LED drivers, lasers, effects machines
and cameras at it, then move, turn, mirror and change height with it. **Release** lets them go. The row is there when there is
something to attach.

To tie one thing, or a festoon, flown frame, symbol, solid or group, select that and pick the position under **Goes With**.
Making the position longer or shorter moves nothing tied to it. Something tied with no weight of its own gets
a **Weight** in its Object Info, which then counts in the position's load: LED tape evenly along it, the rest where it is.
Until you type one, the load reports list it with no weight. A festoon or flown frame is weighed already.

## Position Summary

Tick **Position Summary** to list, under the position's name, each type of device hung on
it with how many and the total. Each line has a small key of that type's symbol.

- **Summary Font**, **Summary Style** (bold, italic) and **Summary Size** (printed mm) set
  how it looks.
- Drag its round handle to move it; it then follows the position at that offset.
  **Summary Placement ▸ Reset** puts it back beside the name.
- Until you drag it, a summary that would cover something moves clear by itself (see
  [Where labels go](rigging.md#where-labels-go)).

## Number the units on a position

Each position keeps its own unit numbering: **Auto Number from** (start) **by** (step),
and **Numbering Direction** (From start or From end of the run). Click **Auto Number** to
number the devices on it in order along it.

**Production ▸ Lighting ▸ Auto Number Positions** (⌥⇧⌘O) does the same for every
selected position, or every position in the drawing when none is selected. It is one
undo step.

To give each device the next unit number as it is hung, turn on **Number units on
hanging positions** in **File ▸ Document Settings ▸ Production Preferences…**. For
channels and other fields see [Numbering](numbering.md).

## Number a truss's sections

**List…** beside **Pieces** in Object Info gives each section the ID on the real one: see [Pieces](pieces.md).

## Change Trim Height of System

Select one level run and choose **Production ▸ Rigging ▸ Change Trim Height of
System…** (also in Object Info and the right-click menu).

1. **Move**: **Connected** (this run and those joined to it) or **Entire System**.
2. **Absolute** sets a new trim height; **Relative** raises (or lowers, with a negative
   value) by an amount.
3. Click **OK**. The positions move together with their devices, hoists and loads, as one
   undo step. Towers stay put.

See [Rigging](rigging.md) for hoists and loads.

## Schematic views

A schematic view draws a position flat in 2D (a boom, tower or raked truss seen from the
front, for example) while staying linked to the 3D rig.

1. Choose **Production ▸ Visualization ▸ Create Schematic View…** (available once the
   drawing has a hanging position).
2. Pick the **Hanging Position** and the **Projection**: Top, Front, Back, Left, Right or
   Unfolded Face.
3. Under **Include**, tick fixture labels and gel swatches, overall and spacing
   dimensions, elevation ruler ticks, a title banner, and the position's equipment
   summary.
4. Optionally pick a saved **Schematic View Set**, or tick **Save Set** and name one to
   reuse these choices.
5. Click **Create**. The view is placed at the middle of the window.

Select a schematic view to change the same options in Object Info, turn it, or click
**Select 3D Position** to select the position it shows.

## Limits

- **Bending** counts side arms and lights, not wind, a boom that leans, or anything else fixed to it. How far it bends isn't worked out.
- New positions and focus points aren't prompted for a name; rename them in Object Info.
- Load figures are planning estimates, including those of
  [Structural Analysis](rigging.md#structural-analysis).

## See also

[Lighting design overview](lighting.md) · [Lighting devices](lighting-devices.md) ·
[Rigging](rigging.md) · [Rigging tools](tools-rigging.md) · [Numbering](numbering.md)
