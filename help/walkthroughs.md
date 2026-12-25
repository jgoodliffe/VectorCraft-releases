# Walkthroughs and cameras

[← Guide](README.md)

Place cameras to keep the views that matter (the director's seat, the back of the
balcony, a follow-spot position), walk through the model in the first person, and make
camera paths that play back or export as animation frames.

## Place a camera

The **Camera** tool is in the **Visualization** tool set.

1. Pick the Camera tool.
2. Click where the camera stands.
3. Click what it looks at.

In plan the camera draws as a small body facing its target, with a dashed sight line to
a target cross and its name. New cameras are named Camera 1, Camera 2 and so on, with
the eye 1700 mm above the layer and the target 1000 mm up. With the Selection tool,
drag the eye or the target handle to re-aim it.

![The Camera tool, in the Visualization tool set](../images/walkthroughs-camera-tool.png)

### Camera settings in Object Info

| Field | What it is |
|---|---|
| Name | The camera's name, as it shows in plan and in lists |
| Eye X, Eye Y, Eye Height | Where the lens is; the height is above the layer |
| Target X, Target Y, Target Height | The point it looks at |
| Focal Length | The lens, 10 to 300 mm (35 mm full-frame equivalent). The **24**, **35**, **50** and **85** buttons set the common ones |
| Horizontal FOV | The angle the lens takes in, worked out from the focal length |

New cameras have a 35 mm lens (about 54° across).

### Look through a camera

Click **Look Through Camera** in Object Info. The drawing turns to a perspective 3D view
from the camera's eye, framed to its lens. The render mode is the one you last used in
3D.

The **Visualization** palette lists every camera too: **Window ▸ Palettes ▸
Visualization**, then the **Cameras** tab (also **Window ▸ Palettes ▸ Cameras**). Each row shows its eye and target heights, with
**Look Through** and **Select** buttons.

### Camera Match

**View ▸ Camera Match** works two ways:

- **In a 3D view with no camera selected**, it places a new camera where the view is
  looking from, aimed at what it is looking at. Use it to keep a view you have orbited
  to.
- **With a camera selected**, it looks through that camera.

## Walk through the model

**Window ▸ Palettes ▸ Walkthrough & Camera Paths** (near the bottom of the list, after
**Resource Browser**) opens the **Walkthrough & Camera Paths** window.

1. Click **Enable Walkthrough**. If you are in Top/Plan, the view turns to Front. The
   view switches to perspective.
2. Click in the drawing, then hold the keys:

   | Key | Moves |
   |---|---|
   | `W` / `S` | Forward / back |
   | `A` / `D` | Left / right |
   | `E` / `Q` | Up / down |
   | `⇧` with any of them | Three times as fast |

3. Set **Speed** (0.5 to 25 m/s; 3 m/s to start) for the size of the venue.

The window shows the eye's position as you go. Turn your head with the Flyover tool or
the view cube ([3D views](3d.md)). Click **● Walkthrough Active** to stop. The keys do
nothing while you are typing in a field.

## Make a camera path

A camera path is a list of keyframes, each a view at a time in seconds. Playback glides
smoothly from one to the next. Paths are saved with the drawing.

1. In **Saved Camera Paths**, click **+ New Path**. It is named Walkthrough 1,
   Walkthrough 2 and so on; pick between paths in the pop-up.
2. Set up the first view (orbit, walk, or look through a camera), then click
   **+ Capture Current 3D View**. The first keyframe is at 0 s; each one after is 2 s
   after the last.
3. Move to the next view and capture again. Repeat.
4. Or click **+ From Placed Cameras** to add a keyframe for every camera in the drawing,
   2 s apart.

The keyframe table lists each one with its **Time (s)** (drag or type to change it) and
its angles round and down. **Go** turns the view to that keyframe; **×** deletes it.

Above the table:

- **FPS** sets frames per second for export (1 to 60; 24 to start).
- **Loop** plays the path round and round.
- **Delete** removes the path.

Every change is one undo step.

### Play it back

- **▶ Play** plays the path in the active view; **⏸ Pause** stops where it is.
- **⏹ Stop** goes back to the start.
- Drag the time slider to scrub to any moment.

Playback is always in perspective, in the view's current render mode. Lit (Live Preview)
shows the rig lit as it plays.

## Orbit the model: Create Animation…

**Model ▸ Create Animation…** makes a camera path that circles the whole drawing.

1. Set **Length** in seconds (2 to 600; 20 to start) and **Looking down**, the angle the
   camera looks down at (0° to 89°; 25° to start).
2. Click **OK**.

The path (Orbit 1, Orbit 2…) has a keyframe every 45° round the centre of the drawing
and loops. The Walkthrough & Camera Paths window opens with it, ready to play or export.

## Export the frames

