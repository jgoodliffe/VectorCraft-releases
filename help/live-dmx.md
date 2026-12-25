# Live DMX

[← Guide](README.md)

VectorCraft can listen to a lighting console on your network and show what the console is
doing on your rig, live. It understands Art-Net and sACN (streaming ACN, E1.31). It only
receives: it never sends DMX, so it cannot change anything on your show.

You can then record what the console sends, keep the recording in the drawing, and play it
back any time without the console, in the drawing's Lit view or in the
[Visualiser](visualiser.md).

![The Visualiser's inspector with Source set to Live DMX: protocol, Start input and status](../images/live-dmx-input.png)

## What you need

1. A console or visualiser output sending Art-Net or sACN on a network your Mac is on
   (a wired connection is best).
2. A drawing whose lighting devices are **patched** with the same universes and addresses
   as the console. See [DMX patch](dmx-patch.md). If you are starting from the console's
   patch, use **File ▸ Import ▸ Console Patch (ASCII / Eos / grandMA)…**
   ([Consoles](consoles.md)).

## Art-Net or sACN?

Choose **sACN E1.31 (UDP 5568)** if the console offers it. sACN uses multicast, so
nothing needs addressing, and it carries a priority that lets a backup desk work properly.
**Art-Net (UDP 6454)** works too but needs the console or node configured to send to your
Mac (directly or broadcast). **Art-Net + sACN** listens for both, which is handy when you
aren't sure what the console is set to.

## Start listening (in the Visualiser)

1. Choose **Production ▸ Live Preview ▸ Visualiser**.
2. In the **Source** pop-up, choose **Live DMX**.
3. Under it, choose the protocol (**Art-Net + sACN** is the default; see above).
4. Click **Start input**. Until you do, the line below it reads "Shared input is off".

**What you should see:** the status line below the button goes from "Waiting for DMX…" to
the protocol, the number of universes and a packet count (for example
`sACN · 2 universes · 4,812 packets`), and the lights follow the console.

Click **Stop input** to stop. **Start input** is greyed out while a recording is running;
stop the recording first.

The receiver is shared with the Live Preview palette. It stays on when you leave the
Visualiser, so remember to stop it when you are done.

## Start listening (in the drawing)

1. Choose **Window ▸ Palettes ▸ Visualization** and click **Live Preview (DMX)**.
2. Choose the **Protocol**, then click **Start Live DMX**.
3. Click **Switch to Lit (Live Preview) 3D** to see the lights.

The status shows a coloured dot. Orange says "Listening — waiting for DMX packets…". Green
says "Live", the protocol, and the packet and universe counts. If a universe has stopped
arriving it says how many are live and how many are held at their last levels, and names
the held universes. Errors (such as a port already in use) show in red. The power button
in the **Live Preview** palette starts and stops listening too. See [Live Preview](showcase.md) for
the rest of this palette, including **Read Back** to write the console's look into the
plot.

## When the console stops, or there are two

- **Lost signal.** The lights hold their last look rather than going dark. sACN is
  considered lost after 2.5 seconds without data (or when the console sends a "stream
  terminated" message); Art-Net after about 5 seconds, because some Art-Net senders only
  repeat an unchanged look every few seconds.
- **Priority and backup desks.** When two desks send the same universe over sACN, the one
  with the higher priority wins; if the priorities are equal, the lower sender ID wins so
  the choice doesn't flip. The losing desk never mixes its levels in. When the winning
  desk stops, the backup takes over after the termination message or the timeout. A
  backup's look is remembered, so a desk handover on a cue doesn't flash.
- **Partial frames.** A desk that sends only the first few slots updates just those slots.
- Movement (pan and tilt) is never blended from two desks.

## Joining multicast

For each universe your drawing patches, VectorCraft joins that universe's sACN multicast
group. If joining fails (some networks block it) the status says so, and only unicast
sACN reaches you. In that case point the console at your Mac's address.

## Record DMX

A recording has every packet the console sends, at the time it came in, however busy the
window is. It keeps only the changes, so a long show stays small. It is saved in the drawing.

1. Start live input (above).
2. Choose **Production ▸ Live Preview ▸ DMX Recording**. The window opens.
3. Click **⏺ Record**. "● REC" appears with the time and the number of changes.
   (It is greyed out, with the tip "Start live input in Live Preview first", until you are
   listening. **Open Live Preview…** in the window takes you there.)
4. Run the cues on the console.
5. Click **Stop Recording**. The take is saved as "DMX Recording 1" (then 2, 3…).

You can also record from the **Live Preview** palette (the record button) and
**Stop Recording** in the Live Preview (DMX) tab. Stopping live input while recording ends
the take first. If the live input stops while recording, the window warns "Live DMX has
stopped: nothing new is being recorded."

To record straight onto the show's cue stack instead, see
[Cue stack: recorded clips](cue-stack.md#recorded-dmx-clips).

## Play a recording back

In the **DMX Recording** window:

1. Choose the recording in **DMX:**.
2. Use the buttons: rewind, play or pause, stop and **Loop**. Drag the slider to scrub.
3. Click **Open in Visualiser** to preview it at the current time, with its own camera.
4. Type a new name beside **Delete** to rename it (undoable), or **Delete** to remove it.

In the Visualiser, choose the recording in the **Source** pop-up. Press Space to play.
Movement, strobe and rotating effects follow the recording's own clock, so scrubbing
backwards shows exactly the same picture as playing forwards.

To turn a recording into a video, use **Export frames…**
([Visualiser](visualiser.md#save-a-still-or-a-sequence)).

## If it doesn't work

| What you see | Try this |
|---|---|
| "Waiting for DMX…" forever | Check the console is sending sACN or Art-Net to the network your Mac is on, not just to a node. Try **Art-Net + sACN**. Check the Mac's firewall hasn't blocked VectorCraft. |
| Red "Could not bind…" error | Something else on the Mac is using the port (another visualiser or Art-Net tool). Quit it, or use sACN. |
| "joined multicast… only unicast sACN" | The network or switch blocks multicast. Point the console at your Mac's address instead. |
| Lights stay dark but packets arrive | The devices aren't patched, or their universe and address differ from the console's. Check the [DMX Patch](dmx-patch.md) map. |
| One universe shows "held at last levels" | That universe stopped arriving. Check the console's output for it. |
| A fixture moves the wrong way | In its Object Info, tick **Invert ▸ Pan** or **Tilt** ([Live Preview](showcase.md)). |

## Limits

- Receive only. VectorCraft never sends DMX, Art-Net or sACN, and never answers console
  discovery.
- Recordings are visual: they keep each universe's slots, not the console's cue list.

**Not yet checked with real hardware:** the receiver has been tested with generated
Art-Net and sACN packets from several simulated desks over local UDP, including priorities,
backups and desk handovers. It has not been tried against a physical console, a node or a
real network with multicast switches. Try it on a small rig before you depend on it.

## See also

- [The Visualiser](visualiser.md)
- [Cue stack and timecode](cue-stack.md)
- [Live Preview](showcase.md)
- [DMX patch](dmx-patch.md)
- [Consoles and exchange](consoles.md)
