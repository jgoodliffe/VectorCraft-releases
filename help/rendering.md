# Rendering

[← Guide](README.md)

How a 3D view is drawn: the render modes, materials and textures, lighting the scene with
the rig, and saving a lit image of the view.

## Choose a render mode

Pick a mode in **View ▸ Render Style**, or from the render pop-up in the
**Visualization** group of the View bar. Each pane of a split window has its own
([3D views](3d.md)). The mode belongs to the 3D view; Top/Plan always draws the plan.

![Wireframe, Hidden Line, Shaded and Sketch in four panes](../images/rendering-modes.png)

### Wireframe (⇧⌘W)

Every edge of every object, front and back, with no surfaces. The quickest to read for
checking how things line up; it gets busy on a full rig.

### Hidden Line (⇧⌘E)

Only the edges you would see; surfaces are filled with the background so they hide what
is behind them. This is the clean line drawing for elevations and isometrics on sheets.

### Dashed Hidden Line

Hidden Line, with the edges behind surfaces drawn dashed, as in a technical drawing.

### Shaded (⇧⌘G)

Solid surfaces in their colours, lit softly from the sky with a warm bounce from below,
and a little darker where upright surfaces meet the floor. Materials show here,
including their textures, roughness and metal.

### Shaded with Edges

Shaded, with each object's edges outlined. New 3D views start in this mode.

### Unshaded Polygon

Each surface in its flat colour: no lighting, no shading and no edges. Useful for
colour-coded studies, and with Data Visualization.

### Lit (Live Preview)

Every lighting device is a spotlight that lights the model:

- its beam and field angles and falloff come from its photometric data;
- its colour comes from its gel, and its brightness from its dimmer level or the active
  cue;
- gobos project in the beam: a pattern from the device's Gobo text (Breakup, Window,
  Leaf, Star and so on), a picture you load, or a slot on its GDTF gobo wheel
  ([lighting devices](lighting-devices.md));
