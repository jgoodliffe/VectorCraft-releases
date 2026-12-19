# 3D models: OBJ, STL, glTF, FBX and 3DS

[← Guide](README.md)

Bring in 3D models (scenery, set pieces, a venue scan, a product model) from other 3D
programs, and send the 3D model of your drawing to visualisers, game engines, 3D
printers and modelling programs.

| Format | Import | Export | Typical use |
|---|---|---|---|
| glTF (`.glb`, `.gltf`) | ✅ | ✅ (`.glb`) | Visualisers, web viewers, game engines |
| OBJ | ✅ | ✅ (with an `.mtl` file) | Most 3D programs |
| STL | ✅ | ✅ | 3D printing, CAD |
| FBX | ✅ | ✅ | Autodesk tools, Blender, Unity, Unreal |
| 3D Studio `.3ds` | ✅ | ✅ | Older visualisers |

For the whole rig with fixture data (not only its shape), use MVR instead: see
[GDTF and MVR](gdtf-mvr.md). For building models, see [IFC](ifc.md).

## Import a 3D model

1. Choose **File ▸ Import ▸ 3D Model (OBJ, STL, glTF, 3DS, FBX)…** and pick the file.
   A `.gltf` file can keep its data in files beside it; VectorCraft reads those too.
2. Large files are read in the background with a progress window.
3. The **Import 3D Model** dialog asks how to read the file:

   | Option | OBJ and STL | glTF, FBX, 3DS |
   |---|---|---|
   | File units | Choose: Millimetres, Centimetres, Metres, Inches or Feet | Fixed: glTF is metres with Y up; FBX says its own units and up axis; 3DS is read as millimetres with Z up |
   | Up axis | **Z up (CAD)** or **Y up (3D apps)** | Fixed, as above |
   | Position | **Keep coordinates**, or **Centre on origin, on the ground** | The same |

   OBJ starts at metres with Y up, STL at millimetres with Z up. For OBJ the dialog
   reminds you: most OBJ files from 3D programs are in metres with Y up, while CAD
   exports are often millimetres with Z up.
4. Click **OK**. The model comes in on the active layer as 3D mesh objects, selected,
   and the view is framed on it. The status bar says how many meshes came in.

**Centre on origin, on the ground** moves the model so the middle of its plan is on the
origin and its lowest point is at height 0: handy when a model was built far from its
origin.

If the model comes in a thousand times too big or too small, undo (**Edit ▸ Undo**),
import again and change **File units**. If it lies on its back, change **Up axis**.

### What comes across on import

- The model's shape, as mesh solids that show in 3D views and draw in plan.
- **OBJ**: one mesh for each group or object in the file, named after it.
- **FBX**: one mesh for each model in the file, placed, turned and scaled as in the
  file, named after it. Binary FBX from version 6.1 to 7.7 is read.
- **glTF** and **3DS**: the whole file as one mesh, named after the file.
- **STL**: one mesh, named after the file. Binary and text STL are both read.

### What doesn't come across (yet)

- Colours, materials and textures in the file.
- Cameras, lights, animation and bones.
- Text (ASCII) FBX files: save them as binary FBX first.
- Editable history: a mesh can't be turned back into the solids it was modelled from.

## Export a 3D model

1. Choose one of **File ▸ Export ▸ glTF 3D Model (GLB)…**, **OBJ 3D Model…**,
   **STL 3D Model…**, **FBX 3D Model…** or **3DS 3D Model…**.
2. In the export dialog, choose **What to export**: visible objects, all objects, or the
   selection (see [File formats](files.md)).
3. Set the units (where the format lets you):

   | Format | Units and axes |
   |---|---|
   | OBJ | **Units** (Metres to start) and **Up axis** (**Y up (3D apps)** to start) |
   | STL | **Units** (Millimetres to start) and **Up axis** (**Z up (CAD)** to start) |
   | glTF | Metres, Y up, as glTF requires |
   | FBX | Millimetres, Z up, stated in the file, so 3D programs convert |
   | 3DS | Millimetres, Z up |

4. Click **OK** and choose where to save.

![The Export OBJ options](../images/3d-formats-export-obj.png)

### What goes out

What the 3D views show: solids, walls, doors and windows, stage decks, hanging
positions and truss, lighting devices, hoists, soft goods, loudspeakers, screens,
seating and other scenery, and the 3D parts of symbols. The flat plan drawing (2D
lines, text, dimensions) and the ground are not included.

| Format | How it is organised |
|---|---|
| glTF | One node per object, named after it, with a material for each colour (double-sided). |
| OBJ | One group per object, named after it, and a material for each colour in an `.mtl` file saved beside the `.obj` with the same name. Keep the two files together. |
| FBX | One model per object, with its geometry and a material of its colour. |
| STL | One mesh of triangles; no colours. |
| 3DS | One mesh; no object names or colours. |

### What doesn't go out (yet)

- Textures and image fills: objects carry flat colours only.
- Light beams, light sources, cameras and animation.
- Live objects: everything goes out as plain meshes.

## Tips

- For a visualiser that reads MVR (Vision, Capture, grandMA3 and others), send MVR: it
  carries the fixtures with their patch and focus, not just their shape. **File ▸ Send to
  Vision** does it in one step. See [GDTF and MVR](gdtf-mvr.md).
- For 3D printing a model of the set, export STL in millimetres with Z up, and export
  **Selected objects only** to print one piece.
- When a program shows an OBJ in grey, check that the `.mtl` file is next to the `.obj`.

## Limits

- Imported models lose their colours, materials and textures.
- glTF, FBX and 3DS units and axes are fixed on export.
- 3DS and STL exports carry no colours or names.

## See also

- [3D views](3d.md) · [Modelling](modelling.md) · [Rendering](rendering.md)
- [File formats at a glance](files.md)
- [GDTF and MVR](gdtf-mvr.md) · [IFC](ifc.md)
