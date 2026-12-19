# References

[← Guide](README.md)

A reference shows design layers from another file in this drawing, and keeps them up to
date with that file. Draw the venue once, then reference it from every show you design in
it.

## How a reference works

- Each referenced layer becomes a design layer of this drawing, holding a copy of the
  source layer's objects. The drawing opens, prints and exports without the source file.
- The copied objects are locked. Change them in their own file, then update.
- Classes, symbols, fills and record formats the objects use come in by name, as when
  pasting.
- Each layer keeps the source layer's name, scale and elevation. If this drawing already
  has a layer of that name, the new one is called "Name (file name)".

You can reference VectorCraft drawings (`.vcd`), Vectorworks files (`.vwx`), DWG, DXF,
MVR and IFC files.

## Open the References window

Choose **Tools ▸ References…**, or open it from any of these:

- the **References** tab of the **Navigation** palette (**Window ▸ Palettes ▸ References**):
  click **References…** under the list;
- **Tools ▸ Organization…**, **References** tab: click **References…**;
- **Tools ▸ Quick Search…**: type "references".

To give it a key, use the Workspace Editor; see [Workspaces](workspaces.md).

## Reference a file

1. In the **References** window, click **Add Reference…**.
2. Choose the file.
3. The window lists the file's design layers, all ticked. Untick any you don't want.
4. Click **Reference**.

The status bar reports how many layers and objects came in. Adding a reference is one
undo step.

If every layer was ticked, the reference follows the whole file: layers added to the
source later come in on the next update. A drawing can't reference itself.

## Keep references up to date

Each row of the References window shows:

| Column | Shows |
|---|---|
| File name | Hover for the full path |
| Layers | The source layers referenced |
| Status | **Up to date**, **Out of date** (the file has changed since the last update) or **File missing** |
| **On open** | Update this reference when the drawing opens, if its file has changed (on for new references) |
| **Update** | Replace the layers with what the file has now |
| **Break** | End the reference and keep its layers as this drawing's own, unlocked |
| **Delete** | End the reference and remove its layers |

Status is worked out from the file's modification time. When you open a drawing, every
reference with **On open** ticked whose file has changed is updated, and the status bar
says how many were.

An update replaces each referenced layer's contents. A layer the source no longer has is
removed. Each update, break and delete is one undo step.

### When the file has moved

VectorCraft looks for the referenced file where it was chosen. If it isn't there, it looks
for a file of the same name in the folder this drawing is in, so a drawing and its
references can be moved together. If neither is found, the status is **File missing**
and **Update** is greyed; the layers stay as they were last updated.

## The Navigation palette's References tab

The **References** tab of the Navigation palette lists each referenced file with its
status, and has the **References…** button. The Organization dialog has a **References**
tab too.

## Show a referenced layer turned or moved: Design Layer Viewports

A Design Layer Viewport shows chosen design layers at 1:1 on another design layer, where
it can be moved, rotated, cropped and given its own class settings. Use one to place a
referenced venue at an angle without changing the venue file:

1. Reference the venue as above.
2. Choose **View ▸ Create Viewport…** and pick **Design Layer Viewport (DLVP)**.
3. Choose the layer to create it on (or a new design layer), tick the referenced layers as
   **Source layers**, and give it a title if you like.
4. Move and rotate the viewport; change its settings in the **Object Info** palette.

See [Viewports](viewports.md) for more.

## Limits

- References don't follow their files live: they update when the drawing opens (with
  **On open**) or when you click **Update**.
- Only design layers come in. The source's sheet layers, saved views and worksheets don't.
- Referenced objects are locked copies; Break the reference to edit them here.
- Out-of-date is judged by the file's modification time alone.

## See also

- [Layers and classes](layers-classes.md)
- [The Organization dialog](organization.md)
- [Project Sharing](project-sharing.md): several people working on one drawing
- [File formats at a glance](files.md)