- framing shutter cuts square off the beam, on surfaces and in the haze;
- the eight brightest lights cast real-time shadows (glass, scrims and other translucent
  surfaces don't);
- with live DMX or a DMX recording playing, heads pan, tilt, zoom, change colour and
  strobe as the console tells them.

Turn on **View ▸ Show ▸ Show Light Beams** to see each beam as a translucent cone.
[Live Preview](showcase.md) covers levels, cues, live DMX and recordings: the previsualisation
side of Lit mode.

![Lit (Live Preview) with light beams](../images/rendering-lit.png)

Lit mode is a planning preview, drawn in real time. It is not a photometric calculation;
for light levels use the [photometric tools](photometrics.md).

### Sketch

Hidden Line drawn as if by hand: each edge redrawn as loose pen strokes that run a little
past its ends. The strokes are the same every time the view is drawn, and the same in
PDF and image exports.

When Sketch is the mode, a style pop-up appears beside it on the View bar:

| Style | Looks like |
|---|---|
| Loose | Two loose strokes in each edge's own colour |
| Pencil | Light grey pencil |
| Fine Pen | One fine stroke |
| Marker | One heavy stroke |
| Charcoal | Three heavy grey strokes, soft |
| Architect | One straight stroke running well past the corners |
| Scribble | Three wandering strokes |

The **…** button beside the pop-up opens the style's settings: **Strokes per edge** (1 to
3), **Wander**, **Overshoot**, **Weight**, **Opacity** and **Graphite** (grey pencil
instead of the objects' pen colours). A changed style shows as Custom and is saved with
the view. A 3D viewport on a sheet has the same choice in its Object Info.

![Sketch rendering in the Charcoal style](../images/rendering-sketch.png)

## Materials

A material is a resource of the file that says how a surface looks in Shaded, Shaded
with Edges and Lit views and in rendered images. Materials are physically based (PBR):
a colour, and how rough and how metallic the surface is.

### Add the stage materials

In the **Resource Manager**, open **Materials** and click **Add Stage Presets**. It adds
eight: Matte Black Velour, Stage Marley (Gloss Black), Brushed Aluminium Truss, Painted
Steel (Black), Stage Deck Plywood, White Cyclorama, Clear Acrylic / Glass and LED
Emissive Panel.

### Make or edit a material

Click **New…** (or **Edit** beside a material, or **Edit Material…** on Object Info's
Render tab). The **New PBR Material** window has:

| Field | What it does |
|---|---|
| Name | The material's name |
| Base Colour | Its colour |
| Roughness | 0.05 is mirror gloss, 1.0 matte velour |
| Metallic | 0 for wood, fabric and paint; 1 for bare metal like truss |
| Opacity | Below 1 the surface is see-through (glass, gauze) |
| Emissive | Glows on its own (LED panels, practicals), 0 to 2 |
| Albedo Map | A PNG or JPEG picture laid over the surface |
| Normal Map | A tangent-space normal map (OpenGL convention) that gives the surface relief |
| Roughness Map | A greyscale picture that multiplies Roughness; set Roughness to 1 for the map's full range |
| Tile Size | How big one repeat of the pictures is, in the drawing's units |
| Data | Properties for schedules, read by worksheets with `MATERIAL(name, property)` |

Click **Load PNG/JPEG…** beside a map to add it, **Clear** to remove it. Pictures are laid
on each face from the side it faces most (box mapping), so they look the same on screen
and in renders.

![A block of planks with normal and roughness maps, Shaded](../images/rendering-material-maps.png)

### Lay a texture on a body

By default a picture is laid on each face from the side it faces most, anchored on the
drawing's origin (**Box (world)**), so a floor and the walls round it share one pattern.
An object can set its own **Texture Mapping** on **Object Info ▸ Render** (a material can
also set a default in its editor, under **Default Mapping**):

| Field | What it does |
|---|---|
| Projection | **Box (world)**, **Planar** (every face flattened along Top, Front or Side), **Cubic (object)** (box mapping anchored on the object's middle), **Cylindrical** (wrapped round the vertical axis; caps from above), **Spherical**, or **From mesh (UV)** (the coordinates an imported model came with) |
| Offset U / V | Slides the picture, in the drawing's units |
| Rotation | Turns the picture about the origin, degrees |
| Scale U / V | 2 makes the picture twice as big |
| Flip | Mirrors the picture along U or V |
| Origin | The point it turns and wraps about: the drawing origin for Box, the object's middle for the others |

**Use Material Default** drops the object's own mapping. Wrapped projections repeat the
picture a whole number of times round the object, so the seam matches; turning a
cylindrical mapping shows the seam, because a picture turned off the axis cannot match itself
round the object; leave Rotation at 0 for a seamless wrap. The **Attribute Mapping** tool drags the offset,
rotation and scale on the object in a 3D view or in plan (see [Basic tools](tools-basic.md#attribute-mapping)).
Normal and roughness maps follow the picture. The Visualiser and **File ▸ Export ▸ Render…**
lay the picture the same way.

A model imported from OBJ (`vt`), glTF/GLB, FBX or 3DS keeps the texture coordinates its file
carries and is set to **From mesh (UV)**, so a picture given to it lands where the model's maker
placed it (one repeat across the 0–1 square; Offset, Rotation, Scale and Flip still apply). A
model with none, or a mesh whose faces were since added or dropped, uses the box mapping
instead; pick another projection to lay a picture on it your own way. The file's own
materials and pictures come in with it (see [3D formats](3d-formats.md)).

### Give objects a material

Select the objects and pick a **3D Material** on **Object Info ▸ Render**, or click
**Apply** beside the material in the Resource Manager. **Dup** copies a material and **×**
deletes it. See [modelling](modelling.md).

## Set the lighting

**View ▸ Set Lighting Options…** opens a small window. Its settings light the live
Lit (Live Preview) view as you change them, and exported renders and animation frames:

| Setting | What it does |
|---|---|
| Ambient light | Light everywhere, as a share of full; 0 is a blackout |
| Environment fill | How much of the ambient light is sky above and ground below, with a soft reflection at the edges of surfaces, so black fixture bodies show their yoke, head and fins in a dark room. 0 is flat ambient; 50% is the default. Render Image shades surface colours in linear light, as the Visualiser does, so walls and bodies match its brightness |
| Exposure (lux at full) | How much light reads as full brightness. Lower it to make dim rigs brighter |
| Haze | How thick the haze is, 0 to 1. Haze shows the beams in the air |
| Shadows | Whether lights cast shadows |

![Set Lighting Options over a Lit (Live Preview) view](../images/rendering-lighting-options.png)

A fixture's curved head or can is shaded as one smooth surface in both the Lit view and the exported render (its hard caps and rims stay crisp), and a lit lens shows the colour of its gel in both, not a pale white.

These settings are shared with **File ▸ Export ▸ Render (lit 3D view)…** and with
animation frames exported from a camera path: change them in either place.

## Save a lit image

**File ▸ Export ▸ Render (lit 3D view)…** saves a picture of the current 3D view, lit
by the rig. In Top/Plan it renders a Right Isometric view of the whole model.

1. Set the view you want: standard view, projection, Clip Cube.
2. Choose **File ▸ Export ▸ Render (lit 3D view)…**.
3. In **Export Render** set:
   - **Size (px)**: width × height, 64 to 8000 each;
   - **Ambient light**, **Environment fill**, **Exposure (lux at full)** and **Haze**, as above;
   - **Cast shadows**;
   - **Label legends**: the [labels that show in 3D views](label-legends.md#show-labels-in-3d-views),
     drawn over the picture;
   - **Anti-aliasing**: **Off**, **2×** or **3×** (smoother edges, slower);
   - **Format**: **PNG** or **JPEG**.
4. Click **OK** and choose where to save it.

The render is drawn by the processor, not the graphics card, so it takes a moment on a
big file. It always renders lit, whatever the view's render mode, on a dark background.
If a DMX recording is playing, the render shows that moment of the show.

For a picture of the view exactly as drawn (Hidden Line, Sketch and so on), use
**File ▸ Export ▸ Image (PNG, JPEG)…** and **Current view** instead ([PDF and images](pdf-images.md)).

## Graphics card and fallback

3D views are drawn on the graphics card (Metal on a Mac) whenever it is available:
Wireframe, Hidden Line, Dashed Hidden Line, Shaded, Shaded with Edges, Unshaded Polygon
and Lit (Live Preview) all draw there, with a true depth buffer, materials, textures and
shadows. Very large files build their 3D scene in the background; a "Building 3D scene…"
label shows at the top of the view meanwhile.

**Sketch** is always drawn by the processor, stroke by stroke.

Without a usable graphics card, every mode is drawn by a simpler processor painter:
surfaces are sorted back to front, Lit (Live Preview) draws like Shaded with no spotlights,
and textures and shadows do not show.

## Limits

- Only the eight brightest lights cast shadows in the live view.
- The render's background is always dark; the 3D background (Ground Grid, Sky and
  Ground) does not appear in it.
- Sketch styles are VectorCraft's own; Vectorworks' sketch style resources and their
  stroke textures are not read.
- There is no UV editing. Pictures follow a projection, or the coordinates an imported
  model came with.

## See also

- [3D views](3d.md)
- [Live Preview](showcase.md): levels, cues, live DMX and recordings
- [Walkthroughs](walkthroughs.md): animation frames
- [Modelling](modelling.md)
- [Photometrics](photometrics.md)
