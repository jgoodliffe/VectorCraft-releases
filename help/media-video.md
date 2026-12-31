# Video and media in the Visualiser

[← Guide](README.md)

Screens and LED walls can play a picture, an image sequence, or live video, and projectors
can throw them onto your scenery. Media is for rehearsing how the show will look. This page
covers pictures and sequences, projectors, live sources (a webcam, a capture card or NDI),
and the permissions macOS asks for.

Drawing screens, projectors and LED walls, and the older **Content** and **Movie…** preview
that plays in the drawing's 3D view, are in [Video](video.md). LED wall production is in
[LED walls](led-walls.md).

## Image sequences and pictures

An image sequence is a folder of numbered PNG or JPEG files. Nothing is embedded in the
drawing: it remembers where the folder is. If the folder is inside or beside the saved
drawing, the path is stored relative to it, so you can move both together. (An unsaved
drawing stores the full path.)

1. Select the screen, LED wall or projector.
2. In **Object Info**, find the **Media** row. Choose **File** (the default).
3. Click **Folder…** and pick the folder of frames, or **Picture…** for a single still.
4. Set:
   - **Rate**: frames per second.
   - **Loop**: tick to start again after the last frame; untick to hold the last frame.
   - **Starts at**: the show-clock second the first frame appears.
   - The pop-up beside it: **Show start**, or the start of one of the cues. A cue works
     here once it has a timecode or follow trigger ([Cue stack](cue-stack.md)).
5. Choose **Production ▸ Live Preview ▸ Visualiser** and press Play.

**Frame order.** Frames play in number order, so `frame2` comes before `frame10`.

**What you should see:** the surface shows the first frame before its start time, then plays
frames at the rate, then loops or holds. The frame depends only on the show clock, so
scrubbing, pausing and exporting frame by frame all agree. A line under the Media row says
what was found, with **Refresh** to read the folder again.

**If it doesn't play:** a missing folder, an empty folder or an unreadable frame is named in
Object Info, and in the Visualiser's **Media** section (below the clips), with a red line
such as "Screen: …". Fix the files and click **Read media again**. The screen keeps its
usual surface, and holds the previous frame if one file is bad.

The Media section also says "Plays from the show clock, 5.0 s" for the longest media; the
timeline's length includes one pass of the media.

### Cropping the source

Select the screen or projector and use the **Crop** row under **Media**: **L**, **T**, **R**, **B**
are the left, top, right and bottom edges of the part of the picture shown, as percentages of
the source. Under them a small preview of the source has a lit rectangle you can drag: drag
inside it to move the crop, or near an edge or corner to resize it. **Reset** shows the whole
picture again. The cropped part is stretched over the whole screen or projector image, so a
crop with a different shape from the screen stretches it. Crops work for files and for live
sources, and a whole drag is one undo step.

### Masks

Under **Crop**, the **Mask** row blacks out parts of the picture on one screen or projector.
Use either or both:

- **Picture…** takes a PNG or JPEG. **Luma** shows the content where the mask is bright and
  hides it where it is dark; **Alpha** shows it where the mask is opaque. The picture is
  stretched over the (cropped) surface.
- **A drawn shape.** Click the preview to add points, drag a point to move it, right-click a
  point to remove it; **Clear shape** starts again. With three or more points, only the inside
  shows.

**Invert** swaps what shows and what hides, and **Clear** removes the mask. A mask picture that
is missing or unreadable is named under the row and hides nothing. Masks work on screens, LED
walls and projectors (a projector's picture stops lighting where it is masked), and on live
sources. One drag is one undo step.

### One picture across several screens (media canvas)

To spread one feed over a wall made of several screens or LED walls:

1. Select the first screen, set its **Media**, then on the **Canvas** row choose **New from this**.
2. Select each other screen and choose that canvas on its **Canvas** row. Each starts out
   showing the whole picture.
3. On any of them, press **Lay out by position**. Every screen on the canvas takes the part of
   the picture it covers, judged by where the screens stand: left to right along the first
   screen's wall line and top to bottom by height, so neighbours show neighbouring parts. A gap
   between two screens is a gap in the picture too.

While a screen is on a canvas, its **Media** rows edit the canvas's one source (so all its
surfaces change together, and they play from the same show clock). The **Slot** row (L, T, R, B)
is the part of the picture that screen shows and can be edited by hand; **Crop** and **Mask**
still apply inside the slot. Projectors can join a canvas too (set their slot by hand). **Canvas
name** renames it; **Delete canvas** frees its screens (they then have no media). Everything is
saved in the drawing and one edit is one undo step.

