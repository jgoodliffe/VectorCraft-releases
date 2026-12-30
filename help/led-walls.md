# LED walls

[← Guide](README.md)

An LED wall in VectorCraft is more than a picture. From the tiles you choose, it works out
the wall's resolution, how its panels chain to the processor's data ports, how they chain
to power breakers, and draws a mirrored rear view for the crew who build it. It can also
make the pixel map image your video team puts on the wall to line it up.

Drawing the wall itself, cutting out panels, and the screen settings are in
[Video](video.md). This page is the production side. Putting video on the wall is in
[Video and media](media-video.md).

![The pixel map exported from a 4 x 3 tile wall](../images/led-wall-pixel-map.png)

## Set up the wall

1. Open **Window ▸ Palettes ▸ Resource Manager**, the **Libraries** tab, and choose an item
   from **LED Tiles**. This picks the **LED Wall** tool with that tile's
   size, pixel pitch, weight and power. (You can also choose the
   [LED Wall](tools-audio-video.md#led-wall) tool and pick the tile there.)
2. Click the two ends of the wall's front edge in plan. The audience is on your right as you
   draw, so draw from stage right to stage left for a wall facing downstage.
3. Select the wall. In **Object Info** check:
   - **Tile Width**, **Tile Height** and **Pixel Pitch (mm)**: the real panel size and
     pitch. The wall's height is always a whole number of tiles.
   - **Tiles Across**, **Tiles High** and **Turn per Column**: change these to resize the wall about its middle.
   - **Curve (Bow)**: the same curve as a distance. Positive bows the wall toward the audience.
   - **Ground Support**: tick **Ballast outriggers** for a floor-standing wall.
   - **Tiles**: across × up, and how many are active.
   - **Tile Pixels**: what one tile has. It is the maker's figure for a library tile, and
     otherwise the tile's size divided by the pitch, to a whole pixel. Type over it if yours differs.
   - **Resolution**: tiles × pixels per tile. A wall of 12 × 6 tiles of 500 mm with 192 × 192
     pixels each is 6 × 3 m, 72 tiles and 2304 × 1152 px.
   - **Lit Area**, and **Spares**: a percentage of extra tiles for the schedule, rounded up.
   - **Hanging Bars** (**Base Bars** on a wall with outriggers): how many columns of tiles one
     bar carries and what it weighs. **Hardware** is everything else in all, such as
     shackles, slings and cable. Take the weights from the maker's sheet; none are guessed.
   - **Weight** and **Max Power**, when the tile's weight and power are known. The weight takes
     in the bars and hardware, and is what the truss and hoists carry, spread along the wall
     column by column. Average power shows for
     tiles whose maker gives it.
   - **Tile Depth**: the maker's for 45 of the library tiles. 0 draws a usual 120 mm.
4. To leave out panels (for an arch or a door), click them in the **Panels** grid with **Leave Out** chosen.
   **Reset** puts them back. Omitted panels leave holes in 3D and don't count in the
   weight, power or tile count.

## Corners, columns, rings and floors

![LED walls as columns, a ring, a floor and a wall with returns](../images/new-led-shapes.png)

**Shape** in Object Info folds the wall, keeping its tiles as near as they divide into the sides:

- **One Corner**, **Front and Returns**, **Three Sides**, **Four Sides** and **Full Circle**. Each is
  still one wall: one resolution, one pixel map, one set of data runs and power chains, and one row
  in the schedule. The picture runs round it from the left. The straight run nearest the middle
  faces the audience.
- **Floor** lays it flat, facing up. Its two ends are the front edge, the bottom of the picture is
  at the front, and **Tiles Deep** sets how far back it goes. In the Tool bar, choose **Floor** to
  draw one.
- **Flat** undoes any of these.

**Corners** lists each turn: how many columns come before it, and its angle. Positive goes round
away from the audience, negative comes toward them. **Add Corner** puts one in the middle of the
longest side. A wall has either corners or a steady curve, not both.

Type **Most Turn per Tile** from the maker's sheet to be warned of a sharper turn. A corner may need
the maker's corner tiles; the drawing shows square ones meeting at their front edges, so check
the gap or overlap behind.

## Fit a wall to a size

**Fit to Size…**, in Object Info and in the Tool bar (**Number of Tiles**), finds the wall of whole tiles nearest to
what was asked for: a width and height, a resolution, or a shape such as 16:9. It shows the
tiles, the size and resolution they really make, and how far that is from the request.

## Data runs

Video reaches the panels through the processor's output ports, and each port can carry only
so many pixels. Under the settings, Object Info works out the data runs:

- **Pixels per Port**: how many pixels one output port can carry. The default is 655,360
  (1280 × 512) which is a common figure, not a promise about your gear. Set it to your
  processor's real limit.
- **Data Route**: how panels chain, **Snake by rows**, **Snake by columns** or **Raster**
  (every row the same direction).
- **Start Corner**: where the route begins, seen from the front: **Bottom left**,
  **Bottom right**, **Top left** or **Top right**.
- **Data Ports**: the result, for example `3 ports, busiest 628,994 px (96 %)`. If one
  panel alone is bigger than a port, it says "A single panel exceeds the port budget".

Omitted panels are skipped, and the numbering stays in cabling order.

## Power chains

![The back of an LED wall, with the distributor output that feeds each chain](../images/new-led-power.png)

- **Panels per Chain**: **From breaker** (the default) works the chain length out from the
  breaker, voltage and tile power. Or type a number of panels to force it.
- **Breaker** (shown when it is working it out) and **Voltage**: your supply. The defaults
  are 16 A and 230 V, with 80% of the breaker treated as the continuous load.
- **Power Chains**: the result, for example `3 chains of up to 19, 12.4 A max`. If it says
  "Set tile power or panels per chain", the tile's power isn't known: choose a tile from the
  library, or type the number of panels per chain.
- **Chain Circuits**: the distributors the chains are on; point at it for each one, and
  **Clear** takes them all off. To put them on, select the wall and a distributor and choose
  **Production ▸ Cable/Power Planning ▸ Assign Selected Loads to Distributor Circuits**, or use
  the [power planner](power-planner.md). The rear view then shows each chain's output, such as
  `Distro 2/7`.

These are planning figures, not an electrical design. Check them against the panel maker's
data and your own power plan.

## The rear view

The rear view is the plan the video crew builds from: the back of the wall, mirrored so it
reads as if you stand behind it.

1. Select the wall.
2. In Object Info, click **Place Rear View**.
3. The rear view appears as one group beside the wall, named "LED Wall Rear View". It is one
   undo step.

**What you see:** every panel numbered in cabling order, data runs in blue and power chains
in red, each data run starting with a port badge and each power chain with a `PWR n IN` box,
and a legend below. Where a run skips an omitted panel, a dashed, labelled jumper goes round
the hole.

![The mirrored rear view beside the wall, with blue data runs and red power chains](../images/led-wall-rear-view.png)

Change a setting and click **Place Rear View** again to make a new one; the old group stays,
so delete it first.

## The pixel map

The pixel map is an image at the wall's exact resolution: each panel is a distinct colour
block with its number and column and row, a white border, and the overall resolution at top
left. Omitted panels are black. Play it from the media server and you can see at once if a
panel is in the wrong place or the wrong way round.

For a panel hung on its side or upside down, choose **Turn** above the panels in Object Info and click it. Its block on the
map turns with it, and the rear view and the wall schedule say so. A panel that isn't square only turns upside down.

1. Select the wall.
2. In Object Info, click **Export Pixel Map…**.
3. Choose a name and folder. It saves `Name Pixel Map.png`, with a CSV and a JSON file beside it.

The CSV lists each installed panel with its pixel origin, port and chain, where its centre
is in the drawing, its ID and how far it is turned. An ID such as `SL-C3R2` is the **ID Prefix** with the panel's
column and row, so it stays the same when the data route changes. The JSON has the same for software that reads it, with the wall's tile,
size and resolution. If the wall is too big (over 16,384 pixels a side, or 120
million pixels) the status line says why and nothing is saved.

## The wall schedule

**Production ▸ Lighting Reports ▸ Place Report on Layer ▸ LED Wall Schedule** lists every wall
with its tiles, spares, size, resolution, pixels, lit area, weight, power, data ports and power
chains, then the tiles of each kind to send.

## LED walls in the Visualiser

In the [Visualiser](visualiser.md) an LED wall is a lit surface that glows, brighter and
more saturated than a painted one. It can play image sequences and live video
([Video and media](media-video.md)).

## Moving a wall to other software

Tile, pitch, bow, omitted panels and the data and power setup are kept when you export and
re-import through VWX, MVR and IFC ([GDTF and MVR](gdtf-mvr.md)). Another program reads the
wall as plain geometry and ignores VectorCraft's data and power setup.

**Not yet checked:** how Spotlight handles the LED wall's extra record is still to be tested,
so check a wall after a round trip.

## Limits

- Pixels per port, breaker and voltage are what you type. VectorCraft knows nothing about a
  particular processor or panel beyond what the library tile says.
- The data route is one of three patterns. A custom cabling order isn't supported.
- Power and weight figures are planning estimates.

## See also

- [Video](video.md)
- [Video and media](media-video.md)
- [The Visualiser](visualiser.md)
- [Cables and power](cables-power.md)
- [Walkthroughs: Plan an LED wall's data and power](walkthroughs.md#plan-an-led-walls-data-and-power)
