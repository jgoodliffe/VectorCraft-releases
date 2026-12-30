# Soft goods

[← Guide](README.md)

Draw the masking and drapes of a stage: borders, legs, travellers, cycloramas, plain drapes and free-standing pipe and drape. Each piece knows its fabric, so it can give a weight for the rigging.

![Soft goods in plan](../images/soft-goods-plan.png)

## Draw a piece

The **Soft Goods** tool is in the **Event** tool set. A piece hangs along a line, like the batten it hangs from.

1. Choose the **Soft Goods** tool.
2. In the Tool bar, pick the kind from the menu.
3. To change the size, click the tool preferences button at the right end of the Tool bar and set **Height**, **Trim** (for a border) or **Bottom** (for everything else) and **Fullness** in the **Tool Preferences** dialog.
4. Click one end of the batten.
5. Click the other end.

Picking a kind resets Height, Trim/Bottom and Fullness to that kind's typical values:

| Kind | Height | Bottom / trim | Fullness | Drawn in plan |
|---|---|---|---|---|
| Border | 2000 mm | 5500 mm trim | 50 % | Dashed (it hangs overhead) |
| Leg | 7000 mm | 0 | 50 % | Solid, pleated |
| Traveller | 7000 mm | 0 | 100 % | Two panels overlapping at centre, with its track dotted |
| Cyclorama | 7500 mm | 0 | 0 % (flat) | Straight line |
| Drape | 6000 mm | 0 | 100 % | Solid, pleated |
| Pipe and Drape | 2440 mm | 0 | 100 % | Uprights, bases and sliders with the drape |

Fabric with fullness is drawn as a zig-zag of pleats in plan; flat fabric is a straight line. The piece's kind is written beside its middle. New soft goods go in the class **Scenery-Soft Goods**.

A line shorter than 1 mm draws nothing.

## Change a piece in Object Info

Select a piece to edit it in **Object Info**. The main rows are:

