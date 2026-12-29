# Building Shell tools

[← Guide](README.md)

The **Building Shell** tool set draws the venue's walls and puts doors and windows in them. Open it from the set switcher at the bottom of the **Tool Sets** palette. The whole workflow (wall styles, joins, components, editing in Object Info) is in [Walls](walls.md).

`U` `I` `O` `P` `[` `]` step the Tool bar's mode groups; the button at the right of the Tool bar opens the tool's preferences. These tools work in Top/Plan.

## Wall (`9`)

![Wall Tool Preferences](../images/tools-building-shell-wall-prefs.png)

Draws walls, one segment per click, joined where they meet.

- **Straight:** click to start, then click each corner; double-click or press `Enter` to finish.
- **Arc:** click the start of the curved wall, then its end, then a point its curve passes (up to a half circle). The next wall starts at its end.

| Group | Modes |
|---|---|
| 1 | Straight · Arc |

**Style** on the Tool bar picks the wall style for new walls, or **Unstyled**.

Preferences:

- With a style: its thickness and height, for reference.
- Unstyled: **Components** (None, or a build-up such as Stud partition, Plastered block or Cavity wall), **Thickness** (shown, not set, when a build-up is chosen, as the build-up decides it) and **Height**.

Walls that meet join by themselves. To join two that don't, select both and choose **Modify ▸ Join** (`⌘J`), or **Join Walls** from the right-click menu.

### Component join

Every layer of a wall has a **P** (join priority) beside it in Object Info and in the Wall Style editor. At a join, a layer runs on through the layers of lower priority of the wall it meets, until it reaches a layer of the same or higher priority; with every priority at 0, each layer simply stops at the face.

**Modify ▸ Component Join** (also on the right-click menu) does the whole job for a selection:

- **Two walls with layers**: joins them as **Join** does (L, T or X), then gives each layer that has a namesake in the other wall a priority of 1 plus its depth in from the nearer face, and the rest 0. A core then runs on through the other wall's finishes to meet its own core, and the finishes stop at the face. If no names match, the thickest layer of each stands in for a core. Where the walls are mitred in an L, equal build-ups already meet layer to layer; a layer runs on only where the geometry leaves something for it to cross.
- **Two slabs** on one layer at the same level and thickness: united into one slab (the first keeps its place); holes stay where the other slab does not cover them. Slabs that do not touch, or differ in level or thickness, are refused.
- **A roof and walls**: each wall lying wholly under the roof gets its top set to the roof's underside, level under a flat roof, sloped or gabled under a pitched one (the walls' Top End and Peak settings). A wall outside the roof, curved, or a curtain wall is left.

Nothing is changed when a join can't be made, and a successful one is a single undo step. Priorities are your own choice: edit them in Object Info afterwards.

## Door (`⌥⇧D`)

Click on a wall, on the side the door should open to. The door goes in at the point clicked; change its swing afterwards in Object Info.

A wall on the active layer comes first. A wall on another design layer is found too when **View ▸ Layer Options** lets you snap to it; the door is part of that wall, so it is on the wall's layer, and the status line names it. In a shared project, the wall or its layer has to be checked out to you. The Window tool does the same.

**Style** on the Tool bar picks a door and window style, **Unstyled**, or **New Style from This…** to save the current settings as a style.

| Group | Modes |
|---|---|
| 1 Hinge | Hinge at start · Hinge at end |
| 2 | Double (on/off): a pair of leaves |

Preferences: **Width** and **Height**.

## Window (`⌥⇧W`)

Click on a wall to put a window in it there. **Style** on the Tool bar works as for the Door. No mode groups. Preferences: **Width**, **Height** and **Sill** (height of the bottom of the window).

On Windows and Linux the Window tool's key is `⇧D`.

## Stair

Draws a flight of stairs between two corner clicks. Click one corner of the footprint, then the opposite one; the stair climbs along the box's depth from the first click's side.

| Group | Modes |
|---|---|
| 1 | Straight Stair · L Stair · U Stair · Winder Stair |
| 2 | Turn Left (on/off, for L, U and winder stairs; the default turns right) |
| 3 | Handrails (on/off): rails on both long sides |

Preferences: **Total Rise** (floor to floor), **Tallest Riser** (the rise is divided into equal risers no taller than this) and, for a straight stair, **Landing** (a flat landing at the top).

The Tool bar shows the number and height of the risers and the going that gives a **2R + G** of 630 mm. This is the old rule of thumb that twice the riser plus the going is comfortable between 550 and 700 mm. It is guidance for laying out steps, **not a code check**: the rules where the stair is built decide.

