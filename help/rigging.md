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

A curved truss shows its **Radius** and **Arc** (the sweep, and how many arc sections it takes) in Object Info. Stock radii run from 1 m to 10 m (1, 1.5, 2, 2.5, 3, 4, 5, 6, 7.5 and 10 m), and arc sections come in 90°, 60°, 45°, 30°, 22.5° and 15°. When the radius isn't a stock one, a **Use …** button next to it sets the nearest stock radius. The **Curved Truss** tool lays a whole arc or circle of such runs at once (see [Rigging tools](tools-rigging.md#curved-truss)).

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

To place a corner or junction as a piece of its own, choose the **Straight Truss** or **Lighting Pipe** tool, then **Junction** and the piece on the Tool bar. Click its middle, then the way it faces. Runs that end at the piece use it, and no other block is counted there.

A **Hinge corner** (book corner) joins two runs at any angle from 30° to 180°:

1. Click where the middles of the two runs cross.
2. Click a point along the first run.
3. Click a point along the second run. This sets the angle.

Drag the end of its second arm to open or close it, or type **Hinge Angle** in Object Info. The trusses turn about the line where their inner chords meet, so they stand further from the middle as the corner closes. The block is drawn as two frames and a brace. Makers' book corners differ, so check the sizes against the one you will use.

### Tower hardware and connectors

A truss's Object Info has:

- **Truss Width**, and **Type** (Pipe, Box Truss, Triangle Truss, Ladder Truss or Boom).
- **Lies**, for level triangle and ladder truss: **Point up**, **Point down**, or to the left or right of the run; **On edge** or **Flat**. In plan, the point's chord is dashed when it is underneath.
- **Connector** can be Conical Coupler / Pin, Fork-End / Pin, Spigot / Clip, Bolted Plate (M12) or Bolted (maker hardware). The last option counts bolt sets without assigning a bolt diameter. Check the required kit for the selected model.
- **Corner Blocks**: 6-way box corners.
- **Model**: the maker and model, if the run came from the library.
- **Load Check**: see [Check truss spans](#check-truss-spans).
- **Tower Hardware** (upright truss only): **Base**, **Top** and **Sleeve**, to count a base plate, a top plate or head, and a sleeve block.
- **Weight (kg/m)**: an estimate for the profile and width. Type your own figure, or click **Default** to go back to the estimate.
- **Upright**: makes any position stand or hang upright, with **Top Height (Z)** and **Bottom Height**.
- **Stands On** (an upright pipe or truss that reaches the floor): a **Tank Trap**, **Square Plate**, **Round Plate** or **Wheeled** base with its ballast, drawn in plan and 3D. **Tip Check** compares the pull of the lights and side arms on the boom with what the base holds. It is a planning estimate, and lights without a weight are listed, not guessed.

The parts list counts one connector set per chord at every joint. A box truss has 4 chords, a triangle 3 and a ladder 2. A joint is section to section, truss to block, or truss to truss. For conical couplers, each set is a coupler, two pins and two safety clips. Bolted plates count four M12 bolts, four nyloc nuts and eight washers per joint.

## Truss grids

The **Truss Grid** tool lays main and cross trusses with their hoists in one go: a "mother grid" (see [Rigging tools](tools-rigging.md#truss-grid)).

## Hang a truss from hoists

1. Choose the **Hoist** tool.
2. Choose **Single** or **Distributed** on the Tool bar.
3. In the tool preferences, set **Rated load (kg)** and **Rigging point** (the height of the steel the hoist hangs from; 0 leaves it unset). In Distributed mode, also set **Hoists to insert** (2–100).
4. **Single:** click on a pipe or truss. **Distributed:** click where the first hoist goes and where the last one goes. The rest are spaced evenly between, in one undo step.

A hoist snaps onto the nearest pipe or truss and moves with it. Hoists are named H1, H2… To hang hoists again after moving things, select them and choose **Production ▸ Lighting ▸ Attach Selected Devices and Hoists to Positions**.

To place a maker's hoist, use one from **Resource Manager ▸ Libraries ▸ Hoists**. Its rated load, model and weights come with it, and it is drawn as that model (see [How a hoist is drawn](#how-a-hoist-is-drawn)).

### How a hoist is drawn

**Symbol** in Object Info sets what stands for a hoist:

- **Circle and Cross:** the same mark for every hoist, at the same printed size, with a plain box in 3D.
- **Its Model:** the hoist's own body at its real size, with its motor housing, chain bag, hooks and load chain. Plan, elevations and 3D show the same body.
- **A symbol from the file:** drawn in plan in place of either.

A body drawn by its model lies along the pipe or truss it carries. In plan, a circle with a cross marks the chain of a **Climbing** hoist and a solid dot marks a **Fixed** one. In 3D the body sits on the load or hangs under the steel to match, and the hooks are at **Trim** and at the rigging point. The chain bag of a climbing hoist hangs clear of the truss. Set **Body Angle** to 180 to put the bag on the other side.

Hoists you place from the library are drawn by their model. To change that, set **Drawn as** in the Tool bar before you place them. Hoists already in a drawing keep the circle until you change them: select any number of hoists and pick **Its Model** under **Symbol**, and all of them change in one undo step.

Under **Body Size**, *maker's figures* means that the length, width and height are all from the maker's published sheet. *Partly estimated* means that one or two of them are, and *estimated* means that the size is typical of a hoist of that weight or rating. The shape of the housing, the bag, the hooks and the chain are general forms. Measure the real hoist where clearance matters.

In 3D the housing is dark unless you give the hoist a fill, a material or a Data Visualization colour of its own. How a hoist is drawn makes no difference to loads, reports, or the hoist data and 3D body sent in MVR and IFC files.

### Hoist Object Info

| Field | What it does |
|---|---|
| Hoist ID, Hoist Name, Function | The rigger's ID (M12), its name, and what it does (Main, Spare…). |
| Symbol | **Circle and Cross**, **Its Model** (its own body at its real size), or any symbol in the file drawn in its place. See [How a hoist is drawn](#how-a-hoist-is-drawn). |
| Body Size, Hangs By, Body Angle | Shown with **Its Model**: the size of the body and where the figures come from, whether a **Hook** or a **Shackle** is on the body, and how far the body is turned. |
| Model | Make and model. |
| Rated Load (kg) | The working load limit that the reports check against. |
| Hoist Weight (kg), Chain Weight (kg/m) | Its own dead load. **Total Weight** shows the hoist plus its chain. |
| Hire / Day, Hire / Week | This hoist's own price. 0 uses the price list. |
| Type | **Climbing** (the body hangs on the load and climbs the chain) or **Fixed** (the body hangs from the steel and lowers the chain). This changes how it is drawn in 3D. |
| Hangs From | The rigging point above it, or the truss it is fixed to, if one is drawn. |
| Low Hook Height | The height of the rigging point it hangs from. |
| Lift (Chain on Hoist) | How much chain the hoist carries. |
| Trim | The height of the position it carries. Editing it moves that position and everything on it. |
| Chain Out | The chain between the hoist body and the far hook. Editing it changes Low Hook Height, and the other way round. |
| Motor Voltage, Motor Current, Phases, Motor Connector | The motor's supply. |
| Load | Its share of the load, and the percentage of its rating. |
| Bridle | None, Two-Leg, Three-Leg or Four-Leg, and which way the legs go: see [Bridles](#bridles). |

Chain Out uses the model’s **Headroom**, the closed distance between its hooks. When the value is missing, VectorCraft shows that it is using an 880 mm estimate. The Columbus McKinnon Lodestar D8+ models F, J, JJ, L, LL, R and RR and the Kito Crosby Krewmate models carry their maker’s figure; for any other, type it from the maker’s sheet.

**Highest Trim** is the trim at which the hoist has taken up all its chain under its point. It is marked **(est.)** when the headroom is assumed, and **wanted trim is higher** appears when the position is set above it. The Rigging Report and the Hoist Report give the same figure. It is a planning estimate: have loads and heights checked by a qualified rigger.

Confirm the installed model’s actual headroom, lift and weight. Krewmate TEM and TSEM presets use net weight for an 18 m lift. For TNER, choose the 10 ft or 60 ft version in the library to load its matching net weight. Changing the lift flags that weight for review in Object Info and the Hoist Report. For TNER020S, check the speed on the installed hoist. The preset uses the manual’s 16 ft/min because the manufacturer’s metric and imperial speed tables disagree.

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

A bridle's legs load the points they are anchored to: see [Anchors on rigging points](#anchors-on-rigging-points).

### Dead-hangs

A pipe or truss can hang straight from rigging points on steel drops, without a hoist. In the rigging point's Object Info, set **Dead-Hangs** to the position. The point then becomes one of that position's supports and shares its load with any hoists on it. A dead-hang can also come down a bridle.

## Bridles

A hoist, or a rigging point carrying a dead-hang, can hang from a bridle of two, three or four legs instead of a single point. Draw one with the [Bridle tool](tools-rigging.md#bridle), or:

1. Select the hoist (or point) and set **Bridle** to **Two-Leg**, **Three-Leg** or **Four-Leg** in Object Info.
2. Set **Apex Below Steel**: how far the point where the legs meet hangs below the steel.
3. Set each leg's anchor on the steel (**Leg 1 X** and **Leg 1 Y**, and so on), or drag its handle on the drawing.

For each leg, Object Info shows its **Length**, with its angle off vertical, its **Pull**, and how much of that is **Sideways** on the steel. A hoist's legs hold the hoist and its chain as well as its load. A leg more than 60° off vertical, or one with a negative pull (the hoist is outside the bridle), is marked ⚠. **Can't hang here** means the legs can't balance where the hoist is drawn, so it would swing to between its anchors. Bridles are drawn dashed in plan, and as steels in 3D.

**Four legs** never share a load evenly: a small difference in length leaves one or two slack. Each leg therefore shows the most it could have to hold with the others slack, marked **up to**, so the four together come to more than the load.

**Reversed** (under **Legs Go**) turns the bridle over. The hoist hangs from one point, and the legs spread from its hook down to the load, each to a ring on the plan. The legs then hold only the load, not the hoist, and **Apex Above Load** raises the hook. [Structural Analysis](#structural-analysis) picks the truss up where the legs meet it, and works out how hard they squeeze it between them: see **Pull**. The Rigging Report takes the load at the hoist's own position. In a load case with one support lost, Structural Analysis also takes each leg away in turn, when the legs come down along the truss: the hook settles over what is left, and the truss hangs lower there. The Rigging Report has this only for joined trusses.

### Anchors on rigging points

An anchor placed on a house point, beam clamp or steel beam, at the same height as the bridle's steel, loads it with that leg's pull. Object Info names it beside the leg (**Leg 1 On**). A clamp passes the pull on to its beam.

A leg pulls sideways as well as down, so the point's **Load** is the two together, and that is held against its rating. Object Info gives both parts under **Down / Sideways**. Two bridles pulling opposite ways on one point cancel each other's sideways pull. **End Reactions** of a beam are for the downward part.

If a leg is anchored to nothing drawn, its share goes to the point the hoist hangs from, if it has one.

### Hoists and bridles fixed to a truss

A truss can hold hoists of its own: a motor slung under a mother grid, say. VectorCraft takes a hoist, a beam clamp, a spreader or a bridle leg as fixed to a pipe or truss when it is on it in plan and at its height (within 300 mm), and hangs from no rigging point. Object Info names the truss under **Hangs From**, or **Leg 1 On** for a bridle.

The truss then carries what the hoist holds, and the hoist with its chain. That reaches the truss's own hoists in the Rigging Report, Show Loads in Plan, the load cases and Structural Analysis. The report lists it under **Load passed between runs**.

If it should not count, change the hoist's **Low Hook Height** to the height it really hangs from.

- A bridle leg also pulls the truss sideways, towards the hoist. [Structural Analysis](#structural-analysis) counts that: two legs on one truss squeeze it between them, and legs on two trusses pull each one aside, so its hoists lean. The Rigging Report counts only the part straight down.
- In a load case with one support lost, losing a hoist or a bridle leg under the truss also works the truss out again, with its own hoists. Where what is left below would tip, the truss has no figure for that loss, and the report says so.
- Trusses hoisted from one another in a ring have no figures, and the report says so.

**Production ▸ Rigging ▸ Manage Bridle Parts…** lists every bridle leg in the drawing. For each leg it shows the length, angle and tension, and the steels and shackles it takes. Steels are counted from stock lengths of 10, 5, 3, 2, 1 and 0.5 m, with one more shackle than steels. At the bottom, click a hoist's name to give it a two-leg bridle (3 m wide, apex 1.5 m down), or click it again to take the bridle off.

![Manage Bridle Parts, before any hoist has a bridle](../images/rigging-bridles.png)

## Rigging origins

A rigger marks hoist points on the floor from a known spot. Place one with the **Rigging Origin** tool: usually where the centre line crosses the setting line. Hoists and rigging points are then measured from it, along its own two axes:

- **SL** (stage left) or **SR** across, and **US** (upstage) or **DS** up and down. **CL** means on the origin's centre line, **0** level with it.
- At **Rotation** 0, stage left is +X (right of the plan) and upstage is +Y (up the plan). In a venue without a stage, read them as the origin's right-hand and far axes.

A drawing can hold several origins. Each hoist and rigging point uses the **nearest** one, or the one chosen under **Origin** in its Object Info (a chosen origin wins, however far; if it is deleted, the nearest is used again). Object Info shows the offsets under **From Origin**, and moving or turning an origin updates them all.

The offsets appear:

- beside each hoist and rigging point in plan and on paper (untick **Plan Labels** on the origin to hide them);
- in the **Hoist Report**, as **Origin**, **Left / Right** and **Up / Down stage**;
- in a [data tag](data-tags.md#write-a-template), with the **Hoist Floor Mark** preset, and in [worksheets and Create Report](worksheets.md#equipment-figures), as `Origin`, `Offset across` (+ is stage left) and `Offset upstage` in mm;
- in **Export Point Offsets CSV…** in the Rigging Report, which also lists rigging points and bridle anchors, with signed millimetres.

Offsets are measured in plan only, to the hoist's or point's position (a bridled hoist's apex); heights stay in Low Hook Height and Trim. This is not the **User Origin** (Tools ▸ Set User Origin…), which only moves where the rulers and coordinate readouts count from.

## Add loads

Loads besides lighting devices (banners, cable picks, set pieces) go on a pipe or truss.

- **Insert Load** tool: set **Weight (kg)** and **Spread over** in the tool preferences (0 makes a point load), then click on a pipe or truss where the load goes. It is named Load 1, Load 2…
- **Object Info ▸ Loads** on a position lists its loads. Each has a name, **at** (where it starts along the run), **over** (how far it spreads) and a weight. Click **Add Load** to add one, or **✕** to remove one.
- **Production ▸ Rigging ▸ Add Point Load at Selection…** and **Add Distributed Load at Selection…**: see the menu below.

Loads are drawn in plan with their name and weight. They count in the hoist loads, the Load Overview and the position's **Total Weight**.

**Cables** load a pipe or truss they run along, and the Load Overview lists each one. A cable counts where it is drawn within about 150 mm of the pipe or truss, at its height, for 1 m or more. Its slack is included. Where it drops to the floor, the drop hangs from the end of the run. A cable with a **Run Height** of 0 is on the floor and weighs on nothing. To add cable weight by hand instead, turn off **Count cables** in the [Load Overview](#load-overview).

Soft goods, flown video screens, [distributors and network gear hung on a truss](cables-power.md#hang-a-distributor-on-a-truss) and loudspeakers hung from hoists also load the rig. See [Soft goods](soft-goods.md), [Video](video.md) and [Loudspeakers](loudspeakers.md).

## Rigging accessories

Shackles, spansets, steels, bridle sets, counterweights and ballast can be added with the **Rigging Accessory** tool (see [Rigging tools](tools-rigging.md#rigging-accessory)) or, for a hoist, in **Object Info ▸ Rigging Accessories** (count and mass each, **Remove**). Their masses are planning estimates until you enter the real ones:

| Kind | Typical mass each (estimate) |
|---|---|
| Shackle | 0.6 kg |
| Spanset | 0.8 kg |
| Steel | 2.5 kg |
| Bridle | 6 kg |
| Counterweight | 25 kg |
| Ballast | 50 kg |

On a hoist the mass is dead load on the rigging point above it, so it shows in the point's load and the hoist's dead load but not in the hoist's own load. On a pipe or truss it is a load on the run (a **Load** in Object Info, named like "4 × Counterweight") and counts in the hoist loads, the Load Overview and the position's total weight. They are listed in the **Truss inventory** (quantity, kind, mass in all and where) and in the **Hoist Report**'s Rigging accessories column. Planning aids only: have the rig checked by a qualified rigger.

## Loads on the plan

Choose **Production ▸ Rigging Reports ▸ Show Loads in Plan**, or tick **Show loads in plan** in the Rigging Report. Every hoist, dead-hang and rigging point then carries its load, and each leg of a bridle its pull. The figures are the Rigging Report's Static ones, worked out by the same calculation, so the two always agree. To show another, see [A load case on the plan](#a-load-case-on-the-plan).

The mark and the words tell the states apart without relying on colour:

- a down arrow: a load within its rating;
- an up arrow and **uplift**: the support is being pulled upwards;
- a triangle with **!** and **OVER**: more than the rating;
- a ringed **?** and **no rating**: no rating entered.

A support that carries load [passed from another run](#trusses-that-rest-or-hang-on-one-another) says how much and from where on a second line. **load not worked out** and a ringed **?** mark a support that has no figure.

**est.** marks a rigging point's or bridle leg's figure that includes a hoist and chain whose weight the Hoist Report also marks estimated. The figures sit just past the edge of the pipe or truss: a hoist's to the right, a rigging point's to the left, starting with its name. The pull of a bridle leg is beside its anchor. The labels print, and follow the layer and class of their hoist or point. The lowest support of each layer also says that the loads are a planning estimate to be checked by a qualified rigger. To move a load, select its hoist or point and drag the round handle on the load's mark. Each leg of a bridle has a handle on its own pull. What you move stays where you put it, with a line back when it is far away; **Reset** beside **Load on Plan** in Object Info puts it all back. The setting is saved with the drawing.

### A load case on the plan

Once the drawing has a [load case](#load-cases), a menu beside **Show loads in plan** picks what the plan shows: **Static**, one of your cases, or **Worst of all**, which gives each support its largest load over all of them.

- A second line says which support is lost when the load is that high, such as **H2 lost**. In **Worst of all** it names the case too.
- A support that is pulled upwards in the case says how far on a line of its own.
- A bridle leg gives the most it holds, with another leg lost if that is worse.
- **not all worked out** means one of the losses has no figure for that support. The Rigging Report says which.

The note under the lowest support names the case and its factors. Wind and hoists out of level are not in these loads: see [Structural analysis](#structural-analysis).

## Where labels go

The names of hanging positions and loads, Position Summaries, hoist and rigging point labels, the loads on the plan and the rigging offsets are placed so that they keep off one another, off symbols and off truss. A label with room where it belongs stays there. One without moves beside, above or below what it labels, and the arrow or mark of a load on the plan moves with its figure. Where there is no room at all it takes the least covered place with a white backing behind the text (black on a black background).

The name, load and offsets of a hoist or rigging point never move nearer to another hoist or point than to their own. A label that ends up well away from what it labels has a thin line back to it, and so does the name of a load or position that ends up beside another one.

The places are the same on screen, in print and in exports. A change moves only the labels near it, and something new gives way to the labels already there. A viewport places its labels among the layers and classes it shows, so they can sit differently from those on the design layer. A Position Summary or load you have dragged stays where you put it.

Walls, dimension lines and other drafting do not move a label, but one that has to move keeps off them where it can. Device labels from a label legend are not moved: the other labels keep off them. To move one, see [Label legends](label-legends.md).

## Rigging Report

Choose **Production ▸ Rigging Reports ▸ Rigging Report…**. The window opens with a reminder that it is a planning estimate.

Weights are in kg, or in pounds when the drawing's units are inches or feet and inches. The same goes for the loads on the plan, the Load Overview, load cases, and the weights you type in Object Info and the rigging tools. The placed Hoist Report and Speaker Array Report and the Truss Checks file follow the drawing too, and so do the weights in the cable, accessory, cut sheet, line-set, video, rack, grip, structure and site lists. Lights' own weights and the library are in pounds too, and cable runs in feet; a stock cable keeps the metric length it is sold by. Worksheet fields and data files stay in kg.

![The Rigging Report: each hoist's load, rating, use, trim and chain](../images/rigging-report.png)

**Hoists** lists each hoist's position, load, rated load, use (%), trim and chain out, with a **Select** button. Warnings show:

- hoists over their rated load;
- hoists that can't fit between their rigging point and their position;
- hoists not on a position;
- positions carrying weight with no hoist;
- **uplift**: a hoist that would have to hold the run down, which a chain cannot do. The run would lift or tip there. Move a hoist or the load until it is gone.

**Total suspended weight** is shown underneath.

How the load is worked out: each flown position is treated as one continuous beam over its hoists and dead-hang points. A curved or cornered one is then balanced on its real shape (see [below](#curved-and-cornered-runs)). A middle hoist on a run with three or more hoists takes its larger share, and what hangs past an end hoist levers on it: that hoist takes more than the overhang's weight, and the next one along is relieved. For example, 100 kg hung 2 m past the second of two hoists 4 m apart puts 150 kg on that hoist and pulls the first one up by 50 kg. Hoists at one spot share its load equally. The load includes the position's own weight per metre, its devices and their accessories, flown screens, soft goods and inserted loads.

**Rigging points** lists each point's kind, load, rating, use, and end reactions or load centre.

### Curved and cornered runs

A bent run can tip sideways as well as along its length, so its loads must balance on its real shape in plan. On three hoists or dead-hangs that are not in one line there is only one answer. On more, VectorCraft starts from the loads of a straight run of the same length and changes them as little as it can until the real shape balances. How stiff the truss is matters there too, and that is not known, so expect the shares to be out by a few percent of the run's weight, and up to about 9% on sharp corners.

If the run would tip, a warning in the Rigging Report says so. That happens where its centre of gravity is to one side of a line of hoists, as on most curved trusses with two, or outside the area they enclose. It cannot hang level, so the loads given are those of a straight run of the same length, and the placed Hoist Report marks them **Would tip** under **Load caution**. Add a hoist, or move one, until the warning goes.

Drawings made in earlier versions show different loads on curved and cornered runs, higher on some hoists and lower on others. They used to be those of a straight run.

## Trusses joined to one another

Trusses that meet at the same height, end to end, at a corner or with one's end against another's side, hold each other up. The Rigging Report, Object Info, [loads on the plan](#loads-on-the-plan), rigging points, the Hoist Report and the load cases take their hoist loads from [Structural Analysis](#structural-analysis), which works all of them out as one structure. The report names each set under **Worked out as one structure**. A truss with one hoist, or none, is no problem if what it is joined to holds it.

If a set can't be worked out together, for example because it would tip, a warning gives the reason and each truss's loads are given as if it hung alone. Don't rely on those: sort out the warning first.

**Truss spans** checks a joined truss as one **whole run**, with the forces it has in the structure, and gives how far it sinks. Trusses that aren't joined are checked span by span between their hoists.

Drawings made in earlier versions show different loads on joined trusses. Each truss used to be worked out by itself.

## Trusses that rest or hang on one another

A pipe or truss can rest on others or hang from them, and its load then reaches their hoists. You say which: VectorCraft never joins two runs just because they cross, since they may be at different heights with nothing between them.

**Link them** in either of two places:

- In **Object Info** of the upper or hung run, **Rests or Hangs On** lists the pipes and trusses it crosses in plan, each with how far above or below it is. Tick the ones that hold it.
- In the **Rigging Report**, **Load passed between runs** lists crossings at about the same height, or one on top of the other, that are neither linked nor [joined](#trusses-joined-to-one-another). **Link** makes the higher one rest on the lower one. **Link All Higher to Lower** does them all in one undo step. Two runs at the same height are only listed, because either could be holding the other: tick one in Object Info.

A run meets another where their centrelines cross in plan, or where one ends against the other's side. A drop pipe or tower standing upright meets a run it stands under or on. Runs lying alongside one another have no one meeting place and are not worked out.

**How it is worked out.** Each crossing is a rigid support for the run above or hung, like a hoist, and a point load on the run that holds it. The point load includes that run's own weight, devices, drops and inserted loads. Chains add up: A on B on C. Crossings, hoists and dead-hangs on one run share its load as one continuous beam. A run that stands on the floor takes what is put on it. The sag of the carrying run is not allowed for. These are planning estimates: have the rig checked by a qualified rigger.

**Where it shows.** The hoist table gains **Passed in** (the part of the load that came from other runs, and which), the report lists each load passed with where it lands, and Object Info shows **Carries**, **Passes On** and, on a hoist or point, **Passed In**. [Loads on the plan](#loads-on-the-plan) add a line such as "incl. 63.3 kg from X1". The Hoist Report gains a **Passed load** column, the load cases factor the passed load and solve linked runs together with each hoist gone, and truss span checks include the point loads.

**Joints.** Type what each clamp, sling or block may carry as **Joint Rating** in **Object Info** of the run that rests or hangs. Take it from the maker. **Passes On** then says how much of the rating each joint uses, and **Load passed between runs** in the Rigging Report warns of any over it. With [load cases](#load-cases), the worst case counts, including a hoist lost. A joint with no rating isn't passed: the report counts those. The rating is checked for load straight down only, so sideways and twisting forces are for your rigger to check. A [side arm](hanging-positions.md)'s joint is its clamp, with its own rating.

![Structural Analysis with a joint over its rating when a hoist is lost](../images/new-joint-loads.png)

**When there is no number.** The report says why in words, and gives no load for any support of the runs linked together, because a partial figure would be too low:

- a run held at one place only, or with its weight outside its two supports, would tip;
- a run would lift off the one it rests on;
- a run has nothing holding it;
- runs rest on one another in a loop;
- linked runs no longer cross, or one stands on the floor.

### Check truss spans

Each span is held to what the maker's table allows on a span of that length, whether the load is spread out, in the middle or at the third or quarter points. Between two published lengths, the stricter one counts. VectorCraft 0.9.45 and earlier used one bending and one shear limit for every length, and could pass loads over the published maximum on some spans. Check again any drawing whose truss loads you relied on. Up to 0.9.46, Global Truss F34 used a table without the maker's reduction for repeated use, which allowed up to about 18% more: check F34 rigs again too.

A truss that came from a library model with a maker's load table is checked span by span. **Truss spans** in the Rigging Report lists each span between hoists, and each overhang. For each it shows the length, use of the allowable load (bending or shear, whichever is worse), and deflection as a fraction of the span. A span is flagged when it is:

- over the allowable bending or shear;
- deflecting more than span/200;
- longer than the maker's table goes.

The check includes the truss's own weight, which is on the safe side. A truss's **Load Check** row in Object Info shows the result, or **No load table** if there isn't one, or **Hang it on hoists to check it**.

### Load cases

The figures above are the **Static** case: every weight as it is, everything in place. Add your own cases to see what else the rig might have to take. Choose **Edit Load Cases…** at the top of the report. Cases are saved with the drawing, and a drawing can hold 12. Every add, rename, copy, delete or factor change is one undo step.

| Setting | What it multiplies or does |
|---|---|
| **Dead ×** | The positions' own weight, the hoists with their chains and accessories, and the rigging points' own weight. |
| **Load ×** | Everything hung: devices, screens, soft goods, loudspeakers and inserted loads. |
| **Moving ×** | Everything on a position with at least one hoist, and every hoist: an allowance for starting and stopping. A position on dead-hangs alone does not move. At least 1. |
| **One support lost** | Takes each hoist and dead-hang of a position away in turn and solves what is left of that run again, and each leg of each bridle. The rig with everything in place is compared too. |
| **Hoists out by** | Sets each hoist in turn this far too high, then too low, up to 200 mm. Only [Structural Analysis](#structural-analysis) uses it: a truss on three or more hoists can move a lot of its load from one to another over a few millimetres. |
| **Gusts of** | Blows on each structure from eight sides at this speed, up to 60 m/s. Type m/s, mph, km/h or knots. Only [Structural Analysis](#wind-on-a-rig) uses it. |
| **Base across** | How wide the base under each tower is, for the ballast it needs in that wind. |

**Every factor you set is your own estimate.** A new case starts with every factor at 1. VectorCraft takes no factor from a standard and checks compliance with none. These are planning figures: a qualified person must verify the rig.

Once a case exists, the report gains **Worst** and **Worst case** columns for hoists, rigging points and truss spans. They compare Static and every case, and name the hoist whose loss gives the figure ("Support lost · H2 lost"). Choose a case under **Load case** to see its own loads. Beam end reactions, load centres and span deflections are shown for Static only.

What the report says when there is no number to give:

- **Cannot stand on what is left.** Fewer than two places would hold the run (all of them on a one-hoist run, and either hoist of a two-hoist run). With two places left, it also says this when the run's weight lies outside them, because a chain or steel drop cannot hold a run down.
- **Not worked out.** A corner block or junction piece is not one run, so losing a support under it is not solved while others remain. Losing a hoist that carries a loudspeaker array hung straight from it is not worked out either.
- **Uplift.** A support that would have to hold the run down is shown as uplift, not as zero. A chain cannot do that, so the other figures assume that support still holds.
- **Unavailable** or "no rating" on a truss span: the maker's table does not cover it, for example where losing a hoist leaves a span longer than the table or an overhang.

With a support gone, a straight run is worked out in the same way as the Static figures. Raked runs are solved like level ones, without any sideways effect.

**A curved or cornered run** is balanced again on its [real shape](#curved-and-cornered-runs) with what is left. Where it would tip, no load is given for that loss.

**If a bridle leg is lost.** What hangs on the bridle cannot stay where it was. With one leg left it swings to hang straight under that anchor. With three left (a four-leg bridle) it stays put if they can still hold it there, and otherwise swings to where they can. With two left (a three-leg bridle) it swings into the upright plane through their anchors, or under the nearer one. The table gives, for each leg lost, how far it swings sideways, how much lower it hangs, and the full pull on each anchor left once it is at rest. The pull uses what the hoist or point holds with the run level, including the hoist and its chain. The hoist drops and can only carry less than it did, so each other support, on a single run or on joined trusses, holds something between its load with everything in place and its load with that whole hoist lost. Both are already in the worst case above. The sideways pull once at rest is in the [calculation report](#structural-analysis). Any rigging points the other legs are anchored to are checked with it. The shock of the fall is not worked out: no dynamic factor is known beyond your own **Moving ×**. A bridle with no drop set has no answer.

**Export Load Cases CSV…** saves every case side by side. The placed **Hoist Report** gains **Worst load**, **Worst case** and **Case warnings** columns.

### Truss inventory and hire prices

The lower part of the Rigging Report is the **Truss parts list**. It shows how many of each section, arc section, junction block and tower plate you need, and the total truss length. Custom lengths are marked as not stock. Below it, **Connecting hardware** lists the couplers, pins and clips (or bolts) for each size and connector system.

- **Place on Layer** puts the Truss Inventory on the active layer as a live table. It is also in **Production ▸ Lighting Reports ▸ Place Report on Layer ▸ Truss Inventory**.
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
- **Extra Load**: what the drawing doesn't show on the batten, such as scenery;
- **Arbor Capacity**;
- **Counterweight**. Click **Balance** to load the counterweight to match the batten.

**Lineset Balance** shows Balanced, batten heavy, arbor heavy, or OVER CAPACITY. It counts the batten, everything hung on it (lights with their accessories, drapes, screens, projectors, festoon, mirror balls and [cables](#add-loads)), inserted loads and Extra Load. Point at it for each part. Versions up to 0.9.49 counted only the batten, lights and Extra Load, so if you typed a drape's or cable's weight into Extra Load, take it out again.

The Rigging Report's **Fly-System Linesets** section lists each lineset's distance from the plaster line, load, arbor weight and balance. **Place Line-Set Schedule** puts a live table on the layer, and **Export Linesets CSV…** saves one.

## Hoist Report

**Production ▸ Lighting Reports ▸ Place Report on Layer ▸ Hoist Report** places a live table on the active layer. Its columns are Hoist ID, Name, Function, Position, Model, Capacity, Load, Utilisation, Hook Height, Trim, Chain Out, Power, Lift, Headroom, Speed, Dead load, Rigging accessories and Highest trim. With runs resting or hanging on one another it also has Passed load. With [load cases](#load-cases) saved, it also has Worst load, Worst case and Case warnings. Like other placed reports, it updates as the drawing changes. See [Paperwork](paperwork.md).

## Load Overview

**Production ▸ Rigging Reports ▸ Load Overview** opens a window listing every flown load. It has two views:

- **Load Summary** gives one row per position, with a column for each category and a total.
- **Load Details** lists each load: its position, category, item, weight, and whether it is a point or distributed load. Click an item to select it, or double-click to select and zoom to it.

The categories are Lighting Device, Video Screen, Inserted Load, Structure (a position's own weight), Hoist (a hoist and its chain), Soft Goods, Loudspeaker, Cable, and Power and Network. A lighting device counts as flown when it is on a position or more than 2.5 m up.

Use **Search**, the category pop-up and **Problems only** to filter the list. Problems are No weight, Not on a position, and No hoist holds this position (a run that rests or hangs on another is held by it). **Copy as CSV** copies the rows shown, ready to paste into a worksheet or spreadsheet.

## Loads to one side of a truss

A light, curtain, screen or load on one chord of a truss twists it. Choose where it hangs with **Chord** in Object Info: **Centre**, or the side named by where it is on the plan, such as **Upstage** or **Downstage**.

- For lights, **Chord** is under **Position**, for one light or several. It moves them to that chord in plan and 3D, and they stay on it when you slide them along, space them out or mirror them with the truss.
- For a curtain or a video screen, it is under **Hung On**. Both ends move to that chord and stay on it as the truss moves.
- For a load on the truss, it is beside the load's weight.

[Structural Analysis](#structural-analysis) works out the twist. If a load hangs so far out that a truss would roll at a hoist, it says so. Hoist loads don't change, because the slings share the twist between the two sides of the truss.

That is for slings round both sides. For a straight truss on its own, Structural Analysis also says about how far it would tilt on single hooks, and which side would go down. It takes the hooks at the top of the truss, the loads at its bottom chords, and the truss as deep as it is wide.

Most makers' load tables don't cover twist. A square box truss, whose four faces are alike, is still rated with it. Other trusses show **Not rated** once the twist is more than slight.

## Structural analysis

**Production ▸ Rigging Reports ▸ Structural Analysis** works out the rig as whole structures instead of one run at a time, and shows how hard each truss works. It updates as you draw.

![A joined rig analysed, with each truss coloured by how hard it works](../images/new-structure.png)

What counts as one structure:

- Trusses and corner blocks that meet end to end, or end to side, with their centres within 50 mm in height, act as one piece.
- A truss that meets a truss tower stands on it. The tower stands on its foot.
- Runs you set to [rest or hang on one another](#trusses-that-rest-or-hang-on-one-another) are held where they cross and free to turn there.
- Trusses that only cross in plan stay apart, and so do pipes you haven't linked.

For each structure the window lists:

- **Run**, and how much of its maker's load table is **Used**: green to 50%, amber to 100%, red above. Then its largest bending, shear, sideways bending, pull or squash, and twist. **Sinks** is how far it sags, when the table gives its stiffness.
- **Held by**: what each hoist, dead-hang and tower foot holds, without the hoist's own weight, beside its rating. Red is over the rating.
- **Joint**: what each run that rests or hangs on another passes on, beside its **Joint Rating**.
- Notes on anything that hangs slack or is estimated.

Click a name to select it on the drawing. With a run selected, a diagram shows one of the forces along it; move the pointer along it to read figures. **Copy as CSV** copies everything.

**Load case** works the whole structure out again with a load case's factors, the same cases the Rigging Report uses. **Edit Cases…** makes and changes them. In a case with **One support lost**, a list shows what losing each hoist or dead-hang would do to the rest: the most of a load table used, and the support or joint closest to its rating. Click one to see all its forces, in the window and on the drawing. The figures are for the rig at rest again. The jolt when a support goes is not in them.

**Show on Drawing** colours each run along its length while the window is open, in plan and in 3D, with its highest figure where it works hardest. Grey is not rated. In a 3D view, **Sag in 3D** also draws the shape the rig sags to, 25 times larger than life unless you choose otherwise. The colours are not printed.

**Save Report…** makes an A4 PDF for an engineer to check. It has a list of anything over its limit or not rated, a plan of each structure, what every support holds against its rating, what each bridle leg pulls down and sideways on the steel, the forces through each joint, what runs that rest or hang on others pass on against their **Joint Rating**, what the wind asks of each tower foot or hoist, and the loads, bending, shear and sag along each level run. It ends with how the figures are worked out, where each load table came from, and a space to sign. The window and the report are in kilograms, metres and kN, or in pounds, feet and lbf when the drawing is in inches or feet.

The joint forces are for checking bolts, corner blocks and couplers against their maker's data, because VectorCraft has no limits for them. A **Joint Rating** covers only the load straight down where one run rests or hangs on another. In a case with **One support lost**, the report also gives the largest of each force with any one support gone, and the most each bridle leg pulls on the steel, straight and sideways, with a support or one of the bridle's own legs gone.

### Wind on a rig

Set **Gusts of** in a load case, and Structural Analysis lists the wind from eight sides.

For a rig that only hangs, it says how far the wind swings it, and gives for each hoist or dead-hang the worst of:

| Column | What it is |
|---|---|
| **Off plumb** | How far its chain leans once the rig hangs still in that wind. |
| **Sideways** | The push that puts on the steel, or on the bridle over it. |
| **Pull** | What the chain pulls as it leans, without the hoist's own weight. It is red over the hoist's rating. |

The distance needs a **Hook height** on every hoist. **A sudden gust can swing the rig about twice as far**, and gusts in time with its swing further still, so leave room around it and stop work well before the wind reaches your limit. A bridle over a hoist is taken as one chain from the steel, and there is no wind on hoists and chains.

For a rig that stands on towers, such as an outdoor goalpost with a screen, set **Base across** too to get ballast. It gives what each tower foot has to do in the worst of the wind:

| Column | What it is |
|---|---|
| **Tipped by** | The turning at the foot that its base must stop. |
| **Sideways** | The push that would slide it. |
| **Least on it** | The least weight left on the foot. Negative means the wind lifts it. |
| **Ballast to balance** | What only just stops a base that wide from tipping about its edge. **There is no safety factor in it**: an engineer sets that. |
| **Grip to hold** | The friction that would then only just stop it sliding, as a share of all the weight on the ground. Compare it with your own figure for the base on that ground. |

Click a row to see the forces in that wind. Screens and curtains are also tried with the push a quarter of their width to one side, shown as "off centre".

The pressure and shape factors come from EN 1991-1-4. How much of a truss is solid, and the size of each light, are estimates. Before you rely on a figure:

- Use the gust speed for the site, height and season. VectorCraft doesn't work that out.
- Hang screens and curtains on the truss or tower they are fixed to. If the bottom of one is tied to the ground or to ballast, tick **Tied at Bottom** in its Object Info: the ties then take half the wind on it, and Structural Analysis says how much they must hold. Tightening them also pulls down on the truss, which is not counted. Leave it off when it is tied to the towers. Loads typed in, loudspeakers and cables have no wind on them.
- Whether the tower, its base and its joints can take the forces is not checked.
- Whether the steel over a hung rig can take the sideways pull is not checked.

If one of the gusts can't be worked out, none of these figures are given and the reason is shown.

### When there is no figure

A structure that would tip or twist far out of level, or that nothing holds, gives the reason and no figures.

**Not rated** means there is no published limit to check against, and the reason is in its tooltip. A run is rated only by its maker's load table, which 86 of the library's 103 trusses have. Each stretch between supports is held to the table's rows for that length, and an overhang to a span twice as long. A truss joined on part-way along doesn't count as a support, because it may be hanging from the run. The table allows for upright bending and shear. In a square box truss, whose four faces are alike, VectorCraft also works out from it what the truss can take in sideways bending, pull and twist. Triangle and ladder truss are rated only where those are next to nothing, and only with a triangle point up and a ladder on edge. Towers, curved truss, corner blocks, couplers and pipes are never rated.

What it takes for granted:

- Hoists are run until the rig is level, so none sits higher than another, and they only pull.
- Tower feet can't tip or slide. Whether yours can depends on their bases, ballast and guys.
- The legs of a [reversed bridle](#bridles) meet the truss at its centreline, when they come down along it. Legs to either side of it, or to another truss, count as one hold at the hoist.
- Loads hang from a run's centreline unless you set them to [one side of a truss](#loads-to-one-side-of-a-truss). The slings at each hoist go round both sides of the truss and hold it level. A truss on single hooks tilts instead: Structural Analysis says how far for a straight truss on its own, but gives its forces as if level.
- With more hoists than are needed to hold a rig, how they share depends on its stiffness. That comes from the maker's table; without one, and always for twist and sideways bending, it is estimated.

It is a planning figure, not a certified calculation. A competent person checks and signs off the rig.

## Truss build tapes

A build tape is a strip as long as the truss, printed at full size. Lay it along the truss on the floor and hang each light and hoist at its mark.

Select one or more trusses or pipes, or none for all of them, and choose **Production ▸ Rigging Reports ▸ Truss Build Tapes…**. Runs that meet end to end at one height make one tape, so a circle truss is one tape as long as its circumference. A tower, boom or ladder is taped from its foot up.

| Setting | What it does |
|---|---|
| **Truss** | Every tape, or one of them. |
| **Paper** | **Roll** makes pages up to 5 m long. A sheet size cuts the tape into sheets: trim them on the dashed lines and join them end to end. |
| **Landscape**, **Portrait** | The tape runs across the page, or down it. |
| **Tape width** | How wide the strip is. On a sheet too small for it, it is narrower. |
| **Measured from** | Where the scale starts: the start of the run, its middle or its end. |
| **Each light says** | Text and [data tag](data-tags.md) fields, such as `#Unit Number#`. |
| **1000 mm prints as** | For a printer that isn't true to size. Print a tape, measure 1000 mm of it and type what it comes to. |
| **List what to collect** | The lights, hoists, loads and truss sections for the run, ahead of its start. |

On the tape:

- A black line and a ring is a light. The ring is on the side it hangs, and the arrow is the way it points.
- A red line and a triangle is a hoist. A thin red line is another load.
- A double grey line is a joint between truss sections, or a corner. A dashed grey line is the middle.
- The small grey triangles say which edge is upstage.

Print the PDF at 100%, never "fit to page", then check that the 100 mm line at its start is right before you use it. A tape shows where things were drawn. It does not check the rig.

Corner and junction pieces have no tape. What hangs on side arms is on the tape of the upright they are clamped to.

## The Rigging menu

![Production ▸ Rigging](../images/rigging-menu.png)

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
| **Reset Rigging IDs** | Numbers the rig afresh, from the back of the plan forward, then left to right. Truss runs get Position IDs T1, T2…, other positions P1, P2…, and hoists Hoist IDs M1, M2…. Rigging points are renamed by kind (HP1, BC1, SB1, SP1…). |

**Production ▸ Rigging Reports ▸** has **Load Overview**, **Rigging Report…**, **Structural Analysis**, **Hoist Report**, **Boom Check** ([side arms](hanging-positions.md#side-arms-and-pipe-ladders)), **Show Loads in Plan** and **Truss Build Tapes…**, described above.

## Limits

- All loads are planning estimates. The Rigging Report works out each run as a simple beam, except that hoist loads on [joined trusses](#trusses-joined-to-one-another) come from [Structural Analysis](#structural-analysis), which works out joined trusses and towers together. Neither works out wind on a hung rig. Neither has dynamic analysis (a load case's Moving factor is only a multiplier you choose), no shock loading, and no sign-off. Load passes between pipes and trusses only where you [link them](#trusses-that-rest-or-hang-on-one-another), with each crossing taken as rigid.
- Hoists are treated as rigid supports, all level. In reality chains stretch and hoists run at slightly different speeds, so on a run with three or more hoists the shares can differ from those shown. **Hoists out by** in a [load case](#load-cases) shows by how much, in Structural Analysis. Curved and cornered runs are worked out as if unrolled into a straight line, except with a [support lost](#load-cases).
- Load cases do not change Object Info, the Load Overview, bridle leg pulls on the plan, Manage Bridle Parts, kinetic winches or fly-system linesets. Only one support or leg is lost at a time.
- Truss span checks need a separate manufacturer's load table. Stock lengths and masses alone cannot establish permitted loads.
- The hoist body is schematic. Verify the configuration and all weights with a qualified rigger.
- The lineset balance leaves out hoists on the batten and other runs resting on it.
- Cables on towers, ladders and corner blocks, and cable trays hung from a truss, aren't counted as load. Nor are cable breakouts.

## See also

- [Rigging tools](tools-rigging.md)
- [Hanging positions](hanging-positions.md)
- [Paperwork](paperwork.md)
- [Cables and power](cables-power.md) (hoist motors)
- [GDTF and MVR](gdtf-mvr.md) (hoists and truss in MVR)
