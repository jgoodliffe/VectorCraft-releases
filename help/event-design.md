# Event design

[← Guide](README.md)

Lay out a room for an event: banquet tables with their chairs, theatre seating with aisles and a rake, and the room, stage, screen and views around them. Then check the seat count against the exits and seat a guest list.

![A ballroom: a stage, theatre seating and two rows of dressed round tables](../images/event-design-room.png)

## The tools and commands

| What | Where |
|---|---|
| **Table and Chairs** tool | Furn/Fixtures tool set |
| **Dance Floor** and **Buffet** tools | Furn/Fixtures tool set: [how to use them](tools-furn-fixtures.md#dance-floor) |
| **Seating Layout** tool | Event tool set (with Soft Goods and Stage Deck) |
| Room, stage, stair, screen, lectern and views | **Production ▸ Event ▸** |
| Seat count against the exits and the floor | **Production ▸ Event ▸ Event Capacity and Exits** |
| Guest list | **Production ▸ Event ▸ Import Guest List…** |
| Reports | **Production ▸ Lighting Reports ▸ Place Report on Layer ▸ Event Seating** and **Seating Report** |

None of these tools has a default key. Tables, dance floors and buffets go in the class **Event-Tables** and seating layouts in **Audience-Seating**.

## Place tables and chairs

1. Choose the **Table and Chairs** tool.
2. In the Tool bar, pick the shape and set its size and the number of chairs (0 to 24).
3. Click to place one table, with its chairs facing it.

The Tool bar shows how many tables and seats the next click places. Changing the shape resets the size and chairs to that shape's usual values (your grid stays).

| Shape | Default | Chairs |
|---|---|---|
| Round | 1800 diameter, 10 chairs | Ringed round the table |
| Rectangular | 1830 × 760, 6 chairs | **Both sides** (an odd one goes at the front), **Sides and ends** (one at each end as well) or **One side** (all behind the table, facing the room: a top table) |
| Cocktail (high) | 800 diameter, 1100 high, no chairs | For standing guests |
| Crescent | 1800 diameter, 6 chairs | Round the back two-thirds; the front stays open to face the stage |
| Serpentine | 3000 outer radius × 760 wide, 4 chairs | A 60° piece of a ring, seated on its outer side; put several end to end for a snake or a circle |

Round, cocktail and crescent tables take a **Diameter**; serpentine tables an **Outer Radius** and **Width**; rectangular tables a **Length** and **Width**.

### Lay out a grid of tables

1. With the Table and Chairs tool, set **Grid:** to the number of tables across and back.
2. Set the two **Spacing** values: the centre-to-centre distance across and back. The default leaves room for the chairs plus a 1.5 m gangway between tables.
3. Click where the first table goes. A preview follows the cursor.

The whole grid is one undo step. Tables are numbered on from the highest table number already in the drawing, and the status bar tells you how many seats the room now has.

![The Table and Chairs tool's options in the Tool bar](../images/event-design-tables-tool.png)

### Dress a table

Select a table and use **Object Info**:

| Field | What it does |
|---|---|
| Table Number | The number drawn in the middle; guest lists match on it |
| Shape, X, Y, Rotation, size | As in the Tool bar. Changing the shape resets size and height |
| Chairs On | Rectangular tables only: which sides take chairs |
| Table Height | 750 by default (1100 for cocktail tables) |
| Chairs | 0 to 24 |
| Guests | One name per line, in chair order. Tick **Show names by the chairs** to draw them in plan |
| Linen | Tick for a cloth, pick its colour. Tick **To the floor**, or untick it and set **Linen Drop** (how far it hangs below the top) |
| Place Settings | A plate, fork and knife at each chair |
| Top Symbol | Draw a symbol from the file (for example a table from the library) for the top in plan, instead of the table's outline. The chairs still draw as usual |
| Chair Width, Chair Depth | The chair's footprint (450 × 450 by default) |
| Chair Gap | From the table edge to the front of the chair: pull chairs in or push them back |
| Room Seats | The seated total for the whole drawing, and how many are at tables |

Tables draw in plan and in 3D (top, legs, seats and backs, and the linen). Place settings draw in plan only.

## Lay out theatre seating

1. Choose the **Seating Layout** tool.
2. In the Tool bar, set **Rows** and **Seats per row**, and tick **Curved** and **Centre aisle** as needed. The Tool bar shows the seat count.
3. Click the front-centre of the first row.
4. Click towards the stage. The seats face that point. With **Curved** on, the rows bend round it (the distance between your clicks is the first row's radius) and each row back gets two more seats.

The defaults are 8 rows of 16 with a centre aisle (only added when a row has at least four seats).

### Edit a layout

Select the layout and use **Object Info**:

| Field | What it does |
|---|---|
| X, Y, Rotation | The front-centre of the first row and its turn |
| Rows, Seats (Front Row) | Up to 60 rows and 120 seats |
| Added per Row | Seats added each row back (0 to 10) |
| Seat Width, Seat Depth | The seat footprint (500 × 500 by default) |
| Row Spacing | Back to back (900 by default; never less than the seat depth) |
| Curve Radius | The first row's radius; 0 for straight rows |
| Aisle Width | 1100 by default |
| Rise per Row | The rake: each row stands this much higher than the one in front, in 3D too |
| Aisles After Seat | Where the aisles go, as seat counts from house left in the first row, e.g. `6, 12` |
| Removed Seats, Wheelchair Spaces, Companion Seats | Places by seat name, e.g. `A1, A3-5, C12` |
| Capacity | Chairs including companion chairs, plus wheelchair spaces |
| Boundary | Whether the layout is clipped to a shape; **Clear** removes the clip |
| Stage Distance, Stage Height | The sightline point of focus (see below) |
| Sightlines | The result of the sightline check, with **Auto-Rake** |
| Rows Lettered | The first and last row letters. Rows run A, B, C… (I and O are skipped), then AA, BB… |
| Staggered | Every other row moved half a seat, so each seat looks between the two in front |
| Seat Numbers | **1, 2, 3… from house left**, **1, 2, 3… from house right**, or **Odd house right, even house left** |
| Show Numbers | Draw each seat's number in it |

### Remove seats and mark wheelchair spaces

With the **Selection** tool:

- Double-click a seat to take it out. Double-click its place again to put it back. The other seats keep their numbers.
- ⌥-double-click a seat to make it a wheelchair space (drawn as a dashed clear floor with a chair symbol), or back into a seat.

Companion seats are set in Object Info (**Companion Seats**); they are drawn with a `C` and count in the capacity.

### Renumber seats by hand

1. Choose the **Seating Layout** tool and tick **Renumber seats** in the Tool bar.
2. Set **Start at:** and, if you want, a **Row letter:** to give the seats. Leave the letter empty to keep each seat's own row letter. The Tool bar shows the next name.
3. Click seats in the order you want them numbered. Each click is one undo step and turns on the layout's seat numbers.

Click **Start Over** to count from the start number again; it also puts every hand-numbered seat on the active layer back to its row's numbering. Removed seats and wheelchair spaces can't be numbered. The layout must be on the active layer and unlocked.

### Clip seating to a shape

1. Draw a closed shape (rectangle, polygon, circle and so on) round the seats you want to keep, on the same layer as the layout.
2. Select the layout and the shape (just those two).
3. In Object Info, click **Clip Seating to Shape**.

Only the seats inside the shape stay. The shape is used up (deleted). To undo the clip later, click **Clear** next to **Boundary**.

### Check sightlines and set the rake

Select a seating layout. In **Object Info** set **Stage Distance** from row A
to the focus point and **Stage Height** above row A’s floor. The defaults
are 3000 and 900 mm. The section assumes eyes 1150 mm above each row floor.

The C-value measures how far the line from the viewer to the focus point
passes above the eyes of the previous occupied row. Cleared or clipped
rows still contribute their distance and rise. A row of wheelchair spaces
counts as occupied. The calculation needs two occupied rows and excludes
side-to-side obstructions.

**Sightlines** shows the smallest C-value, the worst row and a rating:

| Rating | Smallest C-value |
|---|---|
| Excellent | 120 mm or more |
| Good (staggered) | 90 to 119 mm |
| Marginal | 60 to 89 mm |
| Obstructed | under 60 mm |

Choose **Worst pair** to follow the lowest clearance, or select a row to
inspect it. The stage is on the left of the graph. The two axes use
different scales. **Copy sightlines** puts the occupied rows on the
clipboard as tab-separated values for a worksheet. The last column
shows how many of the chairs are companion seats.

Below 120 mm, **Auto-Rake** offers the smallest uniform rise in 5 mm steps
that reaches the target in this section. Click once to set **Rise per Row**.
Undo restores the previous setting.

## Build the room with Production ▸ Event

Each command opens a small dialog, keeps its settings for next time, and makes its objects as one undo step. They work on a design layer, not a sheet.

![The Production ▸ Event menu](../images/event-design-menu.png)

While one of these forms is open, the view shows the outline of what it will make.

### Create Room…

Choose **Production ▸ Event ▸ Create Room…**. If a closed shape is selected, the walls follow it (**Footprint: from the selected shape**); otherwise type a **Width**, **Depth** and centre.

- **Room name**: names the walls (“Room Wall 1”…) and the floor.
- **Walls**: **Plain wall** with a **Thickness**, or a Wall Style from the file.
- **Walls stand**: **On the line** (their middles on the shape), **Inside the line** (the shape is the outside of the room) or **Outside the line** (the shape is the clear floor inside).
- **Ceiling height**: the walls' height (4000 by default).
- **Floor slab**: tick **Add** for a slab of **Slab thickness** (100 by default), its top level with the layer.
- **Ceiling**: tick **Add** for one of **Ceiling thickness** on top of the walls. Hide its class to see into the room from above.

The walls go in the class **Event-Room** and join at the corners; the slab goes in **Event-Room Floor** and the ceiling in **Event-Room Ceiling**. Add doors to the walls with the Door tool (see [Walls, doors and windows](walls.md)): the exit check counts them.

### Create Stage…

Fills the selected closed shape (or a typed size) with stage decks.

- **Deck height** (800 by default).
- **Unit size**: 2000 × 1000, 2440 × 1220 (8′ × 4′), 1220 × 1220 (4′ × 4′) or 1000 × 1000.
- **Skirt**: skirted decks, or decks on legs.

- **Cut units to the shape**: units over the edge of an irregular shape are cut to it, each a [shaped deck](stage-decks.md). Untick it for whole units only, where their middles are inside. Pieces under 0.01 m² are left out.

Whole units are used, with the last row and column cut to fit. See [Stage decks](stage-decks.md).

### Create Stair…

Select one platform deck first. Then choose the **Side** (Front, Back, Left or Right), **Position along side** (0 to 100 %), **Stair width** (1200 by default), **Tread depth** (280 by default) and whether to add **Handrails** on both sides. The flight rises to the deck's height; the number of risers comes from the deck. A deck under 50 mm high needs no stairs.

### Create Screen…

Adds a projection screen:

- **Projection**: Front or Rear.
- **Centre X**, **Centre Y**, **Image width** (4000 by default), **Aspect** (16:9, 16:10, 4:3, 2.39:1, 1:1) and **Bottom height** (2000 by default).
- **Throw ratio**: throw distance ÷ image width. The dialog shows how far the projector sits from the screen.
- **Audience direction**: degrees anticlockwise from +X. −90° (the default) puts the audience towards the bottom of the plan.

See [Video](video.md) for editing the screen afterwards.

### Create Lectern…

Places the built-in **Lectern** symbol (plan and 3D) at **X**, **Y** and **Rotation**. At 0° the speaker faces the bottom of the plan.

### Create Views…

Saves seven views of the selection, or of everything on the active layer if nothing is selected: Plan, Front, Back, Left, Right, Isometric and Audience. Each is named with the **Name prefix** (“Ballroom - Plan”…; selected room walls suggest it). Views with the same names are replaced. The Audience view is a perspective from the back of the room, at **Audience eye height** (1700 by default), looking at the stage decks, or at the far (+Y) end of the room if there are none. Find them in [Saved views](saved-views.md).

The same submenu also has **Create Deck from Shape** and **Replace with Stock Symbols…**, described in [Stage decks](stage-decks.md).

## Check capacity and exits

Choose **Production ▸ Event ▸ Event Capacity and Exits**.

![The Event Capacity and Exits window](../images/event-design-egress.png)

1. Enter how many people are **Standing**, on top of the seats.
2. Set **Exit width per person** (5 mm by default) and **Floor per person standing** (0.5 m² by default). Both are common planning figures, not a rule.
3. Tick **Dance floors: Count as standing room** if people may stand on them.

The window shows:

- **Seated**: chairs at tables and seats in seating layouts.
- **Occupants**: seated plus standing.
- **Exit width needed**: occupants × the width per person.
- **Exits**: each door in a wall is one exit, with its width, and how many exits are needed: 1 for up to 60 people, 2 up to 600, 3 up to 1000, 4 above that.
- **With the widest blocked**: the exit width left if the widest exit can't be used (with two or more exits).
- **Floor taken**: what the tables with their chairs, the seating, the dance floors and the buffets with their queues take.
- **Floor free**: what that leaves of the room, and how many can stand on it. The room is the closed room of walls, or the marquee, that they stand in.
- **Buffets serve**: the covers of every buffet, and how long they need for all the occupants.

It also lists seats that stand on a dance floor or in a buffet's queue, a buffet or its queue within 1.2 m of a door, and buffets with too few covers for the occupants.

A green tick means there are enough exits, exit width and floor; otherwise each shortfall is listed in red. This is a planning check only: local codes and the licensing authority decide.

## Seat a guest list

1. Number your tables (Object Info ▸ **Table Number**).
2. Make a CSV, TSV or text file with one guest a line: the name, then the table number, separated by a comma, tab or semicolon. Quote names that contain commas. A header line (no digit in the table column) is skipped.
3. Choose **Production ▸ Event ▸ Import Guest List…** and pick the file.

Each guest takes the next free chair at their table. A guest already seated anywhere is moved. The status bar says how many were seated and lists (up to four) who couldn't be, because there is no table of that number or it is full. The names land in each table's **Guests** field, where you can edit them; tick **Show names by the chairs** to draw them.

## Count seats in a report

Choose **Production ▸ Lighting Reports ▸ Place Report on Layer ▸ Event Seating**. It lists each kind of table (shape, size and chairs) with how many there are and their seats, adds a **Theatre seating** line for seating layouts, and totals the room's seats.

**Seating Report** in the same submenu lists every row of every seating layout: its seats, wheelchair spaces and the seat numbers it runs through (noting numbers left out), with totals. See [Paperwork](paperwork.md) for editing placed reports.

![The room in 3D](../images/event-design-3d.png)

## Limits

- The exit check counts every door in every wall in the drawing as an exit; it doesn't know which room a door belongs to, travel distances or which way a door opens. Windows don't count.
- The sightline check uses one rise per row for the whole layout and doesn't allow for staggered rows in its numbers.
- Companion seats can only be set by typing their names in Object Info.
- The guest list fills chairs in order at each table; you can't pick a chair from the file.

## See also

- [Event tools reference](tools-event.md)
- [Stage decks](stage-decks.md)
- [Soft goods](soft-goods.md)
- [Video](video.md)
- [Walls, doors and windows](walls.md)
- [Paperwork](paperwork.md)
