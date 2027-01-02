# Audio/Video tools

[← Guide](README.md)

The **Audio/Video** tool set places video screens, projectors, LED walls and video cameras, loudspeakers and line arrays, microphones and stage boxes, and listening planes that map sound level over the audience. Open it from the set switcher at the bottom of the **Tool Sets** palette. The workflows are in [Video](video.md) and [Loudspeakers](loudspeakers.md).

None of these tools has a default key; give them one in the Workspace Editor (see [Workspaces](workspaces.md)). `U` `I` `O` `P` `[` `]` step the Tool bar's mode groups; the button at the right of the Tool bar opens the tool's preferences. These tools work in Top/Plan.

## Video Screen

![Video Screen Tool Preferences](../images/tools-audio-video-screen-prefs.png)

Draws a screen, LED wall or monitor, or a projector on its own.

| Group | Mode |
|---|---|
| 1 | Projector only (on/off): place a projector on its own |

**Screen:** pick the kind in the mode group on the Tool bar (`I` steps it; `U` is Projector only): **Front Projection Screen**, **Rear Projection Screen**, **LED Wall** or **Monitor** (picking one sets its usual bottom height). Click one edge of the image, then the other edge. The audience is on the right as you draw.

**Projector only:** click the projector's lens, then where it throws its image.

Preferences:

| Field | Sets |
|---|---|
| Aspect | 16:9, 16:10, 4:3, 2.39:1 or 1:1 |
| Bottom (screens) | Height of the bottom of the image |
| Throw ratio (projection screens and Projector only) | Throw distance ÷ image width, 0.2–10 |

See [Video](video.md).

## LED Wall

Builds a wall of whole LED tiles, flat or curved. In Top/Plan, click both ends of its front, or its middle and then towards the audience.

![Flat and curved LED walls](../images/new-led-wall.png)

| Group | Modes |
|---|---|
| 1 Size | End to End · Number of Tiles |
| 2 Shape | Flat Wall · Curved Wall |

Preferences: **Tile**, **Tiles across** (in Number of Tiles), **Tiles high**, **Turn per column** (for a curved wall), **Bottom** and **Ballast outriggers**.

**End to End** starts at your first click and uses the whole number of tiles nearest to the length you draw. The audience is on your right as you draw. **Number of Tiles** centres the wall on the first click and faces it towards the second.

**Turn per column** is the angle between one column and the next. A positive angle bows the wall toward the audience, and a negative one wraps it round them. The tiles keep their real width round the curve. The whole wall can turn just short of half a circle.

