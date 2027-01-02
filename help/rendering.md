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
On sheets, in PDFs and in exported images, each edge is cut exactly where it goes behind
something.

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
- its colour comes from its gel and its own lamp ([gels and lamps](photometrics.md#gels-and-lamps)),
  and its brightness from its dimmer level or the active cue; a tungsten lamp warms as it dims;
- gobos project in the beam: a pattern from the device's Gobo text (Breakup, Window,
  Leaf, Star and so on), a picture you load, or a slot on its GDTF gobo wheel
  ([lighting devices](lighting-devices.md));
- framing shutter cuts square off the beam, on surfaces and in the haze;
- every light that reaches the picture, up to 512, casts real-time shadows, of people and moving
  heads too (glass, scrims and other translucent surfaces cast none);
- with live DMX or a DMX recording playing, heads pan, tilt, zoom, change colour and
  strobe as the console tells them.

Turn on **View ▸ Show ▸ Show Light Beams** to see each beam as a translucent cone.
Light adds up as it does in the air: where beams cross they get brighter and keep their
colour, and a lit lens has a white centre with its colour round it. A beam is as strong in a
rig of 1,000 lights as in a rig of ten. The edges of the set, pipes and fixtures are smoothed.
[Live Preview](showcase.md) covers levels, cues, live DMX and recordings: the previsualisation
side of Lit mode.

![Lit (Live Preview) with light beams](../images/rendering-lit.png)

Lit mode is a planning preview, drawn in real time. It is not a photometric calculation;
for light levels use the [photometric tools](photometrics.md).

### Sketch

Hidden Line drawn as if by hand: each edge redrawn as loose pen strokes that run a little
past its ends. Each edge keeps its own strokes as you turn the view, and they are the same in
PDF and image exports. For edges that stop exactly at the corners, choose **Hidden Line**, or set
**Overshoot** to 0 in the style's settings.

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
| Wear | How much a gloss surface has been walked on: 0 is new and mirrors like glass, 1 is a used stage floor, uneven and duller, where each light leaves a soft patch of its own. It does nothing to a matt surface |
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
| Haze | How thick the haze is, 0 to 1. Haze shows the beams in the air. Its soft clouds are the drawing's own: set them in the [Visualiser](visualiser.md#haze-atmosphere-and-exposure) |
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
   - **Quality**: **Draft**, in seconds, or **Final**, in minutes ([below](#final-quality));
   - **Size (px)**: width × height, 64 to 8000 each;
   - **Ambient light**, **Environment fill**, **Exposure (lux at full)** and **Haze**, as above;
   - **Cast shadows**;
   - **Glow** (Final only): light spreads round a lamp that faces the camera, and round anything else far
     brighter than white, as in the Visualiser;
   - **Label legends**: the [labels that show in 3D views](label-legends.md#show-labels-in-3d-views),
     drawn over the picture;
   - **Anti-aliasing**: **Off**, **2×** or **3×** (smoother edges, slower). Final has smooth
     edges already, so it doesn't ask;
   - **Format**: **PNG** or **JPEG**.
4. Click **OK** and choose where to save it.

The render is drawn by the processor, not the graphics card, so it takes a moment on a
big file. It always renders lit, whatever the view's render mode, on a dark background.
If a DMX recording is playing, the render shows that moment of the show.

### Final quality

**Draft** shows only the light that goes straight from a lighting device to a surface. **Final**
follows the light on from there, so the picture has:

- soft shadows, wider from a big lens and further from what casts them;
- light bounced between surfaces: a red set tints the floor beside it, and a bright floor lifts
  the borders above;
- gloss and metal that reflect the set, the screens and the haze round them;
- light from LED walls, screens and materials with **Emissive** set;
- lit lenses, LED cells and strobe tubes as bright as in the Visualiser: white and glowing when they
  point at the camera, a disc of their own colour from the side;
- smooth haze, with each gobo's shafts and the shadows of whatever stands in the beam. A beam is
  much brighter when it points toward the camera than from the side, as in the Visualiser. In
  Draft it is the same from everywhere, so in Final you may want more haze for a view from the side.
  Haze also dims what is far behind it.

The beams, gobos, shutter cuts, gels and levels are the same ones in both, so you can set up a
look in Draft and save it in Final.

![The same stage in Draft and in Final](../images/rendering-final.png)

With **Final** chosen, set:

| Setting | What it does |
|---|---|
| Stop after | A number of **samples per pixel** (128 to start) or of **minutes**. More of either leaves less grain. Four times the samples halves it |
| Take out noise | Smooths the grain that is left, and keeps edges, gobos and textures sharp. Turn it off to see the picture as it was traced |
| Seed | Another number gives different grain. The same number and samples give the same picture every time |

After you choose where to save it, the **Rendering** window shows the picture as it sharpens, how
far it has got and about how long is left. Go on drawing meanwhile: the picture is of the drawing
as it was when you clicked **OK**. **Stop and Save** finishes with what there is so far, and
**Cancel** writes nothing. One final render is made at a time.

![The Rendering window](../images/rendering-final-window.png)

As a guide, a 1600 × 900 picture of a small stage at 128 samples took between one and three
minutes on a 10-core Mac that was busy with other work. The time goes up in step with the samples
and with the number of pixels. Try a small picture or a few samples first.

Three things look different from Draft:

- **Ambient light** is hidden by what is near, so corners, folds and the undersides of things are
  darker than open walls and floors. Fixture bodies keep the soft light that shows their shape.
- Scenery close in front of a lens casts its shadow. Draft can miss it when a drape hangs beside
  the lamp and runs up past it, and lets the light through.
- Screens light the room as if their white were 1,000 cd/m², a typical figure for an LED wall
  indoors. It is an estimate: a product's own brightness isn't used. Lower **Exposure (lux at
  full)** for a room lit by screens alone.

For a picture of the view exactly as drawn (Hidden Line, Sketch and so on), use
**File ▸ Export ▸ Image (PNG, JPEG)…** and **Current view** instead ([PDF and images](pdf-images.md)).

## Graphics card and fallback

3D views are drawn on the graphics card (Metal on a Mac) whenever it is available:
Wireframe, Hidden Line, Dashed Hidden Line, Shaded, Shaded with Edges, Unshaded Polygon
and Lit (Live Preview) all draw there, with a true depth buffer, materials, textures and
shadows. Very large files build their 3D scene in the background; a "Building 3D scene…"
label shows at the top of the view meanwhile.

**Sketch** is always drawn by the processor, stroke by stroke.

On sheets and in exports, the coloured areas of **Shaded** and **Shaded with Edges** are
sorted back to front, so small parts that touch can show in the wrong order. Their edges
are exact.

Without a usable graphics card, every mode is drawn by a simpler processor painter:
surfaces are sorted back to front, Lit (Live Preview) draws like Shaded with no spotlights,
and textures and shadows do not show.

## Limits

- Shadows in the live view have edges of one softness, whatever the size of the lamp. Final softens them with distance.
- Final doesn't gather light through a curved glass or mirror into bright patterns, and glass
  doesn't bend what is seen through it.
- The live 3D view, and rendered viewports on sheets, don't use Final.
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
