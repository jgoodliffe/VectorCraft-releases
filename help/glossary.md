# Glossary

[← Guide](README.md)

Short definitions of the lighting, rigging, video and drawing terms used in this manual,
with the page that explains each in full. If you know a term from another program but
cannot find it here, try [Where is…?](where-is.md).

## Drawing and organisation

| Term | Meaning |
|---|---|
| **Class** | A label on an object that sets its default look and lets you show or hide it as a group (for example "Lighting-Instruments"). See [Layers and classes](layers-classes.md). |
| **Data bar** | The small box beside the pointer where you type exact lengths and angles while drawing. See [The data bar](data-bar.md). |
| **Data tag** | A label tied to an object that shows its data (a channel, a name) and follows it. See [Data tags](data-tags.md). |
| **Data visualization** | Colouring or highlighting objects by their data, such as a colour per Purpose. See [Data Visualization](data-visualization.md). |
| **Design layer** | A layer that holds the model (the stage, the rig). Drawn at a scale. See [Layers and classes](layers-classes.md). |
| **Object Info** | The palette that shows and changes the selected object's settings. See [Palettes](palettes.md). |
| **Plug-in object** | An object such as a lighting device or a truss, with its own settings, rather than plain geometry. |
| **Record** | A set of named fields you attach to objects to carry your own data. See [Records](records.md). |
| **Resource** | A reusable item stored in the drawing or a library: a symbol, a fixture type, a text style, a record format. See [The Resource Manager](resource-manager.md). |
| **Saved view** | A named zoom, layer and class setup you can return to. See [Saved views](saved-views.md). |
| **Sheet layer** | A layer that stands for a printed page. It holds viewports, a title block and notes. See [Sheet layers, printing and PDF](sheets.md). |
| **Symbol** | A drawing stored once and placed many times; edit the definition and every copy changes. See [Symbols](symbols.md). |
| **Title block** | The border and details (project, designer, sheet number, date) on a sheet. See [Title blocks](title-blocks.md). |
| **Viewport** | A window on a sheet layer that shows a design layer at a chosen scale, view and render style. See [Viewports](viewports.md). |
| **Working plane** | A flat plane in 3D that you draw on. See [Working planes](working-planes.md). |
| **Worksheet** | A spreadsheet that reads live data from objects in the drawing. See [Worksheets](worksheets.md). |

## Lighting

