# Visualization tools

[← Guide](README.md)

The **Visualization** tool set holds the Camera tool, which places a named camera in the plan to look through later, the Light tool, which places a render light, the Heliodon tool, which places a sun from a place, date and time, and the Translate View and Rotate View tools, which move and turn a 3D view. Open the set from the switcher at the bottom of the **Tool Sets** palette. Walkthroughs, camera paths and animation are covered in [Walkthroughs](walkthroughs.md). To rehearse a show from an audience camera with haze, cues, recorded DMX and timecode, use the separate [Visualiser](visualiser.md) (**Production ▸ Live Preview ▸ Visualiser**); it is a workspace, not a tool.

## Camera

![The Camera tool, with the tool sets shown as a list](../images/tools-visualization-camera.png)

Places a camera object: an eye point and a target.

1. Choose the Camera tool. It has no default key; give it one in the Workspace Editor (see [Workspaces](workspaces.md)).
2. In Top/Plan, click where the camera stands.
3. Click what it looks at. The camera is named on from the others: Camera 1, Camera 2…

The Camera tool has no modes and no preferences: its preferences button is dimmed. Set everything on the placed camera in the **Object Info** palette:

| Field | What it sets |
|---|---|
| Name | The camera's name |
| Eye X, Eye Y, Eye Height | Where the camera stands, and its eye height |
| Target X, Target Y, Target Height | The point it looks at |
| Focal Length | 10–300 mm; the 24, 35, 50 and 85 buttons set the usual lenses. The horizontal field of view (on a 35 mm full-frame camera) shows under it |
| Look Through Camera | Shows the 3D view from the camera, fitted to its lens |

You can drag a selected camera's eye and target handles in the plan with the Selection tool. Look Through Camera doesn't work on a sheet layer, which is always Top/Plan.

The **Cameras** tab of the **Visualization** palette (**Window ▸ Palettes ▸ Visualization**) lists every camera in the drawing with its eye and target heights, and **Look Through** and **Select** buttons for each. See [Live Preview](showcase.md) and [Walkthroughs](walkthroughs.md).

## Light

Places a plain render light: a source for the **Lit** 3D view, **Render Image** and the [Visualiser](visualiser.md). It is not a lighting device: it has no channel, circuit or position, takes no DMX, and does not appear in the instrument schedule, the patch or the power report.

1. Choose the Light tool and pick **Point**, **Spot** or **Directional** in the Tool bar. Turn **Cast shadows** on or off.
2. Click where the light is, then what it is aimed at.

| Field (Object Info) | What it sets |
|---|---|
| Kind | Point shines all round, with its main hemisphere toward the target; Spot is a cone; Directional is parallel light from far away that travels toward the target, as a sun does |
| X, Y, Height | Where the light is (a directional light's place only positions its symbol) |
| Target X, Y, Height | What it is aimed at |
| Colour | The colour of the light |
| Lumens / Lux | Lumens for a point or spot light; lux on the scene for a directional one |
| Beam angle, Field angle | Spot only: the angle at half intensity and where it fades to a tenth |
| Cast shadows | Whether it casts shadows in views that have shadows on (up to 512 lights that reach the picture, in each GPU view) |

In plan it is a small symbol: a circle with rays for a point light, a lamp with its cone for a spot, a lamp over three arrows for a directional light, with its aim dashed to a cross. Drag its handles to move it and its target. Lumens give an estimate of the on-axis intensity (the lumens over the cone's solid angle).

## Heliodon

Places a sun. Choose the Heliodon tool, set the place, date and time in the Tool bar (the same rows are in Object Info afterwards), and click where its symbol goes. A heliodon is a directional light whose direction is worked out from the sun's place: it lights the **Lit** view and **Render Image** with shadows, and the Visualiser. It is not a lighting device.

| Field | What it sets |
|---|---|
| Latitude, Longitude | The place, in degrees north and east (negative for south and west) |
| Date | Year, month and day |
| Time, UTC | The clock time (`h:mm`) and the zone's offset from UT. Summer time is yours to add to the offset |
| North | Which way true north points in your plan, clockwise from the top of the drawing |
| Set by hand | Type an azimuth (from north, clockwise) and altitude (above the horizon) instead; the date and place are then ignored |
| Lux | The illuminance on the scene with the sun high; it dims toward the horizon (by the square root of the sine of the altitude) and warms, and the sun gives no light below the horizon |

The sun's place comes from the public NOAA solar-position formulas (after Meeus), good to a fraction of a degree for years near the present, without atmospheric refraction.

In plan it is a compass ring with true north marked, the day's sun path as a dotted track (the centre is overhead, the ring the horizon) and a small sun on it at the time set.

## Translate View

Moves the camera of a 3D view. **Drag** to slide it sideways and up or down (what you drag follows the pointer); **Shift-drag** to move it in and out (in an orthogonal view, to zoom). In Top/Plan it pans the plan. It changes only the view: nothing is added to the drawing and there is no undo step. Use **Saved Views** to keep a view.

## Rotate View

Turns a 3D view. In an **orthogonal** view it turns about the point you press on (on the plane through the
middle of the view), so that point stays under the pointer while the model turns around it. In **perspective** it
turns about the selection; with nothing selected, about the point of the model at the centre of the view. In
Top/Plan a drag starts a 3D view from above, as the Flyover tool does. [Flyover](tools-basic.md) turns the view about the middle of the screen instead; the mouse's middle button and the View Cube also turn it.

## Limits

- The Camera, Light and Heliodon tools work in Top/Plan only; in a 3D view, place the camera in plan and then use Look Through Camera.
- A render light is lit at full level in the Visualiser's blackout-free state: the master dims it and blackout turns it off with the fixtures.

## See also

[Walkthroughs](walkthroughs.md) · [3D](3d.md) · [Rendering](rendering.md) · [Viewports](viewports.md) · [Basic tools](tools-basic.md)
