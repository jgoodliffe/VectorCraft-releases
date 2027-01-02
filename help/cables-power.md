# Cables and power

[← Guide](README.md)

Plan the power for a show: place distributors and dimmer racks, put devices on their circuits, check phase loads, then draw or run the cables and pull a stock list. All currents, voltage drops, inrush peaks and weights are planning estimates, not an electrical certificate.

Both tools are in the **Cable/Power Planning** tool set: **Power Distributor** and **Cable**. The commands are under **Production ▸ Cable/Power Planning**.

## Place a distributor or dimmer rack

1. Choose the **Power Distributor** tool.
2. In the mode bar, pick **Power Distributor** or **Dimmer Rack**, and **Three-phase** or **Single-phase**.
3. Set **Feed** (amps per phase) and **Outputs** (or **Dimmers** for a rack, with **Each** in kW). The mode bar shows the name the next one gets (**Next:**) and, for a rack, the dimmer it starts from.
4. Click in the drawing to place it.

Distributors are named PD-A, PD-B… and dimmer racks DIM-A, DIM-B…, skipping names already used. A new rack's dimmers carry on from the highest dimmer of the racks already in the drawing.

### Distributor settings (Object Info)

| Field | What it does |
|---|---|
| Name | The name devices use as their Circuit Name. |
| Internal Wiring | **Edit Internal Wiring…** (see below). Shows "Standard" or the number of wiring problems. |
| X, Y, Rotation | Where it stands. |
| Role | **Source** (house supply), **Generator**, **Distro** (the default) or **Dimmer Rack**. |
| Generator Rating | For a generator: kVA the total load is checked against (0 skips the check). |
| Location | Free text, shown in the Power Report. |
| Fed From | The distributor and output feeding this one (not shown for a source or generator). A warning shows under it when the output's connector or breaker is smaller than this one's supply, or gives one phase where it takes three. |
| Input Connector | What its own supply plugs into; a distributor from your kit has it already. A different connector on the output feeding it is listed as needing an adaptor, for a qualified person to check. |
| Output Connector | The connector on every output: pick from the list (16 A CEE, 32 A CEE, 63 A CEE, 125 A CEE, Powercon, Socapex, Schuko, 13 A) or type your own. |
| Output Overrides | Give one output a different connector: pick **Out** n and a connector, then click **Set** (an empty connector clears the override). |
| First Dimmer, Dimmers | Dimmer racks only: the first dimmer number and the range it covers. |
| Supply | Single-phase or three-phase. |
| Voltage (L–N) | Phase voltage, 230 V by default. |
| Feed per Phase | Amps per phase the feed allows. |
| Outputs / Dimmer Count | How many outputs (up to 96). |
| Output Rating / Dimmer Rating | Amps per output, with the kW it gives. |
| Power Factor | 1 for incandescent loads; LED and discharge sources are often 0.9–0.95. |
| Breakers | The outputs' breaker curve: **Type B (5×)**, **Type C (10×)** or **Type D (20×)** the rating trips them at once. |
| Dimmer Curves | Dimmer racks only: **Linear**, **Square Law**, **S Curve** or **Non-Dim** for each dimmer. |
| Load | kW and kVA on it, with each phase's current against the feed (overloads in the warning colour). |
| Generator Check, Feeds, Inrush | Shown when they apply. |

Outputs take the phases in turn: output 1 on L1, 2 on L2, 3 on L3, 4 on L1 and so on, unless the internal wiring says otherwise.

### Feed one distributor from another

Build the power tree from the supply down:

- In a distributor's Object Info, set **Fed From** to the feeding distributor and pick its output. A dimmer rack can't feed anything, a source or generator can't be fed, and a feed that would make a loop is refused with a message.
- To feed several at once, select them and choose **Production ▸ Cable/Power Planning ▸ Feed Selected From…**. This opens the **Power Report** window; at the top, under **Feed selected distributors from**, pick the distributor and output and click **Feed**. Choose **(none: clear feed)** to clear their feeds. It is one undo step; distributors that would make a loop are left out.

Loads add up the tree phase by phase, so an overloaded feeder output or a generator over its kVA rating is flagged.

### Edit Internal Wiring

