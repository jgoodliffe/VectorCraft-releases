# Signal Flow tools

[← Guide](README.md)

The **Signal Flow** tool set draws how audio, video, network and control signals run between devices. Open it from the set switcher at the bottom of the **Tool Sets** palette. A diagram can go on any design or sheet layer; one of its own keeps it clear of the plan. Blocks and text keep their printed size at every layer scale.

These tools have no default keys; give them one in the Workspace Editor (see [Workspaces](workspaces.md)).

## Signal Device

Pick what it is on the Tool bar, then click where its top left goes. Inputs run down the left, outputs and two-way ports down the right, each in the colour of its signal. Devices are named on from the others: Camera 1, Camera 2…

The kinds offered are generic. Set the rest in Object Info:

| Field | Sets |
|---|---|
| Device, Type, Maker, Model, Location | What it is called, and the line under its name |
| Width | Its printed width, mm |
| Ports | **Edit Ports…** opens a window with each port's name, direction, signal and connector. ▲ moves a port up, ✕ removes it, and **Add** at the bottom adds several at once |

Removing a port or a device removes its circuits. The window says how many before you press **OK**.

### Your own devices

Set up a device once, with its maker, model and ports, then press **Save to My Devices** in Object Info. It goes to the top of the Signal Device tool's list in every drawing, under its maker and model (or its type, when it has neither). Saving one of the same name replaces it. The tool's preferences list your devices, with ✕ to remove one; those already drawn stay as they are.

## Circuit

![Cameras, a playback computer and a vision mixer joined by circuits, with their cable list](../images/new-signal.png)

Click a port, then the port it goes to, in either order. The click lands on the port whose name is under the mouse. The circuit runs square from one to the other and follows both devices when they move.

Only like joins like: an output or two-way port to an input or two-way port, with the same signal. To go from HDMI to SDI, put a converter between them. Each port takes one circuit; use a distribution amp or a router to split a signal.

Circuits are numbered by signal (SDI1, HDMI1, NET1…) with the number at both ends. In Object Info, set the number, the cable to pull and its length. It also warns when the two connectors differ, the signals no longer match or the number is used twice.

Copying devices together with their circuits copies the circuits too, with new names and numbers.

## Rack Elevation

![A rack from the front and the rear](../images/new-racks.png)

Click where the rack's top left goes. The Tool bar picks **Front**, **Rear** or **Front and Rear**; the tool's preferences set its height and the scale it is drawn at, 1:10 to start with on a layer of any scale.

Fill it in Object Info. **Put In** lists the devices of the diagram that go in a rack and aren't in one yet, then blank and vent panels, shelves, drawers, patch panels and power strips. Each goes in the highest free space; change its unit (**U**, counted from the bottom) to move it, or tick **Rear** to fix it to the rear rails. ✕ takes it out.

A device's own height, weight and power are set in its Object Info; a height of 0 keeps it out of racks. The heights the generic devices start with are only typical, so check the real one. Object Info warns when two things are in the same place, something is past the end of the rack, or the load is more than it holds.

## Lengths from the plan

Link a device to the equipment it stands for: press **Choose…** beside **On Plan** in Object Info, then click it in Top/Plan. Link a rack the same way, and every device in it is there too.

A circuit between two linked devices then has a length:

- the length of the cable drawn between them, if there is one, slack included (power cables don't count);
- otherwise an estimate, marked **~** in the list. It runs square to the plan along the floor, up or down to each end, with 10% slack.

A length you type always wins. Two devices in one rack get none. Circuits follow when the equipment moves.

## Lists

These reports follow the diagram. Place them like any other [report](paperwork.md).

- **Signal Devices**: what to supply, by location, with its rack and unit.
- **Signal Circuits**: the cable list, with anything to check.
- **Rack List**: each rack from the top down, with its weight and power.

## Limits

- Rack items are full width, and depth isn't checked.
- An estimate knows nothing of walls, doors or cable paths; draw the cable where that matters.
- In a `.vwx` export the diagram and racks go out as plain drawing.

---

[Audio/Video tools](tools-audio-video.md) · [Cable/Power Planning tools](tools-cable-power.md) · [Network planner](network-planner.md)
