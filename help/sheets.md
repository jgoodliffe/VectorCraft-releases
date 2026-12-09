# Layers, classes and sheets

[← Guide](README.md)

## Design layers

Design layers hold the drawing. Each has its own scale, so a 1:50 plot and a 1:20 detail
can live in one file. A typical plot has a layer for the venue, one for the stage and
set, and one for lighting.

In **Navigation ▸ Design Layers**, the first column makes a layer active and the second
shows or hides it. **⌘↑** and **⌘↓** step through the layers.

## Classes

Classes cut across layers. They do two jobs:

- **Visibility**: hide or grey a class to show or hide everything in it.
- **Attributes**: a class can carry a pen, fill and line weight, and objects set to use
  class attributes take them.

Classes can be nested (`Lighting-Front`, `Lighting-Side`). **⌘←** and **⌘→** change the
active class.

## Layer and class options

The menu on the View bar decides what you see and can touch outside the active layer:
active only, grey others, show others, show and snap, or show, snap and modify.
**⌥⌘3**, **⌥⌘4** and **⌥⌘9** switch between the common ones. Class Options, next to it,
does the same for classes.

## Saved views

A saved view remembers the view, zoom, layer and class visibility. Make them in
**Navigation ▸ Saved Views** and click one to return to it.

## Sheet layers

Sheet layers are the printed pages, at paper size and 1:1.

![A sheet layer](../images/sheet.png)

1. In **Navigation ▸ Sheet Layers**, click **New Sheet** and choose the paper: A4 to A0,
   Letter, Tabloid, ARCH C to E, or a custom size.
2. Click **Create Viewport…** to put a view of the design layers on the sheet, at any
   scale.
3. Fill in the title block: double-click it to edit the production, drawing title,
   designer, date and revision.

## Viewports

A viewport is a window onto the design layers.

- Each viewport has its own scale, layer and class visibility, so one sheet can show the
  plan and another only the rigging.
- Crop a viewport to any closed shape.
- Add annotations (dimensions, notes) that belong to the viewport.
- A viewport can show a 3D view, and Data Visualization can be set per viewport.

## Section viewports

Draw a section line on the plan, then create a section viewport from it: the sheet shows
the model cut along that line.

![A section viewport](../images/section.png)

## Paperwork on sheets

Schedules, hookups, pulls, keys, worksheets and the cable inventory can be placed on a
sheet. They stay linked to the drawing.

![Paperwork on a sheet](../images/paperwork.png)

## Printing and PDF

- **File ▸ Export ▸ PDF** writes one vector page per sheet at true paper size.
- **File ▸ Print** (⌘P) prints directly.
- **File ▸ Publish…** exports a chosen set of sheets in one go.
- **File ▸ Export** also writes PNG and JPEG images and SVG.

Line weights, text and labels are sized in printed millimetres, so they read the same at
1:25 and at 1:100.
