# Lasers

[← Guide](README.md)

> **Safety:** the beams are a visual preview. The [safety planning aid](#safety) estimates
> hazard distances, but laser safety belongs to a qualified laser safety officer and your
> local regulations. Do not use VectorCraft to approve a laser show.

A Laser object lets you place a laser in the plan, aim it, give it a figure or an ILDA show,
patch it, and see its beams cutting through haze and its figure landing on scenery in the
[Visualiser](visualiser.md). [Laser fixtures from the library](#laser-fixtures-from-the-library)
throw beams there too.

![A laser placed in plan, with its scan edges dashed, and the three lasers of the demo rig](../images/laser-plan.png)

## Place a laser

There are two ways.

**With the Laser tool**

1. In the **Lighting** tool set choose the **Laser** tool (or press ⌥⇧J on a Mac; on other
   keyboards Alt+Shift+J).
2. Click where the laser stands. The prompt says "Click where the laser stands (height
   above the layer in Object Info)."
3. Click, or drag from the first click, toward where it points. The prompt says "Click, or
   drag from the first click, toward where it points."

**From the menu**

1. Choose **Production ▸ Effects ▸ Add Laser**.
2. A laser follows the pointer: click where it goes. It is aimed down the plan toward the audience, and is
   selected.

Either way it is one undo step. In plan the laser draws with its scan edges dashed. In 3D it
is a small body with the scan cone.

A laser on a pipe or truss goes with it once you [attach it](hanging-positions.md#tie-tape-lasers-and-effects-to-it).

## Set it up in Object Info

Select the laser. Object Info shows:

| Row | What it does |
|---|---|
| **Model** | A name for the laser |
| **X**, **Y** | Where it stands |
| **Aperture Height** | Height of the beam's exit above the layer |
| **Rotation** | Which way it points in plan |
| **Tilt** | Up (+) or down (−) from level, in degrees |
| **Scan Angle** | The full optical scan angle, the same each way (1° to 120°) |
| **Red Power**, **Green Power**, **Blue Power** | Output per colour in milliwatts. Preview brightness only |
| **Content** | What it draws: a built-in figure, or an ILDA show |
| **ILDA…** | Choose an ILDA `.ild` file to play |
| **Frame Rate** | For an ILDA show, frames per second |
| **Scan Rate** | Points per second the scanner draws, in kpps |
| **Refresh** | Points in the longest frame and the repeat rate it gives. Turns to a warning colour below about 25 Hz, when a real figure flickers |
| **Channel**, **Universe**, **DMX Address** | Its patch, if any |
| **DMX Mode** | The seven channels (below) |
| **Divergence**, **Beam Diameter**, **Audience Below**, **Show in plan** | Inputs for the [safety planning aid](#safety): NOHD and audience result are shown below them. |

Built-in figures in the **Content** pop-up are Dot, Fan, Circle, Square, Triangle, Star,
Cross and Wave.

## Laser fixtures from the library

A laser in the fixture library, such as a Laserworld CS-1000RGB or a GLP impression Laser, is placed,
hung, focused, patched and counted like any other lighting device. In the Visualiser it throws a
fan of beams from its window along its aim, and it lights no pool on the stage.

- **Color** in Object Info colours its beams. **Channel** puts it in cues.
- With live or recorded DMX it reads its own mode: dark when all its channels are at zero, else at
  its dimmer, in the colour it mixes. A moving head turns. Channels that choose or move a figure
  are not followed.
- It can have a track on the [effects timeline](#effects-timeline), which can play any figure on it.
- Power and scan angle are the maker's where we have them. Otherwise they are the same as a new
  Laser object's.
- The [safety planning aid](#safety) does **not** assess it, and says so. For that, add a Laser object
  with the figures from the maker's data sheet.

Units that are mostly LED effects with a small laser added light the stage as LED fixtures do.

## Play an ILDA show

1. Select the laser (or several lasers).
2. Choose **Production ▸ Effects ▸ Import ILDA Show…**, or click **ILDA…** beside Content in
   Object Info.
3. Choose a `.ild` file.

**What you should see:** the Content pop-up reads `ILDA name (frames)` and, for a
multi-frame file, **Frame Rate** appears. A multi-frame show plays at that rate and loops.

ILDA formats 0, 1, 2 (the colour palette), 4 and 5 are read, with the standard 64-colour
palette for indexed frames that have none. A blanked point is a move with the laser off. The
file's own bytes are kept in the drawing, so the drawing is self-contained.

**If it won't load:** a file over 16 MiB, with over 4,096 frames or 2,000,000 points, a
truncated or damaged file, a format 3 file, or an unknown format is refused with a message
and nothing changes.

## Control it by DMX

A laser uses one seven-channel mode, patched by **Universe** and **DMX Address** like any
other device:

| Channel | Control |
|---|---|
| 1 | Dimmer |
| 2 | Red |
| 3 | Green |
| 4 | Blue |
| 5 | Pattern or frame: 0 plays the laser's own content (a show plays all its frames); 1 and up pick built-in pattern N, or hold show frame N |
| 6 | Size, 0 to 100% |
| 7 | Rotation (value × 360 / 256 degrees) |

Recorded DMX and live input ([Live DMX](live-dmx.md)) drive patched lasers. A patched laser
whose universe is missing from a recording is dark, as the lights are. Under the plot, a cue
crossfade or the cue stack, a laser with a channel takes its dimmer from the cue's level for
that channel, and a laser with no channel is not cued and stays on. **Master** and
**Blackout** in the Visualiser apply.

## See it in the Visualiser

1. Choose **Production ▸ Live Preview ▸ Visualiser**.
2. Raise **Haze** if the beams look faint (the default 18% shows them).

![A fan, a circle and a star from three lasers in haze, with the figures landing on the scenery](../images/laser-lit.png)

Each beam runs from the aperture to the first surface it meets, up to 40 metres if it meets
nothing, and the figure is drawn brighter where it lands, following the surface. A figure
on a wall shows even without haze; the beams in the air need haze. Figures with many points
have their beams thinned so the sheet of light doesn't saturate. Per frame, over all lasers,
the preview draws up to 1,024 beams and 4,096 figure segments, and thins the rest.

## Exchange through MVR

Lasers go out in an MVR file and come back as fixtures, each with a generated GDTF
description. Use **File ▸ Export ▸ MVR…** and **File ▸ Import ▸ MVR…** as in
[GDTF and MVR](gdtf-mvr.md). For a console, patch the laser first so the exported fixture
carries a universe and address. A step-by-step recipe is in
[Walkthroughs](walkthroughs.md#place-and-aim-a-laser-and-send-it-to-a-console-by-mvr).

**Not yet checked:** the generated laser GDTF has not yet been opened in another program (a
console or another visualiser). Treat the laser as a placeholder fixture there until you have
checked it.

## Effects timeline

The **Effects timeline** in the Visualiser inspector plays timed laser clips, and clips for
[water, flame and pyro devices](effects.md#effects-timeline), on the show
clock, the same clock the cue stack and recorded clips use.

### Build a timeline

1. Place one or more lasers (the Laser tool, or laser fixtures from the library) and open the Visualiser.
2. Under **Effects timeline**, choose **Add track** and pick a laser. Each track drives one laser.
3. Press **Add clip**. A four second clip lands at the playhead on the chosen track (click a track name to choose it).
4. Select the clip to set what it plays: **Own content** (the laser's ILDA show, or its pattern), a **Frame range** of that show, or a built-in figure. A frame range loops at the laser's frame rate.
5. Set **Fade in** and **out** in seconds.
6. For keyframes, pick a parameter (Intensity, Red, Green, Blue, Size, Rotation, Offset X, Offset Y), set the value, move the playhead inside the clip and press **Key at playhead**. Each key has its own easing to the next one; before the first key and after the last the value holds. Offsets shift the figure before size and rotation apply, so they turn with Rotation.

### Edit on the timeline

| Do | To |
|---|---|
| Click the ruler, or drag along it | Scrub the show clock |
| Drag a bar | Move the clip, also to another track |
| Drag a bar's left or right end | Trim it. Trimming the start keeps the content where it was on the clock |
| Scroll sideways | Pan |
| Pinch, or Ctrl-scroll | Zoom. **-**, **+** and **Fit** do the same |
| **Snap** | Clip starts always land on frames of the show clock. With Snap on, lengths do too |

Each drag is one undo step, made when you let go. Every change is undoable and saved with the drawing. Older drawings open with an empty timeline.

### How it joins the other inputs

- While a clip is playing on a laser, the timeline sets that laser's content, level, colour, size and rotation. The chosen Source (plot, fade, cue stack, console, recording) is not read for that laser, so it shows even with no console connected.
- Outside its clips a laser follows the Source as before.
- **Master** and **Blackout** always apply.
- On one track, the clip that started last plays alone. On two tracks that drive the same laser, the lower track wins.
- Clips end exclusive, so clips placed edge to edge hand over on one frame.
- With MTC or LTC chasing, the timeline follows the incoming timecode exactly as cues do.

## Safety

**This is a planning aid only. It is not a substitute for a laser safety officer, a
site-specific risk assessment, an approval where one is needed, or local regulation. Do
not use it to approve a show.**

Enter what the laser's data sheet says: the three powers, **Divergence** (mrad) and **Beam
Diameter** (mm). VectorCraft then shows, in Object Info:

- **NOHD**, the nominal ocular hazard distance: how far from the laser the beam can still
  exceed the exposure limit for a 0.25 s blink. Shown static (the scan has stopped) and
  with the scan running.
- **Audience**: whether the hazard zone reaches the audience, and by how many metres.

The audience is every seat of every visible **Seating Layout** (a head 1.7 m above the
seat's floor). For a standing audience tick **Audience Below** and set a height above the
layer. Tick **Show in plan** to draw the hazard zone in the plan view.

In the Visualiser inspector, **Laser safety** lists every laser with power, NOHD and
margin, draws the hazard zones in red (brighter where they reach people), and can copy or
save a text report. The check assumes full output, full scan, no scenery in the way, and
the static NOHD.

It does not cover pulsed or non-visible lasers, mirrors and reflective surfaces, aircraft,
binoculars, equipment failure, or beam attenuation and interlocks. The formulas are listed
in the Laser safety section of docs/VISUALISER.md.

## Limits

- The effects timeline has tracks for lasers and effect devices only (not lights), with no per-track merge mode, no
  crossfade between overlapping clips and no audio waveform. A clip plays the laser's own
  ILDA show, not another file. A track whose laser was deleted shows a red mark and plays nothing.
- The safety planning aid covers visible continuous lasers only; see [Safety](#safety) for what it leaves out.
- The preview does not model a real projector's brightness, colour accuracy or scanning on
  curved surfaces. For an ILDA file with several projector numbers, only the first one's frames play.
- Windows and Vulkan are not checked on a real system. No physical laser or laser controller
  has been tried.

## See also

- [The Visualiser](visualiser.md)
- [Live DMX](live-dmx.md)
- [GDTF and MVR](gdtf-mvr.md)
- [Tools: Lighting](tools-lighting.md)