Click **Edit Internal Wiring…** in a distributor's Object Info to open the **Edit Internal Wiring** window. It starts from the standard wiring: a breaker per output on the phases in turn, with neutral and earth busbars.

- Add components with the buttons after **Device Component:**: **Input**, **IO**, **Fuse**, **Bus** and **Output**.
- Each component has a name, a connector and (fuses) a rating in amps; inputs, IOs and outputs have a **Loop-thru** box. **Remove** deletes one.
- Under each component, wire each pin (L1–L3, N, PE) from a source pin in the list, or leave it **(not wired)**.
- Problems (an unwired pin, a fuse fed by nothing) are listed as you go.
- **Standard Wiring** puts the standard wiring back. **Save** keeps your changes as one undo step; closing the window without saving discards them.

Once saved, the phase each output is on follows its wiring, and the phase loads follow too.

## Put devices on circuits

A device is on a distributor's output when its **Circuit Name** is the distributor's name and its **Circuit Number** is the output number. You can type these in Object Info, or let VectorCraft balance them:

1. Select the lights, screens, projectors or loudspeakers (and, if you want a particular one, the distributor).
2. Choose **Production ▸ Cable/Power Planning ▸ Assign Selected Loads to Distributor Circuits**.

It uses the selected distributor, or else the one nearest the devices. Devices go on heaviest first, each on the least-loaded phase and that phase's least-loaded output it fits on without going over the output rating. Devices already on its outputs keep their places. The status bar says how many went on and how many were already on it or didn't fit.

On a dimmer rack, assigning also sets each device's **Dimmer**. Only lighting devices go on dimmers; anything else needs a Non-Dim output.

Loudspeakers, video screens and projectors that draw power have their own **Circuit Name** and **Circuit Number** fields in Object Info and count as loads too.

