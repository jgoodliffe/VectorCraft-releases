# Stage decks

[← Guide](README.md)

Build stages, risers, stairs, ramps and stage lifts from stock deck units, with a hardware takeoff of the legs, clamps, braces, guardrails and toe boards they need.

![Stage decks in plan](../images/stage-decks-plan.png)

## Draw a platform

The **Stage Deck** tool is in the **Event** tool set.

1. Choose the **Stage Deck** tool.
2. In the Tool bar, leave the kind menu on **Platform**. Turn the **Skirted** button on or off.
3. Click the tool preferences button at the right end of the Tool bar. In the **Tool Preferences** dialog, set **Height**, and pick a **Unit** size from the menu or type the unit width and depth beside it.
4. Click one corner of the deck, then the opposite corner.

The **Unit** menu offers common sizes: 2 × 1 m, 2 × 2 m, 1 × 1 m and 2 × 0.5 m, and 8 × 4 ft, 8 × 2 ft, 4 × 4 ft and 4 × 2 ft. It shows **Custom** for any other size.

A deck is drawn with dotted lines at the unit joints and its height. New decks go in the class **Scenery-Decks**.

You can also start from a maker's deck: in the Resource Manager's **Libraries** tab, the **Stage Decks** category lists stock decks. Using one picks the Stage Deck tool to build from that deck; the tool's unit list has them too. The stage keeps the deck's make, thickness, weight and rated load, which show in Object Info and the [Deck Schedule](paperwork.md). Change the unit to another size and it is a generic deck again.

### Draw a round platform

1. With **Platform** chosen, turn on the **Round** button in the Tool bar.
2. In the Tool Preferences dialog, set **Sweep**: 360° for a full circle, less for a sector (180° for a half-round thrust).
3. Click the centre, then click to set the radius. A sector faces the second click.

A round platform is a shaped deck: its units are cut to the curve and counted, as below.

## The kinds of deck

The kind menu in the Tool bar and the **Kind** row in Object Info offer:

| Kind | What it is | How to draw it |
|---|---|---|
| Platform | A level (or raked) deck. | Two corners. |
| Stairs | Steps rising across the depth to the deck's height. | Two corners. |
| Ramp | A slope rising across the depth to the deck's height. | Two corners. |
| Stage Lift | A telescoping mast on folding legs, with forks at a height. | Its middle, then the way the forks face. |

Stairs and ramps rise across the deck's depth, from its front edge to its back edge.

## Change a deck in Object Info

Select a deck to edit it in **Object Info**:

| Row | What it does |
|---|---|
| Kind | Platform, Stairs, Ramp or Stage Lift. |
| X, Y | The deck's corner. |
| Width, Depth, Height | Its size and the height of its top. |
| Unit Width, Unit Depth | The stock unit it is built from. |
| Units From | Shaped decks only: how far in from the left and the front of the outline the first whole unit starts. |
| Deck Thickness | Top to underside. The legs make up the rest of the height. |
| Deck | The maker's deck it is built from, or **Generic**. With one, **Rated Load** is its maker's figure for the deck alone, and **Weight** is the decks' weight, cut ones by their area, without legs or guardrails. |
| Rotation | Its angle in plan. |
| Handrails | Guardrails on the **Back**, **Left**, **Right** and **Front** edges. |
| Toe Boards | Platforms only: kick boards on any edge (see below). |
| Edge Curve | Platforms only: how far the middle of each edge bows out, or in when negative (see below). |
| Rail Height | Shown when it has handrails: the rail height (1100 mm to start with). |

### Change a platform's outline

**Curve an edge.** Type a distance beside the edge in **Edge Curve**, for example 1200 beside **Front** for a thrust that bows out
1.2 m. The edge becomes an arc, with a handle at its middle to drag. Type 0 to make it straight again.

**Add, move and delete corners.** Select the deck and choose the **Reshape** tool (`-`):

- **Add Vertex**: click on an edge. A rectangle becomes a shaped deck, with a handle at each corner. On a curved edge you get two edges on the same curve.
- **Move Vertex** and **Move Edge**: drag a corner, or an edge with both its corners.
- **Delete Vertex**: click a corner. The edges either side of it become one straight one. Three corners are the least.

Guardrails and toe boards stay on their edges. On a deck with a curved edge the stock units stay where they are, and only those at
the new outline are cut. On one with straight edges they are laid again from its left and front; **Units From** starts them
elsewhere, and they then stay put too. The outline can't cross itself. A
deck with more than 20 edges, such as a round one, can't be reshaped this way.

