# Saved views

[← Guide](README.md)

A saved view remembers where you are looking and what is showing, so you can get back to
"the rig from FOH" or "set only, 1:25" in one click. Views are saved in the drawing.

## Save a view

1. Set up the drawing as you want it: pan, zoom, the 3D view, the active layer, which
   layers and classes show, and Data Visualization.
2. Choose **View ▸ Save View…** (or **Save View…** on the View bar's **Saved Views**
   button, or in the Navigation palette's **Saved Views** tab).
3. Type a **Name**.
4. Under **Save:**, untick anything the view should leave alone (all but **Class options** are ticked to start):

   | Option | What it keeps |
   |---|---|
   | Pan, zoom and view (Top/Plan or 3D) | The view centre and zoom, the plan rotation, and the 3D view with its projection and render mode. On a sheet this reads **Sheet LX-1, and the place on it**. |
   | Active layer | Which layer (or sheet) is active. |
   | Layer visibility | Each design layer shown or hidden, and which layers are drawn grey. |
   | Class visibility | Each class visible, invisible or gray. |
   | Layer options | The Layer Options mode (Active Only, Gray Others…). |
   | Class options | The Class Options mode and the active class. VectorCraft 0.9.50 and earlier can't open a drawing that has a view saved with this. |
   | Data Visualization | Which visualization is on. |

5. Click **OK**.

Saving under a name that is already used replaces that view (the dialog says so).

![The Save View dialog](../images/saved-views-save.png)

## Go back to a view

- Click the **Saved Views** button on the View bar and pick the view, or
- in **Navigation ▸ Saved Views**, double-click the view's summary, or select it with its
  radio button and click **Restore**.

Restoring changes only what the view saved. Layer, class and visualization changes are one
undo step. Layers, classes and visualizations deleted since the view was saved are
skipped.

## A place on a sheet

Save a view with a sheet on screen to keep that sheet, the part of it you are looking at and
the zoom: the title block, a detail, a schedule. Restoring it goes to the sheet from anywhere,
and the drawing behind keeps its own view. In the list it reads "Place on sheet LX-1".

If the sheet has been deleted, the list says so. Restoring the view then changes nothing, and
the slide show says so under the view's name.

## Manage views

**View ▸ Saved Views…** (or **Edit Saved Views…** in the View bar's Saved Views menu)
opens the Navigation palette on its **Saved Views** tab. Each row shows the name and a
summary of what the view saves ("Top/Plan, active layer, layers, classes…").

- **Rename**: click the name and type.
- **Redefine**: select a view and click **Redefine** to save the current view into it.
  It keeps its name and the parts it saves.
- **Reorder**: **▲** and **▼** move the selected view. The order is the slide show order.
- **Delete**: select a view and click **Delete**.

In **Tools ▸ Organization…** the **Saved Views** tab also renames, duplicates and deletes
views, and shows each view's active layer and what it saves. **Tools ▸ Batch Rename…** can
rename them all at once.

## Slide show

**View ▸ Slide Show** shows the saved views one after another, in order, with the drawing
filling the window (menus, bars and palettes hidden). Choose:

- **Step with the Arrow Keys**: → (or `Space`, Page Down) for the next view, ← (or Page
  Up) for the one before.
- **Every 5 Seconds** or **Every 10 Seconds**: it moves on by itself. The arrow keys still
  work.

The view's name and number show at the foot. After the last view it starts again. `Esc`
ends the show. You need at least one saved view.

## Saved views on sheets and in output

- **View ▸ Create Viewport…** has a **From view** pop-up (when the drawing has saved
  views). The viewport takes that view's layers, classes (as the viewport's own class
  visibility), Data Visualization and 3D view, and the view's name as its title. See
  [Viewports](viewports.md).
- **File ▸ Export ▸ Image (PNG, JPEG)…** ▸ **Saved views** writes a picture of each view you
  tick. See [PDF and images](pdf-images.md).
- **File ▸ Publish…** can send saved views: each becomes a PDF of the drawing as the view
  shows it (or of its sheet, if the view's active layer is a sheet; a 3D view is fitted to
  a page of the size you choose). See
  [Sheets and printing](sheets.md).

## Limits

- There is no key for Save View….

## See also

- [Layers and classes](layers-classes.md)
- [Viewports](viewports.md)
- [Sheets and printing](sheets.md)
- [3D](3d.md)
