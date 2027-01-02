# Rigging tools

[← Guide](README.md)

The **Rigging** tool set draws truss and lighting pipes, hangs them from hoists and rigging points, and puts loads on them. Open it from the set switcher at the bottom of the **Tool Sets** palette. The workflow, the load calculations and the **Rigging** menus are in [Rigging](rigging.md); pipes, booms and other hanging positions in [Hanging positions](hanging-positions.md).

None of these tools has a default key; give them one in the Workspace Editor (see [Workspaces](workspaces.md)). `U` `I` `O` `P` `[` `]` step the Tool bar's mode groups; the button at the right of the Tool bar opens the tool's preferences. These tools work in Top/Plan.

## Straight Truss

![The Straight Truss tool's modes on the Tool bar](../images/tools-rigging-truss.png)

Draws a truss run or a tower.

| Group | Modes |
|---|---|
| 1 | Run · Tower |
| 2 Run shape (Run only) | Straight · Cornered · Arc |
| 3 Profile | Box Truss · Triangle Truss · Ladder Truss |
| 4 Which way up (triangle and ladder runs) | Point up · Point down · Point to the left · Point to the right, or On edge · Flat |

- **Straight:** click the start, then the end (`Shift` constrains the angle; `Tab` types a length and angle).
- **Cornered:** click the start, then each corner; double-click or press `Return` at the end.
- **Arc:** click where the curved run starts, where it ends, then how far its middle bows out, to either side.
- **Tower:** click where the tower stands, then the way it faces.

Preferences: **Width** of the truss, and **Z** (the run's height; in Tower mode, **Height**). Runs are counted in stock sections (3 m, 2.5 m, 2 m…).

## Lighting Pipe

Draws a lighting pipe or a boom: a hanging position that lighting devices hang on.

| Group | Modes |
|---|---|
| 1 | Pipe · Boom |
| 2 Run shape (Pipe only) | Straight · Cornered · Arc |

Pipes are clicked as for the Straight Truss above. A boom is clicked from end to end in the same way and stands on the floor. Preferences: **Diameter** (pipes only) and **Z** (height).

## Side Arm

Clamps short level pipes to a boom, a truss tower or a drop pipe, for lights beside the stage. Click the boom, then click the way the arm points.

| Group | Modes |
|---|---|
| 1 | One Side · Both Sides |

Preferences: **Length**, **Height** (above the layer's floor), **Arms** (how many, one above another) and their **Spacing**. **Both Sides** puts an arm pointing the other way at each height too. All of them are made in one undo step and named after the boom ("Boom 1 Arm 1"). See [Side arms and pipe ladders](hanging-positions.md#side-arms-and-pipe-ladders).

## Pipe Ladder

Places a frame of two upright pipes with rungs between them, which lights hang on. Click the middle of the ladder, then click the way its rungs run.

| Group | Modes |
|---|---|
| 1 | Hung · Standing |

- **Hung:** click on a pipe or truss and the ladder hangs from it, at its height, and its load passes to it. Anywhere else its top is at **Top (Z)**.
- **Standing:** it stands on the floor on two feet.

Preferences: **Width** (between the uprights), **Height**, **Rungs** and **Lowest Rung** (above the foot of the uprights).

## Curved Truss

Lays an arc or a whole circle of truss as a run of curved segments. Pick **Circle** or **Arc** in the Tool bar's mode group (`U` steps it), then click the centre and click where the truss starts: the distance between them is the radius (rounded to a stock radius, 1 to 10 m, unless **Stock radius** is off) and the direction is where it begins.

Preferences: **Sweep** (an arc's angle, counter-clockwise; negative is clockwise), **Segments** (auto makes one per quarter circle; no segment can turn through more than 180°), **Width**, **Z**, the truss profile and a **truss type** from the library (its profile, width, weight and hardware). The segments are named Curve 1.1, 1.2… and are laid as one undo step.

Each segment is an ordinary curved run: it is rated and hung with hoists like any other, counts in the Truss Inventory as arc sections (a quarter-circle segment is a stock 90° section; the four of a ring list as one line, quantity 4), and carries loads. Selecting a ring and moving it moves all of it.

## Truss Grid

Lays a truss grid, which riggers call a mother grid: main trusses one way, cross trusses the other, and hoists along the mains. Quick Search finds it by either name.

| Group | Modes |
|---|---|
| 1 | Straight · Round |
| 2 | Two Corners (Centre and Edge when round) · By Size |
| 3 | Mains Across · Mains Up the Page (straight only) |
| 4 | Cross on Top · Cross Hung Under |

- **Two Corners:** click two opposite corners. They are on the centrelines of the outer trusses.
- **By Size:** click once for the lower left corner; the grid is **Width** × **Depth**.
- **Turn** turns the whole grid to suit a stage or roof that isn't square to the page. **Cross lean** sets the cross trusses up to 60° from square to the mains, for a skewed grid.
- **Round:** rings of curved truss with straight cross trusses out from an opening in the middle. Click the centre, then the edge; or set a **Diameter** and click the centre. Set the **Opening radius** and **Rings every**. **Cross every** is measured at the edge, and a small opening has only as many cross trusses as fit round it. Each ring is two half circles, or four quarters on a large one. Each of those has at least three hoists, set in from its ends and evenly spaced round the ring, so it hangs level on its own.

![A round truss grid beside a skewed one](../images/new-truss-grids.png)

Preferences: **Mains every**, **Cross every** and **Hoists every** (the furthest apart each may be: the trusses and hoists are spread evenly, with one at each end), **Rated load**, **Z** (the mains' height) and a **truss type** from the library. The hoist model is the one last chosen for the Hoist tool from the library, when its rated load still matches.

To keep a grid's settings for next time, save them by name with **Presets** in its preferences ([tool settings](tools-basic.md)).

The grid is made in one undo step as ordinary truss runs, named Grid 1 Main 1 (Grid 1 Ring 1.1 when round), Grid 1 Cross 1…, and ordinary hoists, so each can be moved, retyped or deleted afterwards. Each cross truss rests or hangs on every main (see [Trusses that rest or hang on one another](rigging.md#trusses-that-rest-or-hang-on-one-another)), so its load reaches the hoists. The cross trusses are a truss width above or below the mains. A hoist placed under a rigging point hangs from it.

The grid is a planning layout: check the trusses, their joints and every load with a qualified rigger.

## Hoist

Hangs a pipe or truss from a chain hoist.

| Group | Modes |
|---|---|
| 1 | Single · Distributed |

- **Single:** click on a pipe or truss to put a hoist there.
- **Distributed:** click where the first and last hoist go; the rest go evenly between.

A hoist placed under a rigging point hangs from it. Where trusses lie over one another, it picks up one below its hook height. Preferences:

- Distributed mode: **Hoists to insert** (2–100).
- **Rated load (kg)**.
- **Rigging point**: the height of the point it hangs from (0: not set).
- **Drawn as**, for a hoist from the library: **Its model** or **Circle and cross**. See [How a hoist is drawn](rigging.md#how-a-hoist-is-drawn).

## Rigging Point

Places a house point, beam clamp, steel beam or spreader beam. Pick the kind in the Tool bar's mode group (`U` steps it): **House Point**, **Beam Clamp**, **Steel Beam** or **Spreader Beam**; picking one fills in its usual rating, length and weight. Click to place it. Hoists placed under it hang from it.

Preferences: **Rating (kg)** and **Height**; for a steel or spreader beam also **Length** and **Rotation**.

## Rigging Origin

Click to place a named reference point that hoists and rigging points are measured from, as riggers mark out a floor. It draws a ringed cross with its two axes: **SL** (stage left) and **US** (upstage). Turn the axes with **Rotation** in Object Info. See [Rigging origins](rigging.md#rigging-origins).

## Bridle

Hangs a hoist, or a rigging point carrying a dead-hang, from two to four points instead of one. Click the hoist or point, then click where each leg meets the steel.

![A truss on bridles, in 3D](../images/new-bridle.png)

| Group | Modes |
|---|---|
| 1 | Two-Leg · Three-Leg · Four-Leg |
| 2 | Click Anchors · By Span |
| 3 | To Steel · Reversed |

- **Click Anchors:** one click for each leg.
- **By Span:** the second click only gives the direction, and the anchors go evenly round the hoist, **Span** apart.
- **Reversed:** the hoist hangs from one point, and the legs spread from its hook down to the load. Near the pipe or truss it carries, a click goes onto it.

Preferences: **Apex Below Steel** (reversed, **Apex Above Load**) and **Span**. Using the tool again on the same hoist replaces its bridle. See [Bridles](rigging.md#bridles).

## Insert Load

Puts a load on a pipe or truss. Click on the pipe or truss where the load goes. No mode groups. Preferences: **Weight (kg)** and **Spread over** (the length the load spreads along; 0 makes a point load).

Loads can also be added from **Production ▸ Rigging ▸ Add Point Load at Selection…** and **Add Distributed Load at Selection…**.

## Rigging Accessory

Puts a **Shackle**, **Spanset** (round sling), **Steel** (wire-rope sling), **Bridle** set, **Counterweight** or **Ballast** on the rig, so its mass counts. Pick the kind in the Tool bar's mode group (`U` steps it); preferences are the **Count** and the **Each (kg)** mass, which picks up a generic estimate when the kind changes. Replace the estimate with the real mass of the item being used, and keep its rating from its own certificate: VectorCraft only adds the mass.

- Click a **hoist**: the accessories hang on it, and their mass is dead load on its rigging point (with the hoist and chain).
- Click a **pipe or truss** elsewhere: they are laid there as a load on the run, carried by its hoists like any inserted load.

Each click is one undo step. See [Rigging accessories](rigging.md#rigging-accessories).

## Limits

- Cornered truss is a mode of the Straight Truss tool. Corner and junction blocks between curved segments are placed separately with the position tools' junction mode.

## See also

[Rigging](rigging.md) · [Hanging positions](hanging-positions.md) · [Lighting tools](tools-lighting.md) · [Lighting devices](lighting-devices.md)