In plan the stair shows its treads, a cut line across the flight and an arrow up with the number of risers and the rise. L, U and winder stairs show the landing or the winder treads. In 3D the steps stand on the floor, with rails where set. Object Info changes the width, depth, turn, second flight, winders, landing, rail height and the maximum riser, and shows the **Step Rule** line for the stair. A stair exports to IFC as an `IfcStair`. It is the same object as the **Stairs** kind of the [Stage Deck](stage-decks.md) tool.

## Railing

Draws a railing that stands on its own, for balconies, terraces and platforms. Click where it starts, then each corner, and double-click or press `Enter` at the end. Finish on the first post to close it into a loop.

![A railing of each kind, one climbing a stair](../images/new-railing.png)

| Group | Modes |
|---|---|
| 1 | Rails · Balusters · Glass · Solid Panels · Open |

Preferences: **Height**, **Post every** (the most between two posts), **Stands at** (the height of what it stands on, such as a balcony) and **Colour**.

A post stands at every corner and end, with the rest spaced evenly. In Object Info:

- **Rise to the End** makes the railing climb evenly from its first post to its last, for a stair or ramp.
- **Rails Below Top** or **Most Between Bars** sets how closely the infill is spaced.
- **Toe Board** adds a board along the foot. Set it to 0 for none.
- **Add Opening** leaves a gap to walk through.

It counts posts, bays, rails, panels and balusters. The Site Equipment report lists railings, and a worksheet can read `PARAM('Posts')`, `Bays`, `Panels`, `Balusters`, `Rail length`, `Openings`, `Height`, `Rise` and `Style`. A railing exports to IFC as an `IfcRailing`.

Sizes and weights are generic. Check the height, the gaps and the strength against your building code and supplier.