Under **Export Animation (PNG Sequence)**:

1. Pick a size: **640 × 360 (Draft)**, **1280 × 720 (HD)** or **1920 × 1080 (Full HD)**.
2. Pick **Draft** or **Final**. Draft takes a second or so a frame; pick its **AA**
   (anti-aliasing), **1×** or **2×**. Final adds soft shadows and bounced light
   ([Final quality](rendering.md#final-quality)); set its samples for each pixel, 48 to start.
3. Click **Export N PNG Frame(s)…** (it says how many frames the path makes at its FPS)
   and choose a folder.

The frames are written as `frame_0001.png`, `frame_0002.png` and so on. They render in
the background while you go on working; a progress bar shows how far it has got, and
**Cancel Export** stops it. The status bar says when it is done.

Final is for short moves. A 1280 × 720 frame of a small stage took about 14 seconds at 48 samples
on a busy 10-core Mac, so ten seconds at 24 frames a second is about an hour. The window says how
long is left. Render one view with **File ▸ Export ▸ Render (lit 3D view)…** first to choose the
samples: with too few, the picture shimmers from frame to frame.

Each frame is a lit render, like **File ▸ Export ▸ Render (lit 3D view)…**: every
lighting device is a spotlight in its gel colour, with the ambient light, exposure, haze
and shadows from **View ▸ Set Lighting Options…** ([rendering](rendering.md)). The view's
Clip Cube applies.

Moving content on video screens and LED walls plays along: each frame shows the screen
at that moment of its clip ([video](video.md)).

To make a movie, put the numbered frames together in a video editor at the path's FPS.

## End-to-end recipes

Five complete jobs, start to finish. Each says what you should see at the main steps and
what to do if it doesn't. The pages they lean on are linked at the top of each.

### Preview a grandMA3 show over sACN

*Uses: [Consoles](consoles.md), [Live DMX](live-dmx.md), [The Visualiser](visualiser.md).*

You need a grandMA3 console or onPC on the same network as your Mac.

1. In VectorCraft, open your plot and patch the lighting devices ([DMX patch](dmx-patch.md)).
   If the desk already has a patch, choose **File ▸ Import ▸ Console Patch (ASCII / Eos /
   grandMA)…** and pick its grandMA CSV, or swap the rig by MVR: **File ▸ Export ▸ MVR…**,
   import it on the desk. Make sure both sides use the same universes and addresses.
2. On the grandMA3, open **Menu ▸ DMX Protocols ▸ sACN**. Add a line for each universe range
   you patch: **Mode** Output, the grandMA3 universe and **Amount**, and the sACN universe.
   Leave multicast on.
3. Turn on **Enable Output**. On onPC with no console or node, also turn on
   **Send sACN If Idle Master**.
4. In VectorCraft choose **Production ▸ Live Preview ▸ Visualiser**.
5. In the **Source** pop-up choose **Live DMX**, choose **sACN E1.31 (UDP 5568)**, then click
   **Start input**.
6. Bring up a few fixtures at the desk.

**What you should see:** the status reads `sACN · 1 universes · …packets` and the matching
fixtures light on screen in the colours and positions the desk sends.

**If not:** "Waiting for DMX…" means nothing has arrived; check **Enable Output**, the
universe numbers and that both computers are on the same network. Lights that stay dark with
packets arriving mean the patch differs. See [Live DMX](live-dmx.md#if-it-doesnt-work).
If you run onPC without a viz key, the number of parameters it sends may be limited; see
[Consoles](consoles.md#preview-a-show-live-over-sacn).

**Not yet checked with real hardware:** this recipe has not been tried against a real
grandMA3.

### Record a rehearsal and play it back from timecode

*Uses: [Live DMX](live-dmx.md), [Cue stack](cue-stack.md).*

1. Start live input as in the recipe above (or any Art-Net or sACN source).
2. In the Visualiser, under **Cue stack**, set the frame rate (for example **25 fps**) and
   type the show's start in **starts at** (for example `01:00:00:00`).
3. Under **Recorded clips**, tick **Arm**.
4. When the rehearsal starts, click **Record**. A red line shows the time.
5. Run the rehearsal. Click **Stop** at the end.
6. The take appears as "Clip 1". Type its start in its **Time** box if it should begin at a
   particular timecode, and choose **HTP** or **Latest**.
7. Set the main **Source** to **Cue stack** and press Space.

**What you should see:** when the clock reaches the clip's time the lights replay the
rehearsal exactly.

8. To play it from a timecode source instead of its own clock, set the stack's **Source** to
   **MTC** (choose the MIDI input) or **LTC** (choose the audio input and **Channel**; allow
   the microphone when macOS asks). Start the timecode.

**What you should see:** a green **Locked** with the incoming time, and the clip starts when
the timecode reaches it.

**If not:** a red **No signal** means nothing arrives (check the port or channel, **Rescan**);
a yellow rate warning means the source and the show use different frame rates. Save the
drawing to keep the clip.

**Not yet checked with real hardware:** MTC, LTC and DMX recording have been tried only with
generated signals.

### Put live camera video on an LED wall

*Uses: [Video and media](media-video.md), [LED walls](led-walls.md).*

1. Draw an LED wall: pick a tile from **Resource Manager ▸ Libraries ▸ LED Tiles**, choose the
   **Video Screen** tool, and click the wall's two ends ([LED walls](led-walls.md)).
2. Select the wall. In **Object Info**, on the **Media** row, choose **Capture**.
3. Choose your camera or capture card in the **Source** pop-up and, if you like, a mode
   (**1080p**).
4. If the status says it has not been allowed yet, click **Allow camera** and allow it when macOS asks.
5. Choose **Production ▸ Live Preview ▸ Visualiser**.

**What you should see:** the status line reads "Receiving 1920 x 1080 …" and the wall shows the
camera, brightly lit. Move in front of the camera and watch it follow.

**If not:** **Retry** after plugging in the device; if you refused permission, turn VectorCraft
on in **System Settings ▸ Privacy & Security ▸ Camera**. NDI sources can't be used in the signed
download ([Video and media](media-video.md#ndi)); use a capture device.

**Not yet checked with real hardware:** no capture card or NDI source has been tested.

### Place and aim a laser and send it to a console by MVR

*Uses: [Lasers](lasers.md), [GDTF and MVR](gdtf-mvr.md).*

This is for previewing and planning only. It is not a laser safety calculation.

1. Choose the **Laser** tool (⌥⇧J) in the **Lighting** tool set.
2. Click where the laser stands, then click (or drag from that click) where it points.
3. Select it. In **Object Info** set **Aperture Height**, **Tilt**, **Scan Angle** and the
   **Red Power**, **Green Power** and **Blue Power** you plan to use. Choose a figure in
   **Content**, or **ILDA…** for a file.
4. Give it a **Universe** and **DMX Address** so it carries a patch.
5. In the plan check the dashed scan edges point where you meant, then open the Visualiser
   (**Production ▸ Live Preview ▸ Visualiser**) and look from **House left**.

**What you should see:** beams through the haze and the figure where it lands.

6. Choose **File ▸ Export ▸ MVR…** and save the file.
7. Import the MVR file in the console's patch ([Consoles](consoles.md)), or use
   **Production ▸ MVR-xchange ▸ MVR-xchange…** to publish it live.

**If not:** no beams means little haze (raise **Haze**); a console that doesn't recognise the
laser may need you to patch it by hand. Remember the generated GDTF has not yet been opened
in another program.

### Plan an LED wall's data and power

*Uses: [LED walls](led-walls.md).*

1. Draw the wall from a library tile ([LED walls](led-walls.md#set-up-the-wall)).
2. Select it. If any panels are missing (an arch, a door), click them in **Panel Cutouts**.
3. In **Object Info** set **Pixels per Port** to your processor's real limit, then choose the
   **Data Route** and **Start Corner**.
4. Read **Data Ports**: for example `3 ports, busiest 628,994 px (96 %)`. If it is near 100%,
   or a single panel exceeds the budget, change the route or add a port.
5. Set the **Breaker** and **Voltage**, or type **Panels per Chain**. Read **Power Chains**,
   for example `3 chains of up to 19, 12.4 A max`.
6. Click **Place Rear View**.

**What you should see:** a mirrored group beside the wall with the panels numbered in cabling
order, blue data runs, red power chains, and `PWR n IN` boxes.

7. Click **Export Pixel Map…** and give the video team the PNG and CSV.

**If not:** "Set tile power or panels per chain" means the tile's power isn't known; type the
panels per chain. If the pixel map refuses to export, the wall is over the size limit.

## Limits

- **Window ▸ Palettes** has two items called **Cameras**: the one under **Lights** opens
  the Visualization palette's Cameras tab, the one after **Resource Browser** opens
  Walkthrough & Camera Paths.
- Animation exports as a PNG sequence only, not as a movie file.
- Exported frames are always lit renders; they do not follow the view's render mode
  (Hidden Line, Sketch and so on).
- A DMX recording does not play along in exported frames; the rig shows its own levels.
- Keyframes store the view's position and angles only; a change of render mode, lens or
  Clip Cube between keyframes is not animated.
- Turning the head while walking needs the mouse (Flyover or the view cube); there are
  no keys for it.

## See also

- [3D views](3d.md)
- [Rendering](rendering.md)
- [Visualization tools](tools-visualization.md)
- [Live Preview](showcase.md): cues, live DMX and recordings
- [Saved views](saved-views.md)