| Term | Meaning |
|---|---|
| **Accessory** | Something added to a fixture: barn doors, a gobo holder, an iris, a top hat. A device lists its accessories. See [Lighting devices](lighting-devices.md). |
| **Address (DMX address)** | The first of the DMX slots a fixture reads, from 1 to 512, within a universe. Written `universe.address`, as in `1.101`. See [DMX patch](dmx-patch.md). |
| **Art-Net** | A network protocol that carries DMX over Ethernet. See [Live DMX](live-dmx.md). |
| **Beam angle and field angle** | How wide a fixture's light cone is, measured to half and to a tenth of its peak. See [Photometrics](photometrics.md). |
| **Channel** | The number a console uses to control a fixture, or a dimmer, in a patch. Not the same as a DMX address. See [Numbering](numbering.md). |
| **Circuit** | A numbered mains outlet on a distributor, bar or dimmer rack that a device is plugged into. See [Cables and power](cables-power.md). |
| **Colour (gel)** | The filter in front of a lamp, by name or number. See [Lighting devices](lighting-devices.md). |
| **Colour wheel** | A wheel of colours inside a moving or LED fixture, read from its GDTF. |
| **Console** | The lighting desk that controls the rig, such as an ETC Eos or grandMA3. See [Consoles and exchange](consoles.md). |
| **Cue** | A stored lighting look, or a numbered step in a show that fires one. VectorCraft keeps cues for previewing; see [Cue stack and timecode](cue-stack.md). |
| **Dimmer** | A device that sets how much power a conventional lamp gets. The Dimmer field in Object Info names the dimmer a device uses. See [Cables and power](cables-power.md). |
| **DMX512 (DMX)** | The control signal for lighting: 512 slots per universe, each a level from 0 to 255. See [DMX patch](dmx-patch.md). |
| **DMX footprint** | How many slots a fixture takes in its current mode. See [DMX patch](dmx-patch.md). |
| **DMX mode** | A fixture's choice of channel layout, for example Standard (16 channels) or Extended (24). Set from the fixture type's GDTF. |
| **Ellipsoidal** | A profile spotlight with a shutter-and-lens barrel; also called a profile or Leko. |
| **Focus** | Where a fixture is aimed, or the act of aiming it. See [Focus points](focus.md). |
| **Focus point** | A marker in the plan that devices aim at. See [Focus points](focus.md). |
| **Followspot** | A manually steered spotlight that follows a performer. A Generic outline in [Lighting devices](lighting-devices.md). |
| **Fresnel** | A soft-edged spotlight with a stepped lens. |
| **GDTF** | General Device Type Format: a file describing one fixture type, with its modes, gobos, colours and 3D model. See [GDTF and MVR](gdtf-mvr.md). |
| **Gobo** | A metal or glass pattern that shapes the beam. A device lists Gobo 1 and Gobo 2. See [Lighting devices](lighting-devices.md) and [Live Preview](showcase.md#gobos). |
| **Hookup** | A table of channel, dimmer, circuit and address for each device, used to wire and patch the rig. See [Paperwork](paperwork.md). |
| **Instrument schedule** | A table of every device with its position, unit, channel, type and colour. See [Paperwork](paperwork.md). |
| **IES and EULUMDAT** | File formats for a luminaire's measured light output. See [Photometrics](photometrics.md). |
| **Inst Type** | A device's type name as it appears in paperwork, for example "Source Four 26°". |
| **Light plot** | The scale plan that shows where every light hangs and what it is for. See [Lighting design overview](lighting.md). |
| **Lightwright** | A paperwork program for lighting. VectorCraft exchanges data with it as XML. See [Paperwork](paperwork.md). |
| **Magic sheet** | A simple plan of the stage with each device's channel marked on it, for the programmer. See [Paperwork](paperwork.md). |
| **Moving light** | A fixture with motorised pan and tilt (and often colour, gobo and focus). |
| **MVR** | My Virtual Rig: a file that carries a rig (positions, fixtures, patch, models) between programs. See [GDTF and MVR](gdtf-mvr.md). |
| **MVR-xchange** | A way to share MVR files with other programs over the network. See [GDTF and MVR](gdtf-mvr.md#mvr-xchange). |
| **Pan and tilt** | The two rotations of a moving light: pan turns it about a vertical axis, tilt nods it. |
| **Patch** | The list that connects each device to a universe and address (and often a channel). See [DMX patch](dmx-patch.md). |
| **Previs** | Previewing a lit show before it is built. See [The Visualiser](visualiser.md) and [Live Preview](showcase.md). |
| **Purpose** | A free-text field saying what a light is for, such as "Front wash". |
| **sACN (E1.31)** | A network protocol that carries DMX over Ethernet, with a priority for each source. See [Live DMX](live-dmx.md). |
| **System** | A named group of universes, such as the output of one console. See [DMX patch](dmx-patch.md). |
| **Universe** | One DMX line of 512 slots. A big rig uses many. See [DMX patch](dmx-patch.md). |
| **Unit number** | A device's number along its hanging position, counted from one end. See [Numbering](numbering.md). |
| **Wash** | A fixture that lights a wide area softly, as opposed to a spot. |

## Rigging and structure

| Term | Meaning |
|---|---|
| **Batten** | A pipe that hangs from a fly-system line set. See [Truss, rigging and hoists](rigging.md). |
| **Bridle** | Two or more slings from separate points that share a load and meet at one hook. See [Truss, rigging and hoists](rigging.md#bridles). |
| **Chain hoist (motor)** | A powered hoist that lifts a truss on a chain. In the drawing, a **Hoist** object. See [Truss, rigging and hoists](rigging.md). |
| **Dead-hang** | A load hung on a fixed length of steel or chain, with no motor. See [Truss, rigging and hoists](rigging.md#dead-hangs). |
| **Electric** | A hanging position for lights, such as "1st Electric". |
| **Fly system** | The counterweighted line sets over a stage. See [Truss, rigging and hoists](rigging.md#linesets-fly-system). |
| **Hanging position** | Any pipe, truss or boom that lights hang on. See [Hanging positions](hanging-positions.md). |
| **Lineset** | One counterweighted line in a fly system, with its batten. See [Truss, rigging and hoists](rigging.md#linesets-fly-system). |
| **Load** | Weight a position carries, in kilograms: lights, a banner, a cable pick. See [Truss, rigging and hoists](rigging.md#add-loads). |
| **Plaster line** | The line along the back of the proscenium arch; stage distances are measured from it. |
| **Proscenium** | The arch between stage and audience. |
| **Rated load (capacity)** | What a hoist or point is rated to carry. The reports flag a load over it. |
| **Rigging point** | A fixed point in the building's structure that loads hang from. See [Truss, rigging and hoists](rigging.md#place-rigging-points). |
| **Trim height** | How high a position hangs above the stage floor. See [Hanging positions](hanging-positions.md). |
| **Truss** | A lattice beam (a box or triangle of tubes) that carries lights and loads. See [Truss, rigging and hoists](rigging.md#draw-truss). |
| **Utilisation** | A load as a share of its rating. 100 per cent is full. |

## Staging and event

| Term | Meaning |
|---|---|
| **Border** | A short curtain that hides the lights above the stage. See [Soft goods](soft-goods.md). |
| **Cyc (cyclorama)** | A smooth backdrop lit for colour. See [Soft goods](soft-goods.md). |
| **House left, house right** | Left and right as the audience sees the stage. Stage left is the reverse. |
| **Leg** | A tall curtain at the side of the stage that masks the wings. See [Soft goods](soft-goods.md). |
| **Listening plane** | A flat area where sound levels are worked out. See [Loudspeakers](loudspeakers.md). |
| **Soft goods** | Drapes: legs, borders, travellers, a cyc. See [Soft goods](soft-goods.md). |
| **Stage deck** | A platform made of units. See [Stage decks](stage-decks.md). |
| **Traveller** | A curtain that opens and closes sideways on a track. |

## Power, cable and network

| Term | Meaning |
|---|---|
| **Cable run (cable)** | A drawn cable of a type, length and route. See [Cables and power](cables-power.md). |
| **CEE (IEC 60309)** | The blue and red industrial plug family. Distributor outputs name their connector. See [Cables and power](cables-power.md). |
| **Distributor** | A power box that feeds many circuits from one supply. See [Cables and power](cables-power.md). |
| **Feeder** | The cable that brings power to a distributor. |
| **Inrush** | The short peak of current when lamps or power supplies switch on. See [Cables and power](cables-power.md#inrush-at-switch-on). |
| **Multicore** | One cable that carries several circuits. See [Cables and power](cables-power.md). |
| **Phase** | One of the three supplies in a three-phase system. The Power Report balances load across them. |
| **Voltage drop** | Voltage lost along a cable. All values are planning figures; see [Cables and power](cables-power.md). |

## Audio, video and LED

| Term | Meaning |
|---|---|
| **Data run** | The chain of cable that carries an LED wall's signal from tile to tile. See [LED walls](led-walls.md#data-runs). |
| **ILDA** | The file format for laser shows. See [Lasers](lasers.md). |
| **Line array** | Loudspeakers hung in a column and angled to cover the audience. See [Loudspeakers](loudspeakers.md). |
| **LED wall** | A video screen built from LED tiles. See [LED walls](led-walls.md). |
| **LTC and MTC** | Two kinds of timecode: linear (an audio signal) and MIDI. See [Cue stack and timecode](cue-stack.md). |
| **NDI** | A way of sending video over a network. See [Video and media](media-video.md#ndi). |
| **Pixel map** | A picture of an LED wall that shows which pixel is on which tile and port. See [LED walls](led-walls.md#the-pixel-map). |
| **Pixel pitch** | The distance between LED pixels, in millimetres. See [Video screens and projectors](video.md). |
| **Splay** | The angle between neighbouring boxes in a line array. See [Loudspeakers](loudspeakers.md). |
| **Throw** | The distance from a projector or a fixture to its surface. |
| **Timecode** | A running clock that a show's cues follow. See [Cue stack and timecode](cue-stack.md). |

## Visualising

| Term | Meaning |
|---|---|
| **Haze** | A fine fog that makes beams visible. The Visualiser simulates it. See [The Visualiser](visualiser.md#haze-atmosphere-and-exposure). |
| **Lit view (Live Preview)** | A render style where each device lights the model with its own beam and colour. See [Live Preview](showcase.md). |
| **Render style** | How a 3D view is drawn: Wireframe, Hidden Line, Shaded, Lit and so on. See [3D views](3d.md). |
| **Shot** | A saved Visualiser camera position. See [The Visualiser](visualiser.md#saved-shots). |
| **Visualiser** | The rehearsal workspace: the rig lit with haze, cues and live DMX. See [The Visualiser](visualiser.md). |
| **Walkthrough** | A camera that moves along a path through the model. See [Cameras, walkthroughs and recipes](walkthroughs.md). |