Stage decks and stairs have handrails of their own: see [Stage decks](stage-decks.md) and [Stair](#stair).

## Slab

Draws a floor slab: a flat plate with a thickness and a top elevation.

| Group | Modes |
|---|---|
| 1 | Draw Boundary · Pick in Walls |

- **Draw Boundary:** click each corner; double-click, press `Enter` or click the first corner again to finish.
- **Pick in Walls:** click inside a room of walls on the active layer. The slab takes its edge from the inside faces of the walls round that point, doors and windows not breaking it. It needs a closed ring of walls; clicking in a wall or outside the building places nothing.

Preferences: **Thickness** (200 mm to start) and **Top at** (the height of the slab's top above the layer; the slab hangs down from there).

In plan the slab is hatched and labelled with its thickness and elevation, and each hole is outlined and crossed. In 3D it is a solid plate with its holes cut through. **Add Hole** in Object Info puts a rectangular opening in the middle (for a stairwell or shaft), and its area, volume and thickness are read there; **Remove Last** takes the last hole away. A slab exports to IFC as an `IfcSlab` of the floor type with its area and volume, and reports through worksheets (`AREA`, `VOLUME`, `THICKNESS`, `ELEVATION`).

### Reshape a slab, roof or space

Select it and drag any corner of its outline or of a hole. The **Reshape** tool (`-`) does the rest:

- **Add Vertex** puts a corner on the edge you click, and **Delete Vertex** takes one away. Three are the least.
- **Move Edge** drags one side of the outline or of a hole.
- **Marquee Vertices** drags several corners together. To move a hole, drag a box round its corners, then drag any one of them.

A gable or hip is worked out again from its new outline.

## Column

Stands a round or square column where you click.

| Group | Modes |
|---|---|
| 1 | Round Column · Square Column |
| 2 | At Wall Joins (on/off): the click snaps to the nearest wall corner or end within 1 m |
| 3 | To Ceiling (on/off): take the height from the floor-to-ceiling height of the layer's story |

Preferences: **Diameter** (or **Width** and **Depth** for a square one), **Height**. With **To Ceiling** on and the layer on a story that has a floor-to-ceiling height, the column takes it; otherwise the height set here is used. In plan the column is a solid with a centre mark; in 3D a post from its foot up. Object Info changes the shape, size, rotation, height and foot elevation, and warns about a very short or very slender column (a prompt to ask an engineer, not a check). A column exports to IFC as an `IfcColumn`, and reports `WIDTH`, `DEPTH`, `HEIGHT` and `SHAPE` through worksheets.

## Structural Member

Draws one straight beam, joist, rafter or brace between two points, or stands a post where you click.

| Group | Modes |
|---|---|
| 1 | Between Two Points · Post |
| 2 Section | I-Beam · Channel · Angle · Box Tube · Round Tube · Solid · Round Bar |

Preferences: the **Material** (steel, aluminium, timber or concrete), the section's sizes, and **Starts at** and **Ends at** (or a post's **Height**). Choosing a section starts it at a plain generic size.

In Object Info:

- **Heights To** says what the two heights measure: the **Top**, **Centre** or **Underside** of the section. Give the ends different heights for a rafter or brace.
- **Roll** turns the member about its own length. **Other Hand** swaps the sides of a channel or angle.
- It shows the length, slope, section area, volume and weight.

Drag an end with the Selection tool to reshape it. In plan a member is its outline with a centre line, and a post is its section, filled.

A worksheet can read `PARAM('Section')`, `Size`, `Material`, `Length`, `Width`, `Depth`, `Slope`, `Weight`, `Weight per metre`, `Start height` and `End height`. A level member exports to IFC as an `IfcBeam`, a sloping one as an `IfcMember` and a post as an `IfcColumn`.

Sections are drawn with square corners, so a rolled section's weight comes out a few per cent under its maker's figure. VectorCraft doesn't check a member's strength: that is for an engineer. Members don't cut or join each other where they meet.

## Roof

Puts a roof over a building: flat, gable or hip, or a single sloping face. A gable, hip or face can have dormers.

| Group | Modes |
|---|---|
| 1 | Draw Roof · Place Dormer |
| 2 | Draw Boundary · Pick in Walls (with Draw Roof) |
| 3 | Flat Roof · Gable Roof · Hip Roof · Roof Face (with Draw Roof) |

Preferences: **Pitch** (gable and hip, in degrees from level), **Overhang** (how far the eaves reach past the outline), **Thickness** (measured straight down) and **Eaves at** (the height of the roof's lowest edge above the layer).

- **Draw Boundary:** click the corners of the building; double-click, press `Enter` or click the first corner to finish.
- **Pick in Walls:** click inside a room of walls. The roof takes the outer face of the walls (the room grown by the thickest wall) and its eaves at the top of the tallest wall.

A **flat** roof follows the outline exactly. A **gable** or **hip** follows it too: a plane rises from every edge at the pitch, and the planes meet in hips, ridges and valleys, so L, T and U shaped buildings, angled corners and short jogs are roofed as drawn. On a gable roof the end of each wing stays upright, so its ridge runs out to the end wall. An end is a wall between two walls that run back beside each other, and may have a jog or a cut corner in it: at least half of its width square to those walls, no deeper than two fifths of its width, and no wider than the two walls are long together. A triangle, or a corner cut off so far that less than that is left, is hipped.

A rectangular building is a special case: its ridge runs along **Ridge Direction** (at first the longest edge). A hip's ridge is shorter than the roof is long by the width of the roof, and a square building gets a pyramid. On other outlines the ridge direction only chooses which walls stay upright where two neighbouring walls could (a square gable tower).

### Sides

Each side of a gable or hip roof (one edge of its outline) can differ from the rest. Select the roof and click near the side's wall line or eaves with the Selection tool, or choose it under **Side** in Object Info, where sides are numbered round the outline and named by the way they face in the plan. The chosen side is marked in the plan.

- **Side Is**: **Automatic** follows the roof's form as above; **Hip** slopes the side down to its eaves; **Gable** stands it up. Gabled sides next to one another, between two walls that run back beside each other, make one end wall with its jogs.
- **Side Pitch**: this side's own slope. Where two slopes of different pitch meet, the ridge or hip moves toward the steeper one.
- **Side Overhang**: how far the eaves reach past this side.
- **Same as the Roof** clears all three.

A side set this way keeps its settings when corners are added or removed. A few combinations have no roof. Two sides that carry straight on into each other, or with only a short jog between them, can't have different pitches, or one be a hip and the other a gable, because the roof would have a step in it; and at least one side has to slope. The roof is then drawn without the sides' own settings, and Object Info says so. Draw such a building as two roofs.

**Drawings made before this changed:** a gable roof already drawn keeps its hipped ends where there is a jog or a cut corner (set those sides to **Gable** to stand them up). And a gable or hip over an outline that is not a rectangle used to cover the rectangle round it, which hung over the yard of an L-shaped building. Such a roof now opens with the new shape, and dormers that no longer fit are reported in Object Info. An outline that cannot be solved (one that crosses itself, or has more than 200 corners) keeps the covering rectangle, and Object Info says so.

In plan the roof shows its eaves, the walls below dashed, the ridges, hips, valleys and slope arrows, and a label with the form, pitch (or pitches) and eaves height. In 3D it is a thin shell, closed round its edges. Object Info changes the form, pitch, ridge direction, overhang, thickness and eaves height, and reads the ridge height and the roof's area (along its slope).

### Roof faces

A **Roof Face** is one sloping plane with your drawn outline as its boundary, with no overhang. It rises from the edge between the first two corners you click. **Eaves at** is the height of that edge. In Object Info, **Slopes Up From** chooses another edge (each is named by the side of the outline it is on). **Its lowest corner** lets the face rise any way you like: set the angle in **Rises Toward**, where 0° is right on the plan and 90° is up. **Pitch**, **Thickness** and **Eaves Height** change the plane, and **Add Hole** and **Remove Last** make openings, which you [move and reshape](#reshape-a-slab-roof-or-space) by their corners. A boundary that runs beyond the eaves edge, so that part of the face is lower than it, is flagged. In plan the eaves edge is drawn heavier, with an arrow down the slope.

### Dormers

There are two ways to add one, on a gable, hip or roof face:

- **By clicking:** in the Roof tool, choose **Place Dormer** in the Tool bar. Point at a slope to see the dormer, then click to put the middle of its front there. Where it will not fit, a cross and the reason show instead. **Width**, **Wall Height** and **Dormer Roof** for the next dormer are in the tool's preferences. The roof has to be on the active layer.
- **From Object Info:** select the roof and click **Add Dormer**. It puts a gable dormer with a window where there is room for one, on the slope facing the bottom of the plan first.

With the Selection tool, a selected roof has a handle at the front of each dormer: drag it to move the dormer on its slope. A dormer that fits stops where it would no longer fit. Each dormer has its own rows in Object Info:

- **Slope**: which slope it stands on, named by the way that slope faces in the plan.
- **Along Eaves**: the distance of its middle from the middle of that slope's eaves. **Up from Eaves**: how far its front is from the eaves, measured level.
- **Width** (outside) and **Wall Height** (at the front, from the main roof to the dormer's roof).
- **Dormer Roof**: **Gable**, or **Single Slope**, which must be at least 5° shallower than the main roof. **Dormer Pitch** is its own slope.
- **Window**: an opening in the front, with its width, height and sill (measured up from the main roof at the front).

The main roof is cut where the dormer passes through it. Walls are 100 mm thick and the dormer's roof is as thick as the main roof, flush with the walls. Dormers move, turn and mirror with their roof. A dormer that does not fit (off the roof, past a ridge, hip or valley, too near an opening in a face, running into another, or too low to open into the roof) is left unbuilt: the plan shows a crossed square where it was asked for, and Object Info says why. A window that does not fit its front is left out in the same way. **Remove** takes a dormer away.

The roof's area leaves out the openings and adds the dormer roofs; its volume adds the dormer walls. A worksheet can read `PARAM('dormers')`.

A roof exports to IFC as an `IfcRoof` of the flat, gable, hip or (for a face) shed type. With dormers it is an assembly: a roof `IfcSlab` for each plane, and for each dormer an `IfcRoof` made of its own slab and an `IfcWall`. The window is a gap in that wall's shape; no `IfcWindow` is written.

## Space

Marks a room as a named area with a number, a use and a ceiling height, and reports its size.

| Group | Modes |
|---|---|
| 1 | Draw Boundary · Pick in Walls |

- **Pick in Walls:** click inside a room of walls on the active layer; the space takes the inside faces of the walls (a column of wall inside the room is left out).
- **Draw Boundary:** click each corner; double-click, press `Enter` or click the first corner to finish.

Preferences: **Name**, **Use** and **Ceiling** for the next space. Spaces are numbered S01, S02 and so on from the ones already drawn; change the number, name, use, ceiling and floor elevation in Object Info, which also reads the **Area**, **Perimeter** and **Volume** (area times ceiling height).

In plan the space is a light tint with a dashed edge and a label of its name, number and area. The **Space Report** ([Paperwork](paperwork.md)) lists every space by number with its use, ceiling, area, perimeter and volume, totals each use and the whole building, and flags a number used twice or missing. It is not drawn in 3D views, being a volume for reports, but exports to IFC as an `IfcSpace`. For reports, a worksheet that lists objects of type `IfcSpace` can show `AREA`, `PERIMETER`, `VOLUME`, `NUMBER`, `USE`, `CEILING HEIGHT` and the object's name.

## Limits

- Walls, doors and windows are placed in Top/Plan only.

## See also

[Walls](walls.md) · [Resource Manager](resource-manager.md) · [Basic tools](tools-basic.md)
