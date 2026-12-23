# Organization dialog

[← Guide](README.md)

The **Organization** dialog lists the drawing's classes, design layers, sheet layers,
viewports, saved views and references in one place, so you can rename, restyle, show,
hide and tidy them together.

## Open it

- Choose **Tools ▸ Organization…** (⇧⌘O), or
- click **Organization…** at the top of the **Navigation** palette. It opens on the tab
  that matches the Navigation tab you were on.

![The Organization dialog on the Classes tab](../images/organization-classes.png)

The dialog works on a copy of the drawing. Nothing changes until you click **OK**, and
everything you did goes in as one undo step. **Cancel** (or `Esc`) throws it all away.

## Tabs

| Tab | Lists | Detail columns |
|---|---|---|
| Classes | The class tree | Use, Tags, Fill, Pen, Line, Thickness, Markers, Opacity |
| Design Layers | Design layers, top first | Use, Scale, Elevation, Opacity, Story |
| Sheet Layers | Sheet layers | Use, Number, Page |
| Viewports | Every viewport on the sheets, as "name (sheet)" | Scale, Layers |
| Saved Views | Saved views | Active Layer, Saves |
| References | Referenced files | Layers, Update |

**Use** is how many objects are in the class or on the layer.

## Details and Visibilities

The switch at the top left changes the list:

- **Details** shows every column.
- **Visibilities** shows only the visibility and the name, for quick show-and-hide work.

On the Classes and Design Layers tabs the **Visibility** column has three cells: visible,
invisible and gray. Click one to set it. On a class branch it sets every class in the
branch; a branch whose classes differ lights none.

![The Design Layers tab](../images/organization-layers.png)

## Find what you want

- **Search** keeps rows whose name contains the text (any case). On the Classes tab the
  branches above a match stay.
- **Filter** shows **All**, **Used**, **Unused**, **Visible** or **Invisible** rows, or one
  of your saved filters.
- On the Classes tab, click ▾ / ▸ on a branch to fold it, or use **Expand All** and
  **Collapse All**.

### Saved filters

1. Click **Manage Filters…**. A pane opens under the list.
2. Click **New Filter**. It starts with the search text you have typed.
3. Set its **Name**, **Name contains**, **Class tag** (classes carrying that tag; other
   tabs ignore it) and **Showing** (**Any**, **Used**, **Unused**, **Visible**,
   **Invisible**).
4. Click **Done**. The filter is now in the **Filter** pop-up.

Filters are saved with the drawing. **Delete** in the pane removes one.

![Manage Filters](../images/organization-filters.png)

## Change things

Select a row, then use the buttons under the list:

| Button | Does |
|---|---|
| New… | A new class, design layer or sheet layer (A3 landscape) with an unused name, open for editing. Only on those three tabs. |
| Edit… | Opens the edit pane for the selected row (or double-click the row). |
| Duplicate | Copies a class, a layer (with its objects) or a saved view under a new name. |
| Delete | Deletes the selected row. A deleted class's objects move to **None**; a deleted layer takes its objects with it. |
| Preview | Shows the changes in the drawing while the dialog stays open. **Cancel** still puts the drawing back. |

The edit pane has **Name** for every tab except References, plus:

- **Classes**: **Tags** (separated by commas) and the class's graphic attributes.
- **Design Layers**: **Scale 1:**, **Elevation** and **Opacity**.
- **Sheet Layers**: **Sheet number**.
- **References**: the file's path and **Update when the drawing opens**.

Click **Done** to close the pane.

New viewports are made with **View ▸ Create Viewport…** and new saved views with **View ▸
Save View…**. On the References tab, **References…** applies the dialog and opens the
References dialog (see [References](references.md)).

## Class tags

Tags group classes across the name tree. Give a class tags in its edit pane, then:

1. On the Classes tab, click **Class Tags List…**.
2. The pane lists every tag and how many classes carry it.
3. Click a tag to rename it in every class, or **Delete** to take it off every class.

Use a tag in a saved filter's **Class tag** to list just those classes.

## Limits

- **Delete** doesn't ask first; **Cancel** undoes everything since the dialog opened.
- The Design Layers edit pane has no Story; set it in the Navigation palette.
- Class markers and text styles are set in the Navigation palette (right-click ▸
  Attributes), not here.

## See also

- [Layers and classes](layers-classes.md)
- [Saved views](saved-views.md)
- [Sheets and printing](sheets.md)
