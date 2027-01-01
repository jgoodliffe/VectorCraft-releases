# Label legends

[← Guide](README.md)

A label legend decides which data is written round each lighting device on the plot, and
how: the channel in a circle at the front, the address in a box, the colour and purpose
behind. Labels read the device's fields, so they change when the data does.

## Open the Label Legend Manager

Choose **Production ▸ Lighting ▸ Label Legend Manager…** (⌥⇧⌘L).

![The Label Legend Manager](../images/label-legends-manager.png)

- **Legend shown on plot** at the top picks the drawing's legend: the one every device
  uses unless it has its own. **None** shows no labels. (The same choice is **Label
  legend** in Production Preferences.)
- The **Legends** list on the left holds the drawing's legends. **New** adds an empty
  one, **Duplicate** copies the one picked, **Delete** removes it (there is always at
  least one).
- On the right you edit the picked legend: its **Name**, its labels, and a preview.

Renaming a legend keeps every device that uses it on it.

## Add and arrange labels

Click **Add Label** for each piece of data, then set its row:

| Column | What it sets |
|---|---|
| Field | Choose a custom parameter, a device field (Channel, Unit Number, Color, Purpose, Address…) or an attached record field. |
| Anchor | Where on the device the label is measured from: **Front** (the lens end), **Center** or **Back**. |
| X, Y | The offset from the anchor in printed millimetres. −Y is towards the beam. |
| Container | **None**, **Circle**, **Box**, **Hexagon**, or any symbol in the drawing. |
| Size | Text height in printed millimetres. |
| Turn | Degrees the label and its container are turned anticlockwise. |
| Style | A menu: typeface (Sans, Serif, Mono), **Bold**, **Italic** and **Colour**. The button shows the choice (for example "Sans B ●"). |
| Remove | Takes the label out. |

A symbol container is scaled evenly to cover the text, so you can use your own bubble or
shape. Labels are sized on paper: they print at the same size at any layer scale, and
turn with the device.

### Show a custom parameter

