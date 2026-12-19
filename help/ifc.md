# IFC

[← Guide](README.md)

IFC is the open format architects and BIM programs use to share building models. Export
IFC to give an architect or production manager your rig, staging and walls as 3D
elements with their data; import IFC to bring a building model in as a 3D reference.

## Export IFC

1. Choose **File ▸ Export ▸ IFC…**.
2. In the **Export IFC** dialog, choose **What to export**: visible objects, all objects,
   or the selection (see [File formats](files.md)). The schema is IFC4; there are no
   other options.
3. Click **OK** and choose where to save.

![The Export IFC options](../images/ifc-export.png)

The file counts in millimetres. It holds one project, one site and one building (named
after the venue in **File ▸ File Info…**), with a building storey for each design layer
at the layer's elevation. Layers that belong to the same story share one storey.

### What each object becomes

| In VectorCraft | In IFC |
|---|---|
| Walls (straight and curved) | IfcWall, with their components as a material layer set |
| Doors and windows in walls | IfcDoor and IfcWindow, each filling an opening in its wall |
| Doors and windows standing alone | IfcDoor and IfcWindow |
| Stage deck platforms | IfcSlab |
| Stage deck stairs and ramps | IfcStair and IfcRamp |
| Hanging positions (pipes, truss, booms) | IfcMember |
| Lighting devices | IfcLightFixture, hung and aimed as in the 3D view, defined by an IfcLightFixtureType for their fixture type |
| Loudspeakers, video screens, projectors | IfcAudioVisualAppliance |
| Seating and table sets | IfcFurniture |
| Power distributors | IfcElectricDistributionBoard |
| Cables | IfcCableSegment: a tube along the run, rising and dropping to each end's height |
| Focus points | IfcAnnotation (object type Focus Point) at their place and height |
| Solids, soft goods, hoists, rigging points, stage lifts | IfcBuildingElementProxy |

Groups are opened up: what is inside them goes out.

### What comes with each element

- **Its 3D shape**, with a surface colour from its fill.
- **Its plan drawing** as a 2D annotation, so IFC viewers that show plans draw it as
  VectorCraft does.
- **Its class** as an IFC presentation layer.
- **Its data** as property sets: every lighting device field, wall and deck sizes, a
  position's trim height, loudspeaker and screen data, a cable's number, type and
  length, and any records attached to the object.
- **Standard property sets** where VectorCraft knows the values:
  `Pset_ManufacturerTypeInformation` (a fixture type's maker and model),
  `Pset_LightFixtureTypeCommon` (total wattage) and `Pset_WallCommon` (the wall style).
- **Quantities** for walls (length, width, height, footprint, side areas and volume,
  with openings taken off) and for platforms.
- **A stable ID**: each element's IFC global ID is the object's own ID, the same one MVR
  export uses. Export again after changes and the elements keep their IDs, so the
  receiving program can match them up.

### Geolocation

If you have set the venue's location in **File ▸ Document Settings ▸ Geolocation…**,
the IFC site carries its latitude, longitude and elevation, so BIM programs can place
the model on a map.

## Import IFC

1. Choose **File ▸ Import ▸ IFC…** and pick the `.ifc` file.
2. There is no dialog: the model comes in, the view is framed on it, and the status bar
   says what came in, for example "IFC4: 412 element(s), 18,604 face(s) on 3 storey
   layer(s) (96 as walls, 40 as extrusions); 58 opening(s) cut; 2,310 propert(ies) as
   records".

The import is one undo step. You can also open an IFC file from **File ▸ Open…** or the
Finder as a new drawing (see [Opening files](opening-files.md)).

### What comes in

- **Storeys** become design layers named "IFC" and the storey's name (for example
  "IFC Level 1"). Elements on no storey go on a layer called "IFC".
- **Classes** are named after the IFC type: "IFC-Wall", "IFC-Slab", "IFC-Column" and so
  on, so you can hide or grey a whole kind at once.
- Each element keeps its **name** and **colour**.
- **Walls** shaped like boxes come in as VectorCraft walls, and walls between two
  matching arcs as curved walls. The doors and windows in their openings come in as the
  wall's doors and windows, with their hinge side and sash. A wall's material layers
  become its components.
- **Slabs, columns** and other shapes pushed straight up from one outline come in as
  extrusions you can edit.
- **Everything else** comes in as a 3D mesh, with its openings cut through it.
- **Data**: each element's property sets and quantity sets come in as records of the
  same names (lengths as dimensions in mm, counts as whole numbers, true/false as
  yes/no). Its type comes in as an "IFC Type" record (name, entity and predefined type),
  with the type's property sets beside the element's own (the element's values win).
  See [Records](records.md).

VectorCraft's own IFC exports come back with every lighting device field in records.

## What doesn't come across (yet)

On export:

- 2D shapes, text, dimensions, images, data tags, viewports, title blocks and reports
  are not written: IFC carries 3D elements only. Placed symbols go out as
  IfcBuildingElementProxy elements named after their symbol, with the symbol's 3D parts
  as their body and its plan graphics as their 2D annotation.
- Light sources and photometric data.
- Element types other than light fixture types.
- Quantity sets other than walls and platforms; standard property sets other than the
  ones listed above.
- IFC2x3 and IFC4.3 files are not written; export is IFC4 only.

On import:

- Spaces, grids, annotations and opening elements on their own are left out.
- Sloped walls come in as meshes, not walls; curved walls with openings too.
- Elements with no readable 3D shape are skipped (the status bar counts them by type).
- The site's geolocation is not read.
- Import has been tested mostly on VectorCraft's own exports and hand-written files.

## Tips

- To give an architect your rig in their model, export IFC with **Visible objects**
  after hiding what they don't need (labels, notes, reports).
- An imported building is heavy: put it on its own layers (it is, by storey) and grey or
  hide those layers while you draw.

## Limits

- Export writes IFC4 only.
- Placed symbols go out as their geometry, one element each, not as IfcMappedItem
  instances of a shared type.
- Import keeps geometry, names, colours and data, but not spaces, grids or annotations.

## See also

- [File formats at a glance](files.md)
- [Walls](walls.md) · [Records](records.md) · [Preferences](preferences.md) (Document
  Settings)
- [GDTF and MVR](gdtf-mvr.md) for exchanging the rig with lighting programs
