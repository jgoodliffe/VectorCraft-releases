# Lighting devices

[← Guide](README.md)

A lighting device is one fixture in the rig: a plan symbol, a 3D body and a set of data
fields (channel, address, colour, purpose and so on) that labels, reports and the patch
all read. This page covers placing devices, choosing their type and editing their data.

## Choose a fixture type

Every device is either **Generic** (drawn from one of eight built-in outlines) or made
from a **fixture type** kept in the drawing.

- **Resource Manager ▸ Libraries**: search the fixture library by maker or name and
  click a fixture. It is added to the drawing as a fixture type and the **Lighting
  Device** tool is set up to place it. See [Resource Manager](resource-manager.md).
- **File ▸ Import ▸ GDTF Fixture Types…** (or **Import GDTF…** in the Resource Manager)
  reads `.gdtf` files you already have, with their DMX modes, wheels, plan view and 3D
  model.
- **Production ▸ GDTF ▸ From GDTF Share…** fetches types from gdtf-share.com with your own
  account. See [GDTF and MVR](gdtf-mvr.md).

The drawing's types are listed under **Fixture Types** in the Resource Manager. Click
one to use it with the Lighting Device tool; **Edit…** beside it changes the type's
defaults (name, wattage, weight, angles, outline, symbol) for every device of it.

**Add Fixture Library** in the Resource Manager adds VectorCraft's generic fixture
outlines as ordinary symbols you can edit and use as device symbols.

## Place devices

Pick the **Lighting Device** tool (Lighting tool set). Its Tool bar has these groups:

