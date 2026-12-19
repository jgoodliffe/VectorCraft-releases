# Rigging

[← Guide](README.md)

Draw truss, hang it from chain hoists and rigging points, add the loads it carries, and check the hoists, points and truss spans in the Rigging Report and the Load Overview.

**Every load figure in VectorCraft is a planning estimate.** Weights come from the data you enter or from library defaults, and the sums use simple beam models. Use them to plan a rig and spot problems early. A qualified rigger must check the real loads before anything is flown.

The tools are in the **Rigging** tool set (Straight Truss, Lighting Pipe, Hoist, Rigging Point, Insert Load). The tool-by-tool reference, with each Tool bar mode, is in [Rigging tools](tools-rigging.md). Pipes and booms are covered in [Hanging positions](hanging-positions.md).

![The Straight Truss tool, with its Run/Tower, run shape and profile modes on the Tool bar](../images/rigging-truss-tool.png)

## Draw truss

1. Choose the **Straight Truss** tool in the Rigging tool set.
2. On the Tool bar, choose **Run** or **Tower**, a run shape (**Straight**, **Cornered** or **Arc**) and a profile (**Box Truss**, **Triangle Truss** or **Ladder Truss**).
3. Set **Width** and **Z** (the trim height) in the tool preferences, from the button at the right end of the Tool bar.
4. Click the start, then the end. `Shift` constrains the angle. `Tab` lets you type the length and angle.

- **Cornered:** click the start, then each corner. Double-click or press `Return` at the last point.
- **Arc:** click where the curve starts, where it ends, then how far its middle bows out, to either side.
- **Tower:** click where the tower stands, then the way it faces. A tower stands from the floor to the height you set (**Height** replaces **Z** in Tower mode).

New runs are named Truss 1, Truss 2… and towers Tower 1, Tower 2…

To draw a maker's truss, open **Resource Manager ▸ Libraries ▸ Truss** and use a model. That picks the Straight Truss tool with the model's profile and width. Runs you draw then carry the maker, model, weight per metre, connector system, hire price and (for models that have one) a load table.

### Stock sections and curves

When you pick a truss from the library, its straight section lengths are saved in the drawing. Choose **Stock Length** in Object Info to change a straight run to a listed size. For longer runs, VectorCraft looks for a combination of stock sections and marks any remainder as custom. A 16 ft run with 5, 8 and 10 ft stock can use two 8 ft sections. Unassigned runs and older drawings without a saved stock list use generic metric lengths.

Where the manufacturer lists individual section weights, the inventory shows them by model. For partially documented models, the library marks each missing mass as **mass unknown**. Those lengths still count as stock. The planning weight combines the known masses with a per-metre estimate for unweighed sections and any custom remainder. A manually entered weight per metre takes precedence. For Litec Pre-Rig Classic, choose **PR60TV** for vertical aluminium forks or **PR60TN** for rotating steel forks. Their section weights exclude the dolly.

A curved truss shows its **Radius** and **Arc** (the sweep, and how many arc sections it takes) in Object Info. Stock radii run from 1 m to 10 m (1, 1.5, 2, 2.5, 3, 4, 5, 6, 7.5 and 10 m), and arc sections come in 90°, 60°, 45°, 30°, 22.5° and 15°. When the radius isn't a stock one, a **Use …** button next to it sets the nearest stock radius.

You can also bow or corner a run after drawing it. Change **Bow** in Object Info, or click **Corners ▸ Add** and drag the new corner's handle. Each piece of a cornered run has its own **Bow, piece N**.

### Corners and junctions

Where truss ends meet, the parts list counts the junction block that the joint needs:

| Ends meeting | Block |
|---|---|
| 2 at 90° | 2-way 90° corner |
| 2 at another angle | book / hinge corner |
| 3 | 3-way T |
| 4 | 4-way cross |
| 5 or more | n-way junction |

Tick **Corner Blocks ▸ 6-way box corners** in a truss's Object Info to count universal box corners instead.

