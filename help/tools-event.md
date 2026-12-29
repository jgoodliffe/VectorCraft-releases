# Event tools

[← Guide](README.md)

The **Event** tool set draws soft goods (drapes, borders, legs, cycloramas), stage decks with stairs, ramps and lifts, and theatre seating. Open it from the set switcher at the bottom of the **Tool Sets** palette. The workflows are in [Soft goods](soft-goods.md), [Stage decks](stage-decks.md) and [Event design](event-design.md).

None of these tools has a default key; give them one in the Workspace Editor (see [Workspaces](workspaces.md)). `U` `I` `O` `P` `[` `]` step the Tool bar's mode groups; the button at the right of the Tool bar opens the tool's preferences. These tools work in Top/Plan.

## Soft Goods

Draws a curtain on a batten. Pick the kind in the Tool bar's first mode group (`U` steps it): **Border**, **Leg**, **Traveller**, **Cyclorama**, **Drape** or **Pipe and Drape**. Picking a kind sets its usual height and fullness. Then click one end of the batten, and the other end. Bow a cyclorama or open a traveller afterwards in Object Info.

Preferences:

| Field | Sets |
|---|---|
| Height | The curtain's height |
| Trim (borders) or Bottom (other kinds) | How high it hangs |
| Fullness | Extra cloth for the gathers, as a percentage |

See [Soft goods](soft-goods.md).

## Stage Deck

![Stage Deck Tool Preferences](../images/tools-event-deck-prefs.png)

Draws a deck from stock units, or a flight of stairs, a ramp or a stage lift. Pick the kind in the Tool bar's first mode group (`U` steps it): **Platform**, **Stairs**, **Ramp** or **Stage Lift**. Click one corner, then the opposite corner. Stairs, ramps and lifts rise across the depth, towards the side of the second click.

| Group | Mode |
|---|---|
| Round (Platform only) | on/off: a round or part-round deck |
| Skirted | on/off: a skirt round the deck |

Round comes first when it shows, so `U` steps Round on a platform and Skirted on stairs, ramps and lifts.

Preferences:

- **Height** of the deck (or the top of the stairs, ramp or lift).
- **Sweep** (Round only): how much of a circle, 5°–360°.
- **Unit**: a stock deck size (2 × 1 m, 2 × 2 m, 1 × 1 m, 2 × 0.5 m, 8 × 4 ft, 8 × 2 ft, 4 × 4 ft, 4 × 2 ft) or your own width × depth.

See [Stage decks](stage-decks.md).

## Stage Plug

Draws a free-form piece of stage to fill a gap between decks. Pick its structure in the Tool bar's first mode group (`U` steps it), click each corner, and double-click, press `Enter` or click the first corner to finish.

| Field | Sets |
|---|---|
| One Piece | On, it is one piece made to fit. Off, it is cut from the Stage Deck tool's stock units |
| Height | The height of its top |
| Legs every | How far apart its legs stand, for a one-piece plug on legs |

See [Stage plugs](stage-decks.md#stage-plugs).

## Seating Layout

Lays out rows of seats facing the stage. Click the front centre of the first row, then click towards the stage: the seats face it, and curved rows bend about it.

| Group | Mode |
|---|---|
| 1 | Renumber seats (on/off): click seats one by one to give them numbers in that order |
| 2 (not renumbering) | Curved (on/off) |
| 3 (not renumbering) | Centre aisle (on/off) |

Preferences:

- Set **Rows** and **Seats per row** to choose the capacity.
- **Seat gap** sets the clear space between adjacent chairs. Aisles use
  their own width. In Object Info, change **Seat Gap** to spread the
  same number of chairs across a wider area. Check the section boundary
  when increasing the gap.
- Renumber seats: **Start at** (the first number) and **Row letter**; the next seat's number shows beside them. **Start Over** on the Tool bar numbers from the start again and puts the clicked seats back to their row's numbering.

Afterwards, double-click a seat with the Selection tool to take it out (or put it back); with `⌥` it becomes a wheelchair space. Other aisles are set in Object Info (**Aisles After Seat**). See [Event design](event-design.md).

## See also

[Soft goods](soft-goods.md) · [Stage decks](stage-decks.md) · [Event design](event-design.md) · [Furn/Fixtures tools](tools-furn-fixtures.md)