- **Insertion mode**: Single Click, Rotational or Distributed (below).
- **Type** (Generic or one of the drawing's fixture types). For a fixture type, also
  its **Mode** (each DMX mode with its channel count). For Generic, the **outline**
  (Ellipsoidal, Fresnel, PAR, Flood / Cyc, LED Wash, Moving Spot, Moving Wash,
  Followspot) and an optional **Symbol** to draw with instead.
- **Along Position**, with its own options.
- **Automatic Numbering** (the 1 2 button): on, each device you place on a hanging
  position takes the next unit number there. It is the drawing's **Number units on
  hanging positions** setting in Spotlight Preferences, and starts off. A row hung
  with Along Position is numbered by **Units from** instead.

| Mode | What you do |
|---|---|
| Single Click | Click to place a device. Near a hanging position it hangs on it. The beam points down the page. |
| Rotational | Click where the device goes, then click where its beam points. |
| Distributed | Click where the first device goes and where the last goes. The number of **Devices to insert** (2–200, set in the tool's preferences) are spread evenly between, as one undo step. |
| Along Position | Click a hanging position: a row of devices hangs along it (see below). |

A device placed near a hanging position hangs on it: it takes the position's name and
trim height and moves with it. **Pick radius**, in the tool's preferences (the button
at the right end of the Tool bar), sets how near the click must be: 14 screen pixels,
and never less than 8 printed millimetres, to start with. A larger or smaller radius
changes both in proportion. It is remembered on this computer, not in the drawing. See
[Hanging positions](hanging-positions.md).

### Hang a row of devices

1. Pick the Lighting Device tool and choose the type.
2. Turn on **Along Position** on the Tool bar.
3. Choose **Number** (a count of devices) or **Every** (one every so far).
4. Open the tool's preferences (the button at the right end of the Tool bar) and type
   the count or the spacing, and **Units from**: the first unit number (0 leaves unit
   numbers alone).
5. Move over a position: a preview of the row shows. Click to hang it.

With Number, each device sits centred in an equal share of the run. The devices face
square off the run and are numbered along it. The whole row is one undo step.

To tidy devices that are already hung, select them and choose **Production ▸ Lighting ▸
Space Devices Evenly** (the end ones stay, the rest are spaced between) or **Spread
Devices Along Position** (spread over the whole run).

## Edit Lighting Device

One window holds everything about a device. Open it by double-clicking a device with the
Selection tool, with right-click ▸ **Edit Lighting Device…**, with **Edit Device…** at the
top of Object Info, or from **Production ▸ Lighting**. Its pages are:

| Page | What is on it |
|---|---|
| Identity & Patch | Type and DMX mode, unit number, channel, dimmer, address, circuit, purpose, wattage, stock and user fields. |
| Position & Focus | Mounting, X, Y, Z, rotation, focus point or pan and tilt, throw, focus notes, hanger, safety bond and weight. |
| Optics | Zoom within the lens's range, beam and field angle, falloff, a second angle for an oval beam and its turn, iris, edge softness, the four shutters with a picture of the gate, lamp, colour temperature and level. |
| Colour & Gobos | Gel or wheel colour, gobos and their rotation, frame size and accessories. |
| Cells & Parts | Each cell of a multi-cell unit, accessory data and the parts that turn on their own. One device at a time. |
| 2D & 3D Look | Symbol or built-in outline, Draw Beam, Focus Line and Light On. |
| Label Legend | Which legend the device uses, what it shows, Reset Labels, and **Edit Label Legends…**. |

The picture beside the page follows what you type. **Beam** shows the light on the floor
or a wall at its throw, with the beam edge solid, the field edge dashed and their sizes
beneath. **Plan Symbol** shows the symbol with its labels.

- **OK** applies everything as one undo step. **Cancel**, the close button or Escape leave
  the drawing as it was. Return presses OK and Escape cancels while no box is being typed in.
- A value that can't be used is explained beside its box, and OK waits until it is
  corrected. A DMX address that overlaps another patch and a unit number already used on
  the same position are warned of beside the box, and OK still accepts them.
- With several devices selected, a box whose values differ reads **(varies)** and is left
  alone unless you type in it. To empty it on all of them, right-click it ▸ **Clear on All**.
- **⟲** beside a box takes back what you changed there.
- Gobo pictures are loaded from Object Info; the window picks among those already there.
  Custom record fields are edited in Object Info.

### Beam and lens settings

These are set per unit and shape the plan beam, the 3D beam, renders and light levels:

- **Zoom**: where a zoom is set, between the two ends of its fixture type's range.
- **Runtime**: for a light with a battery, how many hours it has to last. It dims itself to do so, on mains power too, and the
  list says how much brightness each number of hours leaves. **Full brightness** is what a drawing starts with. Astera's own
  lights have 5 hours after a reset.
- **Beam Angle** and **Falloff** (how far past the beam the field reaches, in percent)
  replace the type's figures. Typing a **Field Angle** sets the falloff that reaches it.
- **Beam Angle 2** makes the beam oval: Beam Angle is then across the light and this is the
  other way. **Beam Turn** turns the oval, anticlockwise as seen from the light.
- **Iris Closed** narrows the beam, to 15% of its width at 100.
  The gobo and the shutters keep their size. A console with an iris channel sets the
  iris instead.

A light with a measured (IES) file uses a calculated beam instead once you set its own
angles. A DMX look that changes zoom or frost takes the place of the oval.
Pixel-mapped bars lit pixel by pixel keep their round pixel beams.

## Edit a device in Object Info

Select a device and open **Object Info** (⌘I).

![Object Info for a selected lighting device](../images/lighting-devices-oip.png)

The top rows set how it is drawn and behaves:

| Row | What it does |
|---|---|
| Parameters | Choose a saved layout or **All Fields**. **Edit…** opens the [layout editor](#organise-device-fields). |
| Fixture Type | Generic or one of the drawing's types. Choosing a type sets the device's type name, wattage, weight, footprint and symbol. |
| DMX Mode | The type's modes, with their channel counts. In a long list, type a mode's number, its channels or a word, and press **Return**. Changing mode changes the footprint (and the cells, for a type whose mode has several emitters). |
| Edit GDTF Data…, Export… | Opens the type's GDTF for editing (see below), or saves it as a file. Shown only for a device with a fixture type. |
| Symbol / Outline | A symbol in the drawing to draw with, or **Built-in outline** and the outline to use. |
| X, Y, Rotation | Where it is and which way it faces. |
| Label Legend | The **Drawing's legend**, another legend, or **No labels**. See [Label legends](label-legends.md). |
| Bar 1, Drum, Head 2 tilt… | Only for a fixture whose housing has parts that turn on their own: the angle of each, in degrees. See [Effect lights that turn](#effect-lights-that-turn). |
| Draw Beam | Draws in plan where the beam (solid) and field (dashed) meet the focus point's height. |
| Focus Line | With a focus set: draws this device's focus line even while Show Focus Lines is off. |
| Light On | Off: the device gives no light in 3D views and renders. |
| Invert (Pan, Tilt) | Two tick boxes. For live DMX, MVR and console exchange when the fixture is hung so its pan or tilt runs the other way. |
| Labels: Reset Labels | Shown after you have dragged labels. Puts them back where the legend draws them. |

Then come the data fields:

| Group | Fields |
|---|---|
| Identity | Inst Type, Unit Number, Position (read only: it comes from the hanging position), Purpose, Mode, Notes |
| Control | Channel, Dimmer, Address (universe.address), Universe, DMX Address, DMX Footprint, System |
| Power | Circuit Name, Circuit Number, Wattage, Voltage, Lamp |
| Look | Color, Gobo 1, Gobo 2, Gobo Rotation, Color Temperature, Frame Size, Accessories |
| Optics | Zoom, Beam Angle, Falloff, Beam Angle 2, Beam Turn, Iris Closed (see [Beam and lens settings](#beam-and-lens-settings)) |
| Aim | Focus, Pan, Tilt, Z, Level (%) |
| Stock | Weight (kg), Inventory Number, Purchase Price, Rental Price |
| User | User Field 1 to User Field 10 |
| Focus session | Shutter Top, Shutter Bottom, Shutter Left, Shutter Right, Edge Softness, Dimmer Law, Focus Notes |
| Hanging hardware | Hanger, Hanger Quantity, Hanger Weight (kg), Safety Bond |

Notes on some fields:

- **Voltage** is the mains voltage the light is made for: one voltage (`230`), a range (`100-240`)
  or a choice (`120/240`). A GDTF fixture that gives it fills it in, and a single voltage goes to
  and from Vectorworks files, which have no room for a range. The [Power Planner](power-planner.md)
  warns when a light is on a distributor that doesn't give that voltage. Left empty, the
  library's figure is used where it has one; otherwise nothing is checked.
- **Shutter Top, Bottom, Left** and **Right** are the framing shutter cuts, named as seen
  from the light. Each has how deep the blade is in (0 to 100 percent) and how far it is
  turned (-45 to 45 degrees). Typed as one value, as in a schedule or Find and Modify,
  write `40% 10°` or just `40`. Object Info offers them for ellipsoidals and for fixture
  types with a framing module. A type that doesn't say, such as one with no channel list,
  gets them when it is drawn as a moving spot or followspot. A unit with cuts entered
  always shows them.

  The cuts shape the beam everywhere it is drawn: the outlines and light levels in plan,
  the beams in 3D, Lit views and Render Image. A blade at 50% reaches the middle of the
  beam, and a positive angle turns it anticlockwise as seen from the light. **Top** is the
  top of the beam as you stand behind the light. When a console moves a head, its blades
  turn with the head. A console can also move the blades themselves (below).
- **Edge Softness** (0 to 100 percent) is how soft the beam is focused, for a unit focused
  off the gate or with diffusion in. At 0, or empty, it is sharp. It softens the blades and
  the gobo in pools on floors and walls and in haze, the blades in light levels, and both in
  Render Image (whose haze shows the blades, not the gobo). A console's frost and focus
  channels soften them too ([Focus and frost](showcase.md#focus-and-frost)), and the softest
  applies.
- **Dimmer Law** is Linear, Square Law, S Curve or Non-Dim. It is a record only. Views and
  light levels use the curve of the dimmer the unit is patched to (see [Power planning](power-planner.md)).
- **Focus Notes** say what to do with this unit at focus. The Focus Chart prints them
  after the focus point's notes, and lists shutter cuts in a **Shutters** column.
- A field left empty is not set, and nothing is printed for it.
- **Hanger** is the clamp or hanger the unit hangs by: choose a generic kind from its
  menu or type your own. **Hanger Weight (kg)** is what one weighs, and an empty **Hanger
  Quantity** means one once either is filled in. VectorCraft holds no weights for hardware:
  only a weight you enter is added to the device's total in rigging weights and load
  reports. **Safety Bond** is Yes, No or not set. Select several devices to set them
  together. The [Accessory Summary](paperwork.md) counts the hangers and safety bonds.
- **Address** takes `1.101` (universe 1, address 101) or just an address. **Universe**
  and **DMX Address** are the same data split in two. See [DMX patch](dmx-patch.md).
- **Color**: type a gel name. For a type whose GDTF has a colour wheel, **Wheel** picks
  one of its slots instead.
- **Gobo 1** and **Gobo 2**: type a name, or **Image** picks one of the type's gobo wheel
  slots, a picture already loaded, or **Load Image/SVG…** to load a PNG, JPEG or SVG
  (white passes light, black blocks it).
- **Focus**: a menu of the drawing's focus points. See [Focus](focus.md).
- **Pan** and **Tilt** aim a device that has no focus point: pan turns from the
  device's front, tilt rises from straight down (0° is down, 90° is level). With a focus
  point they read "Aimed at its focus point".
- **Throw Distance** (shown under Tilt) is the distance from the lens, and says what it
  was measured to: the focus, or along the pan and tilt the floor or a stage deck in the
  way. Walls and scenery are not counted. A beam that never lands (level or upward) has
  no throw. With several devices selected it gives the range, and how many never land.
- **Level (%)** is the dimmer level used in photometric estimates. See
  [Photometrics](photometrics.md).

A value that a numeric field can't take (for example letters in DMX Address) is refused
and the status bar says so.

### Organise device fields

Choose **Edit…** beside **Parameters** in Object Info, or open **Production ▸
File ▸ Document Settings ▸ Production Preferences… ▸ Lighting Device Parameters**.

1. Select **All Fields** and click **New Layout**. Give it a name, such as
   *Electrician*. Use **Duplicate** to start from an existing layout.
2. Choose **Add Group** and name it *Control*. Use **Move to…** beside Channel,
   Universe and DMX Address to put those fields in Control.
3. Use the arrows to move Control above General and put the fields in order.
   Clear **Show** for fields or groups you want to hide.
4. Switch layouts in Object Info. The choice applies to lighting devices in
   this drawing. Choose **All Fields** to restore the original list.

Removing a group moves its fields to the first remaining group. Deleting a
layout removes only its display settings. Hidden values remain available to
schedules, CSV and Lightwright. You can undo layout changes.

### Add custom lighting parameters

In **Production Preferences ▸ Lighting Device Parameters**, choose **New Parameter
Group…**. Name the group *Rental*, add a *Daily rate* number and a *Returned*
Boolean, and set their defaults. Text, integer, dimension, pop-up and date fields
are also available. You can also edit an existing record format and select
**Show on all lighting devices**.

The group appears in Object Info for existing and new devices. Select one or
more devices to set their values. In a named layout, clear a field's checkbox
under **Custom parameters** to hide it. **Edit…** lets you rename a field without
losing its values. Clearing **Show on all lighting devices** keeps the attached
records on the Data tab and stops attaching the group to new devices.

Use a record report for *Rental*, a worksheet reference such as `='Rental'.'Daily rate'`
or a data tag such as `#Rental.Daily rate#`. Device CSV uses `Rental.Daily rate`
as the column name and stores dimensions in millimetres. MVR carries the definitions
and values in VectorCraft metadata. For Lightwright, [map a custom parameter to
an unused User field](paperwork.md#map-custom-parameters).

### Share a layout between drawings

1. In **Production Preferences ▸ Lighting Device Parameters**, select a named
   layout and choose **Export Layout…**. To start from **All Fields**, choose
   **New Layout** first.
2. In the other drawing, choose **Import Layout…** and open the `.vclayout`
   file. The imported layout becomes active. If *Crew* already exists, the
   new layout is called *Crew 2*.

The file includes field order, headings, visibility and all custom lighting
parameter definitions, including defaults and hidden fields. Individual device
values stay in their drawing. New groups attach to existing and future devices.

VectorCraft matches custom groups by name and fields by current or previous
name. Compatible fields keep the receiving drawing’s names and values. If a
group name belongs to an ordinary record format, names are ambiguous, or field
types, choices, defaults or number formats differ, the status bar identifies
the conflict and import leaves the drawing unchanged. Resolve the conflict in
**Edit…** or rename the group before trying again. **Undo** removes the entire
import in one step.

### Edit several devices at once

Select several devices. Object Info shows "*n* lighting devices — edits apply to all",
using the same layout. If any selected device derives a value, the field is
read-only for the selection. A field shows its value when the selected devices agree
and is blank when they differ. Type a value and press Return to give it to all of them
(one undo step). The **Instrument Schedule** is another way to edit many devices: see
[Paperwork](paperwork.md).

## Effect lights that turn

Some bundled effect lights have parts that move apart from the rest: the two bars of a
spider, the drum of a derby, a dome, the mirror bars of the IVL Carré and the small heads
of a party bar. Each such part has its own row in Object Info. The angle is measured from
the pose the unit is drawn in; a part that goes right round takes any angle. Use it to set
up a still picture, or for a unit that runs on its own programs.

Where the fixture's DMX mode has channels for a part, live DMX and recorded DMX move it
instead. Tilt and pan channels set the angle. A rotation channel turns the part at a speed
that follows the channel. In a recording it is timed by the recording, so scrubbing shows the
same angle every time, and a part keeps its place when the console changes its speed, as a
rotating gobo does. No maker gives a speed, so half a turn a second at full is an estimate.

Beams, haze, light levels and rendered images follow the part. The plan symbol shows the
unit as drawn. The Carré's mirrors move, but the preview does not bounce its laser off
them.

## Shutters a console drives

A profile whose DMX mode has blade channels takes its framing from the console. This
happens wherever the console lights the drawing: live Art-Net or sACN in Lit (Live Preview)
and the Visualiser, and DMX recordings played back.

- While the console drives the unit, its blades replace the **Shutter** fields. A channel at
  0 leaves that blade out, so a console that hasn't touched the blades shows an open beam.
- When the console isn't driving the unit, the typed fields apply again. Nothing is written
  to the drawing.
- A mode without blade channels keeps the typed fields all the time.
- Many library profiles come with their blade channels, among them Robe ESPRITE, FORTE,
  T1 Profile and BMFL; Martin ERA, MAC Encore Performance, MAC Viper, MAC Ultra
  Performance and MAC 2000 Performance II; Ayrton Diablo, Domino, Eurus, Ghibli, Huracán,
  Khamsin, Levante, Perseo and Rivale; Chauvet Maverick Force, Force S, Storm 2 and MK3
  Profile CX; and the GLP impression S500 Profile. Pick the mode the light is set to. Where
  a maker doesn't say which way a blade or the frame turns, check it against the real light.

The channels come from the library profile or the fixture's GDTF: **Blade1** to **Blade4** are the top, right,
bottom and left blade, as seen from the light. In the channel list they read **Blade top,
end A** and so on, and **Frame rotation** turns all four blades together. The gobo stays
where it is. A GDTF can also give a second, soft-edged blade on a side (**BladeSoft1A** and
the like); whichever of the two reaches further in is drawn, a soft one with a soft edge.

A mode drives each blade in one of two ways:

- **Two ends** (A and B). Each moves one end of the edge, so unequal values turn the blade.
  GDTF doesn't say which end is A; VectorCraft takes the first one met going clockwise
  round the beam as seen from the light (the left end of the top blade).
- **Insertion and angle** (A and angle). A is how far in the blade is, and the angle turns
  it about its middle, up to 45° either way.

Positive angles and frame rotation turn anticlockwise as seen from the light. If the file
gives no range, angles run from -45° to 45°. If your fixture moves the other way or from
the other end, check its DMX chart. A library profile with no blade channels needs the
maker's GDTF. A fixture type imported before blade channels were read
has to be imported again.

## Floor mounting

A lighting device is **Hung** by default. Set **Mounting** to **Floor** in Object Info (or pick Floor in the Lighting Device tool's mode bar before placing) for a unit that stands on the floor, a deck or a stand: its base sits on the layer's elevation plus the device's **Z** (0 on the floor; set **On Surface** and it also stands on the top of the deck, platform, ramp, stair or site model under it, with Z the height above that. The Lighting Device tool sets On Surface for floor units), the yoke rises above it and the head sits on top, with the beam pointing straight up at rest. Pan and tilt, focus points, beams, shadows, the Visualiser, Lit view and Render Image all follow. **Tilt** for a floor unit without a focus point is measured from straight up.

A conventional unit stands on a base plate and post instead of a clamp, a panel or blinder on one plate with a stirrup saddle, a long bar or batten on a wide plate at each end; a moving head stands on its own case; an imported model or linear bar with no base of its own is given generic plates. In plan a dashed outline shows the base for the family (a round plate, a plate at each end, or the rounded case). A focus point is hit exactly, hung or on the floor: the aim is solved through the lens, not the body's middle. A floor device is taken off any hanging position, adds nothing to a hoist or rig load, and is listed as **Floor** in the Position column (a "(Floor)" row in the channel map). In MVR it is written turned over and comes back as a floor unit. Changing Mounting is one undo step. Older drawings open with every device hung.

## Stands

A small unit can carry its own stand. Choose **Stand** in Object Info: **Straight Mic Stand**, **Boom Mic Stand** (with
**Boom Length** and **Boom Angle**; the pole stands behind the unit), **Light Tripod**, **Tube Tripod** (tubes),
**Floor Base**, or **BrickBase** (PixelBrick). Only the stands that suit the unit are offered: nothing for a moving head,
a laser or a heavy unit, and no BrickBase for anything but a PixelBrick. A bulb gets a holder on top of its stand.

A unit on a stand is a floor unit whose **Stand Height** (the same as its **Z**) is its trim: the stand runs from there
down to the floor, or the deck or platform under it. Moving, turning, copying and undoing the unit take the stand with it.
The stand is drawn in plan and in 3D, throws shadows, adds its weight to the unit, and is listed under the Accessory
Summary report. Hanging the unit or fixing it to a wall takes the stand away.

**Plan View** chooses what the plan shows. **Symbol** is the usual one. **From Above**, **From Below**, **Front**, **Rear**,
**Left Side** and **Right Side** draw the light's real body from that side, aimed level; use them for lights on booms,
ladders and vertical trusses. **As Focused** draws it from above, panned and tilted as it is. Only the drawing changes.

A tube also has **Tube**: **Horizontal** (as it hangs), **Upright** (on end, its light toward its front) or **Leaning**
(tipped back by **Lean** degrees). An upright or leaning tube keeps its pose: its tilt is not used, and pan and Rotation
turn it. In plan it is a small circle with a tick toward its front.

With several units selected, **Stand** and **Tube** in Object Info set all of them in one step (those a stand does not
suit are left as they are).

The sizes and weights of the generic stands are estimates; the Tube Tripod and BrickBase weights are Astera's. A bulb
stands in a holder, and a tube on a mic or light stand in a tube holder. An AX3 and a PixelBrick on its BrickBracket
screw straight onto a mic stand by their bracket's thread.

An MVR export carries each stand as a model of its own, so other programs see it; reading the file back in VectorCraft
gives the light its stand again, without a second copy. A GDTF file describes a fixture type, not one unit, so it holds
no stand.

### Domes, snoots and barn doors

These are accessories too, offered only for the unit they fit, and they change the light in views, renders and light
levels:

- **AX Diffuser Dome 15 cm** and **25 cm** (AX5, and AX3 with its adapter disk) and **BrickDome** (PixelBrick) spread
  the light every way.
- **AX5 Snoot**, **LunaSnoot** and **SolaSnoot** narrow it.
- **8-Leaf Barndoor** (PlutoFresnel, LeoFresnel, QuikSpot) gives the unit the four blade fields, which set its big
  leaves; the beam is cut with soft edges once a leaf is in.

How much a dome or snoot takes and how far a snoot narrows are estimates: the maker states no figures. Their weights
are estimates too.

## Wall mounting

Set **Mounting** to **Wall** (Object Info, or Wall in the Lighting Device tool's mode bar) for a unit fixed to a wall. The wall is the plane **behind** the unit: its back faces the wall along its plan rotation, half the body's depth behind the position the plan symbol is drawn at (so a long followspot stands wholly in front of it), and the beam leaves the wall at rest, level toward the unit's front. **Z** is the mounting height above the layer's elevation (a unit changed to Wall from the floor or a position goes to 2.4 m). A pixel tube is held by a pair of tube clips near its ends (a small plate, a short post and a band round the tube). A conventional unit or bar hangs on a wall bracket (a plate with screws, an arm and a gusset; a bracket at each end of a long bar, one saddle under a panel); a moving head or imported model sits base to wall on a plate behind its base, the yoke pointing out, and its head clears the wall through the whole pan and tilt range. **Tilt** without a focus point is measured down from level, **Pan** turns it along the wall; a focus point is hit within a few millimetres. The unit number sits once on the body (on a thin tube or bar, centred on the bar itself) with a tight gap cut in the lines beneath it, as for a hung or floor unit. A fixture imported from an MVR whose file names no body style is drawn as the body its GDTF suggests (a long thin one as a bar or tube, a mover with pan and tilt as a moving head, by beam type for the rest), so a wall bar or panel arrives as a bar or panel. In plan the wall is a heavy line behind the unit, and the unit is drawn as its laid-back body seen from above (the outline of each solid, bracket and plate included, cut to what the print shows at 1:100), not as its hung top view. Its labels keep off the wall line and the bracket: those anchored at the back stand beside the bracket, the others are moved out in front of it, and labels that would meet are stacked toward the front. A wall unit is taken off any hanging position, adds nothing to a hoist or rig load, and is listed as **Wall** in the Position column (a "(Wall)" row in the channel map). In MVR it is written laid back against its wall with the origin on the wall and comes back a wall unit. Older drawings open with every device hung.

## Accessories

Add top hats, half hats, barn doors, irises, gobo rotators and colour scrollers to a
device:

- with the **Lighting Accessory** tool, pick the kind and click the device (see
  [Lighting tools](tools-lighting.md#lighting-accessory));
- click **+** beside **Accessories** in Object Info and pick one (its typical weight is
  shown), or
- type names into the Accessories field, separated by commas (`Top Hat, Scroller`).

Astera's domes, snoots and barn door are listed only for the units they fit (see [Stands](#stands)).

Known accessories are drawn on the device in plan, add their weight to the rigging
loads, and are counted (with weight and DMX channels) in the Accessory Summary report.
Other names are kept and counted but not drawn.

Once a device has accessories, Object Info shows **Accessory Data**: each accessory's
own channel, colour and address. An accessory with a channel or address lists as its
own line in channel and dimmer hookups and is checked for patch overlaps. With the
device selected each accessory has a diamond handle: drag it to move the accessory
apart from the device. **⟲** in Accessory Data puts it back.

## Multi-cell units

LED battens, strip lights, pixel bars, cyc lights and multi-circuit borders are one
device with several **cells**, each with its own channel, dimmer, circuit, colour and
address.

1. Select the device and set **Cells** in Object Info to the number of cells.
2. Set the **Footprint** of each cell.
3. Fill in the device's own Channel, Circuit Number and Address, choose how the cells of a
   unit on 12 are numbered (**12, 13, 14…**, **12.1, 12.2…** or **12A, 12B…**), then click
   **Number Cells**: channels and circuits follow that, and addresses follow on from
   the unit's, one footprint apart. Cells that exceed a universe’s usable slots
   start at address 1 of the next universe with room. If there is no room for
   the entire run, the existing cell numbers and patch stay in place.
4. Change any cell in the table (Chan, Dim, Circ, Colour, Addr) by hand if needed.

Cells divide the drawn body. In hookups they list as their own lines (unit 3.1, 3.2…),
and they are checked for patch overlaps. A GDTF type whose DMX mode has several beam
emitters gives its devices that many cells automatically, left to right; changing to a
mode without them clears the cells.

With **Fill devices with their colour** on in Production Preferences, each cell fills its
part of the body with its own gel colour. A unit drawn from a symbol has the symbol's
largest closed outline divided and filled; a body drawn solid black stays black. A unit on
a wall shows its cells on the front of its body. On a pixel wash or a matrix panel from a
GDTF file, each cell fills the part round its own lenses. Lines between cells that would
run together at the layer's scale are left out.

## Replace, convert and tidy

- **Production ▸ Lighting ▸ Replace Lighting Device…** (⌥⇧⌘R): makes the selected devices
  another type. Choose the type and mode (or outline and symbol) in the dialog. Unit
  numbers, channels, patch, circuits, position and focus stay; tick **Colour**,
  **Gobos**, **Purpose** and **Accessories** to keep those too.
- **Production ▸ Lighting ▸ Convert to Lighting Device**: each selected symbol becomes a
  device drawn by that symbol, hung on a position in reach. Record fields named like
  device fields (Channel, Unit Number and so on) fill the device's data. If you select
  loose drawing instead of symbols, it becomes one device drawn by a new symbol (the
  symbol goes in the Resource Manager).
- **Production ▸ Lighting ▸ Lighting Symbol Maintenance…**: a window listing each type of
  device in the drawing, how many there are, the symbols they draw with and what they
  disagree on (symbol, weight, wattage, DMX footprint). **Make Consistent** brings every
  device of that type into line with the most common value (a blank never wins over a
  set value).
  A drawing keeps the fixture symbols it was saved with. If the library now has a modelled
  body for some of them, **Redraw Symbols** draws those from the body, seen from above.
  Symbols you edited, or that an earlier version drew differently, are counted apart under
  **Redraw Edited Symbols**, which replaces your changes. Either is one undo step.
- **Production ▸ Lighting ▸ Attach Selected Devices and Hoists to Positions** hangs
  selected loose devices on the position in reach.

![Lighting Symbol Maintenance](../images/lighting-devices-maintenance.png)

### Select devices

From **Production ▸ Lighting** (all but the first are also in the **Lighting Device**
submenu of a device's right-click menu):

- **Select All Lighting Devices**
- **Select Lighting Devices of This Type**, **on This Position** or **with This Focus**:
  every device that shares that with a selected one.
- **Turn Lighting Devices On/Off**: switches the selected devices off, or on again if
  they are all off.

### Locate Symbol and Edit

Right-click a device ▸ **Lighting Device** (or **Production ▸ Lighting**):

- **Locate Symbol** opens the Resource Manager at the device's fixture type, or for a
  Generic device drawn by a symbol, at that symbol.
- **Edit Fixture Type…** opens the type's editor in the Resource Manager; **Edit Symbol**
  opens the symbol on the canvas.

With several devices selected they need to share one type or symbol. Both items are
greyed, with the reason shown when you point at them, for devices that differ and for a
Generic device with a built-in outline.

### Create Labels…

**Production ▸ Lighting ▸ Create Labels…** puts a plain text object under each selected
object, showing its Name, Object type, Class or Layer, or a device's Channel, Unit
Number, Position, Purpose, Color or Address. Set the text height in printed millimetres.
These labels are ordinary text and don't update. For labels that follow the data, use a
label legend.

## Edit GDTF data

For a device whose type came from GDTF (or that VectorCraft made), **Edit GDTF Data…** in
Object Info opens the type in an editor:

- **Fixture Type**: Name, ShortName, LongName, Manufacturer, Description.
- **Physical**: weight, power, beam and field angles, luminous flux, colour temperature.
- **DMX Modes**: pick a mode, **Duplicate** or **Delete** it, rename it, edit each
  channel's offsets, remove channels or add one (attribute, 16-bit).
- **Wheels**: slot names and colours.

Errors are listed as you edit, and **Save** stays off until there are none. Saving asks
whether to update the type and every device of it; it is one undo step. This is a local
edit: GDTF Share isn't changed.

## Symbols and 3D bodies

In plan a device draws with its symbol, its GDTF plan view (from the file's top view
SVG, else an outline sized from its model) or its built-in outline. Labels keep clear of
the symbol.

In 3D views a device hangs under its position and aims at its focus point (or along its
pan and tilt):

- A GDTF type shows the body the file describes, with moving heads panning and tilting
  to their focus.
- A device drawn from a hybrid symbol with 3D uses the symbol's 3D part. Parts marked
  base, yoke, body or light emitter (by a `Parts` record or by name) move apart as
  Spotlight's do.
- Any other device gets a body drawn from its outline and size: an ellipsoidal, fresnel,
  PAR can, LED wash, flood, followspot or moving head.

In a 3D view, **View ▸ Show ▸ Show Light Beams** draws beams sized from each type's beam angle. See
[3D](3d.md) and [Rendering](rendering.md).

![Devices in a shaded 3D view with beams](../images/lighting-devices-3d.png)

## Inventory and Equipment List

**Production ▸ Lighting Reports ▸ Inventory and Equipment List…** counts everything the
drawing uses (devices by type, accessories, truss, hoists, rigging points, cables and
more) against what you own. Type how many you own in **Owned**; **Short** shows in red
what you need to hire in. **Copy as CSV** copies the list. For other reports see
[Paperwork](paperwork.md).

## Limits

- Devices have about 50 data fields; Vectorworks keeps more (template and others). Record
  formats can stand in for missing ones. See [Records](records.md).
- Cells are drawn side by side along the body, even on a unit whose lenses are in a grid or
  a ring, unless its type comes from a GDTF file that says where each lens is.
- The Lighting Device tool has no hanging-hardware option, no pick-radius setting and
  no automatic-numbering toggle of its own (use Production Preferences).
- The fixture library's types draw from the eight built-in outlines unless they come
  from GDTF.

## See also

[Lighting design overview](lighting.md) · [Hanging positions](hanging-positions.md) ·
[Focus](focus.md) · [Numbering](numbering.md) · [DMX patch](dmx-patch.md) ·
[Label legends](label-legends.md) · [Lighting tools](tools-lighting.md) ·
[GDTF and MVR](gdtf-mvr.md)
