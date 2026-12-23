# Scaffold builds

[← Guide](README.md)

A scaffold build is one object: a podium, a stage, a FOH tower (1 to 3 lifts) or a delay tower, made on a grid of bays. It draws in plan and 3D and lists every part with a quantity, a length and a weight.

![A scaffold stage with two towers and a podium in plan](../images/struct-scaffold-plan.png)

![The same builds in 3D](../images/struct-scaffold-3d.png)

## Place one

Choose **Production ▸ Structures & Grip ▸ Scaffold Podium / Stage / FOH Tower / Delay Tower**. It lands at the middle of the view and is selected. Everything else is set in **Object Info**. It moves, turns and mirrors as one, and each change is one undo step.

## What you can set

- **Bays Along** and **Bays Back**: each bay has its own size, so the grid need not be even. Add or remove bays.
- **Lifts** (1 to 3) and **Lift Height**.
- **Feet**: base plates or screw jacks, with the jack extension.
- **Decks**: a deck on the top lift or on every lift, with **Toe boards**, **Guard rails** and **Diagonals**.
- **Ladder**: which side and which bay; the rail opens there on the top deck.
- **Tube Diameter** and **Max Height : Base**. Object Info warns when a tower is taller than that ratio of its narrower side.
- **Part weights**: kg per metre for standards, ledgers, transoms, diagonals, rails, toe boards and ladder, kg per m² of deck, and kg for each base plate or jack.

## Parts list and reports

Object Info lists standards, feet, ledgers and transoms (a row for each bay length), diagonals, deck panels, toe boards, guard rails and the ladder, with the total weight. **Production ▸ Structures & Grip ▸ Structures Parts List** places a report of every structure in the drawing.

A worksheet can read a build with `PARAM('Storeys')`, `Standards`, `Ledgers`, `Transoms`, `Diagonals`, `Deck Panels`, `Deck Area`, `Height`, `Width`, `Depth`, `Weight`, `Bays` and `Kind`.

## Planning aids only

Sizes and weights are generic figures you edit. They are not any maker's system data. Weights, height ratios and loads need an engineer's or the supplier's sign-off before anything is built or loaded.
