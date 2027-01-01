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
   If the maker isn't chosen yet, take a **Generic** tile of the size and pitch you expect. It has
   no weight or power, so type those in or pick the real tile later.
   **Processor**, at the top of the tile list, keeps the tiles that their maker, or the processor's,
   says work with that maker's processors. Most tiles have no such statement in the library, and may work too.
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
     3D shows the bars where they go, at a usual 60 × 80 mm.
   - **Outriggers**, **Ballast** and **Stacking Frames**, on a wall with ground support: how many columns there are to
     each outrigger, how far it reaches behind, and what it, its ballast and each frame weigh. A stack of frames stands at
     each outrigger, as high as the tiles there. They are drawn, counted in the schedule and the equipment list, and added
     to the wall's weight. **Ballast is your engineer's or supplier's figure:** VectorCraft doesn't work out what stops a
     wall tipping or sliding, indoors or in wind.
   - **Cabinet Seams**: draws every cabinet in 3D. Turn it off for one plain surface, which is
     quicker for a very large wall.
   - **Cabinet Backs**, with the seams on: draws a rim and a power and data box behind each cabinet, for views from
     backstage. It is a usual shape, not the maker's, and takes up no more depth than the tile's. See-through tiles and
     floors have none.
   - **Weight** and **Max Power**, when the tile's weight and power are known. The weight takes
     in the bars and hardware, and is what the truss and hoists carry, spread along the wall
     column by column. Average power shows for
     tiles whose maker gives it.
   - **Tile Depth**: the maker's for 45 of the library tiles. 0 draws a usual 120 mm.
   - **Other Heights** and **Other Widths**: rows of taller or shorter cabinets, and columns of wider or narrower ones,
     [described below](#rows-and-columns-of-another-size).
4. To leave out panels (for an arch or a door), click them in the **Panels** grid with **Leave Out** chosen.
   **Reset** puts them back. Omitted panels leave holes in 3D and don't count in the
   weight, power or tile count.

## Rows and columns of another size

**Other Heights** in Object Info makes a row of the wall from other cabinets, such as half-height ones along the top to reach the size you need. **Add Row** lists the library's cabinets that fit, the same maker's first: as wide as the wall's own, with as many pixels across. **Half Height** is for one that isn't there. The new row is at the top; change **Row**, counted from the bottom, to move it. A top row stays at the top when you change **Tiles High**. **×** gives the row the wall's own cabinet back.

**Other Widths** does the same for columns, such as half-width cabinets down one side. **Add Column** lists the cabinets as high as the wall's own with as many pixels up, and the new column is at the right. Columns are counted from the left as the audience sees the wall. A wall on a steady curve has none: giving it a **Turn per Column** takes them off. Walls with corners and floors can have them.

Where an odd row crosses an odd column, the cabinet there is as high as the row and as wide as the column. Its weight and power are worked out from theirs, on the high side.

Check each one's size, pixels, weight and power against the maker's sheet. A weight or power left as **Not known** counts as one of the wall's own cabinets, so the total may be high but not low.

Everything counts the cabinets as they are: size, resolution, weight, power, spares, data runs, power chains, the rear view, the pixel map and the schedule, which totals each kind.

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

## See-through (mesh) walls

A mesh tile has level strips that carry the LEDs, with gaps between them. Picking one from **LED Tiles** sets
**See-through (%)** to the share its maker gives as open, and **Brightness (nits)** where the maker gives one. For a tile
of your own, type them in. 0 % is a solid tile.

A see-through wall shows what is behind it, casts only part of a shadow and lets part of each beam through. In a final
render, and in the Visualiser, the strips are seen from near by; from above or below less shows through, as the strips
have depth. Its back shows no picture. The drawing's own 3D views show it as a see-through sheet.

The shape of the strips and frames is VectorCraft's estimate: makers give only the open share. Pictures aren't made
brighter or dimmer by the nits.

## Data runs

Video reaches the panels through the processor's output ports, and each port can carry only
so many pixels. Under the settings, Object Info works out the data runs:

- **Pixels per Port**: how many pixels one output port can carry. The default is 655,360
  (1280 × 512) which is a common figure, not a promise about your gear. Set it to your
  processor's real limit.
- **Processor**: which one the wall is on. Type a name or pick one from **▾**, which lists those of other walls and the
  LED processors in the [signal flow diagram](tools-signal-flow.md). The wall then takes that processor's next free port.
  **Add Screens to Signal Diagram** [draws it all for you](tools-signal-flow.md#add-the-screens).
- **Processor Model**: what that processor is, for every wall on it. **Pixels per Port** takes the maker's figure unless you
  have typed your own, and a warning shows when the walls on it need more pixels or ports than it has. A device of the same
  name in the signal flow diagram sets the model itself.
- **Colour Depth**: 10 or 12-bit colour leaves fewer pixels for each port. Where the maker gives no figure for it, type
  **Pixels per Port** yourself.
- **Frame Rate**: what the processor sends. A port carries half as many pixels at 120 Hz as at 60. Brompton's processors and
  the NovaStar MX40 Pro follow their makers' figures for it. The other NovaStar models have none above 60 Hz, so
  **Pixels per Port** is brought down in step as an estimate and the **LED Processors** report says so.
- **First Port**: the port its first run is on. **In use** means another wall on the same processor has some of these
  ports; click **Use** to move past them.
- **Backup**: where the far end of each run goes back to, so the picture stays if a cable or port fails.
  **Same processor** uses the ports after the wall's own, and **Second processor** the same ports of the one you name.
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
and a legend below. With a **Backup**, each run ends in a badge such as `B5`, the port it goes back to. Where a run skips an omitted panel, a dashed, labelled jumper goes round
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
**Flip** does the same for a panel whose picture has to go out the other way round, left to right.

**Move** is for a panel that shows another part of the picture than the one behind it. Click the panel and type the left and
top pixel of that part. The map, the picture on the wall in 3D and the meshes for media servers follow, and it says which other
panels show the same pixels. The panel itself stays where it hangs. **Turn** and **Flip** leave the 3D picture as it is, since
the processor puts it right.

**Forward** hangs a panel in front of its wall, or behind it below zero. Click the panel and type how far, up to 5 m. Plan, 3D
and the picture follow. The grid shows it lighter in front and darker behind. Brackets for it are not drawn, and its weight
still counts at the wall.

1. Select the wall.
2. In Object Info, click **Export Pixel Map…**.
3. Choose a name and folder. It saves `Name Pixel Map.png`, with a CSV and a JSON file beside it.

The CSV lists each installed panel with its pixel origin, port and chain, where its centre
is in the drawing, its ID, how far it is turned, its processor, its backup port and whether it is flipped. An ID such as `SL-C3R2` is the **ID Prefix** with the panel's
column and row, so it stays the same when the data route changes. The JSON has the same for software that reads it, with the wall's tile,
size and resolution. If the wall is too big (over 16,384 pixels a side, or 120
million pixels) the status line says why and nothing is saved.

## Screens for a media server

**File ▸ Export ▸ Screens for Media Servers (OBJ)…** writes the surface of every screen that shows a picture, so a media
server can play onto the walls you drew. LED walls and floors, projection screens and monitors all go.

1. Choose what to export, and how the meshes go out:
   - **A file for each, centred**: each faces front with its middle at the origin, for software that places it by
     numbers.
   - **One file, in place**: all where they stand in the drawing.
2. Leave **Units** and **Up axis** at metres and Y up unless your server asks for something else.
3. For a picture to make content on, choose a size under **Content map** (see below).
4. Click **OK** and choose a folder. You are asked before a file there is replaced.

The whole picture lies on each screen from corner to corner, as on its pixel map. Curves and corners are followed, and
omitted panels are holes. The mesh has no colours or materials.

`Screens.json` and `Screens.csv` list every screen with its mesh and file, pixels, cabinets, size, position, turn and
what feeds it. Position is the middle of the screen in the file's units and axes. Turn is in degrees about the upright,
anticlockwise from above, and 0 faces the front.

### Content map

A content map is one picture with the pixels of every LED wall laid out on it: the template for whoever makes the content,
and a test picture to play. Each wall has its name, size and place, numbered tiles and a colour in each corner.

- Walls are packed pixel for pixel. If one picture isn't enough you get `Content Map 1.png`, `Content Map 2.png` and so on,
  and a wall larger than the picture is cut along the edges of its tiles, into `part 1`, `part 2` and so on.
- Tick **As they stand** for a picture that runs on from wall to wall, with the gaps between them left in. It is one
  picture, and the walls are smaller than their own pixels if they don't fit. Walls one behind another overlap, so select
  the ones that belong together and export those.

The CSV beside each picture says which part of it goes where on each wall.

**Not yet checked:** the files haven't been tried in a media server. If a picture arrives upside down or mirrored, look
for a flip or invert option where you import the mesh.

## Laying out a content map by hand

**Production ▸ Visualization ▸ Content Maps…** keeps content maps in the drawing, and lets you decide where each screen lies on
the picture.

1. Select the screens, or none for every LED wall that isn't on a map yet, and click **New**. They are laid out pixel for pixel
   on the smallest of HD, UHD and DCI 4K that takes them. Walls too large for that are cut along their cabinets.
2. Drag a screen on the picture to move it. Edges catch each other and the picture's own edges; hold **Option** (Alt) to move
   freely. The fields on the right set its place, size, turn and mirroring to the pixel.
3. Tick a screen in the list to put it on the map, or untick it to take it off.
4. **Pack** puts everything side by side pixel for pixel. **As They Stand** follows where the screens are in the drawing, with
   the gaps between them.
5. **Export…** writes the picture and a table (CSV) of the places. **Import…** reads such a table back.

Below the picture are the things to look at: a screen that runs off the picture, two pieces that want the same pixels, a screen
that isn't pixel for pixel, or pixels that nothing covers.

A screen is on one map at a time, and takes its picture from that map's **Canvas** in Object Info, in place of its own. While
the canvas has no picture, the screen shows its **Content** as before.

## The wall schedule

**Production ▸ Lighting Reports ▸ Place Report on Layer ▸ LED Wall Schedule** lists every wall
with its tiles, spares, size, resolution, pixels, lit area, weight, power, data ports and power
chains, then the tiles of each kind to send.

## The data port list

**LED Data Ports**, in the same menu, lists every data run by processor and port: its wall, how many tiles, the first and
last of them, pixels, load and backup port. **Check** says when a port has too many pixels or two walls share one.

**LED Processors** lists each processor once: its model, walls, ports used, pixels, and how much of its capacity they take.
**Check** says what doesn't fit, and when there is no maker's figure to go by.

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

- Breaker and voltage are what you type. VectorCraft knows nothing about a
  panel beyond what the library tile says, or about a processor beyond its maker's totals.
- Columns of another width can't be on a wall with a steady curve.
- The data route is one of three patterns. A custom cabling order isn't supported.
- Power and weight figures are planning estimates.

## See also

- [Video](video.md)
- [Video and media](media-video.md)
- [The Visualiser](visualiser.md)
- [Cables and power](cables-power.md)
- [Walkthroughs: Plan an LED wall's data and power](walkthroughs.md#plan-an-led-walls-data-and-power)