An LED wall draws more than one output gives, so each of its [power chains](led-walls.md#power-chains) is a load of its own and goes on its own output. A big wall needs several distributors: assign it to one, then to the next, or let the [power planner](power-planner.md) spread it.

## Hang a distributor on a truss

In Object Info, pick a pipe or truss under **Hung On** and type the distributor's **Weight** from its data sheet. This works for any distributor, dimmer rack, circuit bar or drop box. It then hangs beneath the nearest point of that position and goes with it when it moves. Its weight counts in the hoist loads, the [Load Overview](rigging.md#load-overview) and the structural checks. One with no weight is listed there as a problem. Pick **(Not hung)** to put it back on the floor.

Each item of power kit can have a **Weight** too, which its distributors take when they are made. Cables and the distributor's stand or flying frame aren't included.

Network devices, such as a DMX node or splitter on a truss, hang the same way: see [Network planner](network-planner.md#hang-a-device-on-a-truss).

## Multi-circuit bars and drop boxes

A circuit bar or drop box is a distributor with the **Circuit Bar** role, made with the **Multi-Circuit Object** tool (Lighting tool set, see [Lighting tools](tools-lighting.md#multi-circuit-object)). Its circuits work like a distributor's outputs: a device is on circuit *n* of bar CB1 when its Circuit Name is `CB1` and its Circuit Number is `n`. Each circuit has the rating and phase of an output, so they count in the Power Report and Power sheet (type **Circuit Bar**, with the circuits in use) and in the balancing and feeder planning.

In Object Info a bar has, besides the distributor settings:

- **Style**: bar (one row of outlets) or drop box (two rows). Changing the style or the **Outputs** count resizes the body.
- **Assign Devices**: once the bar hangs on a position, puts the devices hung there that have no circuit on its circuits in order along the position.
- **Circuit Labels**: a label for each circuit ("Stage left", "Down R"…). Labels show beside the circuit number in the Power Report's circuit list.

In plan it draws as a body with numbered outlets; in 3D and MVR it is a box hung under its position. The ratings are planning figures: set the real ones from the maker's data in Object Info.

## Read the Power Report

Choose **Production ▸ Cable/Power Planning ▸ Power Report…**. The window shows:

- The connected load in kW, how many devices are on no circuit, and how many name a circuit that doesn't exist.
- Each distributor in tree order (fed distributors indented under their feed), with its role, location, what feeds it, its kW, kVA against a generator's rating, and each phase's current and percentage of the feed.
- A table of the outputs in use: **Output** (or **Dimmer**), **Phase**, **Load**, **Current**, **Switch-on** (the estimated inrush peak), **Curve** for racks, and **Devices**. Click the devices to select them. Overloads show in the warning colour. Below, how many outputs are free.
- **Voltage drop** for each power cable: length, current and drop, flagged over 5%.
- **Unknown circuits**: loads whose Circuit Name matches no distributor.

**Excel…** and **CSV…** save every output in use with its load, current, rating and percentage, then what is on no circuit.

Current is watts ÷ (phase voltage × the distributor's power factor).

### Lasers and effects

Type a laser's, flame's or other effect's **Power** in Object Info, from its data sheet, and it is a load like any other: it
goes on a circuit and counts in the reports. At 0 W it is left off.

### Inrush at switch-on

Each output's switch-on peak is estimated from what is on it: about 12 times the running current for tungsten lamps and about 15 times for electronic loads (LED and moving fixtures, amplifiers, screens). Loads behind a dimmer that isn't Non-Dim are soft-started and count once. When the peak is over the output rating times the breaker curve's multiple, Object Info shows "may trip at switch-on". Stagger the switch-on, split the load or fit D-curve breakers.

## Place a Power & Data Schematic

Choose **Production ▸ Lighting Reports ▸ Place Report on Layer ▸ Power & Data Schematic** (or click **Place Power & Data Schematic** in the Power Report). A live block diagram goes on the active layer: a summary line (connected load, distributors, DMX universes), the feeder tree with each distributor's phase load bars, each output in use with its devices, load and current, the cable that feeds it with its voltage drop, and a DMX section counting patched fixtures, universes and data cables. It updates as the drawing changes. See [Paperwork](paperwork.md).

## Draw a cable

1. Choose the **Cable** tool.
2. In the mode bar, leave the first menu on **Cable**, and pick a mode (below), the cable type, the **Run Height** and the **Slack** percentage. **Next:** shows the number the cable gets (C1, C2…).
3. Click where the cable starts. Click on a distributor, lighting device, loudspeaker or video screen to plug it in.
4. Click each corner of the route.
5. Double-click, or press `Enter`, at the far end. Ending on an object plugs that end in too.

The cable rises or drops from its run height to each end: a device's or loudspeaker's height, or the floor. Its length counts those rises.

Move what a cable is plugged into, or the truss that carries it, and that end of the cable goes too. A square corner next to it stays square. Locked cables stay where they are, and so does an end right on a cable path. The new route may cross a wall or a deck: see [Route a cable round obstacles](#route-a-cable-round-obstacles).

### Cable modes

The mode decides what kind of cable you get and which socket it uses at each end.

| Mode | What it draws |
|---|---|
| Auto | The type you picked, plugged into the sockets for its signal. |
| Feeder | Heavy power from a distributor output to another distributor's **Feed In** (32 A or more, from the connectors). |
| Multi | A multicore from a distributor's multi output (Socapex, Harting and similar). |
| Jumper | One circuit from an output to a device's **Power In**. |
| Data | DMX, audio or video from one device's output (DMX Thru) to the next one's input. |

Picking a type by hand in the mode bar sets the mode to Auto. If an end has no free socket for the mode, Object Info says so.

Sockets come from the object: a distributor has **Feed In** and **Out 1**, **Out 2**… with their connectors; a lighting device **Power In**, **DMX In** and **DMX Thru**; a loudspeaker **Audio In** (and **Power In** when self-powered); a video screen **Video In** and **Power In**.

### Cable types and stock

| Type | Connector | Stock lengths (m) |
|---|---|---|
| 16 A power | CEE 16A | 1, 2, 3, 5, 10, 15, 20, 25 |
| 32 A power | CEE 32A | 5, 10, 15, 20, 25, 50 |
| 63 A three-phase | CEE 63A 3φ | 5, 10, 15, 20, 25, 50 |
| CEE 125 A | P+N+E or 3P+N+E | Required length only |
| Powerlock | 120, 400, 660 or 800 A, with matching or bare starts | Required length only |
| Cam Lock | 2/0 or 4/0 AWG, with matching or bare starts | Required length only |
| Multicore (6 circuits) | Socapex 19-pin | 5, 10, 15, 20, 25, 30, 50 |
| DMX | XLR 5-pin | 1, 2, 3, 5, 10, 15, 20, 30, 50 |
| Ethernet | etherCON | 1, 2, 5, 10, 20, 30, 50, 75, 100 |
| Audio (XLR) | XLR 3-pin | 1, 2, 3, 5, 10, 15, 20, 30, 50 |
| Video (SDI) | BNC SDI | 1, 2, 5, 10, 20, 30, 50, 100 |
| HDMI, DisplayPort | HDMI or DisplayPort | 1, 2, 3, 5, 10, 15, 20, 30, 50 |
| Fibre | LC | 10, 20, 50, 100, 150, 300 |
| Speaker | speakON | 2, 5, 10, 20, 30, 50 |
| RF (coax), Control | BNC or D-sub 9 | 2, 5, 10, 20, 30 |
| [LED tape leader](led-tape.md#leaders-as-cables) | Bare ends | Required length only |

The length needed (route, rises and slack) is made up from the shortest stock length that reaches, or from the longest lengths joined and finished with the shortest that covers the rest. The tag along the cable reads like "C3 16A 10 m", adding a breakout or a bundle name when it has one. Stock lengths and weights per metre are generic planning figures, not any maker's data.

To use the lengths your own stock comes in, open **Stock Lengths (m)** in the cable report and type them, such as "6, 12, 24". Every cable of that type in the drawing is made up from them, new or already drawn, and so are Network Planner links and signal circuits. **Reset** goes back to the usual ones. Powerlock, Cam Lock and CEE 125 A have none until you give them some.

For these CEE 125 A, Powerlock and Cam Lock types, connector names identify the ends. VectorCraft leaves stock and voltage drop unavailable. Enter **Weight per m** to calculate weight from the required length. Until then, the run and any inventory or bundle total containing it show **Unknown**. Its weight cell in the CSV stays blank.

### Cable settings (Object Info)

| Field | What it does |
|---|---|
| Cable | Its number. |
| Mode | Change the mode; it re-plugs both ends. |
| Sockets | The socket at each end. |
| Type, Connector | The cable type and its usual connector. |
| Bundle | The bundle it runs in. |
| Breakout | **None**, **Socapex → 6× 16A Breakout**, **Socapex → 6× TRUE1 Breakout**, **Harting → 6× 16A Breakout**, **3-way Power Splitter** or **4-way DMX Opto-Splitter**, or a breakout from your [kit list](power-planner.md). Drawn fanned out at the end and counted in the report. |
| Tail Length | How far the breakout's own tails reach (with a breakout only). That much less cable is needed; voltage drop still counts the tails. |
| Way 1, Way 2… | The light each way of the breakout feeds, with its circuit. Its tail is drawn to it, dashed. A warning shows when it is further than **Tail Length**, or when another cable's breakout feeds it too. |
| Fill Ways | Link the free ways to the lights on the position the cable goes to, by circuit then unit number. Lights sharing a circuit take one way, as they are looped. |
| From, To | What each end plugs into. |
| Run Height, Start Height, End Height | Changing the run height detaches the cable from a shared path, shifts its profile and leaves both connection heights fixed. Changing only a connection height keeps the link. |
| Route Vertex, Vertex Height | Choose a point along the run and set its height above the layer. Adding a point interpolates its height. Changing a vertex height releases only the shared stretch containing that vertex. Lead and bridge edits keep the links. **Level at Run Height** releases guides at different heights. |
| Level at Run Height | Remove the height differences along the run. This makes automatic obstacle routing available again. |
| Slack | Percentage added. |
| Loops | Spare left at each end, on top of the slack. 2 m adds 4 m. |
| Length | A length of your own in place of the one worked out. 0 works it out. |
| Weight per m | Change it to match your cable. |
| Route | **Route Around Obstacles** (below). |
| Plan Length, With Rises, Needed | The lengths, in metres. |
| Stock | The pieces to pull, such as "25+10 m". |
| Weight | Stock length × weight per metre, plus any breakout. |
| Conductor | Power cables: cross-section in mm² (2.5 for 16 A and multicore, 6 for 32 A, 16 for 63 A by default), or an American size typed as `12 AWG`, `2/0` or `250 kcmil`. |
| Voltage Drop | Power cables plugged into a load: volts and percentage at the load's current, with a warning over 5%. It uses the same resistances as the [Power Planner](power-planner.md), for conductors at 70 °C. |

In a worksheet database row, `=LENGTH` gives **Plan Length** and `=ROUTELENGTH` gives **With Rises**. The latter includes sloping runs, vertical segments and both connection tails before slack. Use the **Cable Route Length** data tag to show that distance in the drawing.

### Route a cable round obstacles

Select a cable and click **Route Around Obstacles** in Object Info. It re-routes the cable from its first point to its last the shortest way round walls, stage decks, solids, seating and tables on the visible design layers, keeping 300 mm clear. What it plugs into doesn't count as an obstacle. If an end is boxed in, Object Info says "No way round: an end is boxed in".

To do several at once, select them and choose **Production ▸ Cable/Power Planning ▸ Reroute Selected Cables**. It is one undo step, and the status bar says how many moved. It leaves alone any cable that follows a cable path, slopes or is locked.

Both use the cable areas you set up for routing. In an area's Object Info, set **Routing** to:

- **Preferred**: cables run in the area as long as the way through it isn't more than about twice as far.
- **Keep Out**: cables go round the area. One that starts or ends inside it ignores it.
- **No Effect**: routes take no notice of it.

A preferred area is drawn in green and a keep-out area in red. An area that applies to its own layer only is used for cables on that layer.

### Hop cables over each other

Turn on **Hop cables over each other** in **File ▸ Document Settings ▸ Document Preferences…** to draw a small arc in plan wherever two cables on a layer cross. The higher cable gets the arc, or the one in front when they run at the same height. Crossings at a shallow angle, or right beside a corner or an end, are left plain. The arcs print and go to PDF, SVG, DXF and DWG. They don't change the cable's length, and Vectorworks files get the plain route.

## Cable paths and cable areas

![Cables running in a preferred area, clear of one to keep out of](../images/new-cables.png)

The first menu in the Cable tool's mode bar also draws **Cable Path** and **Cable Area**. They draw, select and move like cables but aren't cables: reports, bundles and numbering leave them out.

- **Cable Path**: a shared route at a height (set **Height** in the mode bar). Click the route and finish with a double-click or `Enter`. Paths are named CP1, CP2… A cable you draw with two clicks on the same path follows the path between them, at its height, and keeps following it when the path is moved or reshaped. The path's Object Info shows its length and **Cable Count**. To cross between heights, click twice on each guide in order. The connecting segments slope between them. The 3D length updates when a guide moves. Native VWX export supports direct transitions between level guides for plain DMX runs with one lead at each end. Independent lead offsets and assigned stock use editable groups. Moving a point on a shared stretch releases only that stretch. Moving only its lead keeps the link. With the Select tool, drag a guide handle to reshape the shared section for every attached cable. Moving a whole cable on its own detaches it. Select the guide and the cable together to move both and keep the link. Shortening a path past both join points leaves that run in place and detaches it.
- **Cable Area**: a closed outline (at least three points), named CA1, CA2… Its Object Info sets **Location**, **Slack**, **Cable** (a type, or "As the tool has it"), **Only apply to objects on this layer** and **Routing** (above). A cable started inside it takes its slack and, in Auto mode, its cable type.

## Run cables from a distributor

Instead of drawing each cable:

1. Select the lighting devices (and the distributor, if you want a particular one).
2. Choose **Production ▸ Cable/Power Planning ▸ Run Cables from Distributor** and then:
   - **One Cable per Selected Device**: a 16 A cable to each device, across the floor to it, or for a device on a hanging position, to the position's nearer end and along it.
   - **One Multicore per Position**: a multicore with a Socapex → 6× 16A breakout to the nearer end of each hanging position the devices hang on. **Fill Ways** in its Object Info links its six ways to the lights there. Draw another multicore for more.

The distributor is the selected one, or else the one the devices' Circuit Name names, or the nearest. If some devices are on that distributor's circuits, only those are cabled. Devices or positions that already have a cable from it are skipped. The status bar says how many cables were made and the metres of stock, and the new cables are selected.

## Link multicores to their lights

These work on the selected multicores, or on every cable with a breakout when none is selected:

1. Choose **Production ▸ Cable/Power Planning ▸ Link Multicores to Lights**. Each free way is linked to a light on the position the cable goes to, as **Fill Ways** does. The status bar says how many lights need another multicore.
2. Choose **Number Circuits from Multicores** to put those lights on the distributor each multicore comes from, one output to a way. Lights that have a circuit number keep it. A multicore with none takes the first run of outputs that are all free.
3. Place the **Multicore Schedule** from **Production ▸ Lighting Reports ▸ Place Report on Layer** to list what each way feeds.

![A multicore on the front-of-house truss, with the light on each way in Object Info](../images/new-multicores.png)

A drawing with linked ways can't be opened in VectorCraft 0.9.50 or earlier. **File ▸ Save a Copy for Earlier Version…** leaves the links out.

## Bundle cables

Select two or more cables and choose **Production ▸ Cable/Power Planning ▸ Bundle Selected Cables**. They go into a new bundle named B1, B2… (the status bar says which). You can also type a bundle name in a cable's **Bundle** field.

## The Cable Report and inventory

Choose **Production ▸ Cable/Power Planning ▸ Cable Report…**. The **Cable Report** window lists:

- Totals for each cable type: **Cables**, **Run** metres, **Stock** metres, **Pieces** (such as "4 × 10 m") and **Weight**.
- **Breakouts & Splitters**: each kind, its ways, quantity and weight.
- **Bundles**: the cables in each, the longest, the weight, and **Select** to select them.
- **Assigned feeds to review** lists routed Feed In connections when a distributor assignment has changed or a socket conflicts. Select a cable to inspect it in Object Info, or select all listed runs. For a compatible change on the same source, choose **Use Out** with the new number. If a conflict left both sockets empty, clear the conflict and select the run. Choose **Connect Out 2 to Feed In** for a planned Out 2 feed, or the equivalent for the assigned port. This works for matching 16, 32 and 63 A CEE labels in Auto or Feeder mode. Undo restores both empty sockets. Check partially plugged routes and custom connectors separately.
- **Cables**: every cable with its type, ends, length and stock. Click a number to select the cable.

For imported runs with part history, **VWX source parts** compares the original total with the length needed now, including rises and slack. Click a cable to inspect its part order in Object Info. The selection button highlights only confirmed shortages. An unknown total needs manual review. A covered length says nothing about connector fit or stock availability.

**Export Parts CSV…** writes a separate comparison with the original run ID, ordered parts and adapter references. Import identifier columns as text in a spreadsheet to keep leading zeros. The original VWX total is in millimetres. The comparison columns use metres. Changing the route recalculates demand without reserving or replacing any Spotlight parts.

**Export…** writes every cable to an Excel or CSV file (also **File ▸ Export ▸ Cable List (Excel, CSV)…**). **Place Inventory on Layer** puts a live **Cable Inventory** table (each type's pieces by length, totals and breakouts) on the active layer; it is also in **Production ▸ Lighting Reports ▸ Place Report on Layer**.

## Limits

- Drawing a Feeder cable between two distributors with the Cable tool doesn't set **Fed From**. The [Feeder Route tool](tools-cable-power.md#feeder-route) does both; or set the feed in Object Info or with Feed Selected From….
- The Cable tool plugs into distributors, lighting devices, loudspeakers and video screens only. Hoists have a motor socket, but a cable end can't be clicked onto one.
- Internal wiring is edited in a window, not inside the distributor's symbol on the canvas.
- Cable ramps and data network design are not drawn.

## See also

- [Lighting devices](lighting-devices.md) for Circuit Name, Circuit Number and Dimmer
- [DMX patch](dmx-patch.md)
- [Paperwork](paperwork.md)
- [Loudspeakers](loudspeakers.md) and [Video](video.md) for their power loads
- [Hanging positions](hanging-positions.md)