![A deck with its front bowed out](../images/stage-deck-curved.png)

### Rake a platform

Set **Rake Rise** to how much higher the back edge is than the front (a negative value makes the front higher). **Rake Slope** then shows the slope as 1:N and as a percentage.

### Skirted or on legs

Tick **Skirted** for a solid box down to the floor; untick it to show the top on legs in 3D.

A platform that is not raked, whatever its outline, also has a **Structure** row:

| Structure | What it is |
|---|---|
| Simple | A solid box to its top (the same as Skirted). |
| Border | A top on a closed frame round its edge. |
| Legs-Basic | A top on legs. |
| Legs-Braced | Legs with diagonal braces between them round the edge. Tick **Hide deck** to see the bracing without the top. |
| Deck Only | The top alone, with its legs marked in plan. |

With legs, more rows appear:

- **Leg**: the leg section (**Square**, **Round** or **Octagonal**) and its size.
- **Reference Spacing**: 0 puts a leg at every unit corner; any other value spreads legs evenly at the spacing nearest it.
- **Leg Total**: read only, how many legs.
- **Additions**: **None**, **Casters** or **Blocks** under the legs (not for Deck Only).
- **Skirt Drape** (a level deck, or a whole stage): cloth hung round the open edges of the sides you choose, with its own cloth, fullness, height and colour. On a stage it is left off where another deck as high, a ramp or steps stand against the edge. **Stock Skirt Width** counts the pieces to send. The **Drape Schedule** lists it. **Skirted** closes a deck in solid instead.
- **Openings** (a level deck): **Add Opening** cuts a hole, a grille, a recess or a section that lifts out, rectangular, round or many-sided. The deck's area, units, legs and weight leave out what is cut away, and a section that lifts out has its own line in the Deck Schedule. In a `.vwx` file a deck with openings goes as its drawing.
- **On Site Model**: tick **Stand on site model** to cut each leg to the ground under it. The top stays level at the deck's height, so sightlines, audio and everything standing on the deck are unchanged; each leg is as long as the [site model](site-objects.md)'s height under it allows (a leg on the floor where no model reaches). **Leg Lengths** lists them grouped by length, and warns where the ground is above the deck's underside (those legs have no length). The Site Equipment report adds a **Deck Legs** row for each such deck with its cut list.

Raked decks have no Structure row; they stand skirted or on legs at the unit corners.

![An L-shaped deck on legs in 3D](../images/stage-decks-legs-3d.png)

### Guardrails and toe boards

- Tick the edges in **Handrails** to add guardrails. They are drawn with their posts in plan, and with stanchions and top and middle rails in 3D.
- Tick the edges in **Toe Boards** to stand kick boards on the deck along those edges. They are drawn just inside the edge and follow a rake.

