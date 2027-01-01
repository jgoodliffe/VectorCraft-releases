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
  file, named after it. Binary and text (ASCII) files from version 6.0 to 7.7 are read.
- **glTF** and **3DS**: one mesh for each material the file uses (a model with one material is one
  mesh), named after the file.
- **STL**: one mesh, named after the file. Binary and text STL are both read.

### Materials and pictures

What a model says of a surface comes in as a material (Resource Manager ▸ Materials) assigned to
the mesh: its colour, metallic, roughness, opacity and glow, its picture, and its normal and
roughness maps. The mesh's own texture coordinates (OBJ `vt`, glTF `TEXCOORD_0`, FBX UV layer,
3DS mapping) lay the pictures (**Object Info ▸ Render ▸ Texture Mapping ▸ From mesh (UV)**; a mesh
with no coordinates takes the material's own mapping).

| Format | What is read |
|---|---|
| glTF | Base colour and its texture, metallic and roughness with their texture (the texture's metallic channel is averaged into one value), alpha when the material blends, emission and the normal texture. A colour that tints a picture is baked into the picture. Images inside the file or beside it. |
| OBJ | From the `.mtl` files `mtllib` names: `Kd`, `d` or `Tr`, `Pr`, `Pm`, `Ke`, `map_Kd`, `map_Pr`, `norm`, and `map_Bump` or `bump` when the picture is a normal map (a grey height map is left out). An object that uses several materials becomes one mesh for each. |
| FBX | A model's first material: diffuse colour, opacity or transparency, shininess (as roughness), reflection factor (as metallic), emission, and the textures on the diffuse, normal map, bump and shininess slots, embedded or linked. |
| 3DS | Diffuse colour, transparency, shininess, self-illumination and the texture map's file. |

A glTF or 3DS file is split by material, so each part wears its own. Files are only looked for
**in the folder of the model itself**: a path in the file is ignored but for the last part of the
name (a name written on Windows finds its file here, whatever its case). PNG and JPEG pictures are
kept as they are; BMP (1, 4, 8, 24 and 32-bit, uncompressed), TGA (plain or run-length coded) and
TIFF (8 or 16-bit grey or colour, with or without transparency) are read and kept as PNG. A picture that is missing or unreadable is left out. Materials that look the same are one
material, importing the same model again reuses it, and a name the drawing already uses for another
look is numbered.

### What doesn't come across (yet)

- An FBX model's second and later materials.
- Compressed BMP, palette, CMYK and separate-plane TIFF, and other picture formats (DDS, WebP).
- Occlusion maps, a normal map's strength, texture transforms and second coordinate sets, and
  glows that light only part of a surface.
- Cameras, lights, animation and bones.
- Editable history: a mesh can't be turned back into the solids it was modelled from.

## Export a 3D model

1. Choose one of **File ▸ Export ▸ glTF 3D Model (GLB)…**, **OBJ 3D Model…**,
   **STL 3D Model…**, **FBX 3D Model…**, **3DS 3D Model…**, **DXF 3D Model…** or **DWG 3D Model…**.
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
   | DXF | **Layers** (one for each class, design layer, or both), **Units** (Millimetres to start) and **Up axis** (**Z up (CAD)** to start) |
   | DWG | As DXF, and **Format**, the AutoCAD release it is for |

4. Click **OK** and choose where to save.

![The Export OBJ options](../images/3d-formats-export-obj.png)

### What goes out

What the 3D views show: solids, walls, doors and windows, stage decks, hanging
positions and truss, lighting devices, hoists, soft goods, loudspeakers, screens,
seating and other scenery, and the 3D parts of symbols. The flat plan drawing (2D
lines, text, dimensions) and the ground are not included.

| Format | How it is organised |
|---|---|
| glTF | One node per object, named after it, with a material for each colour or drawing material (double-sided), with its settings. A material with pictures goes out with texture coordinates and the pictures embedded (base colour, normal and metallic-roughness textures, repeating). |
| OBJ | One group per object, named after it, and a material for each colour or drawing material in an `.mtl` file saved beside the `.obj` with the same name. A drawing material keeps its settings; one with pictures gets `vt` coordinates, `map_Kd`, `map_Pr` and `norm`, and the pictures are saved beside the files. Keep them together. |
| FBX | One model per object, with its geometry and a material of its colour or its drawing material. A material with pictures gets a UV layer and the pictures embedded, on the diffuse colour and normal map slots. |
| STL | One mesh of triangles; no colours. |
| 3DS | One mesh; no object names or colours. A material with a picture goes out as a textured material with mapping coordinates, and the picture is saved beside the `.3ds`. |
| DXF | A polyface mesh for each colour of each object, on AutoCAD layers, with true colour and transparency. A large mesh goes out in several parts. AutoCAD 2004 text format, for CAD programs that don't read the others. The plan and sheets go out with [DXF…](dwg-dxf.md) instead. |
| DWG | The same meshes as DXF in a much smaller file, for AutoCAD 2004 to 2018. The plan and sheets go out with [DWG…](dwg-dxf.md). |

### What doesn't go out (yet)

- Image fills of 2D shapes. 3DS, STL and DXF carry no normal or roughness maps. FBX has no standard roughness slot, so the roughness map goes out on a property only VectorCraft reads (the roughness value itself goes out as shininess). The coordinates follow the object's texture mapping (its projection, offset, turn, stretch and flip, or the coordinates an imported mesh came with); a mapping that wraps round an object is unwrapped across its seam, so one triangle never spans the whole picture.
- Light beams, light sources, cameras and animation.
- Live objects: everything goes out as plain meshes.

## Tips

- For a visualiser that reads MVR (Vision, Capture, grandMA3 and others), send MVR: it
  carries the fixtures with their patch and focus, not just their shape. See [GDTF and MVR](gdtf-mvr.md).
- For 3D printing a model of the set, export STL in millimetres with Z up, and export
  **Selected objects only** to print one piece.
- When a program shows an OBJ in grey, check that the `.mtl` file is next to the `.obj`; when it shows a textured one flat, check the picture files saved with them are there too. Importing works the same way: keep the pictures in the folder of the model file.

## Limits

- Imported materials keep what is listed under Materials and pictures above; the rest of a material is not read.
- glTF, FBX and 3DS units and axes are fixed on export.
- A DXF or DWG 3D model carries no object names or pictures.
- 3DS and STL exports carry no colours or names (a 3DS carries textured materials).

## See also

- [3D views](3d.md) · [Modelling](modelling.md) · [Rendering](rendering.md)
- [File formats at a glance](files.md)
- [GDTF and MVR](gdtf-mvr.md) · [IFC](ifc.md)
