# Live Preview: the lit rig and live DMX

[← Guide](README.md)

See the rig lit in 3D: every lighting device a spotlight in its gel colour, at its level,
with beams and gobos. Drive it live from a console over sACN or Art-Net, record what the
console sends, and play it back without the console.

![The sample plot in Lit (Live Preview)](../images/showcase.png)

> For rehearsing a show with an audience camera, haze, exposure, cues, timecode and
> recorded DMX, use the [Visualiser](visualiser.md). This page covers the lit view in
> the drawing itself.

## Show the rig lit

![The sample rig in Lit (Live Preview) with light beams](../images/showcase-lit.png)

1. Go to a 3D view: **View ▸ Standard Views ▸ Right Isometric**, for example.
2. Choose **View ▸ Render Style ▸ Lit (Live Preview)**.
3. Choose **View ▸ Show ▸ Show Light Beams** to see the beam cones.

Or click the bulb button in the **Live Preview** palette, or **Switch to Lit (Live Preview) 3D**
in the Visualization palette: either one goes to Right Isometric if you're in Top/Plan,
and turns Lit and beams on.

In Lit (Live Preview):

- Each device lights the scene from its lens, aimed at its focus point (or by its pan and
  tilt), with its beam and field angles from its fixture type.
- Its colour comes from its gel (Rosco, Lee, GAM and Apollo numbers are known) or a colour
  wheel slot.
- Its brightness comes from its **Level** field, or from its channel's level in the active
  cue, through any non-linear dimmer curve. Devices turned off give no light.
- Up to 1,024 devices light the view. The 512 that light most of the picture cast shadows.
- Live or recorded DMX, when there is some, takes over (see below).

## Gobos

A device projects a gobo when its **Gobo 1** (or, if that is empty, **Gobo 2**) field names
one:

- A word such as Breakup, Window, Bars, Star, Dots, Rings, Leaf or Grid gives that pattern.
  Other text (a catalogue number such as `R77740`) gives one of these patterns, always the
  same for the same text.
- A slot of the device's own GDTF gobo wheel projects the wheel's picture.
- A picture you load: in Object Info, click **Image** beside Gobo 1 or Gobo 2 and choose
  **Load Image/SVG…** (PNG, JPEG or SVG; white passes light, black blocks it). Pictures
  already loaded, and the fixture's wheel slots, are listed in the same menu.

**Gobo Rotation** turns the gobo in the beam. At 0° its top is the top of the beam as you
stand behind the light, or the side toward the unit's front when it points straight down.
When a console moves a head, the gobo turns with it.

A gobo is sharp unless the unit has an **Edge Softness** or a console softens it.

## Focus and frost

Frost softens the gobo and the framing shutters. A **focus** channel does too:

- Where the fixture's GDTF file gives focus distances, the beam is sharp on surfaces at
  that distance from the lens and softer the further they are from it. How fast it softens
  is our estimate, as makers don't publish the lens's width.
- Where no distances are given, the middle of the channel is taken as sharp and both ends as
  soft. **This is a guess.** A real unit is sharp at a value that depends on its throw, so a
  beam may look soft here when it was sharp on stage, or the other way round.
- A focus channel left at zero counts as never set, and stays sharp.
- With the unit's auto focus channel on (above zero), it stays sharp.

## Spinning gobos, prisms and parts

A rotating gobo, a prism or a turning part of a housing goes on from where it is when a
console changes its speed, and stays there when it stops. In a recording, or a clip, the turns
are added up from its start, so scrubbing to a moment shows what playing to it shows. On live
DMX they are counted from when you start listening.

## Use cues

**Production ▸ Visualization ▸ Cues…** holds lighting states: levels by channel, typed one
a line as `channel @ level`. Choose one in the Visualization palette's **Cue** pop-up (or
tick **Use in calculations** in the Cues window) and the Lit view, renders and photometric
readings use its levels. Channels the cue doesn't list are out. Choose **Device Levels**
to go back to each device's own Level.

## The Visualization palette

**Window ▸ Palettes ▸ Visualization** opens it (**Lights** and **Cameras**, just below in
the same menu, open it on that tab). In a 3D view, **Top/Plan** at the top right goes back
to the plan.

**Lights** lists every lighting device in channel order:

- **Cue**: Device Levels or one of the cues. **All On**, **All Off** and **100%** act on
  every device.
- **Filter**: type part of a channel, position, type or colour.
- For each device: an **On** tick, its gel swatch (point at it for the gel's name and
  transmission), channel, position and unit, a **Level** slider and **Select** (selects it
  and centres the view on it). With a cue chosen, the slider sets the channel's level in
  that cue; otherwise it sets the device's own Level.

**Cameras** lists the drawing's cameras with their eye and target heights. **Look Through**
shows the view from one; **Select** selects it. See [Walkthroughs](walkthroughs.md).

**Live Preview (DMX)** is where live DMX starts; see below.

## Run the rig from a console

