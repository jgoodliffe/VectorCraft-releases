# Furn/Fixtures tools

[← Guide](README.md)

The **Furn/Fixtures** tool set holds the Table and Chairs tool, which places banquet and cocktail tables with their chairs, one at a time or as a grid, and the Furniture tool, which places single tables, chairs, sofas, counters, lecterns and plumbing fixtures. The **Dance Floor** and **Buffet** tools lay out a floor of panels and a line of serving tables. Open it from the set switcher at the bottom of the **Tool Sets** palette. Room layouts, capacity and the **Event** menu are in [Event design](event-design.md).

## Table and Chairs

![Table and Chairs Tool Preferences](../images/tools-furn-fixtures-tables-prefs.png)

1. Choose the tool. It has no default key; give it one in the Workspace Editor (see [Workspaces](workspaces.md)).
2. Pick the table's shape in the Tool bar's shape group (`U` steps it): **Round**, **Rectangular**, **Cocktail (high)**, **Crescent** or **Serpentine**. Picking a shape sets its usual size and chairs (the grid stays).
3. Set the size and chairs on the Tool bar, and the grid in the tool's preferences (the button at the right of the Tool bar).
4. Click to place the table, or the first table of the grid. The status bar then says how many the room now seats.

Tables are numbered on from those already in the drawing. A table and its chairs are one object; change them afterwards in Object Info.

The tool works in Top/Plan.

Preferences:

| Field | Sets |
|---|---|
| Diameter (Round, Cocktail, Crescent) | The table's size |
| Outer Radius and Width (Serpentine) | The curve and the table's width |
| Length and Width (Rectangular) | The table's size |
| Chair sides (Rectangular) | Both sides · Sides and ends · One side |
| Chairs | Chairs at each table, 0–24 |
| Grid | Tables across and back, 1–40 each |
| Spacing (more than one table) | How far apart the tables are, across and back |

Under the fields the dialog shows how many tables and seats the grid makes.

## Furniture

Click to place one piece: a **Table**, **Chair**, **Sofa**, **Counter / bar**, **Lectern**, or a plumbing fixture (**WC**, **Basin**, **Sink**, **Shower tray** or **Urinal**). The mode bar sets the **Piece**, its **Length**, **Depth** and **Height**, and the **Turn**; choosing another piece loads that piece's generic sizes, which you can then edit. The front (where you sit or stand to use it) is the bottom edge in plan before turning. Each piece draws as its own plan symbol (a table's top edge, a chair's back, a sofa's arms, back and cushions, a counter's overhanging worktop, a lectern's sloping desk and microphone place; a WC's cistern and bowl, a basin's bowl and tap, a sink's bowl and ribbed drainer, a shower tray's drain, a urinal's bowl) and as a simple 3D body.

**The sizes are generic starting values, not any maker's range**: a table 1800 × 900 × 740 mm, a chair 450 × 450 × 900 mm, a sofa 2000 × 900 × 800 mm, a counter 2400 × 600 × 1100 mm, a lectern 600 × 500 × 1100 mm, a WC 400 × 700 × 800 mm, a basin 550 × 450 × 850 mm, a sink 1200 × 600 × 900 mm, a shower tray 900 × 900 × 100 mm, a urinal 400 × 350 × 700 mm. They are generic, not any maker's fixtures. Enter your supplier's in the mode bar or in Object Info (which also edits the weight).

Furniture is a site object: it moves, turns and mirrors like one, can stand on a site model, and is listed in the **Site Equipment** report. Chairs and sofas also add their seats (one for a chair, one per 600 mm of a sofa) to the **Event Seating** report as a *Loose seating* row and in its total. Tables made with the Table and Chairs tool above are the ones for banquets; use this tool for a single table, a lounge or a bar.

### Plumbing fixtures and the welfare line

The plumbing fixtures are site objects too, never seats. The **Site Equipment** report lists each and totals them by type (WC, Basin, Sink, Shower tray, Urinal). When a plumbing piece is chosen, the mode bar also has **Attendees**: the number you expect. With it entered, the report ends with a **Welfare ratio (planning aid)** line giving the attendees per WC, per WC or urinal, and per basin, and the counts of the others; with none entered it asks for the number. **This is a planning aid, not a regulation**: the licence conditions and the guidance that applies to your event say how many facilities are required, and how wheelchair-accessible ones, separate provision and servicing are counted. Setting the attendees is one undo step and is saved with the drawing.

## Dance Floor

![A dance floor with buffets and tables round it](../images/event-floor-plan.png)

Click two opposite corners. The floor takes the whole panels that fit best, starting from the first corner. The edge trim goes round the outside.

Set the panels in the tool's preferences (the button at the right of the Tool bar) before you draw, or in Object Info afterwards:

| Field | Sets |
|---|---|
| Panel Size | A common size, or type your own **Panel Width** and **Panel Depth** |
| Panels | How many across and deep |
| Finish | White, black, light or dark wood, grey or red. **Chequer** gives every other panel the **Second Finish** |
| Edge Trim | The width of the sloped trim. 0 leaves it out, and Object Info warns that the edge is a trip hazard |
| Thickness, Weight kg/m² | Generic starting values: enter your supplier's |

**Counts** in Object Info lists the panels of each finish, the trim lengths and corners, the area to dance on, and the area with the trim. The **Site Equipment** report lists the same for each dance floor, with a total. Worksheets read `Panels`, `Area`, `Finish`, `Second Finish` and `Trim`.

## Buffet

Click where guests take a plate, then the far end of the line. The buffet takes the whole tables that fit best. Guests pass in front, which is on your right as you draw. The Tool bar changes that to **Serve Behind** or **Serve Both Sides**.

In plan, the dashed box is the space kept for the queue. Stacks of plates come first, then the dishes. In 3D you see the tables or their cloth, the dishes and the sneeze guard.

| Field | Sets |
|---|---|
| Tables | How many, and their size |
| Serving Side | Front, back or both |
| Queue Space | The space along each serving side, 1200 mm to start with. Object Info warns under 900 mm |
| Sneeze Guard | Whether it is fitted. **Guard Height** is its height above the table |
| Cloth | A cloth to the floor in its own colour, or bare tables on legs |
| Guests/min a Side | How fast the line serves. The 3 it starts with is only an estimate: ask your caterer |
| Serving Minutes | How long it serves for |

The **covers** are the guests a minute × the serving sides × the serving time. Object Info, the label in plan and the **Site Equipment** report show them. Worksheets read `Tables`, `Covers`, `Rate`, `Minutes` and `Serving Side`.

Dance floors and buffets go in the class **Event-Tables**. Both count in [Event Capacity and Exits](event-design.md#check-capacity-and-exits). Drawings that have one need this version of VectorCraft or later to open.

## Limits

- Place any other furniture as symbols with the Symbol Insertion tool (see [Symbols](symbols.md)).

## See also

[Event design](event-design.md) · [Event tools](tools-event.md) · [Symbols](symbols.md) · [Basic tools](tools-basic.md)
