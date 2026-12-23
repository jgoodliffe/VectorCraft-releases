# Ladder truss arrays and floor stands

[← Guide](README.md)

Two objects for hanging and standing fixtures: a **ladder truss array** and a **floor stand**.

![Truss arrays and floor stands in plan](../images/struct-truss-plan.png)

![The same in 3D](../images/struct-truss-3d.png)

## Ladder truss arrays

Choose **Production ▸ Structures & Grip ▸ Ladder Truss / Row / Arc / Grid**. It lands at the middle of the view.

- **Layout**: a single piece, a row end to end, an arc, or a grid of rows.
- **Pieces**, **Piece Length**, **Width** and **Gap**.
- **Arc Radius**: the arc is made of straight pieces, each turned to follow the circle. A negative radius bends the other way. Object Info warns when the radius is too small for the pieces.
- **Rows** and **Row Spacing** for a grid.
- **Rung Spacing**: the rungs run from one end of a piece to the other, no further apart than you set. Object Info shows the actual spacing and the rung count.
- **Height** and **On edge**: hung flat or standing on edge.

The parts list counts pieces, rungs, joining sets and the weight at the **Truss kg/m** and **Joint Set kg** you enter. Worksheets can read `PARAM('Pieces')`, `Rungs`, `Rung Spacing`, `Joints`, `Length`, `Weight` and `Layout`.

## Floor stands

**Floor Stand** is a tank-trap style base: two crossed bars braced to a pole. Set the **Base Span**, **Base kg** (the weight you ballast it to), pole height and diameter, and add arms. Each arm has a height, length, direction in plan and a number of fixtures.

**Production ▸ Structures & Grip ▸ Place Fixtures on Stand Arms** puts a lighting device at each fixture point on the selected stands, at the arm's height, one undo step. Run it again and it only adds the ones that are missing.

**Tip Check** compares the pull of the fixtures and arms about the pole with what the base and pole hold, with the factor you set. Object Info warns when it fails.

## Planning aids only

Sizes, weights, rung spacing and the tip check are generic figures you edit. They are not any maker's data. Everything needs an engineer's or the supplier's sign-off before anything is hung or stood.