1. Patch the devices: each needs a universe and DMX address
   ([DMX patch](dmx-patch.md)). A device with a GDTF fixture type and mode decodes its
   channels exactly; see [What DMX drives](#what-dmx-drives).
2. Open **Window ▸ Palettes ▸ Visualization** and click **Live Preview (DMX)**.
3. Choose the **Protocol**: **Art-Net + sACN**, **Art-Net (UDP 6454)** or
   **sACN E1.31 (UDP 5568)**.
4. Click **Start Live DMX**. VectorCraft listens on the network for the universes the
   drawing uses. The status reads "Listening — waiting for DMX packets…" until data
   arrives, then "Live" with the packet and universe counts. Errors (a port already in
   use) show in red.
5. Click **Switch to Lit (Live Preview) 3D**. **Show Beams** turns the beam cones on and off.

**DMX Monitor Universe** shows the levels of up to 48 non-zero slots of a universe, as
`slot:level%`.

Click **Stop Live DMX** to stop listening. The power button in the Live Preview palette starts
and stops live DMX too.

## What DMX drives

When a device's fixture type has a DMX mode with known channels (from GDTF), DMX drives:

- intensity, and the shutter (closed is dark; a strobe flashes at a rate from the channel);
- each part of a GLP JDC1 or JDC2 IP in its pixel modes: the white line and the coloured plates;
- colour mixing, colour wheel slots and CTO;
- pan and tilt: the fixture body turns as well as the beam;
- zoom (across the type's zoom range), iris, frost and [focus](#focus-and-frost);
- the gobo wheel slot, gobo spin and indexed gobo angle;
- the prism, which splits the beam and turns.

Without a known mode, VectorCraft guesses from the footprint: 1–2 channels are intensity;
an LED wash or 3–7 channels are intensity and red, green, blue (3 channels: red, green,
blue only); larger footprints are read as dimmer, pan, tilt, then red, green, blue.

If a device pans or tilts the wrong way, tick **Invert ▸ Pan** or **Tilt** in its Object
Info.

## Write the console's look back to the plot

In the Visualization palette's **Live Preview (DMX)** tab, under
**Console / Vision Read-Back Sync**:

1. Tick what to take: **Pan / Tilt**, **Level**, **Colour**, and **Clear Focus** (removes
   the device's focus point so it aims by the console's pan and tilt).
2. Click **Read Back Focus & Look from DMX**.

The devices' Pan, Tilt, Level and Color fields take the values from live DMX, or from the
recording playing, so paperwork and plan match the console. It is one undo step.

## Edit scenery DMX in a spreadsheet

**File ▸ Export ▸ Scenery DMX (CSV)…** writes one row for each Transform or Glow control
on a design object, with its universe, address, last address, overlaps and record values.
Edit the sheet and bring it back with **File ▸ Import ▸ Scenery DMX (CSV)…**.

Rows are matched by the `__UID` and **Control** columns, so keep both. Clearing both
**Universe** and **Address** unpatches the control. An empty value cell leaves that value
as it is, and **Last address** and **Overlaps** are worked out again.

Before anything changes, a review lists each object with its old and new address and
values, the overlaps there would be afterwards, rows that match nothing in the drawing and
rows worth checking (the file's object name differs, or a row is repeated). Click **Apply**
to make the changes as one undo step, or **Cancel** to leave the drawing as it is. A row
with an address that doesn't fit its universe, or a value its field rejects, stops the
whole import.

## Record and play back DMX

![The DMX Recording window](../images/showcase-dmx-recording.png)

**Production ▸ Live Preview ▸ DMX Recording** opens the **DMX Recording** window.

1. Start live DMX (above). Until then **⏺ Record** is greyed out, and **Open Live Preview…**
   takes you to the Visualization palette.
2. Click **⏺ Record**. The window shows the time and how many changes are recorded.
3. Click **Stop Recording**. The recording is saved in the drawing as "DMX Recording 1"
   (2, 3…).

To play one back, choose it in **DMX**, then use rewind, play/pause, stop and loop, or
drag the timeline to scrub. Playback drives the 3D view (best in Lit (Live Preview)) while
the window is open. Rename a recording in the field beside **Delete**.

## The Live Preview palette

**Window ▸ Palettes ▸ Live Preview** is a compact transport for the same thing:

- **DMX**: `<Console>` (live) or one of the drawing's recordings.
- The timeline: drag to scrub a recording; while recording it shows "● REC" and the time.
- Buttons, left to right: start/stop live DMX, rewind, play/pause, stop, loop, record
  (while live DMX runs), and show the 3D view lit.

A recording chosen here plays while the palette is showing.

## Set Lighting Options

**View ▸ Set Lighting Options…** sets **Ambient light**, **Exposure (lux at full)**,
**Haze** and **Shadows** for the live Lit (Live Preview) view and for lit renders
(**File ▸ Export ▸ Render (lit 3D view)…**). Haze fills the air so the beams show.

## Limits

- Strobe flashing and gobo spin are shown live and in playback, but stand still in
  exported renders.
- Up to 1,024 devices light the view, and only 512 cast shadows.
- Read-back uses each device's main address; cells patched separately aren't read back.

## See also

- [The Visualiser](visualiser.md)
- [Live DMX](live-dmx.md)
- [Cue stack and timecode](cue-stack.md)
- [DMX patch](dmx-patch.md)
- [GDTF and MVR](gdtf-mvr.md), for fixture modes and sending the rig to another visualiser
- [Photometrics](photometrics.md)
- [Rendering](rendering.md) and [3D](3d.md)
- [Palettes](palettes.md)
