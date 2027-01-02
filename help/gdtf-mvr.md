# GDTF and MVR

[← Guide](README.md)

GDTF files describe a fixture type (its modes, wheels, beam and 3D model). MVR files carry
a whole rig (devices, positions, truss and set) between design software, consoles and
visualisers. This page covers bringing both in, sending the rig out, and syncing it live
over the network.

## Import GDTF fixture types

1. Choose **File ▸ Import ▸ GDTF Fixture Types…** (or **Import GDTF…** in the Resource
   Manager's fixture section).
2. Pick one or more `.gdtf` files.

Each becomes a fixture type in the Resource Manager's **Fixture Types** list, as one undo
step. The Lighting Device tool then uses the last one imported. You can also open a
`.gdtf` file from the Finder; see [Opening files](opening-files.md).

What VectorCraft reads from a GDTF file:

- name, manufacturer, description and FixtureTypeID;
- the DMX modes, with their channels, footprints and every DMX break;
- power, weight, luminous flux, beam and field angles, zoom range, pan and tilt ranges;
- where the shutter is open, closed and strobing, and how fast: regular, random and pulse strobes;
- the colour and gobo wheels: colour swatches, and gobo pictures from the `wheels` folder
  (PNG, JPEG or SVG), which the type's devices project in Lit (Live Preview);
- emitters and filters, used to colour what a mode's channels mix;
- the 3D model, used in 3D views, and its overall height;
- the SVG Top views of its base, yoke and head, put together as the plan symbol (otherwise
  an outline sized from the model). Symbols already in a drawing stay as they are
  until you [redraw them](#redraw-symbols-from-gdtf-files).

A beam with a flux and beam angle also gives the type a candela table for
[photometrics](photometrics.md): a model of the lamp, not a measurement.

The original file is kept whole in the drawing, so MVR exports carry it unchanged.

To change a type's data (names, physical data, modes, channels, wheel slots), select a
device of that type and click **Edit GDTF Data…** in Object Info; see
[Lighting devices](lighting-devices.md).

To save a light's type as a `.gdtf` file of its own, select one or more lights and choose
**Production ▸ GDTF ▸ Export GDTF of Selected Lights…**, or click **Export…** in Object Info.
A type that came from a GDTF saves that file, with any edits you made. For any other type
VectorCraft writes one: its modes and channels, with a plain body in place of a 3D model.
Several types go in one folder, and no file already there is written over.

## Add fixture types from GDTF Share

![The GDTF Share window before signing in](../images/gdtf-mvr-share.png)

GDTF Share (gdtf-share.com) holds fixture files published by makers and users. You need
your own free account there.

1. Choose **Production ▸ GDTF ▸ From GDTF Share…** (or click **GDTF Share…** in the
   Resource Manager's fixture section).
2. Type your **User name** and **Password** and click **Sign In**. The password goes only
   to gdtf-share.com; VectorCraft keeps the session, not the password.
3. Search by fixture, maker or mode. Narrow the list with the makers pop-up and
   **Manufacturer files only**.
4. Click **Add** beside a fixture. Each row shows its revision, who uploaded it, the GDTF
   version, the file size and its modes with their footprints.

**Refresh List** fetches the list again; **Sign Out** ends the session.

## Redraw symbols from GDTF files

VectorCraft 0.9.45 and earlier drew some GDTF fixtures' plan symbols with parts missing, at
the wrong size or with outlines that took no fill. To put those right in a drawing, choose
**Production ▸ GDTF ▸ Redraw Symbols from GDTF Files**. It uses the files kept in the
drawing, so you don't need the originals or GDTF Share, and it is one undo step.

It also reads where each lens is, so cells in a grid or a ring fill the right parts of the
body. A symbol that isn't as its file drew it, because you edited it or an earlier version
updated its type, is kept. The status bar says how many were redrawn and kept.

When a fixture type is replaced by a newer revision of its GDTF file, its symbol is drawn
again from the new file. A symbol you edited is kept, and so is one that other types use.

## Import an MVR file

1. Choose **File ▸ Import ▸ MVR…** and pick the file. It is read in the background.
2. The **Import MVR** dialog asks what to take:

| Option | What it does |
|---|---|
| Import Mode | For objects the drawing already has (matched by UUID): **Data and geometry**; **Data only** (patch, numbers, type, focus; devices stay where they are, other objects are left as they were); or **Geometry only** (where they are and their shape; devices keep their data). |
| Update existing objects only | Only objects already in the drawing are updated; nothing new comes in. |
| Bring in | **Lighting devices**; **Positions, truss, hoists and rigging points**; **Other scene objects (scenery, geometry, symbols)**. |
| Hidden classes | Also bring in objects in classes the file hides. |
| Position | **Keep coordinates**, or **Centre on origin**. |

3. Open **Merge View** to see, before importing, what will be **New** and what
   **Changed** (with the changes listed under each object).
4. Click OK. The import is one undo step, and the status bar sums it up.

What comes in:

- fixtures as lighting devices, with their GDTF types, patch (including several DMX
  breaks), gel colours and the Spotlight data VectorCraft itself wrote;
- where a lamp without pan and tilt points, from the way its body is turned in the file (a
  moving head's place in the file is that of its base);
- focus points;
- trusses as hanging positions measured from their model (a truss sent as a GDTF of its
  own is read from that GDTF's model);
- supports as hoists;
- video screens as screens with their sources;
- scene objects and projectors as 3D objects with their models (3DS or glTF), including
  materials and textures;
- MVR layers as design layers of the same names.

Importing an MVR that came back from a console updates the plot rather than adding a
second copy, because objects are matched by UUID. What the file doesn't carry stays as it is in the drawing: a truss's
numbering and hire price, a hoist's rigging origin and house point, a focus point's notes.

A light with **On Surface** goes out at its real height, deck included, and comes back onto its deck. In a new drawing
it has that height with On Surface off.

If the other program left out VectorCraft's own data, trusses, bridles, stands and LED tape stay where they are. The
status bar says when a truss is somewhere else in the file; move it in the drawing if that is where it belongs.

### Fixtures without their GDTF

Some programs name a fixture's GDTF file in the MVR and don't put the file in, or put in one
that has a body and no DMX channels. VectorCraft then looks for the same maker and model in
its own library, or for the fixture's name if the file says no more than that. It never takes
a model that is only similar. The fixture keeps its address, ID, name and place, and the
status bar says how many were found.

- **In a guessed mode:** the library has no mode of that name or number of channels, so the
  fixture has the model's mode of the same number, or its first one. Check it in Object Info.
- **Drawn as generic lights**, or **with the body in the file:** the library doesn't have the
  model. Import its GDTF file and choose that type in Object Info.

If you import the same MVR again, the types and modes you corrected stay.

### GDTF files that don't fit

Some programs put in a GDTF file that is of little use. WYSIWYG and grandMA3 may leave its channels without names, and Vectorworks
gives its own symbols the same four channel names whatever the fixture is. Before such an MVR comes in, **Check the Fixtures in
This MVR** lists each type where:

- the file doesn't say what the channels do,
- it has no mode of the name in the MVR,
- it calls itself another fixture,
- it has more channels than there are before the next fixture's address, or
- it can't be read or has no channels, and the library has the fixture.

For each, choose the library's fixture or the file in the MVR, and the mode. What fits best is chosen already: the library's
fixture if it is the same model with a mode of the same name or number of channels, and otherwise the file. Click **OK** to
import, or **Cancel** to leave the drawing as it was. You can change a type later in Object Info.

## Lasers, LED walls and aiming in MVR

- **Lasers** go out as fixtures with a generated GDTF and come back as lasers ([Lasers](lasers.md)).
- **LED tape** goes out as a fixture for each feed or universe and comes back as tape ([LED tape](led-tape.md#export)).
- **Water jets, flame projectors and pyro** go out as fixtures with a generated GDTF per kind and come back as effect devices with their type, DMX patch and settings ([Effects](effects.md#mvr)).
  That GDTF has not yet been opened in another program.
- **LED walls** keep their tile, pitch, bow, omitted panels and data and power setup
  ([LED walls](led-walls.md)). Another program reads the wall as plain geometry.
- Matching MVR returns can pair fixtures that arrive with new UUIDs by fixture ID, GDTF
  file and mode.
- Exported lighting devices are aimed at their focus points, with pan and tilt in
  Spotlight's own convention.
- For consoles, see [Consoles and exchange](consoles.md).

## Export an MVR file

![The Export MVR options](../images/gdtf-mvr-export.png)

Choose **File ▸ Export ▸ MVR…**. The **Export MVR** dialog has:

| Option | What it does |
|---|---|
| Layer | **All Design Layers**, or one. |
| Object Types | The kinds of object on that layer that go to MVR, each with a count: Lighting Devices, Focus Points, Hanging Positions / Truss, Hoists, Video Screens, Listening Planes and Scene Objects. Untick a kind to leave it out. A device whose position is left out still goes, without the link. |
| Models: Use legacy 3ds format | 3D Studio models with their materials, for older visualisers; glTF otherwise. |
| GDTF: Update GDTF files | See below. |
| Truss: Export truss as GDTF | Each truss goes as a GDTF file with its model and weight (trusses with the same model share a file); otherwise as simple geometry. |
| Mesh Quality | **Auto**, **Low**, **Medium**, **High** or **Very High**. Lower qualities thin the models for smaller files; Auto keeps light models whole and thins heavy ones. |

**Scene Objects** are everything else with a 3D body: stages, decks, walls, floors, roofs, tents and site items, truss
structures, drapes, seating, loudspeakers, projectors, cameras, mirror balls, festoon and equipment. Other programs read
them as plain geometry. Back in the drawing they came from they stay as they were; in a new drawing they are 3D objects.

**Not in the file** lists what MVR has no place for, such as cables and dimensions. **Select Them** closes the dialog and
selects them. The other CAD and 3D exports have the same list.

A hoist on a bridle goes out at its own hook, with the bridle's legs as an object of their own beside it. Back in VectorCraft it is a bridle again.

VectorCraft includes the original GDTF or generates one when needed. Gel colours travel
as MVR colours. VectorCraft user data carries extra fields such as purpose and circuit.
The export omits 2D graphics, annotations and paperwork.

### Cell addresses

You can patch individual cells and leave the unit unpatched. VectorCraft uses
[the MVR address list](https://github.com/mvrdevelopment/spec/blob/main/mvr-spec.md#node-definition-address)
for those patches. Break 0 is the unit. Breaks 1, 2 and so on correspond to individual
cells in order. Patching cells 1 and 3 leaves cell 2 free. The absolute addresses use
512 slots per universe even if you restrict the usable slots in DMX Patch.

If the fixture's mode has several DMX breaks, the addresses are those breaks instead: break 0
is the unit's address and break 1 is **DMX 2** in Object Info. Its cells aren't numbered.

After a console repatches a cell or clears a break, review the address changes in
**Merge View**. On a return to the original drawing, VectorCraft can retain the local
cell layout for the same fixture and mode if the console discarded the extra data.
A new drawing may lack channel names, footprints and trailing unpatched cells without
that data. Check fixtures whose GDTF places several emitters on a single break. The
cell numbers in VectorCraft may differ from the console’s break assignments.

### Update GDTF files on export

Tick **Update GDTF files** to check the drawing's fixture types against GDTF Share before
the file is written:

- Types that came from GDTF are matched by FixtureTypeID and replaced by a newer
  revision. **Sync to** chooses **Manufacturer uploaded data if available** or **The most
  recent data available**.
- Devices with no GDTF get the type of the same name, in the mode they use.
  **Update only lighting devices without GDTF data** limits it to those.

You need to be signed in to GDTF Share. The update runs in the background, as one undo
step, then the export goes ahead.

## Listening planes

Select **Listening Planes** in Export MVR. The default [MVR 1.6 format](https://github.com/mvrdevelopment/spec/blob/main/mvr-spec.md) sends an ordinary 3D surface at ear height. VectorCraft also stores the original settings, fixed measurement positions and results in its own user data. Other applications may discard that information.

Select **Use draft audio format for listening planes** only if the recipient
supports the [MVR audio proposal](https://github.com/mvrdevelopment/spec/pull/179).
It sends a listening surface, the requested X and Y spacing in millimetres and,
when available, an XML file of triangular faces with their frequencies, units,
amplitudes and CIE colours. Local SPL estimates are not measured results.

On return, choose **Data and geometry**. Reimporting the same UUID updates the
plane on its existing drawing layer. When the source layer moves, the surface and
its measurements move together. Expand **Merge View** to check grid changes,
surface rings and the selected frequency before applying an update.

**Data only** updates readings on a matching surface. A frequency map can
arrive without survey points, or points without a map. VectorCraft replaces
each collection that arrives and keeps the other one. A return with no
readings keeps both. A changed surface needs a geometry update.

When you have both, select **Show fixed points** in Object Info to review
the survey. Clear it to see your selected frequency again. Both sets of
results stay in the drawing. **Clear Measurements** removes both.

**Geometry only** keeps the ear height, sampling grid and records. Moving
or reshaping the listening surface clears readings tied to the old surface.
Check the heights, levels and colours in 3D. The frequency
menu shows the band’s class, falling back to the collection class. If the file
has no matching class name, the menu shows its UUID. These labels describe the
analysis and leave the listening plane’s drawing class independent. Reordered
results keep the selected frequency, unit and class when available. If several
classes have the same name, their UUIDs distinguish them. Result files in
subfolders can share a filename when the archive specifies the path. An
ambiguous filename triggers a warning and leaves the existing plane intact.

Returned surfaces can include cut-outs, separate seating banks and internal
height changes. VectorCraft keeps those triangles for the next export and
leaves the gaps clear when computing local coverage. Split vertically overlapping
banks into separate listening planes. The importer accepts up to 4,096 distinct
vertices and 8,192 triangles per plane. Unsupported new surfaces may come in
as ordinary geometry. A broken result file leaves an
existing plane intact. The draft has been tested with generated archives.
Interoperability with an external audio application still needs confirmation.

## MVR-xchange

Open **Production ▸ MVR-xchange ▸ MVR-xchange…**. Use a trusted network.
Other stations can request the published drawing. Choose **Local only**
before starting for a private exchange on this computer. In that mode
use a numeric loopback address such as `127.0.0.1:5801`. Each station
needs a different listening port. Discovery and advertising stay off.

### Share a drawing

1. Check the active tab. Set **Station Name**, **Group** and **TCP Port**.
   **Start MVR-xchange Station** shares a snapshot straight away. In network
   mode the station also attempts to advertise via mDNS. Older drawings may
   need identifiers for matching objects on return. Check out those objects
   first in shared projects.
2. To share later edits, set **Commit comment** and click **Publish Current Plot**.
   The newest snapshot replaces the previous one. Further drawing edits stay
   local until you publish again.
3. To offer that revision, enter the receiving station's listening address in
   **Remote host:port** and choose **Announce Published Plot**. The recipient
   can then request it. **Push to VectorCraft** sends the current drawing
   directly to another VectorCraft station for review.
4. Finish reviewing incoming files before choosing **Stop**. Stopping disconnects
   the station and discards its in-memory snapshot, offers and inbox.
   Closing the window alone leaves the station running.

### Review a return

1. Enter the sender's listening address in **Remote host:port** or use
   **Scan Network** and **Use** in network mode. Choose **Pull Latest MVR**
   or **Pull Revision** beside a particular offer. For a direct upload choose
   **Review Revision** under **Incoming commits**.
2. Check the destination tab and revision. Hover over the title for the path.
   Pick an import mode. For a repatch choose **Data only** and **Update
   existing objects only**. **Merge View** lists proposed changes. If
   nothing matches, change the filters or cancel.
3. Choose **Apply** for one undoable edit. **Cancel** leaves the drawing
   alone and keeps direct uploads queued. If you change drawings, restart
   the station or change a checkout, review the revision again.

## Limits

- Live exchange uses TCP and keeps one published snapshot. Transfers are
  limited to 256 MiB. Confirm compatibility with your receiving application
  on a disposable drawing first. You can also exchange files with
  **File ▸ Import ▸ MVR…**.
- Scene objects VectorCraft doesn't model are skipped on import (the status bar counts
  them).

## See also

- [Lighting devices](lighting-devices.md)
- [Consoles and exchange](consoles.md)
- [Live DMX](live-dmx.md)
- [Live Preview](showcase.md) for live DMX from a console
- [Files](files.md) for every format
- [Opening files](opening-files.md)
