# Rigging tools

[← Guide](README.md)

The **Rigging** tool set draws truss and lighting pipes, hangs them from hoists and rigging points, and puts loads on them. Open it from the set switcher at the bottom of the **Tool Sets** palette. The workflow, the load calculations and the **Rigging/Braceworks** menus are in [Rigging](rigging.md); pipes, booms and other hanging positions in [Hanging positions](hanging-positions.md).

None of these tools has a default key; give them one in the Workspace Editor (see [Workspaces](workspaces.md)). `U` `I` `O` `P` `[` `]` step the Tool bar's mode groups; the button at the right of the Tool bar opens the tool's preferences. These tools work in Top/Plan.

## Straight Truss

![The Straight Truss tool's modes on the Tool bar](../images/tools-rigging-truss.png)

Draws a truss run or a tower.

| Group | Modes |
|---|---|
| 1 | Run · Tower |
| 2 Run shape (Run only) | Straight · Cornered · Arc |
| 3 Profile | Box Truss · Triangle Truss · Ladder Truss |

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

## Hoist

Hangs a pipe or truss from a chain hoist.

| Group | Modes |
|---|---|
| 1 | Single · Distributed |

- **Single:** click on a pipe or truss to put a hoist there.
- **Distributed:** click where the first and last hoist go; the rest go evenly between.

A hoist placed under a rigging point hangs from it. Preferences:

- Distributed mode: **Hoists to insert** (2–100).
- **Rated load (kg)**.
- **Rigging point**: the height of the point it hangs from (0: not set).

## Rigging Point

Places a house point, beam clamp, steel beam or spreader beam. Pick the kind in the Tool bar's mode group (`U` steps it): **House Point**, **Beam Clamp**, **Steel Beam** or **Spreader Beam**; picking one fills in its usual rating, length and weight. Click to place it. Hoists placed under it hang from it.

Preferences: **Rating (kg)** and **Height**; for a steel or spreader beam also **Length** and **Rotation**.

## Insert Load

Puts a load on a pipe or truss. Click on the pipe or truss where the load goes. No mode groups. Preferences: **Weight (kg)** and **Spread over** (the length the load spreads along; 0 makes a point load).

Loads can also be added from **Spotlight ▸ Rigging/Braceworks ▸ Add Point Load at Selection…** and **Add Distributed Load at Selection…**.

## Limits

- Curved and cornered truss are modes of the Straight Truss tool; there is no separate curved truss tool.

## See also

[Rigging](rigging.md) · [Hanging positions](hanging-positions.md) · [Lighting tools](tools-lighting.md) · [Lighting devices](lighting-devices.md)
