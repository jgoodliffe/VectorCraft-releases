# Kinetic arrays

[← Guide](README.md)

A kinetic array is a row, grid or circle of winches (or floor-standing lifting columns and wind-up towers), each carrying one element: a ball, bar, light, LED tile or panel. Heights follow shapes you choose, on the show clock, in 3D and in the Visualiser.

![A kinetic array in plan](../images/kinetic-arrays-plan.png)

![A ring of LED tiles in 3D](../images/kinetic-arrays-3d.png)

![The Visualiser at 6 s](../images/kinetic-arrays-visualiser.png)

## Place one

1. Choose the **Kinetic Array** tool in the **Rigging** set.
2. Click two opposite corners. A 5 × 5 grid of winches fills the box.
3. Set everything else in **Object Info**.

The array moves, turns and mirrors as one object, and each change is one undo step.

## What you can set

- **Layout**: single, row, grid or circle, with counts, spacing or radius. An array is limited to 400 winches.
- **Lifted By**: a hung winch, a lifting column or a wind-up tower. A winch hangs the element from the **Winch Height**; a column or tower stands on the layer and lifts the element from its **Lowest Top**.
- **Carries**: ball, bar, light, LED tile or panel, each with a generic size and weight you can replace. Lights and LED tiles glow in the Visualiser.
- **Winch Ratings**: capacity, maximum speed and acceleration, travel, cable length, fittings and winch weight, and a dynamic factor applied to the load. A **Speed Limit** below the winch's own is a house limit.
- **Moves**: each move takes the array from where it is to a shape, starting at a second on the show clock and taking a time. The shapes are **Flat**, **Wave**, **Ripple**, **Tilt plane**, **Sphere** and **Random** (repeatable from a seed). Moves can be sliding phases of one wave to travel it across the array. A shape that asks a winch for more than its travel is clipped and reported.

## DMX addresses

1. Type **DMX per Winch**: the channels one winch takes, from its maker.
2. Type the **Universe** and **First Channel** of the first winch. The others follow in order, and none is split between universes.

Winches you add carry on from the last. Each winch is on the [DMX Patch](dmx-patch.md) map, where you can move one on its own, and a light on the same channels is reported as a clash.

## Speed and load checks

Every move is eased so each winch starts and stops gently. Object Info lists the peak speed and acceleration the busiest winch is asked for, and, when it is over the limit, the shortest time the move may take. Load is the element plus fittings times the dynamic factor, against the capacity. Object Info also warns about a cable shorter than the travel and elements that would go below the layer.

## In the Visualiser

Open the Visualiser and play or scrub the show clock: the elements move with it. In a CAD 3D view the array is shown at its **Rest Extension**.

## Reports and worksheets

**Production ▸ Rigging Reports ▸ Automation Schedule** lists every winch, column and tower, then every stage lift. Each has its lowest and highest trim, travel, capacity, load and address. **Moves Lowest** and **Moves Highest** are how far that winch's own moves take it. **Note** says what is wrong with it: over capacity, a move that is too fast or past its travel, going below the layer, or channels used twice. Winches are numbered from the array: K1.5 is the fifth of the first array.

![The Automation Schedule of an array and a stage lift](../images/automation-schedule.png)

Each array adds a row to the **Hoist Report** with its number of winches, rated load, loaded percentage, travel and speed. A worksheet can read an array with `PARAM('Winches')`, `Capacity`, `Load`, `Utilisation`, `Travel`, `Speed`, `Element`, `Support`, `Weight` and `Moves`.

## Planning aids only

All sizes, weights, ratings, speeds and clearances are generic figures you edit. They are not maker data. Anything hung or moving over people needs an engineer's or the supplier's sign-off.