A shaped deck lists its edges by number instead (**Edge 1**, **Edge 2**… with each edge's length for handrails); **All** and **None** set every handrail at once.

## Stairs

For a deck of kind **Stairs**, Object Info works out the steps:

- **Tallest Riser** is 180 mm unless you change it. **Risers** shows how many that makes and how tall each is.
- **Going** is the depth of each tread. Type one and a straight stair becomes as deep as it needs to be.
- **Flights** breaks a straight stair with landings. They are as deep as the stair is wide unless you change **Landings**.
- **Lit Edges** adds a light strip along every step, with the length it takes. Winder steps have none.
- **Width at Top** narrows a straight stair as it climbs. **Curve** bows its steps: how far the ends of the bottom step sit behind its middle, or in front of it for a negative figure. The curve eases to a straight edge at the top, and **Going** adds the least tread depth it leaves.
- **Limits** checks every stair in the drawing against figures you set: tallest riser, least going, width and landing, and most risers without a landing. None is filled in, because they depend on where the stairs are. This is a planning check, not a code check.
- **Top Landing** sets a flat landing at the top of a straight stair (up to 60 % of the depth).

![Lit curved steps that narrow to the top](../images/feature-steps.png)

### Turn a stair

**Turn** offers **Straight**, **Turn Left**, **Turn Right**, **U-Turn Left** and **U-Turn Right**.

- For an L-shaped stair (**Turn Left** or **Turn Right**), the first flight runs up the depth to a square landing, then **Second Flight** sets the length of the flight after the turn. Make the depth longer than the width to leave room for the landing.
- Tick **Turn on winder steps** to turn on steps instead of a flat landing: three steps fanning round the inside corner for an L-shaped stair, or six steps fanning half a circle for a U-turn.

![An L-shaped stair](../images/stage-decks-lstair.png)

## Ramps

For a ramp, **Gradient** shows its slope as 1:N (its depth divided by its height). Make the ramp deeper to make it gentler.

## Stage lifts

To place a lift, choose **Stage Lift** in the kind menu, set **Height** in the tool preferences (the fork height, 1000 mm or more), click where its middle goes, then click the way its forks face. Its footprint is the spread of its outrigger legs.

| Row | What it does |
|---|---|
| Stored | Folds it: mast down, legs in, forks stowed. |
| Fork Position | **Up** (above the crossbar), **Down** (under it) or **No Forks**. |
| Fork Width | The inside width of the forks; 0 hides them and keeps the crossbar. |
| Orientation | **Horizontal** (forks flat) or **Vertical** (forks upright). |
| Mast | Number of sections and the length of each. |
| Maximum Height | Read only: the highest the forks reach with every section out. A warning shows when the height is more than that. |
| Load | What it carries and its weight in kg. |
| Capacity | Its safe working load in kg. A warning shows when the load is over it. |

## Hardware takeoff

A platform's Object Info ends with a planning takeoff:

- **Units**: how many full units, and how many cut units where the deck is not a whole number of units.
- **Smaller Decks**: tick the smaller sizes you have, half as wide, half as deep or both (1 × 1 m, 2 × 0.5 m and 1 × 0.5 m beside 2 × 1 m). They go along the right and back edges in place of cut units wherever they fit exactly, and are drawn and scheduled by size. Tick the **triangle** sizes too if you have triangular decks: half a unit, or half a 1 × 1 m, cut corner to corner. On a shaped deck they and the smaller decks make up the units its edge crosses, so a corner off at 45° needs no cut decks. An edge at another angle, or a curve, is still cut. Long triangles are left- or right-handed: the count is of both together.
- **Hardware**: legs, deck clamps (two along every seam between units) and, for decks 1000 mm or higher, cross braces. A platform with no structure set counts four legs a unit.
- **Guardrails**: the total rail length and the number of posts (about one every 1.5 m, plus one).
- **Toe Boards**: the total toe board length.

These are planning figures, not a maker's pull list. Check them against your deck supplier.

## Stage plugs

A **stage plug** is a free-form piece of stage, made to fill a gap that stock decks can't.

1. Choose the **Stage Plug** tool in the **Event** tool set.
2. In the Tool bar, choose the structure. Leave **One Piece** on for a piece made to fit, or turn it off to cut the outline from the Stage Deck tool's stock units.
3. Click each corner of the outline. Double-click, press `Enter` or click the first corner to finish. The outline can't cross itself.

Its corners and edges [change like any platform's](#change-a-platforms-outline). In Object Info, **Width** and **Depth** stretch the whole outline. A plug in one piece has no unit corners, so its legs are spread at the **Reference Spacing** and stand along every edge.

## Make a deck from a shape

1. Draw any closed shape for the outline (a polygon, a rectangle, a circle).
2. Set the height and unit in the Stage Deck tool's preferences, and its Skirted button (the command uses them).
3. Select the shape and choose **Production ▸ Event ▸ Create Deck from Shape**.

Each selected closed shape is replaced by a platform of its outline, its units cut to the shape. It is one undo step.

## Replace decks with stock symbols

When a supplier's decks are in the drawing as symbols, you can swap your decks for them so that they count as those stock items.

1. Bring the stock deck symbols into the drawing first (from a library).
2. Select the decks.
3. Choose **Production ▸ Event ▸ Replace with Stock Symbols…**.
4. The dialog lists each category of identical decks once (same size, height, shape, structure, legs, railings and toe boards), with how many there are. For each, choose a symbol in **Replace with Symbol**, or click **Keep** or **Delete**.
5. Click **OK**.

Each replaced deck becomes an instance of the symbol where it stood, turned as it was, in its layer and class, with its records. The whole change is one undo step.

## Limits

- Structure (border, braced legs, casters and so on) applies only to rectangular platforms that are not raked.
- Stairs and ramps have no structure, toe boards or unit takeoff.
- The hardware counts are typical planning figures, not a maker's.
- VectorCraft ships no makers' deck symbols for Replace with Stock Symbols; bring in your own.

## See also

- [Event design](event-design.md) (Create Stage… and Create Stair… in the Event menu)
- [Soft goods](soft-goods.md)
- [Event tools](tools-event.md)
- [Symbols](symbols.md)
