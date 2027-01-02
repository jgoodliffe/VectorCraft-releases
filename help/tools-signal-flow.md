# Signal Flow tools

[← Guide](README.md)

The **Signal Flow** tool set draws how audio, video, network and control signals run between devices. Open it from the set switcher at the bottom of the **Tool Sets** palette. A diagram can go on any design or sheet layer; one of its own keeps it clear of the plan. Blocks and text keep their printed size at every layer scale.

These tools have no default keys; give them one in the Workspace Editor (see [Workspaces](workspaces.md)).

## Signal Device

Pick what it is on the Tool bar, then click where its top left goes. Inputs run down the left, outputs and two-way ports down the right, each in the colour of its signal. Devices are named on from the others: Camera 1, Camera 2…

The 37 generic kinds come first: cameras, control units, mixers, screen processors, routers, converters and more. Below
them are makers' own devices, from Barco, Blackmagic Design, Brompton, NovaStar and others, with their ports, connectors,
speeds, height, weight and power. Those figures come from each maker's sheet; what the maker doesn't publish is left
empty, and hovering over a device says what to check. Set the rest in Object Info:

| Field | Sets |
|---|---|
| Device, Type, Maker, Model, Location | What it is called, and the line under its name |
| Width | Its printed width, mm |
| Ports | **Edit Ports…** opens a window with each port's name, direction, signal and connector, and its [speed and format](#formats). ▲ moves a port up, ✕ removes it, and **Add** at the bottom adds several at once |

Removing a port or a device removes its circuits. The window says how many before you press **OK**.

### Your own devices

Set up a device once, with its maker, model and ports, then press **Save to My Devices** in Object Info. It goes to the top of the Signal Device tool's list in every drawing, under its maker and model (or its type, when it has neither). Saving one of the same name replaces it. The tool's preferences list your devices, with ✕ to remove one; those already drawn stay as they are. **Save to File…** there saves them all to give to someone else, who picks **Add from File…**.

## Circuit

![Cameras, a playback computer and a vision mixer joined by circuits, with their cable list](../images/new-signal.png)

Click a port, then the port it goes to, in either order. The click lands on the port whose name is under the mouse. The circuit runs square from one to the other, round any device in between, and follows both devices when they move.

Only like joins like: an output or two-way port to an input or two-way port, with the same signal. To go from HDMI to SDI, put a converter between them. Each port takes one circuit; use a distribution amp or a router to split a signal.

Circuits are numbered by signal (SDI1, HDMI1, NET1…) with the number at both ends. In Object Info, set the number, the cable to pull and its length. It also shows the picture's format and anything to check.

Copying devices together with their circuits copies the circuits too, with new names and numbers.

## Formats

In **Edit Ports…**, video ports have three more settings:

| Setting | Says |
|---|---|
| Up To | The fastest signal the port takes or gives: SD to 12G-SDI, HDMI 1.4 to 2.1, HDBaseT 1.0 to 3.0, DisplayPort 1.1 to 1.4. On a fibre port it is the SDI it carries. Left at **Not known**, it is never checked |
| Sends | For an output that makes its own picture: size, frame rate and interlaced or not. 59.94 and 60 are kept apart |
| 3G | Level A or B, where an SDI port only does one |
| Takes | The input an output sends, on a router or other device with several. **Straight Through** sets output 1 to input 1, 2 to 2, and so on |

A **Patch Panel** (BNC, network, fibre, audio or DMX) joins each port on its back to the same number on its front. Whatever is plugged in is followed through it, and the cables on both sides are measured together against the longest run. Change which joins which under **Takes** in **Edit Ports…**.

Tick **Passes Pictures On** in Object Info for a device whose video outputs send what it is fed. Routers, distribution amps and converters start with it. A format is then followed from its source through them, to every circuit it reaches. An output that **Takes** one input sends what that is fed. One that isn't set, on a device fed two different formats, gives none.

