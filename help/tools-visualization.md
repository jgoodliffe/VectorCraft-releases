# Visualization tools

[← Guide](README.md)

The **Visualization** tool set holds the Camera tool, which places a named camera in the plan to look through later. Open the set from the switcher at the bottom of the **Tool Sets** palette. Walkthroughs, camera paths and animation are covered in [Walkthroughs](walkthroughs.md). To rehearse a show from an audience camera with haze, cues, recorded DMX and timecode, use the separate [Visualiser](visualiser.md) (**Spotlight ▸ Showcase ▸ Visualiser**); it is a workspace, not a tool.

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

The **Cameras** tab of the **Visualization** palette (**Window ▸ Palettes ▸ Visualization**) lists every camera in the drawing with its eye and target heights, and **Look Through** and **Select** buttons for each. See [Showcase](showcase.md) and [Walkthroughs](walkthroughs.md).

## Limits

- The Camera tool works in Top/Plan only; in a 3D view, place the camera in plan and then use Look Through Camera.
- The Camera tool is the only tool in this set.

## See also

[Walkthroughs](walkthroughs.md) · [3D](3d.md) · [Rendering](rendering.md) · [Viewports](viewports.md) · [Basic tools](tools-basic.md)