### Tower hardware and connectors

A truss's Object Info has:

- **Truss Width**, and **Type** (Pipe, Box Truss, Triangle Truss, Ladder Truss or Boom).
- **Connector** can be Conical Coupler / Pin, Fork-End / Pin, Spigot / Clip, Bolted Plate (M12) or Bolted (maker hardware). The last option counts bolt sets without assigning a bolt diameter. Check the required kit for the selected model.
- **Corner Blocks**: 6-way box corners.
- **Model**: the maker and model, if the run came from the library.
- **Load Check**: see [Check truss spans](#check-truss-spans).
- **Tower Hardware** (upright truss only): **Base**, **Top** and **Sleeve**, to count a base plate, a top plate or head, and a sleeve block.
- **Weight (kg/m)**: an estimate for the profile and width. Type your own figure, or click **Default** to go back to the estimate.
- **Upright**: makes any position stand or hang upright, with **Top Height (Z)** and **Bottom Height**.

The parts list counts one connector set per chord at every joint. A box truss has 4 chords, a triangle 3 and a ladder 2. A joint is section to section, truss to block, or truss to truss. For conical couplers, each set is a coupler, two pins and two safety clips. Bolted plates count four M12 bolts, four nyloc nuts and eight washers per joint.

## Hang a truss from hoists

1. Choose the **Hoist** tool.
2. Choose **Single** or **Distributed** on the Tool bar.
3. In the tool preferences, set **Rated load (kg)** and **Rigging point** (the height of the steel the hoist hangs from; 0 leaves it unset). In Distributed mode, also set **Hoists to insert** (2–100).
4. **Single:** click on a pipe or truss. **Distributed:** click where the first hoist goes and where the last one goes. The rest are spaced evenly between, in one undo step.

A hoist snaps onto the nearest pipe or truss and moves with it. Hoists are named H1, H2… To hang hoists again after moving things, select them and choose **Spotlight ▸ Lighting ▸ Attach Selected Devices and Hoists to Positions**.

To place a maker's hoist, use one from **Resource Manager ▸ Libraries ▸ Hoists**. Its rated load, model and weights come with it.

### Hoist Object Info

| Field | What it does |
|---|---|
| Hoist ID, Hoist Name, Function | The rigger's ID (M12), its name, and what it does (Main, Spare…). |
| Symbol | **Built-in** (a circle with a cross), or any symbol in the file drawn in its place. |
| Model | Make and model. |
| Rated Load (kg) | The working load limit that the reports check against. |
| Hoist Weight (kg), Chain Weight (kg/m) | Its own dead load. **Total Weight** shows the hoist plus its chain. |
| Hire / Day, Hire / Week | This hoist's own price. 0 uses the price list. |
| Type | **Climbing** (the body hangs on the load and climbs the chain) or **Fixed** (the body hangs from the steel and lowers the chain). This changes how it is drawn in 3D. |
| Hangs From | The rigging point above it, if one is drawn. |
| Low Hook Height | The height of the rigging point it hangs from. |
| Lift (Chain on Hoist) | How much chain the hoist carries. |
| Trim | The height of the position it carries. Editing it moves that position and everything on it. |
| Chain Out | The chain between the hoist body and the far hook. Editing it changes Low Hook Height, and the other way round. |
| Motor Voltage, Motor Current, Phases, Motor Connector | The motor's supply. |
| Load | Its share of the load, and the percentage of its rating. |
| Bridle | None, Two-Leg or Three-Leg: see [Bridles](#bridles). |

Chain Out uses the model’s **Headroom**. When the value is missing, VectorCraft shows that it is using an 880 mm estimate. Confirm the installed model’s actual headroom, lift and weight. Krewmate TEM and TSEM presets use net weight for an 18 m lift. For TNER, choose the 10 ft or 60 ft version in the library to load its matching net weight. Changing the lift flags that weight for review in Object Info and the Hoist Report. For TNER020S, check the speed on the installed hoist. The preset uses the manual’s 16 ft/min because the manufacturer’s metric and imperial speed tables disagree.

![Hoists hanging the electrics and the FOH truss, with their chains running up, in a shaded 3D view](../images/rigging-3d.png)

## Place rigging points

The **Rigging Point** tool places the venue's steel and points. Pick the kind on the Tool bar:

| Kind | Default rating | Notes |
|---|---|---|
| House Point | 1000 kg | A rated point in the roof. Named HP1, HP2… |
| Beam Clamp | 1000 kg | A clamp on a steel beam (3 kg). It snaps onto the nearest Steel Beam, at its height. BC1… |
| Steel Beam | 2000 kg | A length of roof steel (6 m by default) that clamps hang on. SB1… |
| Spreader Beam | 1000 kg | A 2 m, 25 kg beam hung from a house point or clamp, with hoists along it. SP1… |

Set **Rating (kg)** and **Height** in the tool preferences, plus **Length** and **Rotation** for a beam or spreader. Click to place it.

A hoist placed under a point hangs from it, and its Low Hook Height then follows the point's height. The Rigging Report adds each point's load up the chain: hoist to spreader, spreader to clamp, clamp to beam. It holds each point against its rating. A beam or spreader also shows its **End Reactions**, and a spreader shows its **Load Centre** (how far the load sits off its middle).

A point's Object Info has Name, Kind, Rating, X, Y, Height, Length and Rotation (for bars), Own Weight, Hangs From, and the Load on it.

### Dead-hangs

A pipe or truss can hang straight from rigging points on steel drops, without a hoist. In the rigging point's Object Info, set **Dead-Hangs** to the position. The point then becomes one of that position's supports and shares its load with any hoists on it. A dead-hang can also come down a bridle.

## Bridles

A hoist, or a rigging point carrying a dead-hang, can hang from a two- or three-leg bridle instead of a single point.

1. Select the hoist (or point) and set **Bridle** to **Two-Leg** or **Three-Leg** in Object Info.
2. Set **Apex Below Steel**: how far the point where the legs meet hangs below the steel.
3. Set each leg's anchor on the steel (**Leg 1 X / Y**, and so on).

Under each leg, Object Info shows its length, its angle off vertical and the pull in it. A leg more than 60° off vertical, or one with a negative pull (the hoist is outside the bridle), is marked ⚠. Bridles are drawn dashed in plan.

**Spotlight ▸ Rigging/Braceworks ▸ Manage Bridle Parts…** lists every bridle leg in the drawing. For each leg it shows the length, angle and tension, and the steels and shackles it takes. Steels are counted from stock lengths of 10, 5, 3, 2, 1 and 0.5 m, with one more shackle than steels. At the bottom, click a hoist's name to give it a two-leg bridle (3 m wide, apex 1.5 m down), or click it again to take the bridle off.

![Manage Bridle Parts, before any hoist has a bridle](../images/rigging-bridles.png)

## Add loads

Loads besides lighting devices (banners, cable picks, set pieces) go on a pipe or truss.

- **Insert Load** tool: set **Weight (kg)** and **Spread over** in the tool preferences (0 makes a point load), then click on a pipe or truss where the load goes. It is named Load 1, Load 2…
- **Object Info ▸ Loads** on a position lists its loads. Each has a name, **at** (where it starts along the run), **over** (how far it spreads) and a weight. Click **Add Load** to add one, or **✕** to remove one.
- **Spotlight ▸ Rigging/Braceworks ▸ Add Point Load at Selection…** and **Add Distributed Load at Selection…**: see the menu below.

Loads are drawn in plan with their name and weight. They count in the hoist loads, the Load Overview and the position's **Total Weight**.

Soft goods, flown video screens and loudspeakers hung from hoists also load the rig. See [Soft goods](soft-goods.md), [Video](video.md) and [Loudspeakers](loudspeakers.md).

## Rigging Report

Choose **Spotlight ▸ Rigging/Braceworks Reports ▸ Rigging Report…**. The window opens with a reminder that it is a planning estimate.

![The Rigging Report: each hoist's load, rating, use, trim and chain](../images/rigging-report.png)

**Hoists** lists each hoist's position, load, rated load, use (%), trim and chain out, with a **Select** button. Warnings show:

- hoists over their rated load;
- hoists that can't fit between their rigging point and their position;
- hoists not on a position;
- positions carrying weight with no hoist.

**Total suspended weight** is shown underneath.

How the load is worked out: each flown position is treated as one continuous beam over its hoists and dead-hang points. A middle hoist on a run with three or more hoists takes its larger share, and overhangs past the end hoists hang on the end hoists. The load includes the position's own weight per metre, its devices and their accessories, flown screens, soft goods and inserted loads.

**Rigging points** lists each point's kind, load, rating, use, and end reactions or load centre.

### Check truss spans

A truss that came from a library model with a maker's load table is checked span by span. **Truss spans** in the Rigging Report lists each span between hoists, and each overhang. For each it shows the length, use of the allowable load (bending or shear, whichever is worse), and deflection as a fraction of the span. A span is flagged when it is:

- over the allowable bending or shear;
- deflecting more than span/200;
- longer than the maker's table goes.

The check includes the truss's own weight, which is on the safe side. A truss's **Load Check** row in Object Info shows the result, or **No load table** if there isn't one, or **Hang it on hoists to check it**.

### Truss inventory and hire prices

The lower part of the Rigging Report is the **Truss parts list**. It shows how many of each section, arc section, junction block and tower plate you need, and the total truss length. Custom lengths are marked as not stock. Below it, **Connecting hardware** lists the couplers, pins and clips (or bolts) for each size and connector system.

- **Place on Layer** puts the Truss Inventory on the active layer as a live table. It is also in **Spotlight ▸ Lighting Reports ▸ Place Report on Layer ▸ Truss Inventory**.
- **Export CSV…** saves it as a CSV file.

Open **Hire prices** to price the hire:

- **Currency**: a symbol or code shown with prices.
- **Hire period**: in days. Whole weeks are charged at the weekly price where there is one.
- **Block / accessory**: one price for each corner block, tower plate and sleeve block.
- Each truss system and hoist model in the drawing, with a price per day and per week. Truss is priced per metre, hoists each.

A single object's own price is set in its Object Info (**Hire / Day**, **Hire / Week**). Once prices are set, the parts list shows unit prices, line totals and the hire total.

### Linesets (fly system)

To treat a pipe or truss as a counterweight lineset batten, tick **Fly-System Lineset** in its Object Info. Then set:

- **Lineset #** and **Use / Description**;
- **Out Trim**;
- **Extra Load (kg)**: scenery, soft goods or cable beyond the devices and the batten;
- **Arbor Capacity**;
- **Counterweight**. Click **Balance** to load the counterweight to match the batten.

**Lineset Balance** shows Balanced, batten heavy, arbor heavy, or OVER CAPACITY.

The Rigging Report's **Fly-System Linesets** section lists each lineset's distance from the plaster line, load, arbor weight and balance. **Place Line-Set Schedule** puts a live table on the layer, and **Export Linesets CSV…** saves one.

## Hoist Report

**Spotlight ▸ Rigging/Braceworks Reports ▸ Hoist Report** places a live table on the active layer. Its columns are Hoist ID, Name, Function, Position, Model, Capacity (kg), Load (kg), Utilisation, Hook Height, Trim, Chain Out and Power. Like other placed reports, it updates as the drawing changes. See [Paperwork](paperwork.md).

## Load Overview

**Spotlight ▸ Rigging/Braceworks Reports ▸ Load Overview** opens a window listing every flown load. It has two views:

- **Load Summary** gives one row per position, with a column for each category and a total.
- **Load Details** lists each load: its position, category, item, weight, and whether it is a point or distributed load. Click an item to select it, or double-click to select and zoom to it.

The categories are Lighting Device, Video Screen, Inserted Load, Structure (a position's own weight), Hoist (a hoist and its chain), Soft Goods and Loudspeaker. A lighting device counts as flown when it is on a position or more than 2.5 m up.

Use **Search**, the category pop-up and **Problems only** to filter the list. Problems are No weight, Not on a position, and No hoist holds this position. **Copy as CSV** copies the rows shown, ready to paste into a worksheet or spreadsheet.

## The Rigging/Braceworks menu

![Spotlight ▸ Rigging/Braceworks](../images/rigging-menu.png)

| Item | What it does |
|---|---|
| **Change Trim Height of System…** | Select one level pipe or truss. Under **Move**, choose **Connected** (runs joined to it in plan at its height) or **Entire System** (joined runs at any height). Then choose **Absolute** (a new trim height) or **Relative** (raise by). Devices, hoist trims and loads follow; towers stay put. It is one undo step. Also in the position's Object Info and its right-click menu. |
| **Replace Truss Type…** | Gives the selected truss runs a new profile, a width (220, 290, 400 or 520) and optionally a truss system name. Their weight per metre goes back to the estimate, and the maker, library model and load table they came with are cleared, since they described the old type. |
| **Convert to Truss** | Turns selected lines, arcs and open polylines into 290 mm box truss at the Z set in the Straight Truss and Lighting Pipe tool preferences. |
| **Convert Truss to Symbol** | Turns each type of selected truss (same model or profile, width, length and height) into a hybrid symbol, named after the truss (for example "Box Truss 290 × 3000"), in the Truss folder of the Resource Browser. Each run is replaced by an instance of its symbol. Symbols draw faster, but they are plain geometry: they no longer count in the Rigging Report, Load Overview or truss checks, so keep real truss where you need the loads. |
| **Update Truss Magnets** | Closes up the ends of level truss runs that are within 150 mm of another run's end, so they meet exactly. Needs two or more truss runs. |
| **Insert House Rigging Point at Selection** | For each selected hoist that hangs from no point, puts a house point above it at its rigging point height (12 m if unset) and hangs the hoist from it. For each selected level position, puts a house point over each end, 3 m above its trim. The new points are selected. |
| **Insert Drop…** | Puts an upright drop pipe (Drop 1, Drop 2…) under each selected hoist, house point and beam clamp, hanging from its height. Set **Length (mm)**; the default is 2000. |
| **Manage Bridle Parts…** | Opens the bridle list described in [Bridles](#bridles). |
| **Add Point Load at Selection…** | Adds a load, with a name and weight (25 kg by default), at the middle of each selected level position. |
| **Add Distributed Load at Selection…** | The same, spread along the whole of each selected position. |
| **Reset Braceworks IDs** | Numbers the rig afresh, from the back of the plan forward, then left to right. Truss runs get Position IDs T1, T2…, other positions P1, P2…, and hoists Hoist IDs M1, M2…. Rigging points are renamed by kind (HP1, BC1, SB1, SP1…). |

**Spotlight ▸ Rigging/Braceworks Reports ▸** has **Load Overview**, **Rigging Report…** and **Hoist Report**, described above.

## Limits

- All loads are planning estimates from simple beam models. There is no structural analysis of the kind Braceworks does: no dynamic loads, no truss-to-truss load paths, and no sign-off.
- Truss span checks need a separate manufacturer's load table. Stock lengths and masses alone cannot establish permitted loads.
- The hoist body is schematic. Verify the configuration and all weights with a qualified rigger.
- The lineset balance counts the batten, the devices' own weight and Extra Load. Accessories and inserted loads are not counted.

## See also

- [Rigging tools](tools-rigging.md)
- [Hanging positions](hanging-positions.md)
- [Paperwork](paperwork.md)
- [Cables and power](cables-power.md) (hoist motors)
- [GDTF and MVR](gdtf-mvr.md) (hoists and truss in MVR)
