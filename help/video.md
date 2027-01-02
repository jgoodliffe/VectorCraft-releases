# Video

[← Guide](README.md)

Draw projection screens, LED walls and monitors, place projectors, check throw,
lens shift and brightness, put pictures or moving video on the screens, and list it
all in the Video Report and the Video Signal Flow.

The **Video Screen** tool is in the **Audio/Video** tool set (with **Loudspeaker** and
**Listening Plane**, see [Loudspeakers](loudspeakers.md)). It has no default key.

## Kinds of screen

| Kind | What it is | Default bottom height | Default frame |
|---|---|---|---|
| Front Projection Screen | A screen with its projector in front, on the audience side | 1500 mm | 100 mm |
| Rear Projection Screen | A screen with its projector behind | 1500 mm | 100 mm |
| LED Wall | A wall of LED tiles, flat or curved | 0 (on the floor) | none |
| Monitor | A flat panel display | 1000 mm | 15 mm bezel |

## Draw a screen

1. Choose the **Video Screen** tool.
2. On the Tool bar, pick the kind. Click the Tool preferences button at the right of
   the Tool bar to set the **Aspect:** (16:9, 16:10, 4:3, 2.39:1 or 1:1) and the
   **Bottom:** height of the image, and for a projection screen the **Throw ratio:**.
3. Click one edge of the image.
4. Click the other edge. The audience is on your right as you draw: draw from stage
   right to stage left for a screen facing downstage.

![The Video Screen tool with its Tool Preferences](../images/video-tool-prefs.png)

The image is as wide as the line you drew; its height comes from the aspect. A
projection screen draws its projector at the throw distance (the throw ratio times
the image width), in front or behind, with dashed lines to the image edges. To turn
a screen round, select it and click **Flip Facing** in Object Info.

To start from a real product, open the **Resource Manager** ▸ **Libraries** tab and
use an item from **LED Tiles** or **Projectors**. An LED tile sets the tool to LED
Wall with that tile's size, pitch, weight and power. A projector sets the tool to a
projection screen with that projector's throw ratio and data. With the Video Screen
tool set to LED Wall, the **Tile** menu in the tool bar picks the tile for the next
wall from the same list.

## Screen settings in Object Info

Every screen has **Kind**, **Start X/Y** and **End X/Y** (the image edges), **Model**
(called **Projector** on a projection screen and **Tile Model** on an LED wall),
**Aspect**, **Bottom**, **Frame**, and a read-only **Image** size. On an LED wall or
a projection screen, the **▾** button beside the model name lists the library's
tiles or projectors: choosing one sets the tile's size, pitch, weight and power, or
the projector's brightness and lens. Typing a name only renames the model.

