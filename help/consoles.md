# Consoles and exchange

[← Guide](README.md)

VectorCraft talks to lighting consoles in three ways:

1. **Patch files**: it writes a patch your console imports (ETC Eos CSV, USITT ASCII,
   grandMA CSV), and reads a patch back.
2. **MVR**: the whole rig (fixtures, positions, focus, objects) as one file, by hand or live
   over the network with MVR-xchange.
3. **Live DMX**: it listens to the console's sACN or Art-Net output and shows the rig lit
   ([Live DMX](live-dmx.md)).

It does not speak a console's own network protocol (see [Why not MA-Net3](#why-not-ma-net3)).

## Patch files

### Send the patch to the console

Patch your drawing first ([DMX patch](dmx-patch.md)). Then choose **File ▸ Export** and one of:

| Command | For |
|---|---|
| **ETC Eos Patch (CSV)…** | Eos, Nomad, Gio and Apex |
| **USITT ASCII Showfile (.asc)…** | Consoles that read USITT ASCII; devices need a whole-number channel |
| **grandMA Patch (CSV)…** | grandMA2 and grandMA3 |

Columns and details are in [Paperwork and reports](paperwork.md#console-patch-files).
Import the file at the console as its manual describes.

### Read a patch back

1. Choose **File ▸ Import ▸ Console Patch (ASCII / Eos / grandMA)…**
2. Pick the file (`.asc`, `.csv` or `.txt`). VectorCraft recognises the format from its
   content: USITT ASCII, the Eos `START_TARGETS` table, or a grandMA fixture table with
   universe and address.
3. The **Console Patch** review lists what the file would do before anything changes:
   addresses that move (channel, old and new address), how many are unchanged, console
   channels with no device in the drawing, devices the file leaves out, and conflicts.
4. Click **Apply** to make the changes, or **Cancel** (or Esc) to leave the drawing as it
   was. Apply is greyed out when the file changes nothing.

**How it matches.** Rows are matched to lighting devices by **channel number**. The
console's patch wins where it differs. Nothing is applied blindly: an ambiguous channel, an
address out of range or overlapping another, or a channel with no device is counted as a
conflict or "unmatched" and that device is left alone. Only universe and address change;
fixture modes and labels are not touched. Apply is one undo step, and Cancel, a file that
changes nothing, or one that can't be read ("Console patch import failed…") leaves the
drawing and its undo history untouched.

Use **Edit ▸ Undo** to take it back, then fix the channel numbers and import again.

## grandMA3

VectorCraft previews a grandMA3 show from its network DMX output and exchanges the rig with
the desk through MVR. It does not use MA-Net3.

### Preview a show live over sACN

Use sACN rather than Art-Net: it is multicast, so there are no IP addresses to set up.

On the grandMA3 (console or onPC, version 2.x):

1. Open **Menu ▸ DMX Protocols ▸ sACN**.
2. Add a line for each universe range you patch. Set **Mode** to Output, the grandMA3
   universe and **Amount**, and the sACN universe. Leave multicast on.
3. Turn on **Enable Output**. On onPC with no console or node attached, also turn on
   **Send sACN If Idle Master**.

On a grandMA3 onPC, network DMX is limited to the parameters the station has. A viz key on
the visualiser computer adds parameters for visualisation. MA's manuals describe the limits
differently for different versions, so check the manual for the version you run. The larger,
unlimited allowance needs the MA-Net3 connection, which VectorCraft lacks.

In VectorCraft:

1. Patch the drawing with the same universes and addresses as the desk. **File ▸ Export ▸
   grandMA Patch (CSV)…** writes a patch for the desk, or exchange the rig through MVR (below).
2. Choose **Production ▸ Live Preview ▸ Visualiser**, set **Source** to **Live DMX**, choose
   **sACN E1.31 (UDP 5568)**, and click **Start input**.
3. The status reads `sACN · N universes · N packets` once data arrives. VectorCraft joins the
   multicast group of each patched universe; if joining fails it says so and only unicast
   sACN arrives.

With two grandMA3 stations the higher sACN priority wins, and when the winning desk stops
the backup takes over (see [Live DMX](live-dmx.md#when-the-console-stops-or-there-are-two)).
A step-by-step version is in
[Walkthroughs](walkthroughs.md#preview-a-grandma3-show-over-sacn).

### Run the Visualiser from the desk's timecode

Set the cue stack's **Source** to **MTC** or **LTC** and send MIDI timecode or audio timecode
from the desk's timecode source or your playback system
([Cue stack](cue-stack.md#chase-outside-timecode)).

### Why not MA-Net3

MA-Net3 is MA Lighting's closed protocol: MA publishes no specification or SDK for it.
Visualisers that connect over MA-Net3 embed MA's own grandMA3 net duct software, which MA
supplies to partners. VectorCraft will not reverse-engineer the protocol, so native MA-Net3
support needs MA's agreement and the net duct. Until then, use sACN for the live picture and
MVR for the rig. A viz key does not change this on its own.

## MVR files

MVR carries the rig between programs: fixtures with their UUID, patch, position and focus,
plus supports, screens and lasers.

- **Send the rig:** **File ▸ Export ▸ MVR…**, then import the file in the console's patch.
- **Take it back:** **File ▸ Import ▸ MVR…** (options and what is updated are in
  [GDTF and MVR](gdtf-mvr.md)). Fixtures match by UUID. A return that carries new UUIDs can
  still pair fixtures by fixture ID, GDTF file and mode.
- Returns with duplicate or conflicting fixture IDs are rejected before anything changes.

## MVR-xchange

MVR-xchange moves MVR commits between stations on your local network without saving files.

1. Choose **Production ▸ MVR-xchange ▸ MVR-xchange…**.
2. Under **Local Station (Host)** set the **Station Name**, **Group** and **TCP Port**, then
   click **Start MVR-xchange Station**. The line turns to "● Listening on …".
3. Other stations on the network are listed under **Seen peers**. Click
   **Publish Current Plot** to send the drawing.
4. A commit sent to you appears under **Incoming commits**. Click **Review Revision** to look
   before it changes your drawing.
5. **Stop** ends the session.

Use a trusted network; anyone on it can see and offer commits. More detail, including
joining another station and private exchange on one computer, is in
[GDTF and MVR](gdtf-mvr.md#mvr-xchange). Check your console's version supports MVR-xchange
before relying on it.

## Not yet checked with real hardware

None of this has been tried against a real grandMA3, onPC, Eos or other console. The sACN
receiver is tested with generated packets from several simulated desks over local UDP.
MVR-xchange is tested against a simulated station. Console patch import has been tested
with generated and local files only; a round trip through a real console has not.

The first real check: patch ten fixtures on onPC, send sACN and compare the preview with the
desk.

## See also

- [Live DMX](live-dmx.md)
- [GDTF and MVR](gdtf-mvr.md)
- [DMX patch](dmx-patch.md)
- [Paperwork and reports](paperwork.md)
- [Files at a glance](files.md)
