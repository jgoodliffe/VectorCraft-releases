# Label legends

[← Guide](README.md)

A label legend decides which data is written round each lighting device on the plot, and
how: the channel in a circle at the front, the address in a box, the colour and purpose
behind. Labels read the device's fields, so they change when the data does.

## Open the Label Legend Manager

Choose **Spotlight ▸ Lighting ▸ Label Legend Manager…** (⌥⇧⌘L).

![The Label Legend Manager](../images/label-legends-manager.png)

- **Legend shown on plot** at the top picks the drawing's legend: the one every device
  uses unless it has its own. **None** shows no labels. (The same choice is **Label
  legend** in Spotlight Preferences.)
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

### Preview

Under the table, the preview draws the legend round the selected device, or round a
sample ellipsoidal with made-up data when no device is selected, as it prints at 1:50.
The sample uses the defaults for custom parameters. Select a real device to
check its values and see whether long labels fit.

## Give a device its own legend

Select one or more devices and either:

- set **Label Legend** in Object Info to **Drawing's legend**, **No labels** or any
  other legend, or
- choose **Spotlight ▸ Lighting ▸ Assign Legend to Lighting Devices…**, pick **The
  drawing's legend**, a named legend or **No labels**, and click **OK**.

Use this for a different legend on movers, or none on practicals.

## Move labels on the plot

Select a device: each of its labels has a handle. Drag a handle to move that label where
it reads best (labels on the device's centre can be dragged too). Moved labels keep
their offset when the device moves or turns, and keep their printed size.

To put them back, click **Reset Labels** in the device's Object Info (shown once a label
has been moved).

## Make a legend from a device

When you have dragged one device's labels into the arrangement you want:

1. Select that one device.
2. Choose **Spotlight ▸ Lighting ▸ Create Label Legend from Lighting Device…**.

3. Enter a name for the new legend. The suggestion is the device's legend with "-1"
   (or the next free number) added. Click **OK**.

A new legend is made from the legend the device shows, with its labels where you dragged
them (a number is added if the name is taken), and the device now uses it with its labels
no longer moved. Use **Assign Legend to Lighting Devices…** to give it to others.

![Labels round devices on the plot](../images/label-legends-plot.png)

## Legends from Vectorworks files

When you open or import a Vectorworks file, symbol definitions kept in a resource folder
called **Label Legends** come in as label legends: each text object in the symbol, named
after a device field, becomes a label at its place and size. Each device keeps the legend
it used. A legend with the same name and the same labels as one you already have is
reused; one with the same name and different labels is added under a new name. If the
drawing had no devices yet, the legend most devices use becomes the drawing's. See
[Vectorworks files](vwx.md).

## Plain text labels

**Spotlight ▸ Lighting ▸ Create Labels…** writes a one-off text object under each
selected object instead (its name, type, class, layer or one device field). These don't
update with the data. See [Lighting devices](lighting-devices.md).

## Limits

- Labels are drawn in plan only, not in 3D.
- There is no graphical layout editor: set positions by offset in the table, or drag
  labels on a device and use Create Label Legend from Lighting Device….
- From Vectorworks legends, containers, rotation, fonts and colours aren't brought in.

## See also

[Lighting design overview](lighting.md) · [Lighting devices](lighting-devices.md) ·
[Data visualization](data-visualization.md) · [Records](records.md)
