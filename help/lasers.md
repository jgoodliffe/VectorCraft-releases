# Lasers

[← Guide](README.md)

> **Safety: this is a visual preview, not a laser safety calculation.** VectorCraft does
> not work out maximum permissible exposure (MPE), nominal ocular hazard distance, a laser
> class, or the rules for scanning the audience. The power you type only sets how bright the
> preview looks. Do not use VectorCraft to approve a laser show. Laser safety belongs to a
> qualified laser safety officer and your local regulations.

A Laser object lets you place a laser in the plan, aim it, give it a figure or an ILDA show,
patch it, and see its beams cutting through haze and its figure landing on scenery in the
[Visualiser](visualiser.md) and in the drawing's Lit view.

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

1. Choose **Spotlight ▸ Effects ▸ Add Laser**.
2. A laser appears at the middle of the view, aimed down the plan toward the audience, and is
   selected.

Either way it is one undo step. In plan the laser draws with its scan edges dashed. In 3D it
is a small body with the scan cone.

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
| **Safety** | "Visual preview only. Not an MPE or hazard-distance calculation." |

Built-in figures in the **Content** pop-up are Dot, Fan, Circle, Square, Triangle, Star,
Cross and Wave.

## Play an ILDA show

1. Select the laser (or several lasers).
2. Choose **Spotlight ▸ Effects ▸ Import ILDA Show…**, or click **ILDA…** beside Content in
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

1. Choose **Spotlight ▸ Showcase ▸ Visualiser**.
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

## Limits

- No hazard calculation of any kind (see the safety note).
- The preview does not model a real projector's brightness, colour accuracy or scanning on
  curved surfaces. For an ILDA file with several projector numbers, only the first one's frames play.
- Windows and Vulkan are not checked on a real system. No physical laser or laser controller
  has been tried.

## See also

- [The Visualiser](visualiser.md)
- [Live DMX](live-dmx.md)
- [GDTF and MVR](gdtf-mvr.md)
- [Tools: Lighting](tools-lighting.md)
