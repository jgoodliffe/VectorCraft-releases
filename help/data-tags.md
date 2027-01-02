# Data tags

[← Guide](README.md)

A data tag is a small label with a leader that shows data from the object it points at: a device's channel, a hoist's asset number, a room's area. The text is filled in live, so the tag stays right as the data changes and follows the object when it moves.

## Tag an object

The **Data Tag** tool is in the **Dims/Notes** tool set. It has no default key.

1. Choose the **Data Tag** tool.
2. In the mode bar, pick what the tag shows (see [Set up the tool](#set-up-the-tool)).
3. Click the object to tag. An empty spot picks nothing; the status bar says "Click an object to tag it".
4. Move the pointer: a preview of the tag follows it. Click where the tag goes.

The new tag is selected, ready to edit in **Object Info**. Data tags cannot themselves be tagged.

The leader points at the insertion point of placed objects (lighting devices, hoists, rigging points, focus points, symbols, loudspeakers, distributors, photometers and table sets) and at the middle of anything else.

## Tag many objects at once

1. Select the objects.
2. Choose the **Data Tag** tool.
3. Click **Tag Selection** in the mode bar.

Every selected object (tags excepted) gets a tag just above it, with the mode bar's settings and its tag style, if one is chosen. The new tags are selected; use **Arrange Data Tags** to spread them out (below).

## Set up the tool

![The Data Tag tool's mode bar](../images/data-tags-tool.png)

The mode bar holds the settings for new tags:

| Setting | What it does |
| --- | --- |
| **Style** | None, or one of the document's tag styles. With a style chosen, the other settings come from the style and are hidden. |
| **Shows** | A preset pop-up and the template text. In the mode bar the lines of the template are typed on one line, separated by `\|`. |
| Shape | None, Box, Rounded Box, Circle or [QR Code](#qr-code-labels). |
| **Text** | The printed text height in mm (0.5 to 20; 2.5 by default). For a QR code this is **Code**, its printed width (20 by default). |
| Text style | The typeface, bold, italic, how lines of different lengths line up, and the tag's own colour and fill. Shown as the typeface's name. |
| **In 3D** | [Shows the tag in 3D views too](#show-tags-in-3d-views). |
| **Leader** | Draws a line from the tag to the object. |
| Leader end | None, Arrow or Dot (shown when Leader is on). |
| **Shoulder** | The leader comes in level to the side of the tag (shown when Leader is on). |

The presets are:

| Preset | Template |
| --- | --- |
| Name | `#Name#` |
| Name and Class | `#Name#` / `#Class#` |
| Channel and Unit | `(#Channel#)` / `#Position# #Unit Number#` |
| Instrument Type | `#Inst Type#` / `#Wattage#` |
| Type and Layer | `#Type#` / `#Layer#` |
| Area | `#Area#` |
| Area and Perimeter | `#Area#` / `#Perimeter#` |
| Cable Route Length | `#Route Length#` |
| Screen | `#Name#` / `#Screen Size#` / `#Resolution#` |
| Model, Weight and Power | `#Model#` / `#Weight#` / `#Power#` |

(`/` marks a new line.) If the template matches none of them the pop-up reads Custom.

## QR code labels

![A QR code label on a light](../images/new-qr.png)

Choose **QR Code** as the tag's **Shape** to draw what the tag says as a QR code that a phone can read. The code
holds the object's own data and changes when the data does. For a label with an asset number, use a
[record field](records.md) such as `#Hire.Asset No#` as the template. For a web page, type its address with the field in it:
`https://example.com/kit/#Hire.Asset No#`.

- The code is always black on white, with the clear margin a reader needs. Keep other objects off it.
- Object Info warns when the squares would print too small for a phone. Make the code larger or its text shorter.
- A code holds up to 666 characters, fewer with accents. Longer text shows "Too long for a QR code".
- To print words beside a code, add a second tag to the same object.
- In Vectorworks files a code is a group of drawn squares, so it no longer follows its object there.

## Write a template

A template is ordinary text with fields between `#` signs. Each line of the template is a line of the tag.

| Field | Shows |
| --- | --- |
| `#Name#` | The object's name, or what it is called (a hoist's name, a device's position and unit number). |
| `#Class#`, `#Layer#`, `#Type#` | Its class, its layer, its object type. |
| `#Area#` | The area of a closed shape, in the document's units. |
| `#Perimeter#` or `#Length#` | The length of a shape, wall, hanging position (pipe or truss) or cable in plan. |
| `#Route Length#` | The 3D length of a cable including its vertical ends, before slack. Blank on cable paths and areas. |
| `#Width#`, `#Height#` | The width and height of its extent. |
| `#Model#`, `#Weight#`, `#Power#`, `#Circuit#`, `#Position#` | Of a screen, projector, loudspeaker, light or signal device. |
| `#Resolution#`, `#Total Pixels#`, `#Cabinets#`, `#Pixel Pitch#` | Of an LED wall. |
| `#Screen Size#`, `#Aspect Ratio#` | Of any screen. |
| `#Capacity#`, `#Hook Height#` | Of a hoist or rigging point. |
| `#Origin#`, `#Up / Down Stage#`, `#Left / Right#` | The [rigging origin](rigging.md#rigging-origins) a hoist or rigging point is measured from, and how far it is from it. |
| `#Channel#`, `#Unit Number#`, `#DMX Address#` … | Any lighting device field, by its label as in Object Info. |
| `#Record.Field#` | A record field, such as `#Rigging Hire.Asset No#`. See [Records](records.md). |
| `#Plug-in.Parameter#` | For a plug-in object, a parameter of its script by name (its own value or the script's default). |

Field names are not case-sensitive. A few rules help:

- A line whose fields are all empty is left out, so a device with no colour drops a `#Color#` line instead of showing a blank one.
- A field the tag doesn't know stays as typed (`#Chanel#`), so a typing mistake shows on the drawing.
- A tag with nothing to show draws `-`. A tag whose object has gone draws `?`.

The **Hoist Floor Mark** preset gives a hoist's name, its capacity and where to mark it on the floor.

The Area and Area and Perimeter presets make live area labels for rooms and zones drawn as closed shapes.

## Edit a tag

Select a tag to see its fields in **Object Info**:

| Field | What it does |
| --- | --- |
| Tags | The object it points at, with its layer. |
| Style | None or a tag style; **New Style** makes one from this tag. |
| Preset | Puts a preset template in Shows. |
| Shows | The template, on as many lines as you like. |
| Add Field… | Adds a field on a new line: Name, Class, Layer, Type, every device field and every field of every record format in the document. |
| Shape, Text Size (mm), Text Style, In 3D Views, Leader, Leader end, Shoulder | As in the mode bar. |
| Offset X, Offset Y | Where the tag sits from its object. |

You can also drag a tag with the Selection tool. It keeps that offset when its object moves.

## Tags and their objects

- Move an object and its tag follows. Move both together and the tag moves once, not twice.
- Rotate or mirror a tag with its object and the tag moves round, but its text stays upright.
- Duplicate an object together with its tag and the copy gets its own tag. Duplicate a tag on its own and the copy still tags the original object.
- Delete an object and its tags are deleted with it.

New tags go in the class set for data tags in **File ▸ Document Settings ▸ Production Preferences…** (Classes ▸ Data tags), whatever class is active.

## Share settings with a tag style

A tag style holds a template, shape, text size, text style, leader, leader end and shoulder, and whether its tags show in 3D views. Every tag of a style changes when any one of them is changed.

To make a style:

- Select a tag and click **New Style** next to Style in Object Info. The style is named Tag Style 1, Tag Style 2 and so on. Or
- Select one tag and choose **Tools ▸ Utilities ▸ Create Data Tag Style…**, type a name and confirm. A style of that name already in the document is replaced.

To use a style:

- Pick it from **Style** in the Data Tag tool's mode bar before you click, or
- Pick it from **Style** in a tag's Object Info. The tag takes the style's settings; its object and position stay.
- In the **Resource Manager**, use a tag style (**Use with Data Tag**) to choose the Data Tag tool with that style.

With a style chosen, Object Info says "Changes here change every tag of this style". To change one tag on its own, set its Style to None first: it keeps the settings it has.

Tag styles are listed under **Tag Styles** in the Resource Manager, with how many tags use each. Rename a style there (its tags follow) or delete it (its tags keep their settings as their own). Tag styles in other files can be imported from the Resource Manager's other files. See [Resource Manager](resource-manager.md).

## Arrange data tags

**Tools ▸ Utilities ▸ Arrange Data Tags** moves tags so they don't overlap each other or the drawing.

- With tags selected, it moves those. With objects selected, it moves their tags too.
- With nothing relevant selected, it moves every tag in the document.

Each tag tries spots round its object, nearest first, in eight directions (up and to the right first), then further out, and takes the first spot that is clear of other tags and of every other object on its layer. If nothing round it is clear of its own object (a large object), it settles for a spot that overlaps only that. Tags arranged earlier in the run keep their spots. The status bar says how many moved. It is one step to undo.

## Tag through a viewport on a sheet

On a sheet layer you can tag what a viewport shows, without going into the design layer:

1. Make the sheet layer active.
2. Choose the **Data Tag** tool and click an object inside a viewport.
3. Click where the tag goes on the sheet.

The tag lives on the sheet layer. Its leader follows the object where the viewport shows it, so moving the object or the viewport keeps it pointing right. If the object or the viewport is deleted, so is the tag. Only plan viewports work this way (not 3D camera viewports), and only objects on layers and in classes the viewport shows can be picked. See [Viewports](viewports.md).

Magic sheets use the same kind of tag, pinned in place with no leader, to show each device's channel. See [Paperwork](paperwork.md).

## Show tags in 3D views

Tick **In 3D** in the mode bar, or **In 3D Views** in Object Info. The tag stands upright over the top of its object, with its leader coming down to it, whichever way you look.

- On screen, a tag that would cover a nearer one is left out until you zoom in. 3D viewports on sheets print every tag, stacked where they would overlap.
- A tag disappears with its object: when its layer or class is hidden, or a clip cube or section cuts it away.
- Tags on sheets and magic sheet tags stay flat.

## Limits

- A tag with no colour or fill of its own takes them from the **Attributes** palette, white when it has no fill. Its line weight always comes from there. A QR code is always black on white.
- In 3D, tags are drawn over scenery in front of their object, and their offset in plan isn't used.
- `#Area#` works on closed drawn shapes only; there are no wall, space or slab area fields.
- Fields can't do arithmetic or formatting (no prefixes or rounding rules per field).

## See also

- [Records](records.md)
- [Worksheets](worksheets.md)
- [Dimensions and notes](dimensions-notes.md)
- [Lighting devices](lighting-devices.md)
- [Sheets](sheets.md)