HDMI and DisplayPort speeds are worked out for 8-bit colour with short blanking. Deeper colour needs more.

## Network video

A network port can send or take pictures as **NDI**, **NDI HX3**, **NDI HX2** or **ST 2110**. In **Edit Ports…**:

1. On each sender's network port, choose the kind under **3G or Network** and its picture under **Sends**. A converter that passes on what it is fed needs no picture set.
2. On each receiver's port, choose the kind, then tick the pictures it takes under **Takes**. It can take several, and can send one of its own as well.
3. Set **Up To** to each port's link speed, on the switches too, so that links can be checked.
4. Draw the network circuits as usual, through as many **Network Switch** devices as there are.

Select a circuit to see the most **Network Video** it has to carry each way. [Signal Patch](#signal-patch) reports a link that carries more than its slower end can, a picture with no way to its receiver, and ST 2110 set against NDI. The **Network Video** report lists every picture, who takes it, its rate and the circuits it goes over.

The figures are planning estimates of the video alone. NDI's are the most its makers publish at 50 and 60 pictures a second. Slower pictures are given the next figure up, and there is none above UHD. Each NDI receiver is counted as a copy of its own. ST 2110 is worked out for uncompressed 10-bit 4:2:2, and shared by its receivers. Leave room for sound, control and other traffic.

## Signal Patch

**Production ▸ Cable/Power Planning ▸ Signal Patch…** lists every circuit. Change numbers, cables and lengths there, or click a circuit to select it.

Give a circuit a **Name** for what it carries, such as "PGM 1". It shows after the number where the circuit starts, and in the list.

To patch several at once, choose the devices to go **From** and **To**, how many, and press **Join**. The next free ports of each are joined in order, like to like, in one undo step.

**Checks** lists what to look at, worst first. Click one to select it; double-click to go to it.

- **Errors:** a format too fast for a port, different signals, a circuit running the wrong way, 3G levels that differ, a signal that goes round in a loop.
- **Warnings:** an output that takes an input nothing feeds, different connectors, a number used twice, a run over the limit, a size that isn't standard SDI, a screen or router with nothing feeding it, a mixer fed two frame rates, a sync input with no reference when there is one in the diagram, an LED processor sent more pictures a second than the **Frame Rate** its walls are planned for.
- **Notes:** a source that nothing takes, a router output in use that isn't set to an input, an LED wall with more pixels than any picture sent to its processor.

**Longest Runs** sets the limit for each signal. Network cable and HDBaseT start at 100 m and DMX at 300 m, from their standards. HDBaseT reaches less with 4K on some cable. The rest have none until you set your cable's own.

The checks read only what is in the diagram. They don't replace a test with the real equipment.

## Rack Elevation

![A rack from the front and the rear](../images/new-racks.png)

Click where the rack's top left goes. The Tool bar picks **Front**, **Rear** or **Front and Rear**; the tool's preferences set its height and the scale it is drawn at, 1:10 to start with on a layer of any scale.

Fill it in Object Info. **Put In** lists the devices of the diagram that go in a rack and aren't in one yet, then blank and vent panels, shelves, drawers, patch panels and power strips. Each goes in the highest free space; change its unit (**U**, counted from the bottom) to move it, or tick **Rear** to fix it to the rear rails. ✕ takes it out.

A device's own height, depth, weight and power are set in its Object Info; a height of 0 keeps it out of racks. Two devices with **Half Width** ticked go side by side in one unit, and **Right** swaps the side. The heights the generic devices start with are only typical, so check the real one. Object Info warns when two things are in the same place, something is past the end of the rack, or the load is more than it holds. With a **Depth** for the rack and its devices, it also warns when one is too deep, or two back to back don't both fit. Give depths with the plugs and cables included. **Free** lists the empty units.

Devices of the [Network Planner](network-planner.md) go in racks too, once they have a height in Object Info. In a rack they are part of its load on the power plan.

### A rack on the plan

Press **Stand on Plan** in the elevation's Object Info, then click where the rack goes. It stands there in plan and in 3D with its equipment at the right heights, front and rear, and follows its elevation from then on. The arrow in plan points out of the front. Its devices then have a place for [lengths from the plan](#lengths-from-the-plan), and the [clash check](lighting-checks.md#clashes) includes it.

Object Info sets its width, castors and rotation. Its name, height and empty weight come from the elevation, and its depth too when one is set there. A device with no depth is drawn shallow. The frame is a plain one, not a maker's.

To fly it, pick a pipe or truss under **Hung On**. The rack hangs beneath it and goes with it when it moves, and its weight with everything in it counts in the hoist loads and the [Load Overview](rigging.md#load-overview). Object Info says when something in it has no weight. Set **Castors** to 0 if it flies without them.

**Production ▸ Structures & Grip ▸ Equipment Rack** places an empty one. To fill it, draw its elevation and press **Choose…** beside **On Plan**.

## Add the screens

**Production ▸ Cable/Power Planning ▸ Add Screens to Signal Diagram** draws the selected LED walls and other screens, or all of them when none is selected. For an LED wall it uses the wall's [processor, first port and backup](led-walls.md) to add:

- a device for the wall, linked to it on the plan, with an input for each data run and each backup;
- its processor, unless the diagram has one of that name;
- the data distributors a maker's processor needs, such as Tessera XDs after a Tessera SX40. Ports count through them in turn, so port 11 is the first output of the second;
- the source of its picture, from the wall's **Sources** in Object Info. `File: Media Server` takes that device's next free output that fits, and `File: Media Server / DP Out 2` takes that one. A name that isn't in the diagram becomes a new device. NDI and CITP sources are left out.

A projection screen gets a projector and a monitor gets a monitor, linked to it on the plan and fed from its **Sources** in the same way. Those without a source are left out. So are projectors drawn on their own, which have no **Sources**.

A wall with no processor takes the one it is wired to, or gets one of its own.

Devices and circuits that are there already are kept, so choose it again after changing a screen. Circuits a change leaves behind aren't removed. The message at the bottom says when something couldn't be joined, such as a port that is in use.

## Add the plan's cables

![A console, switches, a node and two lines of lights, cabled on the plan and taken into the diagram](../images/signal-from-plan.png)

**Production ▸ Cable/Power Planning ▸ Add Plan Cables to Signal Diagram** turns the signal cables you have drawn on the plan, and the links of the [Network Planner](network-planner.md), into circuits. Select cables or equipment first to add only those cables and what is plugged into that equipment.

- Equipment that isn't in the diagram gets a device, linked to it. A network device brings its own ports. Others get the usual ports for their kind, and one more where a cable needs it.
- Each circuit has its cable's number, unless another circuit has that already.
- A circuit that is there already is matched to its cable instead of being drawn twice, so choose the command again after drawing more.
- A device you drew yourself is given no new ports. The message at the bottom names the first cable with no free port.

Both ends of a cable have to be plugged into something: draw it from one object to the other. Power cables are left out. The signal is the usual one for the cable's type: a video cable is taken as SDI, an audio cable as mic or line, unless the devices' ports say otherwise. The way a signal goes follows the ports, or else the way the cable was drawn. Deleting a cable leaves its circuit.

The [Signal Patch](#signal-patch) checks also list a cable between two devices of the diagram that no circuit joins.

## Lengths from the plan

Link a device to the equipment it stands for: press **Choose…** beside **On Plan** in Object Info, then click it in Top/Plan. Link a rack the same way, and every device in it is there too.

A circuit between two linked devices then has a length:

- the length of the cable drawn between them, if there is one, slack included (power cables don't count);
- otherwise an estimate, marked **~** in the list. It runs square to the plan along the floor, or along the cable paths that go its way, up or down to each end, with 10% slack.

A length you type always wins. Two devices in one rack get none. Circuits follow when the equipment moves.

### Draw the cables

**Production ▸ Cable/Power Planning ▸ Draw Signal Circuits on Plan** draws a cable for each circuit linked at both ends, so that it counts in the [cable report](cables-power.md). Select circuits or devices first to draw only theirs. Each cable has its circuit's number and type, and follows the [cable paths](cables-power.md#cable-paths-and-cable-areas) that go its way, as long as that isn't more than about twice as far. It changes from one path to the next where they cross or come closest, and the climb between two at different heights is in its length. With no such path it goes round walls and scenery where it can. Reshape it as you like: the circuit takes its length.

Choosing it again draws only what is missing. Deleting a circuit leaves its cable. Long HDMI and DisplayPort runs usually need active or fibre cables, which aren't checked.

## Lists

![A router matrix under a signal diagram](../images/new-routing.png)

These reports follow the diagram. Place them like any other [report](paperwork.md).

- **Signal Devices**: what to supply, by location, with its rack and unit.
- **Signal Circuits**: the cable list, with names, formats, the stock lengths to pull and anything to check.
- **Signal Checks**: what the Signal Patch window finds.
- **Reference Distribution**: each reference generator and, set in beneath it, what it feeds in
  turn, with the reference, circuit, cable and length. Devices with an unconnected reference
  input are listed last.
- **Reference Diagram**: the same drawn from left to right, with the circuit, cable and length on
  each run. A device that won't lock is outlined in red and the reason is given underneath.
- **Router Matrix**: each router as a grid, with its inputs and what feeds them across, its outputs and where they go down, and × where an output takes an input.
- **Video Outputs**: every output that makes a picture, such as a media server's, with its format, where its circuit goes and where the picture ends up.
- **Network Video**: every picture on the network, who takes it, the most it needs and the circuits it goes over.
- **Port Use**: how many ports of each sort every device has, used and free.
- **Rack List**: each rack from the top down, with its weight, power and free units.
- **Rack Wiring**: every circuit and network cable that starts or ends in a rack, with the rack and unit of its other end.

A screen linked to a device in the diagram takes its sources in the **Video Signal Flow** report from there, back to where each picture is made. Link the screen to its LED processor, or to a device of its own with a data input. The picture is followed back through processors and data distributors.

**Export…** in the Signal Patch window writes either list to Excel or CSV.

## Limits

- Network video takes the way with the fewest circuits. Multicast NDI and spare paths aren't worked out.
- In a crowded diagram some circuits still lie on each other, or cross a device that leaves no way round.
- An estimate knows nothing of walls or doors; draw the cable where that matters. A circuit takes each cable path once at most, and the way to, between and from them isn't taken round walls.
- In a `.vwx` export the diagram and racks go out as plain drawing.

---

[Audio/Video tools](tools-audio-video.md) · [Cable/Power Planning tools](tools-cable-power.md) · [Network planner](network-planner.md)

## Reference (genlock)

In **Edit Ports…**, set what a generator's Sync outputs send under **Format**: **Black burst** at
50 or 59.94, or **Tri-level** at any rate. Outputs left at **What it's fed** pass on what the
device's own Sync input gets, so a distribution amp needs nothing set. The reference then shows
on each Sync circuit, and **Locked To** in a device's Object Info names its generator.

Signal Patch checks that:

- each Sync input is connected, once the drawing has something to feed it;
- a device sends pictures at a rate that locks to its reference (25 locks to 50; 59.94 doesn't);
- a mixer or screen and the devices feeding it are locked to the same generator. A generator fed
  by another counts as the same;
- a source with no reference input is pointed out, so you can check that the device it feeds times it.

Tick **Re-times Its Inputs** in Object Info for a device that takes pictures of any rate or timing, as many mixers and
scalers do. Its sources then needn't share its reference.

It doesn't work out timing offsets or cable delay.
