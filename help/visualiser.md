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
  objects (the sample plot is a good start: **File ▸ Open Sample Lighting Plot**).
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

### Try a sample rehearsal

The **File** menu has four rehearsals that need no console and no extra files. Each opens
in a new tab with a short recording. Press Space to play and Escape to return to the
drawing.

| Menu | What it shows |
|---|---|
| **File ▸ Open Wash Rehearsal** | Three moving washes (seven-lens and two 19-lens) lighting up and sweeping, 4 seconds |
| **File ▸ Open 36-Head Rehearsal** | 36 moving washes in three colour groups, a good test of how your Mac copes |
| **File ▸ Open GDTF Rehearsal** | One imported fixture's lens following a cue |
| **File ▸ Open Twin-Lens Rehearsal** | One head with two lenses driven by different DMX values |

**File ▸ Open DMX Scenery** is a different sample: a scenic panel that moves and glows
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

- **Audience**, **House left**, **House right** and **Overhead** jump to those views.
- **Fit** frames the whole stage again.
- **Reset** (small, at the right) clears every preview override and returns the camera.
- **Output** (at the right) sets the picture size for stills and sequences (below).

Drag with the main button to orbit, drag with the secondary button to pan, scroll to
zoom, double-click to fit.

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
shot to return to it and **Delete** to remove it.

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
- **Beams**: shows the light cones. **Shadows** lets objects block light.
- **Haze**: how much haze is in the air, 0 to 100% (the default is 18%). Haze is what
  makes light shafts, gobo patterns and laser beams visible: with none, you see lit
  surfaces only. Beams fade through haze naturally, and dense rigs thin their cones so
  they don't wash to white.
- **Ambient light**: fill light so scenery and the audience read when the stage is dark.
  At the default 15% walls and seats show as a soft grey.
- **Exposure reference** and **Auto**: the slider sets, in lux, how bright a surface must be
  to look white. With **Auto** ticked, the Visualiser meters the rig and raises the
  reference for a dense rig so colour and beams stay readable; it settles smoothly as
  you work. The slider is then the floor. Untick **Auto** for a fixed exposure.
- **Glow**: lenses, LED walls and very bright floor highlights spill soft light around
  them. Untick it for crisp edges or to save a little time.

Glossy surfaces also show soft reflected hot spots; there is nothing to set for that.

### Gobos in haze

In the Lit view a gobo's pattern runs through the beam as streaks and gaps, and gobos
break the haze into shafts that shadows can cut. This detail is drawn for rigs of up to
32 lights. Above that the beams are plain cones, to keep the frame rate up. Custom
picture gobos (loaded in Object Info, see [Live Preview](showcase.md#gobos)) project more
sharply than before.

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

### How much rig it can show

The Visualiser (and the Lit view in the drawing) lights up to **1,024 light sources**, of
which the **16 brightest cast shadows**. Beyond that the extra lights are left out. A
rig of 512 or 1,024 lights draws in well under half the time it did before 0.9.39, but a
large rig on an older Mac can still fall short of 60 fps. If playback is choppy:

1. Switch **Playback quality** to **Auto** or **Performance** and the target to 30 fps.
2. Turn **Shadows** off, then **Beams**.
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
their saved stills (live sources use the newest frame at that moment).

Leave the window size alone while you export if you chose **Stage size**.

## Limits

- It needs GPU 3D, and works on Mac. Windows has not been checked on a real system.
- Preview is a visual approximation. Brightness and colour are not calibrated to a
  manufacturer's light output. Strobe timing, lens positions and zoom between published
  values are estimates.
- Camera memories are per tab and not saved. Saved shots and shot paths are saved.
- The Visualiser never sends DMX.
- Rigs of over 32 lights lose gobo streaks in haze; over 1,024 lights, the extra lights
  are left out. A derby, moonflower or mirror-ball effect counts as one light for each of its
  beams, up to 48. Its beams don't rotate.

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
