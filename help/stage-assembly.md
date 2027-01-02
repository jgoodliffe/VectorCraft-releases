# Stage assemblies

[← Guide](README.md)

A stage assembly is one object made of a main stage and, if you want them, a thrust, walkways, B-stages, stage lifts, grills and holes, and band risers. It is built from deck modules, so every part is counted.

![A stage assembly in plan](../images/stage-assembly-plan.png)

![The same assembly in 3D](../images/stage-assembly-3d.png)

## Draw one

1. Choose the **Stage Deck** tool and leave the kind on **Platform**.
2. Turn on **Assembly** in the Tool bar, and set the **Height** and **Unit** (the module).
3. Click two opposite corners of the main stage.

Everything else is set in **Object Info**. The assembly moves, turns and mirrors as one, and each change is one undo step.

## What you can set

![A stage with a rounded thrust, openings, a runway and a round B-stage](../images/new-stage-shapes.png)

- **Platform**: the level deck there is to stand on, less its openings, and how far it is round the
  outside. Steps, ramps and band risers aren't counted.
- **Main Width** and **Main Depth**: change them and the B-stages, lifts, openings and risers keep their distance from the nearest edge or the middle, whichever is closer.
- **Deck Module**: 2 × 1 m, 8 × 4 ft, or a custom size. Whole and cut deck counts for every part are listed under **Parts List**.
- **Smaller Decks**: the smaller sizes you have, and triangular ones, used [at the edges](stage-decks.md) in place of cut units.
- **Thrust**: a level deck in front of the main stage, or a ramp falling away from it. A ramp's length is the stage height times its gradient (1:12 by default). The gradient is written on the plan, and Object Info warns when it is steeper than 1:12. A level one can taper or widen to its **Front Width**, and **Front Curve** rounds its front: type how far the middle stands out, up to half its width.
- **Walkways**: runs of deck out from any side of the main stage, as many as you add. Each has its own side, **Offset** from the middle of that side, width, height, length and **Angle** from straight out, and can end in steps or a ramp. Use them for a second thrust, a wing or an angled runway. Under **Runs To**, pick a B-stage for a walkway to go to and follow when either is moved or resized.
- **B-stages**: as many as you add with **Add B-stage**. Each is a rectangle, round or a polygon, with its own size, height and corner. Steps, ramps and walkways meet its edge. Reach it by **Ramp** or **Steps** from any side. Steps use a **Max Riser** (200 mm) and **Tread** (300 mm) you can change. Rails go on the sides of ramps and steps.
- **Lit Step Edges** puts a light strip along every step of the stage, in a colour you choose. **Limits** holds its steps to the [drawing's stair limits](stage-decks.md#stairs).
- **Lifts**: scissor, spiral, telescopic, chain or toaster (which throws a performer up through the stage), each drawn with its own kind of gear. Each has a platform size, lowest and highest height and a height to show. **Show both ends** draws the platform see-through at the ends of its travel. Type its **Capacity**, **Load** and **Own Weight** from the supplier's figures to be warned when it carries too much; the **Stage Lift Schedule** report lists them. A lift opens a hole in the main stage. The check reports a lift whose opening runs past the stage edge, two lifts that are too close, a lift that overlaps a hole or riser, and a lift that does not leave the headroom under the **Ceiling / Grid** height you set.
- **Openings**: cut in the main stage in plan and 3D. Each is a rectangle, round or a polygon, and can be turned.
  - **Hole** is open, and **Grill** has bars across it.
  - **Removable Section** is deck that lifts out. It is dashed in plan and listed as a part of its own.
  - **Recess** is a pit with its own floor, for lights or effects set below the deck. Type its **Recess Depth**. The makers' instructions decide what may go in one.
- What an opening or a lift takes out isn't counted: units wholly in it aren't sent, those it runs through count as cut, and the area, weight, legs and clamps go down to match. A lift's own platform is listed as a part of its own.
- **Band Risers**: see below.

## Band risers

![A stage with a round drum riser and a keyboard riser](../images/new-risers.png)

**Add Riser** offers **Drums**, **Keyboards** and **Guitars**, each a whole number of your deck units, or a plain one. Then set:

- **Shape**: rectangle, round, wedge, curved or custom. **Curve** is how far the middle of a curved riser's edges sits behind their ends. **Custom** has its own corners: pick a **Corner**, type where it is **From Centre**, or **Add** and **Remove** them.
- **Turn**: its angle on the stage. Its steps and skirts turn with it.
- **Stands On**: the main stage or the floor. Object Info warns when a riser or its steps run past the stage.
- **Built**: closed, a frame, legs or braced legs. Legs can have **Casters**. One that isn't closed can have a **Skirt** on the sides you choose, so leave out **Front** for an open front.
- **Fixture Rails**: hanging positions built into the edge on the sides you pick, named after the riser. Hang lights on them as on any pipe. They stay on the edge, with their lights, when you move, turn, resize, reshape or raise the riser or its stage. **Rail Below Top** and **Rail Out** set where they run; a negative **Rail Out** puts them under an open riser. Take one out here, or delete it, and its lights stay where they are.
- **Steps**: on any side. They use the stage's **Max Riser** and **Tread**.
- **LED Edge**: a strip of light round the top edge that glows in the Visualiser, in a colour you choose.

![A chevron riser with steps at the back](../images/riser-custom.png)

![Lights on a rail along a chevron riser's front](../images/riser-rails.png)

To draw a riser, draw its outline on the stage with any closed shape, then choose **Modify ▸ Create Objects from Shapes… ▸ Band risers** and set its **Height**. The outline becomes a riser of that stage. For one beside the stage, select the stage too; it stands on the floor.

A riser's deck units, legs and weight are in the **Parts List**, and the **Riser Schedule** report lists every riser.

## Move the equipment with the stage

Select the stage and choose **Attach** beside **Equipment** in Object Info. What stands on it then moves, turns, mirrors and rises with it, and a copy of the stage made with its equipment keeps them together. **Release** lets go. To change one item, select it and choose its stage under **Goes With**. The same rows are on a single stage deck.

Flown equipment isn't attached: it goes with what it hangs from. A video camera's support is stood on the stage when it is attached. Resizing a stage moves nothing on it.

## Number the decks

**List…** beside **Pieces** in Object Info gives each deck the ID on the real one: see [Pieces](pieces.md).

## Worksheets and reports

A worksheet can read an assembly with `PARAM('Deck Count')`, `Full Decks`, `Cut Decks`, `Deck Module`, `Weight`, `Platform Area` (m²), `Platform Perimeter` (m), `Thrust Gradient`, `Walkways`, `Lifts`, `Holes` and `Risers`.

## Planning aids only

Sizes are generic and yours to edit. The deck weight per square metre and a lift's figures are planning numbers, not maker data. Loads, weights and lift travel need an engineer's or the supplier's sign-off before anything is built or used.
