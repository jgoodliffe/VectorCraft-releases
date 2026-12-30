# Cable/Power Planning tools

[← Guide](README.md)

The **Cable/Power Planning** tool set places power distributors and dimmer racks, and draws cables, feeder routes, cable paths and cable areas. Open it from the set switcher at the bottom of the **Tool Sets** palette. The full workflow (circuits, reports, the power and data schematic) is in [Cables and power](cables-power.md).

These tools have no default keys; give them one in the Workspace Editor (see [Workspaces](workspaces.md)). `U` `I` `O` `P` `[` `]` step the Tool bar's mode groups; the button at the right of the Tool bar opens the tool's preferences. These tools work in Top/Plan.

## Power Distributor

Places a power distributor or a dimmer rack. On the Tool bar, the first mode group picks **Power Distributor** or **Dimmer Rack** (`U` steps it), the second **Single-phase** or **Three-phase** (`I`). Click to place it. It is named on from the others: PD-A, PD-B… (DIM-A… for dimmer racks).

Preferences:

| Field | Sets |
|---|---|
| Feed | The incoming supply, in amps |
| Outputs (Dimmers for a rack) | How many circuits it has, 1–96 |
| Each (racks) | Each dimmer's rating, 0.5–12 kW |

The dialog also shows the name the next one gets and, for a rack, the dimmer it numbers from (after the highest rack's last). Put devices on it with **Production ▸ Cable/Power Planning ▸ Assign Selected Loads to Distributor Circuits**.

## Cable

![The Cable tool's modes on the Tool bar](../images/tools-cable-power-cable.png)

Draws a cable run, or a cable path or cable area for cables to follow.

| Group | Modes |
|---|---|
| 1 | Cable · Cable Path · Cable Area |
| 2 Kind (Cable only) | Auto · Feeder · Multi · Jumper · Data |

**Cable:** click where the cable starts (on a distributor, lighting device or loudspeaker to plug it in), then each corner of the route; double-click or press `Enter` at the far end. Its ends plug into what they are clicked on. Two clicks on the same cable path make the cable follow the path between them. A cable drawn from inside a cable area takes the area's slack and kind. The second group picks the sockets at each end:

| Mode | Plugs |
|---|---|
| Auto | The cable kind chosen in the preferences, into the sockets for its signal |
| Feeder | A source or distributor output to another distributor's feed input |
| Multi | A multi-circuit cable from a distributor's multi output |
| Jumper | A single circuit from an output to a device's power input |
| Data | DMX, audio or video from a device's thru (or a controller) to the next device's data input |

**Cable Path:** click each corner; double-click or press `Enter` to finish. **Cable Area:** click at least three corners of the area, then finish the same way.

Preferences:

- Cable: the cable kind (16 A power, 32 A power, 63 A three-phase, Multicore (6 circuits), DMX, Ethernet, Audio (XLR), Video (SDI), HDMI, DisplayPort, Fibre, Speaker, RF (coax), Control; picking one by hand sets the mode to Auto), **Run Height**, **Slack** (%), **Loops** (spare at each end), and the label the next cable gets.
- Cable Path: **Height**.
- Cable Area: none.

## Feeder Route

Draws the cable that feeds one distributor from another, along the way it is laid. Click the first distributor, then each corner; double-click or press `Enter` on the distributor at the other end. If the route doesn't end on a distributor, the status bar says so and you can carry on clicking.

- The second distributor's **Fed From** is set to the first, on the free output with the smallest rating that carries its feed (or the largest there is). If the two are already connected, the feed and its output stay as they are, whichever end you start from.
- The result is a Feeder cable: it prints, exports, follows cable paths, reshapes and is in the Cable Report like any other.
- The [Power Planner](power-planner.md#feeder-lengths) uses its length for the cable schedule and the voltage drop.
- A route is refused, with the reason, when the second distributor is fed from another one, already has a feeder drawn, or no output is free.

Drawing the route and setting the feed are one undo step. The preferences are the **Run Height**, the **Slack** (%) and the label the next cable gets.

## Cable Ramp

Lays a cable protector across a walkway. Click each corner of the run; double-click or press `Enter` at the end. In the mode bar and Object Info, set the number of **Channels**, the **Channel** width, the **Height**, the sloped **Edge** on each side, each **Piece**'s length and weight, and the **Colour**. The ramp is drawn as whole pieces along each straight run, with the channels shown in plan and a sloped body in 3D. At a bend of more than 5° a mitred corner piece joins the runs (see [Site objects](site-objects.md#cable-ramps)).

The **Site Equipment** report counts the pieces and their weight, and Object Info (and the report) list the floor cables whose route crosses the ramp. All sizes and weights are generic planning values you replace with your supplier's. See [Site objects](site-objects.md#cable-ramps).

## Cable Tray

Lays an overhead or floor cable tray. The mode bar picks **Ladder**, **Basket** or **Trough**; click each corner of the run and double-click or press `Enter` at the end. Set the **Width**, side **Depth**, **Height above floor** (0 lies on the floor) and how often a **hanger** holds it. Overhead trays get hangers at each end and corner and at the spacing between; the 3D view shows the base, the side rails and a rod up from each hanger.

In Object Info, **Make Cable Path Along Tray** adds a cable path on the tray's centre line (one undo step), so cables drawn with the Cable tool follow it. The path stays linked to the tray: move the tray, reshape its route or change its height and the path (and the cables on it) follow. **Unlink Cable Path** leaves the path where it is. A copy of a tray starts unlinked, and deleting the path also ends the link. The tray totals the cables that run along it (at its height or on a riser, with at least half their length within its width) and compares their weight and the tray's own with a **Rated kg/m** if you enter one. The Site Equipment report lists the sections, hangers and bends. Sizes, weights and the rating are generic planning values; hangers and the structure above need an engineer's sign-off.

### Fittings: bends, tees and crosses

To make a run **change height**, give it a point where the change happens (click one there as you draw, or use
**Add Point**), select the tray and tick **Changes here** beside that point in Object Info, then type the height it
runs at from there on. It takes a vertical **riser** with an inside and an outside bend: drawn in plan as the
upright piece crossed corner to corner, labelled up or down with the change, and built in 3D. Where the point is
also a turn, the riser stands just before the bend. The hangers move to either side of it, and the report counts
**Inside riser bend** and **Outside riser bend**.

To put a riser at an **end of the run**, tick **Add** beside **Riser at Start** or **Riser at End** in Object Info.
If another tray is there, end to end or with this one stopping at its side, the riser goes to that tray's height.
If the run stops over a distributor or rack, it goes to the top of the cabinet. Otherwise it goes down 1 m, and you
type the height it should reach. **Level** gives the riser a second bend, so that it can join another tray.
**Open end** stops the upright piece over what it feeds. When the other tray or rack changes height, press
**Match Height**. Object Info and the Site Equipment report note a tray that stops above or below the tray it meets.

A cable path made along the tray goes up and down its risers, and so do the cables that follow it. Their lengths
include each climb, and their ends drop from the height the tray has there. In a drawing made with an earlier
version, the path of a tray with risers was level. It takes the tray's heights with the first change you make to the
drawing, and the cables on it may get longer.

Where a tray turns, its two runs stop short and a mitred **bend** joins them (drawn with its mitre line, built in 3D with the base and rails). Where one tray's end meets the side of another at the same height and roughly square, the other tray gets a **tee** box and the branch stops at its edge; where two trays cross square, or two branches meet a third from opposite sides, the box is a **cross**. Trays at different heights pass over each other with no fitting, and a meeting that is not square gets no fitting (Object Info notes it). The Site Equipment report counts **Bend**, **Tee** and **Cross** fittings as their own rows. A tee or cross stands in place of part of a straight section, so the section count is not reduced for it.

## See also

[Cables and power](cables-power.md) · [Lighting devices](lighting-devices.md) · [Paperwork](paperwork.md) · [Audio/Video tools](tools-audio-video.md)
