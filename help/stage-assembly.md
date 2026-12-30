# Stage assemblies

[← Guide](README.md)

A stage assembly is one object made of a main stage and, if you want them, a thrust, a B-stage, stage lifts, grills and holes, and band risers. It is built from deck modules, so every part is counted.

![A stage assembly in plan](../images/stage-assembly-plan.png)

![The same assembly in 3D](../images/stage-assembly-3d.png)

## Draw one

1. Choose the **Stage Deck** tool and leave the kind on **Platform**.
2. Turn on **Assembly** in the Tool bar, and set the **Height** and **Unit** (the module).
3. Click two opposite corners of the main stage.

Everything else is set in **Object Info**. The assembly moves, turns and mirrors as one, and each change is one undo step.

## What you can set

- **Deck Module**: 2 × 1 m, 8 × 4 ft, or a custom size. Whole and cut deck counts for every part are listed under **Parts List**.
- **Thrust**: a level deck in front of the main stage, or a ramp falling away from it. A ramp's length is the stage height times its gradient (1:12 by default). The gradient is written on the plan, and Object Info warns when it is steeper than 1:12.
- **B-stage**: its own size, height and corner. Reach it by **Ramp** or **Steps** from any side. Steps use a **Max Riser** (200 mm) and **Tread** (300 mm) you can change. Rails go on the sides of ramps and steps.
- **Lifts**: scissor, spiral, telescopic or chain. Each has a platform size, lowest and highest height and a height to show. A lift opens a hole in the main stage. The check reports a lift whose opening runs past the stage edge, two lifts that are too close, a lift that overlaps a hole or riser, and a lift that does not leave the headroom under the **Ceiling / Grid** height you set.
- **Grills / Holes**: openings cut through the main stage in plan and 3D. A grill is drawn with bars.
- **Band Risers**: see below.

## Band risers

![A stage with a round drum riser and a keyboard riser](../images/new-risers.png)

**Add Riser** offers **Drums**, **Keyboards** and **Guitars**, each a whole number of your deck units, or a plain one. Then set:

- **Shape**: rectangle, round, wedge or curved. **Curve** is how far the middle of a curved riser's edges sits behind their ends.
- **Stands On**: the main stage or the floor. Object Info warns when a riser or its steps run past the stage.
- **Built**: closed, a frame, legs or braced legs. Legs can have **Casters**. One that isn't closed can have a **Skirt** on the sides you choose, so leave out **Front** for an open front.
- **Steps**: on any side. They use the stage's **Max Riser** and **Tread**.
- **LED Edge**: a strip of light round the top edge that glows in the Visualiser, in a colour you choose.

A riser's deck units, legs and weight are in the **Parts List**, and the **Riser Schedule** report lists every riser.

## Move the equipment with the stage

Select the stage and choose **Attach** beside **Equipment** in Object Info. What stands on it then moves, turns, mirrors and rises with it, and a copy of the stage made with its equipment keeps them together. **Release** lets go. To change one item, select it and choose its stage under **Goes With**. The same rows are on a single stage deck.

Flown equipment isn't attached: it goes with what it hangs from. Resizing a stage moves nothing on it.

## Worksheets and reports

A worksheet can read an assembly with `PARAM('Deck Count')`, `Full Decks`, `Cut Decks`, `Deck Module`, `Weight`, `Thrust Gradient`, `Lifts`, `Holes` and `Risers`.

## Planning aids only

Sizes are generic and yours to edit. The deck weight per square metre and a lift's figures are planning numbers, not maker data. Loads, weights and lift travel need an engineer's or the supplier's sign-off before anything is built or used.