### Sizes and limits

- Frames are decoded into a shared cache of at most 24 frames and 48 MiB, oldest out first.
- In the **Visualiser**, **Render Image**, final renders and camera path exports, a screen shows as
  many pixels as it has: one for each LED of a wall (up to 3840 along it), and 1920 along the
  longer side of a monitor or projection screen. Go close to an LED wall in the Visualiser and you
  see its LEDs.
- In the drawing's own 3D views each frame is shrunk to 96 pixels on its long side, and
  each pixel becomes one lit cell. That is enough to judge look and colour, not to check detail.
- While a show plays, a screen keeps its last picture until the next one is ready. Files that are
  much larger than the screen take longer to read, so if the picture stutters, save them at the
  screen's own size.
- A folder that is missing, or a live source that sends nothing, leaves the screen dark in renders.
- A projector's picture is one 1024 × 1024 layer. Up to four projectors can show pictures at
  once.

## Projectors throwing media

A projector ([Video](video.md#a-projector-on-its-own)) with media plays it as light in the
Lit view and the Visualiser. Its light is a flat-topped beam a little wider than the image,
carrying its **Lumens** over the image area, so it falls off with distance like any lamp. The
picture lands on whatever it hits, can be shadowed, and appears in the haze. **Master** and
**Blackout** dim it.

1. Place a projector (the **Video Screen** tool with **Projector only**) and aim it at the
   scenery.
2. Set its **Lumens**, **Throw Ratio** and **Aspect**.
3. In its **Media** row, choose a folder or picture as above.
4. Open the Visualiser.

The picture is faint against the default 15% ambient light and only the picture's rectangle
is lit, so lower **Ambient light** to see it. The preview is not colour calibrated, and has no
surface-aware keystone.

Projectors show media in the Visualiser only. The drawing's own 3D view plays screen media
with its **▶ Play** button but doesn't draw projector pictures.

### Soft edge between two projectors

Where two pictures overlap the light doubles, which shows as a bright band. Give each
projector an **Edge blend** (Object Info ▸ Projector, L T R B as a percent of the picture's
width or height) as wide as the overlap, on the sides that overlap: for a left and a right
projector, the right edge of the left one and the left edge of the right one. Each picture
fades over that width and the two add to one. **Fit Edge Blends** in Object Info works the widths
out from the drawing. The easiest way to keep the picture continuous is
to put both projectors on one [media canvas](#one-picture-across-several-screens-media-canvas) and give
their slots the same overlap. The edge blend is one undo step and is saved with the drawing.
Pictures land on everything in front of the lens, the floor and set pieces included, and a
nearer set piece shadows what is behind it (the Visualiser only; the 3D view does not draw
projectors).

## Live sources

Screens, LED walls and projectors can show live video instead of files.

1. Select the screen or projector.
2. In **Object Info**, on the **Media** row, choose **NDI** or **Capture**.
3. Choose the **Source** from the pop-up:
   - **NDI** lists NDI sources seen on the network. With none, it reads
     "No NDI sources found yet".
   - **Capture** lists webcams and HDMI or SDI capture cards. With none: "No capture devices
     found".
4. For a capture device, a second pop-up sets the mode: **Device default**, **720p**,
   **1080p** or **2160p**. The nearest mode the device has is used.
5. Watch the status line.

| Status | Meaning |
|---|---|
| "Connecting…" | Opening the source |
| "Receiving 1920 x 1080, 29.9 fps, 0 dropped" | Working |
| "No frames for 4 s…" | The source went quiet |
| a message with **Retry** | Something is wrong; fix it and click **Retry**. VectorCraft looks again every 3 seconds anyway |

**Clear** removes the source. The Visualiser's **Media** section lists every live source with
the same status, but you choose the source by selecting the screen or projector.

Live video is not tied to the show clock. A view shows the newest frame, scrubbing doesn't
move it, and it adds nothing to the timeline's length. A still or a PNG sequence export uses
the newest frame at the moment each image is drawn, so it won't be repeatable.

A source is opened only while a view is showing it, and closed five seconds after the last
view stops, so a camera's light goes off when you leave.

### Camera and microphone permissions

macOS only lets an app use the camera or microphone with your permission. VectorCraft never
asks at start-up.

- **Camera.** The first time you pick a capture device, its status says it has not been
  allowed yet. Click **Allow camera**; macOS asks once. If you said no, open
  **System Settings ▸ Privacy & Security ▸ Camera** and switch VectorCraft on, then **Retry**.
  This is a camera or capture card as macOS sees it; nothing is recorded or kept.
- **Microphone.** Only when you choose **LTC** as the cue stack's timecode source, for the
  audio input ([Cue stack](cue-stack.md#linear-audio-timecode-ltc)).

### NDI

NDI needs NDI's own free runtime (NDI Tools) installed on your Mac; VectorCraft does not
include it. Without it, the Source pop-up reads "Install NDI Tools / runtime to use NDI
sources".

**The signed download can't use NDI yet.** The version you download from the releases page is
signed and notarised by Apple. macOS stops such an app from loading NDI's library, which is
signed by another company. VectorCraft then says: "NDI is installed, but this signed build of
VectorCraft cannot load it yet. Use a development build for NDI". Builds made from source can
use NDI. Capture devices work in the signed build.

The text "NDI® is a registered trademark of Vizrt NDI AB." and a link to ndi.video show
wherever NDI is offered.

**Not yet checked with real hardware:** no NDI frame has been received, and no webcam or
capture card has been run in a signed build; the AVFoundation capture, NDI loading and the
permission prompts have been tested with simulated sources and listed devices only. Frame
rate and dropped frames at 1080p60 are not yet measured.

## If it doesn't work

| What you see | Try this |
|---|---|
| The wall stays dark | No media chosen, the first frame is black, or the Visualiser's Source isn't playing. Check the Media row and the status line |
| "…has not been allowed yet" | Click **Allow camera**, or turn it on in **Privacy & Security ▸ Camera** |
| "No capture devices found" | Plug the device in; wait a few seconds; **Retry** |
| NDI source missing | Check both computers are on the same network, NDI Tools is installed, and (signed build) see above |
| The picture is soft | The drawing's own 3D views show 96 cells on the long side. The **Visualiser** and **Render Image** show every pixel of the screen. A movie kept in the drawing has at most 96 pixels a side: use a folder, NDI or a capture device. A picture put in with an earlier version has too: choose it again |
| A projector shows nothing | Lower **Ambient light**; check **Lumens** isn't 0 and that the projector points at a surface |

## Limits

- Image sequences and pictures only; there is no movie file playback in the Visualiser
  (the drawing's **Movie…** content, which needs ffmpeg, is separate: [Video](video.md)).
- Live capture on Windows isn't available yet.
- Software **Render Image** doesn't draw projector pictures.
- Lay out by position places screens (not projectors), seen along one wall line, so screens on
  different walls at an angle share the first screen's line.

## See also

- [Video](video.md)
- [LED walls](led-walls.md)
- [The Visualiser](visualiser.md)
- [Cue stack and timecode](cue-stack.md)
- [Walkthroughs: Put live camera video on an LED wall](walkthroughs.md#put-live-camera-video-on-an-led-wall)
