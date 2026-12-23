# Cue stack and timecode

[← Guide](README.md)

The cue stack is the Visualiser's show: a list of numbered cues with fades, follows, camera
moves and timecode triggers, plus recorded DMX clips placed on the same timeline. It is
saved with the drawing. You can run it by hand (**Go**), from its own clock, or by
chasing timecode from outside (MIDI timecode or audio LTC).

Everything is in the **Cue stack** and **Recorded clips** sections of the Visualiser's
right-hand column ([The Visualiser](visualiser.md)).

![The Visualiser's Cue stack and Recorded clips sections: the Source picker, frame rate, start time and two recorded clips](../images/visualiser-cue-stack.png)

## Look first: the drawing's cues

A cue in the stack recalls a **look**: one of the drawing's own lighting cues (the levels
by channel you made in **Production ▸ Visualization ▸ Cues…**, see
[Live Preview](showcase.md#use-cues)). Make the looks first, then string them into the stack.

## Make a cue stack

1. Open the Visualiser: **Production ▸ Live Preview ▸ Visualiser**.
2. Under **Cue stack**, click **Add cue**. It takes the look you are working with (the
   crossfade target, the active stack look, or the drawing's active look) and numbers
   itself after the last cue.
3. Each cue has these controls:
   - the **cue number** (decimals are fine: 1, 1.5, 2; they stay in order, no duplicates),
     and its **name**;
   - a pop-up for its **look** (**Drawing levels** or one of the drawing's cues);
   - **Fade**: seconds to fade in from the previous look;
   - **Follow** (tick, then a delay in seconds): the cue goes on its own that long after
     the previous cue finishes fading;
   - **Time**: a timecode trigger (below);
   - a camera move: a saved shot (or **No camera move**) with an easing;
   - **x** to delete.
4. Set the **Source** pop-up in this section to **Internal** for now, and choose
   **Cue stack** as the main **Source** at the top of the column so you see the lighting.

### Run it

- **Go** starts the next cue at the clock and plays. **Back** starts the one before.
  **Release** clears every Go and returns to the start.
- The line under the buttons shows the cue running and how far through its fade it is
  (`Cue 2 · 45%`).
- The timecode readout and the slider show the show clock. **Play** and Space start and
  pause the clock; drag the slider to scrub.

### How a cue starts

A cue starts by, in this order: a manual **Go**; its **Time** trigger; the previous cue's
**Follow**. If a new cue starts while a fade is running, the fade snaps from the previous
cue's look, not from the half-faded mix.

The picture is worked out from the stack and the Go log alone, so scrubbing backwards
shows exactly what playing forwards showed, and after you save and reopen it is the same.
The Go log itself is not saved: cues with a timecode trigger or a follow replay without
it, cues you fired by hand do not.

### Cues and shots

Each cue can start a camera move to a saved shot, with an easing of **Linear**, **Ease
in**, **Ease out**, **Ease in and out** or **Cut**. Make the shots first
([The Visualiser](visualiser.md#saved-shots)). A cue that names a shot you later deleted
says **Missing shot** and holds the camera; a cue whose look was deleted fades to the
drawing's levels. The section counts both in red. Renaming a look does not break cues
that use it.

## Frame rate and start time

Next to **starts at** is a frame-rate pop-up with five choices:

| Choice | Meaning |
|---|---|
| **24 fps** | Film |
| **25 fps** | PAL and most of Europe |
| **29.97 DF** | Drop-frame: the label skips numbers 00 and 01 at the start of every minute except every tenth, so the clock stays in step with real time. Shown as `HH:MM:SS;FF` |
| **29.97 NDF** | Non-drop: labels run slow against the wall clock |
| **30 fps** | |

**starts at** is the timecode the show clock begins on (for example 01:00:00:00).
Changing the frame rate keeps every trigger at the same moment. In drop-frame, a time you
type that does not exist (a label drop-frame skips) is refused.

## Timecode triggers

In a cue's **Time** box, type `HH:MM:SS:FF` (or `HH:MM:SS;FF` in drop-frame) and click
away. The cue fires when the show clock reaches that time, however the clock got there:
playing, scrubbing, or chasing outside timecode. Empty the box to remove the trigger.

## Chase outside timecode

By default the show runs from its own clock (**Source: Internal**). To follow a lighting
desk, a media server or a timecode generator, set the stack's **Source** (the small pop-up
beside the label "Source" in the Cue stack section) to **MTC** or **LTC**. The Visualiser
then switches to the cue stack and the clock follows the incoming time. Triggers fire
wherever the timecode jumps.

The source is not saved with the drawing; set it each session.

### MIDI timecode (MTC)

1. Connect the MIDI source (a USB MIDI interface, a network MIDI session, or a virtual
   port from another app).
2. Set **Source** to **MTC**.
3. In the pop-up that says **Choose a MIDI input**, choose the port. **Rescan** looks
   again if you plugged it in afterwards.
4. Start the timecode at the source.

MTC has no 29.97 non-drop code, so a non-drop 29.97 source reads as 30 fps.

### Linear (audio) timecode (LTC)

1. Plug the timecode audio into an audio interface (or the Mac's input).
2. Set **Source** to **LTC**. macOS asks for **microphone access** the first time. This
   is the only time VectorCraft asks, and only when you choose LTC; it reads the audio
   input to decode timecode and records nothing. Click **Allow**. If you said no, turn it
   on in **System Settings ▸ Privacy & Security ▸ Microphone**.
3. In the pop-up that says **Choose an audio input**, choose the device (**Rescan** to
   refresh the list).
4. On an interface with several inputs, choose the **Channel** carrying the code.
5. Start the timecode. Watch **Level**: the bar should move. If it barely moves, raise the
   level at the source or the interface's gain. If it is pinned at the top, lower it.

The decoder handles 24, 25, 29.97 drop-frame and 30 fps, at any sample rate your device
runs. The audio stream is opened only while LTC is chosen and closed when you leave it.

### Reading the status

Below the pickers a coloured line says:

| Status | Meaning |
|---|---|
| **Locked** (green) | Timecode is arriving. It also shows the last time and its rate |
| **Freewheeling** (yellow) | The signal dropped. The clock keeps running for five frames in case it returns |
| **No signal** (red) | Nothing is arriving; the clock holds where it stopped |

If the source's rate differs from the show's, a yellow warning says so
("The source runs at 25 fps and the show at 24 fps."). Match them with the frame-rate
pop-up.

**Not yet checked with real hardware:** MTC and LTC have been tested only with generated
MIDI bytes and generated LTC audio (several sample rates and buffer sizes, channel
selection). No MIDI device, audio interface or real timecode signal has been tried, nor
the macOS microphone prompt in a signed build. If a source doesn't lock, see the table
below and please report what you used.

## Recorded DMX clips

A clip is a take of live DMX placed at a timecode on the stack, so a rehearsal's lighting
can run under timecode with no console.

### Record a clip

1. Start live input ([Live DMX](live-dmx.md)). Keep the Visualiser's Source on
   **Live DMX**, or use **Start Live DMX** in the Live Preview palette.
2. Under **Recorded clips**, tick **Arm**. (It reads "Start listening to Art-Net or sACN
   in Live Preview to record." until you are listening.)
3. Click **Record**. A red line shows the time and where on the timeline it began.
4. Run the lighting from the console.
5. Click **Stop**.

The take becomes a clip named "Clip 1" (2, 3…), placed at the show-clock time where you
started recording. It is one undo step. The status line says if the clip was cut at the
size limit (2,000,000 changes).

### Place and edit a clip

Each clip has:

- a tick box to **Play this clip** (untick to mute it);
- its **name** (type to rename);
- **Time**: the timecode it plays at; type a new one and click away;
- a merge pop-up, **HTP** or **Latest** (below);
- a summary line (its length and number of changes) and **x** to delete.

### HTP or Latest

While the clock is inside a clip, and the **Source** is **Cue stack** (also when chasing
MTC or LTC), the clip drives the lights as well as the cue look. How they combine:

- **HTP** (highest takes precedence): each fixture shows the brighter of clip and cue.
- **Latest**: whichever started last wins for each fixture. The clip takes its fixtures if
  it started after the cue; otherwise the cue stands.

Overlapping clips merge slot by slot in the same way. If clips are not showing, check the
Visualiser's main **Source** is **Cue stack** ("Choose Cue stack as the source to see
clips.").

Clips store only the changes, so they are small, and old drawings simply have none.
Fixtures are matched between clip and cue by position (within 400 mm), so a pixel fixture
a clip holds dark may not take over from a cue.

**Not yet checked with real hardware:** clips have been recorded from generated DMX only.

## If it doesn't work

| What you see | Try this |
|---|---|
| **Go** is greyed out | There are no cues yet. Click **Add cue** |
| Cues don't change the lights | Set the main **Source** to **Cue stack** |
| "No signal" with MTC | Check the right port is chosen (**Rescan**) and the source is running and sending MTC, not just clock |
| "No signal" with LTC, level bar flat | Wrong device or channel, or the microphone permission was refused |
| The cue fires at the wrong time | Frame rates differ (see the yellow warning), or **starts at** differs from the source's start |
| A clip does nothing | Check it is ticked, its **Time** is where you expect, and the Source is **Cue stack** |
| "The audio input stopped. Rescan and choose it again." | The interface was unplugged or changed. **Rescan** and choose it again |

## Limits

- The Go log is not saved.
- The chase source is not saved with the drawing.
- Windows builds of the MIDI and audio inputs have not been checked on a real system.

## See also

- [The Visualiser](visualiser.md)
- [Live DMX](live-dmx.md)
- [Walkthroughs: Record a rehearsal and play it back from timecode](walkthroughs.md#record-a-rehearsal-and-play-it-back-from-timecode)
- [Live Preview](showcase.md)
