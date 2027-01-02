# Kinetic arrays

[← Guide](README.md)

A kinetic array is a row, grid or circle of winches, lifting columns or wind-up towers, each carrying one element: a ball, bar, light, LED tile, panel, tube or ring, a symbol of your own, or a real light from the drawing. Heights follow shapes you choose, on the show clock, in 3D and in the Visualiser.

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
- **Lifted By**: a hung winch, a column or a wind-up tower.
  - A **Winch** hangs the element from the **Winch Height**.
  - A **Lifting column** or **Wind-up tower** stands on the layer and lifts the element from its **Lowest Top**.
  - A **Hung column** is fixed by its top at the **Fixing Height** and extends down.
  - A **Sideways column** is fixed at one end at the **Fixing Height** and reaches out level, along the array's x. In a circle the columns reach outwards.
  - A hung or sideways column is its **Closed Length** when shut, and that plus its travel when open.
- **Carries**: ball, bar, light, LED tile, panel, tube, ring or mounting plate, each with a generic size and weight you can replace. A tube's sizes are its length and thickness; a ring's are its outer diameter and the thickness of its tube. Lights and LED tiles glow in the Visualiser.
- **Lines Each**: one, two or three lines to each element of a hung array. A tube starts with two and a ring with three. Lines that aren't under the winch run up to pulleys and along to it. The load is still one winch's: the lines share it.
- **Lean** and **Turn**: tip each element, its far end down, and turn it from the array. **Face Outwards** turns the elements of a circle to face away from its middle; with a **Turn** of 90° they lie round it. An element that leans needs two lines or more, and Object Info says so.
- **Product**: a maker's own winch, column or tower, with its published capacity, speed, travel, weight and DMX channels. There are five Wahlberg DMX winches (1 to 50 kg), Wahlberg's Lifting Column standing or sideways, and VMB's TE-071, TE-074, TE-076 and TE-086 towers. It is listed once it can be used the way **Lifted By** says. Change a figure by hand and it is **Generic** again.
- **Ratings**: capacity, maximum speed and acceleration, travel, cable length, fittings and winch weight, and a dynamic factor applied to the load. A **Speed Limit** below the winch's own is a house limit.
- **Nearest Stop** and **Furthest Stop**: the least and most travel you let it use. A move that asks for more is held at the stop and reported. A furthest stop of 0 is all the travel.
- **Show Travel in 3D**: a pale volume round each element from one stop to the other. It isn't exported.
- **Own Trims**: click **Add Winch** for one that sits further out than the rest, or carries another weight. It keeps its trim whatever the moves are, and when the array is mirrored. Winches are numbered as in the Automation Schedule.
- **Moves**: each move takes the array from where it is to a shape, starting at a second on the show clock and taking a time. The shapes are **Flat**, **Wave**, **Ripple**, **Tilt plane**, **Sphere**, **Spiral** (a stair once round the centre; a negative amount climbs the other way) and **Random** (repeatable from a seed). Moves can be sliding phases of one wave to travel it across the array. A shape that asks a winch for more than its travel is clipped and reported.

## Carry your own symbol

1. Draw the object in 3D and choose **Create Symbol**.
2. Select the array and choose the symbol under **Carries**, below the built-in elements.
3. Type its weight in **Element kg**. It is filled in only when the symbol holds equipment with a known weight.

Each winch carries a copy, hung from the middle of its top. **Lean**, **Turn** and the moves work as for any element. **Element Size** is the symbol's own, and follows it when you edit the symbol. Delete the symbol and the array carries panels of that size. Clash Detection checks a symbol's travel by the box round it.

A drawing with a symbol on a winch needs VectorCraft 0.9.51 or later. [A copy for an earlier version](opening-files.md#a-copy-for-an-earlier-version) has panels instead.

![Lanterns on winches, in a wave](../images/kinetic-symbol.png)

## Carry real equipment

1. Set **Carries** to **Mounting plate**, or keep any other element.
2. Place lights on the winches or columns in plan. Near is enough.
3. Select the array and click **Attach** beside **Equipment**. For one light, select it and choose the array under **Goes With**.

A light goes to its element's height: hung under what hangs or reaches out, standing on top of what stands. One on its own stand keeps its height. It then moves, turns and mirrors with the array, and up and down as you change **3D Shows** or the rest extension. Its weight is added to that winch's load, and Clash Detection checks its whole way. Stage decks, screens, loudspeakers and other equipment can be attached too; they keep the height you gave them. **Release** lets go.

Attached equipment doesn't move with the show clock in the Visualiser yet.

![Moving lights on six columns, with their travel shown](../images/new-kinetic.png)

## DMX addresses

1. Type **DMX per Winch**: the channels one winch takes, from its maker.
2. Type the **Universe** and **First Channel** of the first winch. The others follow in order, and none is split between universes.

Winches you add carry on from the last. Each winch is on the [DMX Patch](dmx-patch.md) map, where you can move one on its own, and a light on the same channels is reported as a clash.

## Speed and load checks

Every move is eased so each winch starts and stops gently. Object Info lists the peak speed and acceleration the busiest winch is asked for, and, when it is over the limit, the shortest time the move may take. Load is the element, what is attached to it and the fittings, times the dynamic factor, against the capacity. A column carries less sideways than upright: type the maker's sideways rating as the capacity. Object Info also warns about a cable shorter than the travel and elements that would go below the layer.

## Weight on a truss

A hung winch or column, or one fixed sideways, puts its weight on the pipe or truss it is at: the same place on the plan, with **Winch Height** within 300 mm of it. The winch, its fittings, its element and what is attached then count in the [Rigging Report](rigging.md), load cases, truss checks and **Load Overview**. Object Info says which runs the array hangs from, and how many winches are at none.

The dynamic factor is left out there. Allow for movement with a load case. A sideways column's pull to one side isn't worked out. If you typed the array in as an inserted load, delete that load or it counts twice.

## In the Visualiser

Open the Visualiser and play or scrub the show clock: the elements move with it. In a CAD 3D view and in exports the array is shown at the second typed in **3D Shows**: 0 is its **Rest Extension**, before the first move.

![Tubes on two lines each, in a spiral, with their travel shown](../images/kinetic-tubes.png)

## Reports and worksheets

**Production ▸ Rigging Reports ▸ Automation Schedule** lists every winch, column and tower, then every stage lift. Each has its lowest and highest trim, travel, cable, capacity, load and address. **Cable** is what is on that winch's drums, such as 2 × 4500mm for an element on two lines. **Moves Lowest** and **Moves Highest** are how far that winch's own moves take it. **Note** says what is wrong with it: over capacity, a move that is too fast or past its travel, going below the layer, or channels used twice. Winches are numbered from the array: K1.5 is the fifth of the first array.

![The Automation Schedule of an array and a stage lift](../images/automation-schedule.png)

Each array adds a row to the **Hoist Report** with its number of winches, rated load, loaded percentage, travel and speed. A worksheet can read an array with `PARAM('Winches')`, `Capacity`, `Load`, `Utilisation`, `Travel`, `Speed`, `Element`, `Support`, `Weight`, `Lines`, `Cable`, `Tilt` and `Moves`. `Cable` is the whole array's, in mm: Object Info gives the same total under **Loads**.

## Planning aids only

Sizes, weights, ratings, speeds and clearances are generic figures you edit, unless you pick a **Product**. Even then the acceleration, fittings and dynamic factor are generic: the makers don't publish them. Check a product's figures with its supplier. Anything hung or moving over people needs an engineer's or the supplier's sign-off.