**Fit to Size…** finds the nearest wall of whole tiles to a size, a resolution or a shape: see [LED walls](led-walls.md#fit-a-wall-to-a-size).

In Object Info, change **Tiles Across**, **Tiles High** and **Turn per Column** to resize the wall about its middle. Cutouts, data runs and power are in [LED walls](led-walls.md).

## Projector

Places a projector on its own. Click where the lens is, then where it throws its image: the throw distance is how far that is, and the projector turns to face it. Set the **Aspect**, **Throw ratio** (throw distance ÷ image width), **Lens height** and **Lumens** in the Tool bar; tilt, zoom range, weight and the picture it throws are in Object Info. A **Model** from the library also brings its weight and, for most, its power. See [Video](video.md#a-projector-on-its-own).

In a 3D view the projector is a body with the frame of its image and four rays out to it. Give it a picture (Object Info ▸ Media) and the **Lit** view, **Render Image** and the Visualiser all light the scenery with it, landing on any wall, floor or set piece in its path.

## Video Camera

Places a real camera, with its body, lens and support, and shows the picture it takes. In Top/Plan, click where the lens is, then what it looks at.

![Video cameras on each kind of support](../images/new-video-camera.png)

| Group | Modes |
|---|---|
| 1 Camera | Studio Camera · Shoulder Camera · Cinema Camera · PTZ Camera · Mini Camera |
| 2 Support | Tripod · Pedestal · Handheld · Jib · Track and Dolly · Hung · Body-Worn Stabiliser · Telescopic Crane · Robotic Rail |

Preferences: **Lens height**, **Aims at height** and **Picture width there**. The lens zooms to give that width where the camera looks, or stops at the end of its range.

In plan the camera and its support are drawn at true size. Dashed lines show the edges of the picture, with its width and the kind of shot at the far end. Untick **Show View** in Object Info to hide them. In 3D you see the camera, its lens and what holds it up.

In Object Info:

- **Sensor**, **Lens Widest** and **Lens Longest** describe the camera. Each kind starts with plain generic figures, so set them from your own camera and lens.
- **Focal Length** is the lens's own. Under it is the same view on a full-frame camera.
- **Picture Width** zooms to frame a width where the camera looks. **Shot** names the result for a standing person, from an extreme close-up to a wide shot.
- **Number** is the camera's number, shown before its name in plan and in the Camera Schedule.
- **Stands At** is the height of the floor or deck under the camera's support. Attaching the camera to a stage or [scaffold](scaffold.md) sets it.
- **Arm Reach** and **Pivot Height** set a jib or a telescopic crane. A crane also has a **Shortest Reach** and **Longest Reach**. A dashed circle in plan shows all that either can swing over.
- **Track** sets the rails of a dolly or a robotic camera: **Straight**, **Curve**, **Corner**, **Circle** or **Oval**. Change the length, radius and turn of each piece, or add your own. **Track Angle** turns the whole track: 90° runs across the shot.
- **Straight Sections** and **Curved Sections** are the sizes you own. **To Send** counts the sections, and so do the Camera Schedule and the equipment list. The sizes it starts with are only a start: use your hire company's.
- **Dolly Position** rolls the camera along its track with the rails left where they are and the shot kept on its target. **Make Walkthrough** saves the whole move as a camera path to play or export. It keeps the walkthrough's own lens, not the camera's.
- **View In 3D** draws what the camera covers as a see-through volume, in 3D views and elevations: **This Shot**, or **All It Can Turn To** when it has pan and tilt limits.
- **Operator Space** keeps floor behind the camera for whoever works it, drawn dashed in plan.
- **Pan and Tilt Limits** say how far it can be turned, each way from **Centre Here** and down and up from level. Plan shows the arc it covers, and a shot outside it gets a warning here and in the Camera Schedule. For a jib or crane, pan is how far the arm swings, and **Lowest Lens** and **Highest Lens** are how high it takes the camera; the [clash check](lighting-checks.md#clashes) looks for what it can hit. The figures it starts with are only a start: use your head's.
- **Lens Model** is your lens's name, for the schedule and the equipment list. **▾** lists 29 Fujinon and Canon zooms at the makers' figures, those that cover the camera's **Sensor**, and sets the lens's range too. One with a built-in extender is listed again with it in. A name you type doesn't change the figures.
- **Look Through Camera** shows its 16:9 picture in 3D.

![What two cameras cover, one with its shot and one with all it can turn to](../images/new-camera-cover.png)

Drag the lens or the target with the Selection tool to move them. The camera also works in [Walkthroughs](walkthroughs.md) and in the **Cameras** tab of the Visualization palette. To turn a plain camera into a video camera, click **Make It a Video Camera** in its Object Info.

A worksheet can read `PARAM('Type')`, `Support`, `Sensor`, `Lens`, `Lens model`, `Number`, `Operator width`, `Operator depth`, `Pan limit`, `Tilt limit`, `Focal length`, `Full frame focal length`, `Field of view`, `Distance`, `Frame width`, `Frame height`, `Shot` and `Eye height`. A video camera exports to IFC with its shape. A Vectorworks file gets a view camera, without the body or support.

## Loudspeaker

Places a loudspeaker and aims it. Pick the kind in the Tool bar's first mode group (`U` steps it): **Loudspeaker**, **Line Array**, **Subwoofer**, **Monitor Wedge** or **Ceiling Speaker**. When the document has a speaker catalogue, **Catalog** beside it picks a saved speaker or array (or `<Generic>`). Click where the loudspeaker goes, then where it should aim.

Preferences:

- **Bottom** (for a line array, **Trim**): its height.
- Line array: **Boxes** (1–32) and **Splay** between boxes (0°–15°).

Configure an array's box types afterwards in Object Info. See [Loudspeakers](loudspeakers.md).

## Microphone

Places a microphone and aims it. In the Tool bar set the **Type** (Dynamic, Condenser, Ribbon, Boundary, Lavalier, Headset or DI Box), the **Mount** (Stand, Boom Stand, Hanging, Lectern, Handheld or Floor, which sets a usual capsule height), the console **Channel**, the **Stage box** it plugs into, the **Input** on that box, and the **Source** it picks up ("Kick", "Lead vocal"). Click where the microphone is, then where it points. Channel and input count on by one for the next microphone, so a row of mics patches itself in order.

In plan a microphone is a small capsule with its mount (a cross for a stand, a boom line, a dotted ring for a hanging mic, a lectern block), an arrow for where it points and its channel and source. In 3D it is a capsule on a stand or boom, or hung on a thin line. Drag its handles to move it and turn its aim; everything else is in Object Info.

**Production ▸ … ▸ Place Report ▸ Mic Patch** (or the Reports window) lists each microphone as **Stage Box**, **Input**, **Console Ch**, **Source**, **Mic**, **Type**, **Mount** and **Height**, in box and input order, with notes for a channel or an input used twice, a stage box that is not in the drawing, an input past the box's count, a mic on no box and a mic with no channel. After the mics comes one row per stage box saying how many of its inputs are used.

## Stage Box

Places a stage box: click where it stands. Set the **Label** (`SB1`; the next one counts on to `SB2`), the number of **Inputs** and **Outputs** in the Tool bar. A microphone is patched to a box by typing the box's label in its **Stage box** field, so renaming a box in Object Info needs the mics' fields changed to match.

## Listening Plane

Choose **Corner to Corner** or **Create Polygon**. Set the ear height and sampling spacing. For a slope, edit the surface vertices in Object Info or convert an existing shape with **Production ▸ Event ▸ Create Listening Plane from Object**. See [Loudspeakers](loudspeakers.md).

## Limits

- Microphones and stage boxes are placed objects with a patch report; they carry no audio, and there is no console or snake model beyond the box label.
- Local SPL is a direct-sound estimate. Measurements returned by an audio application take precedence.

## See also

[Video](video.md) · [Loudspeakers](loudspeakers.md) · [Cable/Power tools](tools-cable-power.md) · [Event tools](tools-event.md)