**Hung On** hangs the screen from a pipe or truss: the image lines up along the
position and the top of its frame sits under it. On a level truss, **Chord** moves it
to the chord on one side (see
[Loads to one side of a truss](rigging.md#loads-to-one-side-of-a-truss)).

**Power** is the mains draw in watts. An LED wall uses its tiles at full power until
you type a figure, and a library projector brings its own, for each one stacked on the picture. When there is power, set the **Circuit Name** and **Circuit
Number** so the screen counts in the power reports (see
[Cables and power](cables-power.md)).

## Projectors

A projection screen carries its projector. Its rows:

| Field | What it does |
|---|---|
| Throw Ratio | Throw distance ÷ image width; warns "outside the lens" when it is beyond the Lens Zoom |
| Lens Zoom | The lens's throw ratios at its widest and longest (0 when not known) |
| Throw | The throw distance (read only) |
| Lumens | The output of one projector |
| Projectors | How many are stacked on the same image (their light adds up) |
| Screen Gain | How much brighter than matte white the screen looks from straight on |
| Lens Height | Height of the lens; by default level with the top of the image (front) or its middle (rear) |
| Lens Offset | How far the projector sits sideways from the image centre, along the screen |
| Lens Shift | The shift needed, up or down and across, as a share of the image (read only) |
| Lens Range | The lens's vertical and horizontal shift range from its spec (0 when not known) |
| Keystone | Shown when the Lens Range is known: "None needed" within the shift, or the vertical and horizontal angles the projector must tilt or turn, with digital correction |
| Brightness | Lux, nits and foot-lamberts on the image |

**Brightness** is the lumens of all the stacked projectors over the image area, times
the gain divided by π for what the audience sees. There are no lens or room losses,
so treat it as an estimate. For scale, cinema aims for about 14 fL; a lit stage needs
several times that.

### A projector on its own

To place a projector without a screen (for example throwing onto a wall or a set
piece):

1. Choose the **Projector** tool (or the **Video Screen** tool with **Projector only** turned on in the Tool bar).
2. Pick a **Model:** from the library with **▾** in the Tool bar, or set the **Aspect:**, **Throw ratio:**, **Lens height:** and **Lumens:** yourself.
3. Click the projector's lens. On or beside a truss or pipe, it hangs there.
4. Click where it throws its image. The throw reaches that point.

**Hung On** says which truss or pipe it hangs under, and moves it to another or to none. **Drop** is the gap from the
underside of the truss to the top of the projector, for its frame or clamps. It moves and trims with the truss, and its
**Weight** counts in the truss's load, its hoists, the Load Overview and Structural Analysis.

![A projector hung under a truss, with what it hangs on and its drop in Object Info](../images/video-projector-hung.png)

Select it to set its **Model** (**▾** lists the library's), **X**, **Y**, **Lens Height**, **Rotation**, **Tilt**,
**Throw**, **Throw Ratio** (with the lens range shown, in a warning colour when
outside it), **Lens Range**, **Aspect** and **Lumens**. Object Info shows the
**Image** size and the **Brightness** in lux. **Weight** and **Power** (with its
circuit) count in the reports. The projector shows in plan with its throw and in 3D, as a body with the frame of its image and rays out to it. Give it a picture (**Media**) and the Lit 3D view and Render Image light what it lands on with that picture, as the Visualiser does.

Where two projectors' pictures overlap, the plan marks the overlap on each with a thick line and
gives its width. Object Info lists it as **Overlap**, with the edge it is on. **Fit Edge Blends**
sets the **Edge blend** of both projectors, and of any others the picture runs on into, to match,
so that their light adds to one. Pictures one over the other to add their light up are left as they
are. This takes each picture as landing at its own throw, so set the throws to the surface first.

**Lens Shift** moves the picture **up** (+) or down as a share of its height, and **across** to the projector's right (+)
or left as a share of its width, without turning the projector. 50% up puts the bottom of the picture level with the lens.

Object Info says what the picture **Lands On**, with the share of it on each thing, and the
**Light There** in lux, for the distance and slant of each surface. It counts what is shown, and
the floor where nothing is drawn. When something straight ahead is nearer or farther than the
throw, **Meets At** gives the distance and **Set Throw** takes it.

### Blend several projectors on one screen

1. Select a projection screen. In Object Info, beside **Projectors**, click **Blend Several…**.
2. Choose the **Projector** from the library (**▾**) and its **Throw Ratio**.
3. Set how many go **Across** and **Up**, and the **Least Overlap** between their pictures.
4. Tick **Picture: Divide among them** to give each projector its part of one picture. It starts ticked when the screen has a picture.
5. Check the throw, the overlap, the lens shift and the brightness, and change the **Lens Height** if the projectors hang elsewhere.
6. Click **Add Projectors**.

![Three projectors blended on a wide screen, with the overlaps marked](../images/new-blend-projectors.png)

Each picture is as large as covers the screen. Where the pictures are then taller or wider than the screen, **Past the
Screen** says by how much. Projectors for a second row go above those of the first. The lenses point straight at the
screen and the lens shift does the rest, so check it against the range the maker gives for the lens.

A divided picture goes on a [media canvas](media-video.md#one-picture-across-several-screens-media-canvas) named after the screen,
pixel for pixel, with the same picture on both sides of each overlap and black past the edge of the screen. From behind, each part is
mirrored so that it reads the right way from the front. Change the picture on any of the projectors, or the parts in
**Production ▸ Visualization ▸ Content Maps…**. A screen that is already on a content map gives its place there to the projectors.
A picture with a mask can't be divided. Lit views show a rear-projected picture on the back of the screen only.

The projectors are separate objects that you can hang, patch for power and give a picture each. The screen then has no
projector of its own: **Use Its Own** in its Object Info gives it back.

Tick **Show Coverage** to see the space the light crosses in 3D views, stopping at whatever it
meets. The edge of the picture is drawn where it lands, in plan and in 3D. A projection screen has
**Show Coverage** too, from its projector to the screen.

![A picture landing on a flat, a platform, the floor and the back wall](../images/new-coverage.png)

These are planning figures: the light is taken as even over the picture, with nothing lost in the
lens or the room.

![A projector on its own (at the bottom, labelled Laser 20K) with its throw lines up to the back wall](../images/video-projector.png)

## LED walls

An LED wall is built from tiles. Its extra rows:

- **Tile Width**, **Tile Height** and **Pixel Pitch (mm)**.
- **Tiles Across**, **Tiles High** and **Turn per Column** resize the wall in whole tiles
  about its middle.
- **Curve (Bow)**: a positive value bows the wall toward the audience, a negative one
  away. 0 is flat.
- **Ground Support**: tick **Ballast outriggers** for a floor-standing wall.
- **Tiles**: across × up, and how many are active.
- **Label**: what the plan says beside the screen. A [data tag](data-tags.md) can say more. Tick **In 3D** to stand it over the screen in elevations, other 3D views and 3D viewports too.
- **Tile Pixels**, **Resolution**, and the **Weight** and **Max Power** of the active tiles (when the
  tile's weight and power are known).

The height is always a whole number of tiles; the number across is the width
rounded to whole tiles. The [LED Wall](tools-audio-video.md#led-wall) tool draws walls
in exact tiles, and counts a curved wall's tiles round its curve.

### Your own equipment

To add an LED tile, projector, network device, loudspeaker, truss, hoist or stage deck of your own, open the Resource Manager's
**Libraries** tab, choose the category and use the **Edit** menu:

- **New…** starts an empty entry. **Duplicate…** starts from the one chosen in the list.
- Fill in the figures you have and leave the rest at 0. Tick **Estimate** beside any that isn't the maker's.
- **Source** and **Checked on** say where the figures come from and when you looked. With both, the entry's figures
  show as the maker's; without them they show as entered by hand.
- **Add Connector** and **Add Property** keep its connectors and anything else you want to note. They are for
  reference: cabling doesn't use them.
- **Add Mounting Point** keeps how many there are, what fixes to them and the most each may carry. VectorCraft shows
  what each takes when the weight is shared evenly, in a warning colour when that is more than it may. A real load is
  rarely shared evenly, so treat it as a guide. Projectors carry theirs into the drawing, under **Mounting**.
- **Edit…** and **Delete** work on your own entries. Drawings that use an entry keep their own copy of its figures.
- **Export My Equipment…** writes them all to a file. **Import Equipment…** adds the entries of such a file on
  another computer, leaving out any the library already has.

A truss of your own has no load table, even when it is a duplicate, so its spans show as not rated.

### Lists in files

Longer lists, and devices for the signal flow diagram, can be written as files. Put a folder for each list under
`Local Libraries` in the VectorCraft data folder (on a Mac,
`~/Library/Application Support/VectorCraft/Local Libraries/<your list>/`; on Windows,
`%APPDATA%\VectorCraft\Local Libraries`; elsewhere `~/.local/share/VectorCraft/Local Libraries`)
and put a `video.json` in it, in the same format as the built-in file: `tiles` with
`manufacturer`, `model`, `pitch` (mm), `tile_w`, `tile_h` (mm), and optionally `weight` (kg),
`power` (W) and `pixels` (across and up, such as `[192, 192]`); `projectors` with `manufacturer`, `model`, `lumens`, `resolution`, `power` (W), `voltage` (such as `200-240`),
`weight`, `throw_min` and `throw_max`; `devices` for the signal flow diagram with `manufacturer`, `model`, `kind`
and `ports` (each with `name`, `count`, `dir`, `signal` and optionally `connector` and `speed`), and optionally
`rack_units`, `weight` and `power`. An LED processor can have `led` with its limits at 60 Hz: `pixels` in all,
`port` for one data port and `outputs` for how many ports, and `pixels_deep` and `port_deep` for 10 or 12-bit colour. `port_by_rate` and `pixels_by_rate` set to `true` say that those go down as the frame rate goes up. A `rigging.json` with `truss`, `hoists` and `decks`, and an `audio.json` with
`speakers`, work the same way. Restart VectorCraft to pick up changes made to these files. The app keeps its own
entries in the folder `My Equipment`.

- Your entries show a **local** tag in the Libraries tab and in the tile menu of the
  LED wall tool.
- When a maker and model are in the built-in list, the built-in entry is kept. If two
  of your lists have the same one, the list with the later name (`... 2026` before
  `... 2024`) is kept.
- A drawing keeps its own copy of the numbers when you use an entry, so it opens the
  same on a computer without your lists.
- A file that is not valid, or bigger than 32 MB, is skipped, and the Libraries tab says
  so. Single entries that are missing a required number are skipped too.

### Cut panels out of a wall

For an arch, a door or a shaped wall, take out single tiles:

1. Select the LED wall (up to 24 tiles across and 16 up).
2. Under **Panels**, with **Leave Out** chosen, click a tile in the small grid to omit it. Click it again
   to put it back. **Reset** restores them all.

Omitted tiles leave holes in 3D and in the picture on the wall, and don't count in
the weight, power or tile count. In plan, a column with every tile omitted is drawn
dashed.

## Show content on a screen

In Object Info, **Content** sets what the screen shows in 3D views and renders:

- **Picture…**: a PNG or JPEG. The drawing keeps a copy with at most 1920 pixels along its longer
  side, which the Visualiser and renders show. Each screen has its own copy, which adds a few
  hundred kilobytes to the drawing's file, or more for a detailed photograph. If a picture you put in
  with an earlier version looks soft, choose it again.
- **Movie…**: any video file ffmpeg can read, up to a minute at 10 frames a second.
  You need ffmpeg installed (on a Mac: `brew install ffmpeg`).
- **Frames…**: several pictures, played in name order. All must be the size of the
  first.

  Movies and frames are shrunk to at most 96 pixels a side. For a sharp moving picture, play a
  folder, NDI or a capture device instead: see [Media on screens](media-video.md).
- **Bars ▾** ▸ **Colour Bars**, or **Moving Bars** to check playback.
- **Clear** removes the content.

The picture follows a curved wall and misses out omitted tiles. It glows on its own
in 3D, so it shows in a dark, lit scene.

![Colour bars on the sample's projection screen in a shaded 3D view](../images/video-screen-3d.png)

### Play moving video

Select the screen and open **Object Info ▸ Shape**. Under **Still frame**, enter
a frame number or choose **First** or **Last**. The drawing remembers a separate
still for each screen. Stopped 3D views and still renders use that choice.

**▶ Play** starts every screen silently from frame 1. Set each screen’s rate
beside the button. During playback, **Use current** saves the displayed frame
on the selected screen and stops playback. **■ Stop** returns to the saved
stills without changing them. **Stop video** in the status bar also works
after you deselect the screen.

### Audition or save a soundtrack

**Movie…** embeds the first audio stream if it can be decoded. With
**ffplay** installed, **Play with audio** restarts all screens and plays only
this screen’s soundtrack. **Mute** leaves the picture running. A change of
speed also changes pitch. Switching tabs stops playback.

**Save WAV…** writes one loop to a new stereo WAV file at the current rate.
Pick a new name if the file already exists. **Remove** drops the soundtrack
from the drawing. Undo restores it. Use **Movie…** again to add sound to a
movie imported in an older version.

A [walkthrough](walkthroughs.md) exports the moving frames as a silent PNG
sequence. Use **Save WAV…** separately if you need the soundtrack.

## Media in the Visualiser, and LED walls

Screens, LED walls and projectors can play image sequences and live video (a capture card,
camera or NDI) in the Visualiser: see [Video and media](media-video.md). An LED wall's
data runs, power chains, pixel map and rear view are in [LED walls](led-walls.md).

## Media sources

**Sources** lists what feeds the screen, one per line, as `kind: name` (for example
`NDI: Stage Cam 1`). The kinds MVR uses are NDI, File, CITP and CaptureDevice. The
sources travel in MVR files (see [GDTF and MVR](gdtf-mvr.md)).

## Video Report and Video Signal Flow

Choose **Production ▸ Lighting Reports ▸ Place Report on Layer ▸ Video Report** (or
**Video Signal Flow**) to place a report table on the active layer. It updates as
the drawing changes; see [Paperwork](paperwork.md) for editing and placing reports.

- **Video Report**: one row per screen and per lone projector, with Screen, Kind,
  Model, Image (size and aspect), Bottom, Source (throw and ratio with any overlap, or the LED tiles
  and pitch), Output (lumens and foot-lamberts, or the LED resolution), Power,
  Weight and Circuit, then a total of screens, projectors, power and weight.
  Unnamed screens are called Screen 1, Screen 2 and so on.
- **Projector Schedule**: one row per projector, on its own or with a screen, with Model, Lens,
  Lumens, where its lens is, Turn and Tilt, Throw, Throw Ratio (with the lens's range), Image,
  Lens Shift and Keystone for a screen's projector, what it Lands On, Lux, and the pipe or truss
  it is Hung On.
- **Video Signal Flow**: one row per media source, with the Signal kind, the Screen it
  feeds, its Kind, Resolution, where it is Hung On, and its Circuit. A screen with no
  sources shows "(none set)". A screen linked to a device in the
  [signal flow diagram](tools-signal-flow.md#lists) takes its sources from the diagram.

## Limits

- Audio preview plays one soundtrack at a time. It has no hardware sync or mixer.
- Imported sound is stereo 16-bit PCM at 24 kHz at the original 10 fps.
- Movies and frames kept in the drawing are at most 96 pixels a side, and a picture at most 1920.
  The colour bars are drawn at the screen's own size in the Visualiser and in renders.
- Brightness ignores lens and room losses.

## See also

- [Video and media](media-video.md)
- [LED walls](led-walls.md)
- [Loudspeakers](loudspeakers.md)
- [Paperwork](paperwork.md)
- [Rendering](rendering.md)
- [Hanging positions](hanging-positions.md)
- [Cables and power](cables-power.md)