| Row | What it does |
|---|---|
| Kind | Change it to another kind of soft goods. |
| Start X/Y, End X/Y | The two ends of its line. |
| Width | Read only: the length of the line (along the curve if it is bowed). |
| Height | The height of the fabric. |
| Trim / Bottom | How far the bottom of the fabric is above the layer. |
| Fullness | Extra fabric sewn in, 0–200 %. |
| Curve | Bows the line into an arc: the middle stands this far to the left of the line (a negative value bows it right). Use it for a curved cyc. |
| Open | How far a curtain that opens is drawn open, 0–100 %. Shown only when **Open From** is not None. |
| Top | Read only: bottom plus height. |
| Hung On | The lighting pipe or truss it hangs from, or **(Not hung)**. |
| Chord | On a level truss: under its middle, or on the chord to one side. See [Loads to one side of a truss](rigging.md#loads-to-one-side-of-a-truss). |

### Hang a piece on a pipe or truss

Pick a position in **Hung On**. The ends of the piece move onto the position's line and the top of the fabric moves to the underside of the position. A piece that is hung on a position counts as a load on it (see [Rigging](rigging.md)).

## Fabrics

**Fabric** offers eight kinds, each with a typical weight per square metre used until you enter your own:

| Fabric | Typical weight |
|---|---|
| Velour | 600 g/m² |
| Wool Serge | 450 g/m² |
| Commando | 400 g/m² |
| Sharkstooth Scrim | 130 g/m² |
| Bobbinet | 50 g/m² |
| Muslin | 180 g/m² |
| Leno Filled Scrim | 200 g/m² |
| Spandex | 230 g/m² |

New cycloramas are muslin; every other kind starts as velour.

- **Fabric Weight** shows the weight in use. Type your fabric's real figure from its spec sheet; click **Typical** to go back to the typical figure. The typical figures are for planning only.
- **Colour** sets its colour in 3D. Click **Default** to go back to the usual colour (black, or white for a cyc).
- **3D Display** chooses how it shows in 3D: **By fabric** (scrims, bobbinet and leno see-through, the rest solid), **Opaque** or **Scrim**.

### Keep fabrics in the drawing's catalogue

The **Catalog** row holds fabrics saved in this drawing. VectorCraft ships no makers' fabric data, so the catalogue is your own.

1. Set up a piece with the fabric, weight, colour and 3D display you want.
2. Click **Save…** beside **Catalog**, type a name and click **Save**. A fabric of the same name is replaced.
3. To use it on another piece, select that piece and pick the name from the **Catalog** menu.
4. To remove it, apply it to a piece and click **Delete**.

Saving and deleting are each one undo step.

## Stock drapes

To plan a drape made up of stock panels, set **Stock Drape Width** to the width of one panel (0 means it is not made of stock drapes). Then:

- **Minimum Overlap** sets how far neighbouring panels overlap.
- **Total Drape Count** shows how many stock drapes make up its width with its fullness. Each half of a traveller is counted on its own.
- **Show drape breaks** ticks across the line in plan where each drape meets the next.

## Track

Tick **On a curtain track** to hang the piece on a track along its line instead of tying it to a batten. The track is drawn dotted in plan, built in 3D along the full run, and its weight (2.5 kg per metre) is added. Travellers always draw their track in plan.

## Open a curtain

**Open From** sets which side the curtain opens from: **None**, **Left**, **Right** or **Center**. A traveller opens from the centre unless you choose otherwise.

1. Choose a side in **Open From**.
2. Set **Open** to how far it is drawn open. Open fabric gathers up to a quarter of its width, with more pleats in less space.
3. Tick **Show ghost curtain** to show the open part dotted in plan.

## Solenoids

Tick **Curtain release solenoids** to put solenoids along the top.

- **Ends Inset** is the distance from each end to the first solenoid.
- **Target Spacing** is the spacing you want. The run is divided evenly at the spacing nearest it.
- **Actual Spacing** shows the spacing that results and how many solenoids there are.

Solenoids are drawn in plan, built in 3D and add 1.2 kg each to the weight.

## Markers and finishes

- **Markers** puts start and end markers in plan: **None**, **Start**, **End** or **Both**.
- **Top Finish**: **Plain**, **Webbing**, **Ties**, **Grommets**, **Pipe Pocket** or **Hooks**. Ties, grommets and hooks have a spacing (**every**).
- **Bottom Finish**: **Hem**, **Chain Pocket** or **Pipe Pocket**.
- **Sides Finish**: **Hem** or **Webbing**.

Each finish adds typical hardware weight (webbing, ties, grommets, hooks, pocket pipe, chain). Plain tops and hemmed bottoms and sides add nothing.

## Colour panels in 3D

**Panel Colours** lets panels take different colours in turn in 3D. Click **+** to add a colour and **×** to take one out. The panels are the stock drapes if it has them, otherwise as many equal panels as there are colours.

## Weights

The bottom of the soft goods rows gives the weight:

- **Weight**: the fabric (with its fullness) and the hardware (track, solenoids and finishes), in kg.
- **Safety Margin**: a percentage added on top.
- **Final Total Weight**: everything plus the margin. This is the figure that counts as a load when the piece is hung on a position.

All these figures are planning estimates from typical weights. Use the maker's figures for anything that will be rigged.

## Pipe and drape

The **Pipe and Drape** kind is a free-standing run of uprights on bases, with a slider (cross pipe) between each pair and the drape hung from them. It has extra rows:

| Row | What it does |
|---|---|
| Target Slider | The slider length you want. The run is divided evenly at the length nearest it. |
| Actual Slider | Read only: how many sliders and how long each is. |
| Base | The size of each base plate; tick **Round boom base** for round bases. |
| Double wall | Adds a second curtain 150 mm beside the first, with its own uprights. |
| Show sliders | Draws the sliders along the top. |
| Hardware | Read only: the number of uprights and bases, and their weight. It stands on the floor, so this is not a rigging load. |

## In 3D

Soft goods are built as thin panels from their bottom to their top. Fabric with fullness hangs in smooth folds. Tracks, solenoids and pipe-and-drape hardware are built too.

![Borders, legs, a traveller and a cyc in 3D](../images/soft-goods-3d.png)

## Limits

- There is no library of makers' fabrics: the fabric catalogue holds only what you save.
- Hardware weights are typical values for the parts, not a maker's.
- A piece has one straight or evenly bowed line; you cannot draw a soft goods run with corners.

## See also

- [Rigging](rigging.md)
- [Hanging positions](hanging-positions.md)
- [Stage decks](stage-decks.md)
- [Event tools](tools-event.md)
