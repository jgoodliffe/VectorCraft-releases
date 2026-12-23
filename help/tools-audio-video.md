# Audio/Video tools

[← Guide](README.md)

The **Audio/Video** tool set places video screens, projectors and LED walls, loudspeakers and line arrays, microphones and stage boxes, and listening planes that map sound level over the audience. Open it from the set switcher at the bottom of the **Tool Sets** palette. The workflows are in [Video](video.md) and [Loudspeakers](loudspeakers.md).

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

## Projector

Places a projector on its own. Click where the lens is, then where it throws its image: the throw distance is how far that is, and the projector turns to face it. Set the **Aspect**, **Throw ratio** (throw distance ÷ image width), **Lens height** and **Lumens** in the Tool bar; tilt, zoom range, weight and the picture it throws are in Object Info. See [Video](video.md#a-projector-on-its-own).

In a 3D view the projector is a body with the frame of its image and four rays out to it. Give it a picture (Object Info ▸ Media) and the **Lit** view, **Render Image** and the Visualiser all light the scenery with it, landing on any wall, floor or set piece in its path.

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
