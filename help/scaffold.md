# Scaffold builds

[← Guide](README.md)

A scaffold build is one object: a podium, a stage, a FOH tower (1 to 3 lifts) or a delay tower, made on a grid of bays. It draws in plan and 3D and lists every part with a quantity, a length and a weight.

![A scaffold stage with two towers and a podium in plan](../images/struct-scaffold-plan.png)

![The same builds in 3D](../images/struct-scaffold-3d.png)

## Place one

Choose **Production ▸ Structures & Grip ▸ Scaffold Podium / Stage / FOH Tower / Delay Tower / PA Tower / Camera Platform / Camera Tower**. It follows the pointer: click where it goes (**Enter** puts it in the middle of the view, **Esc** puts it away). It is then selected. Everything else is set in **Object Info**. It moves, turns and mirrors as one, and each change is one undo step.

## What you can set

- **Bays Along** and **Bays Back**: each bay has its own size, so the grid need not be even. Add or remove bays.
- **Lifts** (up to 12) and **Lift Height**. Above 3 lifts, Object Info says that the tower needs an engineer's design.
- **Longest Standard**: taller standards are listed in pieces of this length, the last one rounded up to the next 500 mm. 0 lists each as one piece.
- **Feet**: base plates or screw jacks, with the jack extension.
- **Decks**: a deck on the top lift or on every lift, with **Toe boards**, **Guard rails** and **Diagonals**.
- **Ladder**: which side and which bay; the rail opens there on the top deck. Tick **Inside** to run it up inside the bay instead: each deck there becomes a hatch deck and the rail stays closed.
- **Projecting Platforms**: **Add Projecting Platform** puts one beyond a bay of the top deck, on gallows brackets, with its own rails and toe boards. Set its side, bay and how far out it goes. Platforms side by side share a bracket.
- **Nets**: on the sides you tick, from the ground to the top of the rails.
- **Tube Diameter** and **Max Height : Base**. Object Info warns when a tower is taller than that ratio of its narrower side.
- **Part weights**: kg per metre for standards, ledgers, transoms, diagonals, rails, toe boards and ladder, kg per m² of deck, and kg for each base plate, jack or gallows bracket, and per m² of net.

## Cameras and equipment on it

Select the build and choose **Attach** beside **Equipment** in Object Info. What stands on it then moves, turns and rises with it, as it does [on a stage](stage-assembly.md). A video camera's tripod or other support is stood on the top deck; other equipment keeps its own height, so set that to the deck first.

## Parts list and reports

Object Info lists standards, feet, ledgers and transoms (a row for each bay length), diagonals, deck panels, hatch decks, toe boards, guard rails, the ladder, brackets and nets, with the total weight. **Production ▸ Structures & Grip ▸ Structures Parts List** places a report of every structure in the drawing.

A worksheet can read a build with `PARAM('Storeys')`, `Standards`, `Ledgers`, `Transoms`, `Diagonals`, `Deck Panels`, `Deck Area`, `Height`, `Width`, `Depth`, `Weight`, `Bays` and `Kind`.

## Planning aids only

Sizes and weights are generic figures you edit. They are not any maker's system data. Weights, height ratios and loads need an engineer's or the supplier's sign-off before anything is built or loaded.
