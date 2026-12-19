# Audio/Video tools

[← Guide](README.md)

The **Audio/Video** tool set places video screens, projectors and LED walls, loudspeakers and line arrays, and listening planes that map sound level over the audience. Open it from the set switcher at the bottom of the **Tool Sets** palette. The workflows are in [Video](video.md) and [Loudspeakers](loudspeakers.md).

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

## Loudspeaker

Places a loudspeaker and aims it. Pick the kind in the Tool bar's first mode group (`U` steps it): **Loudspeaker**, **Line Array**, **Subwoofer**, **Monitor Wedge** or **Ceiling Speaker**. When the document has a speaker catalogue, **Catalog** beside it picks a saved speaker or array (or **&lt;Generic&gt;**). Click where the loudspeaker goes, then where it should aim.

No mode groups. Preferences:

- **Bottom** (for a line array, **Trim**): its height.
- Line array: **Boxes** (1–32) and **Splay** between boxes (0°–15°).

Configure an array's box types afterwards in Object Info. See [Loudspeakers](loudspeakers.md).

## Listening Plane

Choose **Corner to Corner** or **Create Polygon**. Set the ear height and sampling spacing. For a slope, edit the surface vertices in Object Info or convert an existing shape with **Spotlight ▸ Event ▸ Create Listening Plane from Object**. See [Loudspeakers](loudspeakers.md).

## Limits

- Local SPL is a direct-sound estimate. Measurements returned by an audio application take precedence.

## See also

[Video](video.md) · [Loudspeakers](loudspeakers.md) · [Cable/Power tools](tools-cable-power.md) · [Event tools](tools-event.md)
