# The Visualiser

[← Guide](README.md)

The Visualiser is a separate workspace for rehearsing a show. It shows your rig lit, from
an audience camera that has nothing to do with the plot, and plays cues, recordings,
live console output and camera moves against one clock. You can save stills and numbered
PNG sequences of what you see. It sends no DMX of its own: it only listens.

This page covers the view itself: the camera, the look of the light and haze, and how
much rig it can show. The other parts of a rehearsal have their own pages:

- [Live DMX](live-dmx.md): driving the picture from a console, and recording DMX.
- [Cue stack and timecode](cue-stack.md): cues, fades, follows, camera moves and chasing
  timecode.
- [Video and media](media-video.md): pictures and live video on screens and projectors.
- [LED walls](led-walls.md) and [Lasers](lasers.md).

![The Visualiser showing the sample plot lit, with haze, from the audience](../images/visualiser-lit.png)

## Before you start

- The Visualiser needs the GPU 3D view. It opens in a drawing that has visible 3D
  objects (the sample plot is a good start: **File ▸ Demo Projects ▸ Sample Lighting Plot**).
- Lighting devices must be in the drawing and, to be driven by DMX, patched
  ([DMX patch](dmx-patch.md)). A device with a GDTF fixture type and mode is decoded
  exactly; others are guessed from their footprint. See [Live Preview](showcase.md#what-dmx-drives).

## Open and leave it

1. Choose **Production ▸ Live Preview ▸ Visualiser**.
2. The workspace replaces the plotting window: the stage fills the middle, a column of
   controls is on the right, the camera buttons are along the top and the transport (the
   time slider) is along the bottom.
3. To go back, click **Return to drawing** at the top right, or press Escape. Rehearsal
   pauses and the plotting window returns.

You can also open it from **DMX Recording** (**Open in Visualiser**) and from the sample
rehearsals (below).

**What you should see:** the rig lit with the plot's current levels, haze in the air and
a header reading "Visualiser" with the preview size. If you see "Preview only" instead of
a size, the first frame is still being drawn.

**If it doesn't open:** the Visualiser needs the GPU 3D view. If your Mac can't start it,
the menu command does nothing useful; see [Troubleshooting](troubleshooting.md).

### Go to the Visualiser app

If you have the VectorCraft Visualiser app, **View ▸ Open in Visualiser** opens the drawing there,
with what is selected picked out.

- The app reads the drawing's file. If the drawing has changes that aren't saved, click **Save and Open**,
  or **Cancel** to stay.
- It never writes to your drawing. When you save the drawing again, the app shows the new version.
- In the app, **Show in VectorCraft** brings you back to the drawing, with the fixture you clicked selected.
- If the app isn't installed, VectorCraft says so.

### Open a demo project

**File ▸ Demo Projects** has shows that need no console and no extra files. Each opens
in a new tab with a short recording. Press Space to play and Escape to return to the
drawing.

| Demo | What it shows |
|---|---|
| **Three Moving Washes** | Three moving washes (seven-lens and two 19-lens) lighting up and sweeping, 4 seconds |
| **36 Moving Washes** | 36 moving washes in three colour groups, a good test of how your Mac copes |
| **GDTF Fixture** | One imported fixture's lens following a cue |
| **Twin-Lens Head** | One head with two lenses driven by different DMX values |
| **Arena Concert** | A band on an arena stage with 76 moving heads (spots, beams and washes, some with a glow of their own behind the lenses), pixel bars and Tornados that tilt and chase, warm retro blinders, strobes, pixel tape round the deck and moving pictures on an LED wall, through eight looks in 36 seconds |
| **Theatre** | A room set in front of a cyc, lit with profiles, fresnels, colour units, a followspot, moving profiles and washes, warm footlights and tape along the lip, through seven looks in 40 seconds |
| **Lighting Effects** | A dark stage and runway with a crowd of 900 in front, under 100 moving heads, a wall of 48 strobes and 25 blinders. It runs twenty-five looks of four seconds each: colour washes, crossing beams, fans, chases, sparkle, a white hit, a blackout with one beam, the whole rig together, and heads that turn over the audience one after another. Nine saved shots show it from the house, wide and close, from inside the crowd, from each end, from the stage, from far away and right in front of two of the strobes. There is no light in the room but the rig's, so it is black between looks. The people are on a layer of their own, **Audience**; hide it for an empty room |
| **Club Night** | A club in a marquee: a square of truss with beams, washes, pixel battens and strobes all round, tilting bars and Tornados on the floor, warm hexagon blinders and tape round the DJ booth, through five looks in 32 seconds |
| **Retro Studio** | A warm television studio: Portman lamps and PATTs that breathe like tungsten, Astera tubes on stands with their pixels running, LightDrops up a slatted wall and soft washes overhead, through five looks in 32 seconds |

**Arena Concert**, **Theatre**, **Club Night**, **Retro Studio** and **Lighting Effects** are whole drawings you can look round and change. They open on
their first shot; the others are under **Saved shots** in the right column, and a slow camera
move is under **Camera path**.

![The stadium production in 3D](../images/new-stadium.png)

**File ▸ Demo Projects ▸ Stadium Production** is a plan rather than a show: a stage with a thrust,
six LED walls, 200 lights on flown trusses, cameras, and the video, network and power behind them.
Everything is linked, so move a truss, widen a wall or rename something and see it follow in the
reports, the signal flow and the exports.

**File ▸ Demo Projects ▸ DMX Scenery** is a different demo: a scenic panel that moves and glows
with DMX, played from the Live Preview palette in the drawing (see [Live Preview](showcase.md)).

## Wireframe, Lit and the Visualiser

VectorCraft shows 3D in two places, and they are easy to mix up.

- **The drawing's own 3D view** has render styles under **View ▸ Render Style**:
  **Wireframe**, **Hidden Line**, **Shaded** and others, up to **Lit (Live Preview)**.
  Wireframe is for plotting: lines only, fast, no light. **Lit (Live Preview)** shows each
  lighting device as a spotlight in your plot's own view, which you can keep working in.
  See [Live Preview](showcase.md).
- **The Visualiser** is always lit. It has no wireframe mode: it is the rehearsal room,
  with its own camera, haze, exposure, cues and recordings. Use the drawing's view to
  build the plot, and the Visualiser to judge the show.

Both use the same lights and the same limits (see [How much rig](#how-much-rig-it-can-show)).

## The camera and shots

Along the top of the Visualiser:

- **Audience** sits you down in the middle of the house, far enough back to see the whole
  stage, looking up at it. **House left**, **House right** and **Overhead** look down on it.
- **Fit** fills the picture with the stage from the way you are looking.
- **Reset** (small, at the right) clears every preview override and returns the camera.
- **Output** (at the right) sets the picture size for stills and sequences (below).

Drag with the main button to orbit, drag with the secondary button to pan, scroll to
zoom, double-click to fit.

These views frame the stage itself. Seats and people in front of it, hidden layers and
anything left far away in the drawing don't make it smaller, so some of them may be out of
the picture. If the auditorium has a back wall, **Audience** stays in front of it and uses a
wider lens.

### The floor and the room

Under **Surroundings** in the right column, choose what stands round the stage. The first
menu has:

- **Automatic**: a floor, if the drawing has none of its own. This is what every drawing
  starts with.
- **None**: only what you drew.
- **Floor**: always a floor. It fades away into the dark some way past the stage.
- **Black box**: a dark room round the stage, with a floor, walls and a ceiling. Walls
  between you and the stage are left out when you look from outside.

The second menu is what the floor is made of: **Matt black**, **Polished concrete** or
**Gloss black**.

Light, shadows and haze fall on the floor and the walls as on anything you drew. They are kept with the
drawing, and changing them is one undo step, but they are seen only in the Visualiser. They
are not on the plan, in the drawing's own 3D view, in a Final render or in anything you
export, and can't be selected.

### Camera memories

Under **Camera memories** in the right column are three slots, 01 to 03. Click **Store**
to keep the current framing and **Recall** to return to it. They live in the open tab
only and are lost when you close the drawing. For shots that stay with the drawing, use
saved shots.

### Saved shots

1. Frame the camera the way you want it.
2. Under **Saved shots**, type a name in **Shot name**.
3. Click **Save shot**.

Shots are kept in the drawing and survive saving and reopening. Use **Recall** beside a
shot to return to it, with the lens it was saved with, and **Delete** to remove it.

### Shot paths

A shot path moves the camera from shot to shot while the show plays.

1. Save two or more shots.
2. Under **Shot path**, click **New path**.
3. Click **Add shot to path** once for each stop, in order. Each step after the first has
   a travel time and an easing: **Linear**, **Ease in**, **Ease out**,
   **Ease in and out** or **Cut** (holds the previous shot for that time, then jumps).
4. Tick **Loop path** if it should repeat.
5. Press **Play** or drag the time slider.

The camera is worked out from the time alone, so scrubbing backwards shows exactly what
playing forwards showed. If you delete a shot a path used, that step says **Missing shot**
and playback skips it. Every edit is one undo step.

Paths made in **Window ▸ Palettes ▸ Walkthrough & Camera Paths** also appear under **Camera path**
once they have keyframes: choose one, set the **Lens** in millimetres, and the camera
follows it. Choose **Free camera** to take control again. See
[Cameras and walkthroughs](walkthroughs.md).

## Choosing what drives the lights

The **Source** pop-up at the top of the right column decides what the lights are doing:

| Source | What happens |
|---|---|
| **Drawing levels** | The active cue or each device's own level |
| **Cue crossfade** | Fades between two of the drawing's cues (**From**, **To**, **Fade time**) |
| **Cue stack** | The show's cue stack and timecode ([Cue stack](cue-stack.md)) |
| **Live DMX** | What a console is sending now ([Live DMX](live-dmx.md)) |
| a recording name | Plays one of the drawing's DMX recordings |

Press Space or click **Play** to start and pause. **Start** returns to the beginning and
**Loop** repeats. The slider scrubs; dragging it pauses at that moment.

## Haze, atmosphere and exposure

The **Preview lighting** and **Atmosphere** sections shape the picture. They change the
preview only; the plot and the recording are never altered.

- **Master** dims every preview fixture. **Blackout** (it becomes **Release blackout**)
  mutes them all.
- **Colour override**: **Plot** shows the true colours. **Split**, **Ice** and **Gold**
  recolour the whole rig for a quick look at a different palette.
- **Beams**: shows the light in the haze. **Shadows** lets objects block light, for the
  [512 lights that matter most to the picture](#how-much-rig-it-can-show).
- **Haze**: how much haze is in the air, 0 to 100% (the default is 18%). Haze is what
  makes light shafts, gobo patterns and laser beams visible: with none, you see lit
  surfaces only. A beam leaves the lens as wide as the glass, fades along its throw, and
  is much brighter when it turns toward the camera than from the side. It is as strong in
  a rig of a thousand as on its own.
- **Haze texture** and **Haze drift**: real haze hangs in wide, soft clouds, and beams
  brighten and fade where they pass through them. **Haze texture** sets how strong that is
  (the default is 75%; at 0% the haze is even), and **Haze drift** how fast the clouds move,
  up to 1 m/s. They move with the show: pause it and they stand still, and the same moment
  always looks the same. With **Live DMX** they keep moving. They are saved with the drawing,
  and Final and Render Image show them too.
- **Haze machines**: put a hazer or a fogger in the drawing and the haze is thickest round it
  and thinner over the house. With none it is as thick everywhere.
- The air between beams glows softly in their colour, most where many beams are close together.
- **Ambient light**: fill light so scenery and the audience read when the stage is dark.
  At the default 8% walls and seats only just show. Raise it to see the room. With
  **Bounced light** on, it is darker in corners and close behind things. At 0 whatever no
  lamp lights is black.
- **Exposure reference** and **Auto**: the slider sets, in lux, how bright a surface must be
  to look white. With **Auto** ticked, the Visualiser works out how bright your whole rig is
  at full and sets the exposure for it, whether that is six lamps or a thousand. Cues,
  flashes and blackouts don't change it, so a quiet look stays quiet and a full hit is much
  brighter. It settles smoothly when you change the drawing or the haze. The slider then
  makes the picture darker (up) or brighter (down) from there. If a look that uses only a
  few lights of a big rig is too dark, lower it. If blinders or beams that face the camera
  fog the whole picture, turn those lamps down: their lenses stay white well below full.
- **Bounced light**: light carries on from what it lands on, so a beam on the floor lights the
  set round it, a red wall tints what stands beside it, and LED walls and screens light the
  stage in front of them. Glossy floors and panels mirror the set and the lit lenses. It
  follows the show exactly: a flash, a blackout or a new colour bounces in the same frame.
  After you open or change a drawing the light fills in over a second or two while you carry
  on working. A line in the panel says which kind of ray tracing is in use, or why there is no
  bounced light. Untick it to save time: surfaces then get the plain **Ambient light**.
- **Glow**: lamps, flames and bright screens spread soft light round themselves, more the
  brighter they are. A lamp flares when it points at you. Untick it for crisp edges.

Glossy surfaces also show soft reflected hot spots, with or without **Bounced light**.

### Gobos in haze

In the Lit view a gobo's pattern runs through the beam as shafts and gaps, and shutters
cut the beam in the air where they cut it on the floor. This is so in a rig of any size. What
stands in a beam cuts its shadow out of the haze as it does on the floor. Custom picture gobos (loaded in Object
Info, see [Live Preview](showcase.md#gobos)) show in the haze like the built-in ones.

## Playback quality and speed

Under **Playback quality**:

- **Auto** adapts the preview's resolution to keep the rate up while playing. Pause for
  full detail. **Performance**, **Balanced** and **Quality** fix the trade-off.
- Choose **30 fps** or **60 fps** as the target. Playback follows elapsed time, so a slow
  machine drops frames rather than slowing the show down.
- The line below shows the preview size as a percentage, and the measured frame rate.
  Hover over the rate for the average, the 95th percentile and the number of slow frames.
  Your graphics chip and backend (for example Metal) show beside it.

Stills and sequences always use the output size you chose, not the preview size.

### Strobes

A strobe's flash lasts as long as the real one's where the maker says how long that is. Otherwise it is
25 thousandths of a second for LEDs and 60 for lamps behind shutter blades, which are estimates, and shorter when the
flashes come fast. Random strobes have uneven gaps, and no two fixtures flash together for long. The same moment of a show
always looks the same, so you can stop, go back and export it.

On a GLP JDC1 and a JDC2 IP the strobe channels also play random parts, ramps, double, triple and (on the JDC1)
quadruple flashes, lightning, spikes, and runs along the white line. GLP names these and doesn't publish their timing, so the
steps and the speed are close to the real ones and not the same.

### Built-in effects

A Martin MAC Aura PXL in its Basic, Extended and Ludicrous modes plays its own effects when a console calls them up: chases, random
pixels, rings, lines, letters, lightning, colour effects such as fire and water, and those for Beam, Aura and zoom together. Channel 23 keeps
units in step, sets them apart or lets each run by itself. The numbers are Martin's. Martin describes each effect in a few words, so the patterns,
colours and speeds are close to the real ones and not the same.

A GLP KNV Cube or KNV Arc plays its strobe patterns too: lines, dots, circles, a snake, a spiral, raindrops and random pixels, with the flare, crossfade,
orientation and colours that you set on its other channels. To run one pattern through a row of units, give them all the same length and
each a later offset: with a line on six units, a length of 30 and offsets of 1, 6, 11, 16, 21 and 26. Rates and flash lengths are GLP's. How each pattern is
drawn, and how fast its steps go, is close to the real one and not the same.

### Real head speed

A real moving head needs time to get to its next position. With **Real head speed** ticked,
as it is to begin with, heads in the Visualiser do too. On live DMX, a recording or a
recorded clip, pan and tilt speed up, travel and slow to a stop on their mark, and a new cue
half way through a move turns the head from where it is. Zoom, focus, iris, frost and framing
blades take their time as well. Dimmers, strobes, cells, colour and wheels change at once, in
the same frame as their DMX.

Untick it and every head jumps straight to where its channels ask.

- **How fast:** the times in the fixture's own GDTF, if it gives any. For a few heads, the
  pan and tilt times their maker publishes. Otherwise an estimate for that kind of head: beam,
  wash, spot or large profile.
- A moment in a recording always looks the same, whether you play to it, scrub to it or save
  it as a still.
- Cues made in VectorCraft, the drawing's own 3D view, Render Image and light levels always
  show heads at their final position.
- A movement speed channel on the fixture is not followed.

### How much rig it can show

The Visualiser (and the Lit view in the drawing) lights up to **1,024 light sources**. Beyond
that the extra lights are left out. Up to **512 of them cast shadows**: the ones that light most of what
the camera sees, so a dim lamp on a face comes before a bright one that points out of the
picture. In a larger rig the shadows of the least of those 512 are lighter, so that none comes or goes
with a jump as heads and camera move. A
rig of 512 or 1,024 lights draws in well under half the time it did before 0.9.39, but a
large rig on an older Mac can still fall short of 60 fps. If playback is choppy:

1. Switch **Playback quality** to **Auto** or **Performance** and the target to 30 fps.
2. Turn **Bounced light** off, then **Shadows**, then **Beams**.
3. Close other busy apps.

## Save a still or a sequence

- **Save still…** (top right) writes the stage as a PNG.
- **Export frames…** writes a numbered PNG sequence at 1 to 60 frames a second from a
  recording, a cue fade, the cue stack or a camera path. It is greyed out until one of
  those is chosen, and live DMX must be recorded first.

Choose **Output** to set the size: **Stage size**, **HD · 1280 × 720**,
**Full HD · 1920 × 1080**, **UHD · 3840 × 2160**, **Portrait · 1080 × 1920** or
**Square · 1080 × 1080**. In the export window set **Start** and **End (exclusive)**,
the **Frame rate** and **Output**, then click **Choose folder…**. VectorCraft makes a new
subfolder for each take and writes a `sequence.json` with it. **Cancel · Esc** stops an
export and keeps the frames already written. The result is silent, and video screens show
their saved stills (live sources use the newest frame at that moment). To have a screen's own
video run with the show, select the screen and tick **Play with the show** in Object Info.

Leave the window size alone while you export if you chose **Stage size**.

## Limits

- It needs GPU 3D, and works on Mac. Windows has not been checked on a real system.
- Preview is a visual approximation. Brightness and colour are not calibrated to a
  manufacturer's light output. Strobe timing, lens positions and zoom between published
  values are estimates.
- Camera memories are per tab and not saved. Saved shots and shot paths are saved.
- The Visualiser never sends DMX.
- Over 1,024 lights, the extra lights are left out. A derby, moonflower or mirror-ball effect
  counts as one light for each of its beams, up to 48. Its beams don't rotate.

**Not yet checked with real hardware:** the picture has been compared with generated
recordings and test drawings, not side by side with a real rig or a real console.

## See also

- [Live DMX](live-dmx.md)
- [Cue stack and timecode](cue-stack.md)
- [Video and media](media-video.md)
- [LED walls](led-walls.md)
- [Lasers](lasers.md)
- [Live Preview](showcase.md)
- [Cameras and walkthroughs](walkthroughs.md)