Create a [custom lighting parameter](lighting-devices.md#add-custom-lighting-parameters)
or [import a layout](lighting-devices.md#share-a-layout-between-drawings). In the
Label Legend Manager, click **Add Label**, open **Field** and choose a value
such as *Rental.Daily rate* under **Custom parameters**. Fields hidden in Object
Info remain available. Hover over a field to check its type.

The label follows changes to the device value, group name and parameter name.
If a definition is missing, the manager flags the field as **(missing)** and
leaves its label blank on the plot. Choose another field or restore the
definition to show a label again.

## Lay a legend out in the preview

Under the table, the preview draws the legend round the selected device, or round a
sample ellipsoidal with made-up data when no device is selected, as it prints at 1:50.
It shows the device's own symbol. A label whose field is empty on that device shows the
field's name in grey, so that you can still place it.

- **Click** a label to pick it. Its row in the table is highlighted.
- **Drag** a label to move it; its **X** and **Y** follow. It snaps to the centres of the
  other labels and to the device's two axes, and a dashed line shows what it has lined
  up with.
- With a label picked, the **arrow keys** move it 0.1 mm; hold **Shift** for 1 mm.
- To add a label, choose its field in the menu above the preview, click **Place by
  Clicking**, then click where it goes. It is measured from the nearest anchor. **Esc**
  cancels.
- **Show on** tries the layout on any fixture type in the drawing.
- **−**, **Fit** and **+**, the scroll wheel or a pinch zoom the preview. Drag an empty
  part of it to look elsewhere.

Like the rest of the manager, changes apply to the drawing as you make them, and each
drag is one step to undo. The sample uses the defaults for custom parameters. Select a
real device to check its values and see whether long labels fit.

## Keep labels in place when lights turn

Labels go round with a light when you turn it. Tick **Keep places when turned**, beside the legend's name, to keep them
where they are on the page instead: the channel stays below the light and the colour above it, whichever way it faces.
Labels of lights on a wall are always laid out from the wall.

## Show labels in 3D views

Labels show only in plan until a legend asks for more. Set **In 3D views**, beside the
legend's name, to:

- **Facing the viewer**: the labels stand upright, laid out as in the preview, whichever
  way you look.
- **Flat, as in plan**: the labels lie level. From above they match the plot; they
  foreshorten as the view tips and are left out when seen nearly edge-on, as from the front.
- **Not shown**: the default.

Each label stands at its device's height, with its container, colour, typeface and size.
Hidden layers, classes and objects, Data Visualization and the Clip Cube apply to the
labels as they do to the devices.

Labels are drawn over the model. Tick **View ▸ Labels ▸ Hide Behind Scenery in 3D** to leave out the labels of
lights, screens and tagged objects that are wholly behind a wall, set, drape, screen or building. Lights, pipes,
trusses, hoists and cables never hide a label, and nothing does in Wireframe or through a see-through LED screen.
The choice is saved in the drawing, and 3D viewports and rendered pictures follow it.

On screen, text never shrinks below a readable size: a legend that would be smaller is
enlarged as a whole, and labels that would then cover one another are left out. Every
device's first label (in **Standard**, the channel) is placed before any second one,
nearest first. Zoom in to see the rest.

3D viewports on sheet layers print the labels too, at their printed size. Nothing is left
out there: a device's labels that would cover another's move together to the nearest clear
place, with a thin line back to the device if they go far. Where there is no room they take
the least covered place with a backing behind the text. In a very crowded view a larger viewport scale,
a clip cube or a second legend still reads better. In printed views a flat label's text is
turned and shortened to match its plane but not slanted.

A screen or LED wall can have its label there too: tick **In 3D** beside **Label** in its Object Info.

Pictures have them too. In **File ▸ Export ▸ Render** tick **Label legends** (off unless
you do): the labels are drawn over the picture at its full size, so they stay sharp, and
text never gets too small to read. The picture frames a little wider if a label would
otherwise fall off the edge. As in the 3D view, labels that would cover one another are left out. Dark text with no container gets a white box,
so that it reads on a dark picture. **Export Image ▸ Current view** has the labels as the
view shows them, and a rendered viewport has them as other 3D viewports do.

## Show and hide labels

**View ▸ Labels** lists the kinds of label on the design layers: lights, data tags, hanging positions, hoists and
rigging points, loads, stage, drapes, site and buildings, screens, audio, power and network, seating, and effects.
Untick one to leave its names and figures out of the drawing, in plan, 3D, print and exports. The objects stay. **All
Labels** hides or shows every kind.

- The choice is saved in the drawing, and can be undone.
- A viewport can make its own choice: see [Choose a viewport's labels](viewports.md#choose-a-viewports-labels).
- Notes, dimensions, schedules and signal diagrams are not labels, and always show.

## Give a device its own legend

Select one or more devices and either:

- set **Label Legend** in Object Info to **Drawing's legend**, **No labels** or any
  other legend, or
- choose **Production ▸ Lighting ▸ Assign Legend to Lighting Devices…**, pick **The
  drawing's legend**, a named legend or **No labels**, and click **OK**.

Use this for a different legend on movers, or none on practicals.

## Move labels on the plot

Select a device: each of its labels has a handle. Drag a handle to move that label where
it reads best (labels on the device's centre can be dragged too). Moved labels keep
their offset when the device moves or turns, and keep their printed size.

To do it for a whole plot, choose **Production ▸ Lighting ▸ Arrange Light Labels**. It moves the
labels of the selected lights, or of all of them, that lie on other text or symbols to the nearest
clear place. Labels you can already read stay where they are, as do numbers on a light's body and
the labels of wall lights. A label with no clear place within 12 mm on paper stays too, and the message
at the bottom says how many.

To put them back, click **Reset Labels** in the device's Object Info (shown once a label
has been moved).

## Make a legend from a device

When you have dragged one device's labels into the arrangement you want:

1. Select that one device.
2. Choose **Production ▸ Lighting ▸ Create Label Legend from Lighting Device…**.

3. Enter a name for the new legend. The suggestion is the device's legend with "-1"
   (or the next free number) added. Click **OK**.

A new legend is made from the legend the device shows, with its labels where you dragged
them (a number is added if the name is taken), and the device now uses it with its labels
no longer moved. Use **Assign Legend to Lighting Devices…** to give it to others.

![Labels round devices on the plot](../images/label-legends-plot.png)

## Legends from Vectorworks files

When you open or import a Vectorworks file, symbol definitions kept in a resource folder
called **Label Legends** come in as label legends: each text object in the symbol, named
after a device field, becomes a label at its place and size, with its turn, typeface,
colour and any circle, box or hexagon round it. Each device keeps the legend
it used. A legend with the same name and the same labels as one you already have is
reused; one with the same name and different labels is added under a new name. If the
drawing had no devices yet, the legend most devices use becomes the drawing's. See
[Vectorworks files](vwx.md).

## Plain text labels

**Production ▸ Lighting ▸ Create Labels…** writes a one-off text object under each
selected object instead (its name, type, class, layer or one device field). These don't
update with the data. See [Lighting devices](lighting-devices.md).

## Limits

- Changes in the manager apply at once; there is no Cancel. Use Undo.
- The preview draws the fixture without its cells or accessories.
- From Vectorworks legends: a circle, box or hexagon drawn round a text comes in as its
  container, with the text's turn, typeface family, bold, italic, underline and colour.
  Symbols and other shapes used as containers don't, and a text drawn black takes the
  device's pen.

## See also

[Lighting design overview](lighting.md) · [Lighting devices](lighting-devices.md) ·
[Data visualization](data-visualization.md) · [Records](records.md)
