# Ladder truss arrays and floor stands

[← Guide](README.md)

Two objects for hanging and standing fixtures: a **ladder truss array** and a **floor stand**.

![Truss arrays and floor stands in plan](../images/struct-truss-plan.png)

![The same in 3D](../images/struct-truss-3d.png)

## Ladder truss arrays

Choose **Production ▸ Structures & Grip ▸ Ladder Truss / Row / Arc / Grid / Chevron**, or **Truss Ladders on Bases** there. It follows the pointer: click where it goes, or press **Enter** for the middle of the view.

- **Layout**: a single piece, a row end to end, an arc, a grid of rows, or a chevron of two arms from a point.
- **Pieces**, **Piece Length**, **Width** and **Gap**.
- **Arc Radius**: the arc is made of straight pieces, each turned to follow the circle. A negative radius bends the other way. Object Info warns when the radius is too small for the pieces.
- **Rows** and **Row Spacing** for a grid.
- **Pieces per Arm** and **Swept Back °** for a chevron.
- **Rung Spacing**: the rungs run from one end of a piece to the other, no further apart than you set. Object Info shows the actual spacing and the rung count.
- **Height** and **On edge**: hung flat or standing on edge.
- **Upright**: each piece stands as a ladder or tower of its own, **Ladder Height** tall, with the **Gap** between them. The layouts then set them out on the floor, so a grid is rows of towers.
- **Stands On**, for upright pieces: the same bases as a floor stand, with castors on **Wheeled**. **Base Width**, **Base kg** and **Ballast Pieces** are for each one. Object Info warns when the bases overlap.

![Two rows of ladders on wheeled bases](../images/truss-ladders.png)

The parts list counts pieces, rungs, joining sets and the weight at the **Truss kg/m** and **Joint Set kg** you enter. Worksheets can read `PARAM('Pieces')`, `Rungs`, `Rung Spacing`, `Joints`, `Length`, `Weight` and `Layout`.

### Hanging lights and hoists on one

An array is a layout only. To hang lights, add hoists or check loads, select it and choose **Production ▸ Structures & Grip ▸ Truss or Stand to Hanging Positions**. It is replaced by named ladder trusses at the same height and weight: one for each run of joined pieces, with corners where an arc or a chevron turns, or one for each piece when there is a gap between them. Upright pieces become [pipe ladders](hanging-positions.md#side-arms-and-pipe-ladders) on the same bases: a light goes on a rung, moves with its ladder and counts in the **Tip Check**. It is one undo step. Lay the array out first, as the trusses are then edited one by one.

## Floor stands

**Floor Stand** is a base with a pole, arms and plates. New ones are named **Floor Boom 1**, **2** and so on.

- **Base**: **Tank Trap** (two crossed bars braced to the pole), **Square Plate**, **Round Plate** or **Wheeled**. Choosing one fills in a usual width and weight to edit. **Pole At** puts the pole in the centre, at a side or at a corner of a square base.
- **Ballast Pieces** and **Each Piece kg**: drawn on the base in plan and 3D, and counted in the tip check and the parts list.
- **Pole Tube**: steel or aluminium; it sets **Pole kg/m** from the metal in the tube.
- **Arms**: each has a height, length, direction in plan and a number of fixtures. **Hinged Up °** tips it from level. **Add Baby Arm** adds a short one with a fixture at its end.
- **Plates**: a **Top Plate** on the pole, or a **Shelf** beside it, for a light that stands.

**Production ▸ Structures & Grip ▸ Place Fixtures on Stand Arms** puts a lighting device at each fixture point on the selected stands' arms and plates, one undo step. Run it again and it only adds the ones that are missing. The lights then move, turn and copy with their stand; **Goes With** in a light's Object Info lets it go. Changing an arm or plate afterwards doesn't move the lights already on it.

To have a stand in the hanging position lists, numbering and schematic views, select it and choose **Truss or Stand to Hanging Positions**. It becomes a boom on the same base with a side arm for each arm. Its lights hang on those arms where they were, and the **Tip Check** then uses the lights' own weights. A stand with plates or hinged arms stays as it is.

**Tip Check** takes each side of the base in turn and compares the pull of the fixtures, arms and plates reaching past it with what the base, ballast, pole and any load inside it hold, with the factor you set, and reports the weakest side. On a tank trap the pull is taken about the pole and no load helps. A wheeled base tips about its castors, which are taken as locked. Object Info warns when it fails.

## Planning aids only

Sizes, weights, rung spacing and the tip check are generic figures you edit. They are not any maker's data. Everything needs an engineer's or the supplier's sign-off before anything is hung or stood.
