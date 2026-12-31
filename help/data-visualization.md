# Data visualization

[← Guide](README.md)

Colour the drawing by its data (purpose, wattage, circuit, class, a record field) without
changing any object. A visualization is a saved set of rules: switch one on for the
drawing, and give each sheet viewport its own.

![Devices coloured by purpose](../images/dataviz.png)

## Switch a visualization on

The **Visualization** group of the View bar has a Data Visualization pop-up. Choose a
visualization in it to colour the drawing, or **None** to go back to normal. Switching is
one undo step.

While one is on, its key shows in the bottom-left corner of the drawing area: the
visualization's name, what it colours by, and a swatch for each value (up to 24, then
"…and *n* more"). The on-screen key doesn't print; see [Print the key](#print-the-key).

The colours apply to design layers on screen, in 3D views, and in SVG and DXF exports.
Objects inside groups are coloured too.

The sample lighting plot has two visualizations, **Purpose** and **Wattage**.

## Make a visualization

![The Data Visualization window, with the key on the drawing](../images/data-visualization-window.png)

Choose **Edit…** in the View bar pop-up to open the **Data Visualization** window. The
left side lists the visualizations ("(on)" marks the one shown); **New**, **Duplicate** and
**Delete** are below it. Deleting one puts the drawing and any viewport using it back to
normal.

On the right, for the selected visualization:

| Setting | What it does |
|---|---|
| Show on the drawing | Switches this one on (the same as choosing it in the View bar). |
| Name | Its name, as listed in the View bar and in viewports. |
| Colour by | What it looks at: **Class**, **Layer**, **Object Type**, any **Lighting Device** field, or any field of the file's record formats. Changing it starts the colours again from the values in the drawing. |
| Override | What takes the colour: **Fill**, **Pen**, and **Text** (text objects and device labels of matching objects). In 3D, a filled object loses its material, so the colour is the one in the key. |
| Line weight | Tick to give matching objects a pen weight (0.05 to 2 mm). |
| Line style | The object's own, or a set line style. |
| Other objects | How objects that aren't coloured draw: **Draw normally**, **Gray**, **Use colour** (pick it beside the pop-up) or **Hide**. |

### Colour each value

With **Each value**, every value found gets its own colour. A new visualization starts
with the values now in the drawing.

- Click a swatch to change its colour; edit the text to change which value it matches.
- Each row can have its own pen weight (tick the box) and line style, or use the
  visualization's.
- **Remove** drops a value; objects with it draw as other objects.
- **Add Values from Drawing** gives a colour to every value that has appeared since;
  colours you've set stay.

### Colour number ranges

With **Number ranges**, values are read as numbers ("750W" counts as 750) and coloured by
range. Click **2**, **3**, **4**, **5**, **6** or **8** to split the drawing's lowest to
highest value into that many equal ranges, then adjust each range's **From** and **To**,
colour, pen weight and line style.

## Colour only some objects

Conditions limit which objects are coloured; the rest draw as other objects.

1. Under the settings, click **Add Condition** beside "Only objects where". A condition
   "Object Type is Lighting Device" appears.
2. Choose what it tests (the same choices as Colour by), the test (**is**, **is not** or
   **contains**) and type the value. Case doesn't matter.
3. With more than one condition, choose **all are true** or **any is true**.
4. Click **Add Group** for a nested group of conditions with its own all/any choice.
   Groups can hold groups. **Remove Group** takes one out.

An object with no value for what a condition tests only passes **is not**.

With no conditions, every object is considered ("(every object)").

## Use a visualization on a sheet

Each sheet viewport chooses its own visualization, independent of the drawing's:

1. Select the viewport.
2. In Object Info, pick one in **Data Visualization**.

So a sheet can show "colour by purpose" while you work with "colour by circuit" on
screen.

### Print the key

- In the viewport's Object Info, tick **Key** beside its visualization. The key prints in
  the viewport's top-left corner.
- Or choose **Place Key** in the View bar pop-up. A key object goes on the active layer
  (design layer or sheet) in the middle of the view, and is selected. In its Object Info,
  **Visualization** chooses which one it shows; **The one shown** follows whatever is
  switched on. The key follows renames.

## Saved views

**View ▸ Save View…** can save the Data Visualization with the view, so restoring the view
switches it back on. See [Saved views](saved-views.md).

## Limits

- The on-screen key lists the first 24 values only.
- Conditions compare text: there is no "greater than" test; use Number ranges for that.

## See also

- [Lighting devices](lighting-devices.md) for the fields you can colour by
- [Records](records.md) for record fields
- [Viewports](viewports.md)
- [Workspace](workspace.md) for the View bar
