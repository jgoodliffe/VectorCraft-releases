# Plan rotation

[← Guide](README.md)

Plan rotation turns your view of the design layers so that a part of the drawing set at
an angle (a thrust stage, a rig at 30°, a venue that isn't square to north) lies square
to the screen while you work on it. It turns the view only: the objects stay where they
are in the drawing.

![A plan rotated 30°](../images/plan-rotation-30.png)

## Rotate the plan

Use any of these:

- **View ▸ Plan Rotation ▸ Rotate Plan…** opens the **Rotate Plan** dialog. Type the
  **Rotation** in degrees (counter-clockwise is positive, from −180° to 180°), or click
  0°, 90°, −90° or 180°, then click **OK**.
- **View ▸ Plan Rotation ▸ Rotate Plan to Selection** lays the selected object level on
  screen. Select one line, wall, hanging position, rectangle, rounded rectangle, oval,
  text or polyline first (a polyline is laid level along its first segment). The plan
  turns the least way, so the object reads left to right.
- The **Plan Rotation** group on the View bar has a **Rotate Plan…** button (highlighted
  while the plan is rotated) and an angle field: drag in it or type an angle.
- With a trackpad, turn two fingers on it, if you have turned on **Two-finger trackpad
  rotation turns the plan** in **VectorCraft ▸ Preferences ▸ Interactive** (off to start
  with).

The view turns about the centre of the window, so what you were looking at stays in
the middle.

![The Rotate Plan dialog](../images/plan-rotation-dialog.png)

## Go back to square

- **View ▸ Plan Rotation ▸ Unrotated Plan** shows the plan square to the drawing for a
  while without forgetting the rotation. Choose it again (it has a check mark while on)
  to go back to the rotated view.
- **View ▸ Plan Rotation ▸ Clear Plan Rotation** sets the rotation back to 0°.

Both are greyed when the plan isn't rotated.

## What follows the rotation

Everything you see and do on screen in Top/Plan follows the turned view:

- the drawing, the page and its grid, text and the origin marker;
- the rulers (they measure across and up the screen) and the navigation graphic's X and
  Y axes;
- marquee selection (the box is square to the screen);
- Shift-constrained angles while drawing (in steps square to the screen);
- the data bar's angle, shown and typed as it points on screen, with the rotation shown
  in the status bar beside X and Y (see [The data bar](data-bar.md));
- the Rectangle, Rounded Rectangle and Oval tools, which draw boxes square to the screen
  (so the objects come out turned in the drawing);
- new text, which is placed level on screen;
- the arrow keys (panning, and ⇧ or ⇧⌘ arrows moving the selection) and panning with the
  mouse.

## What doesn't

- **Sheet layers** are never rotated, and neither are **3D views**. The Plan Rotation
  commands and the View bar field are greyed there.
- **Undo** leaves the rotation alone: it isn't a change to the drawing.
- The **Modify ▸ Move ▸ Nudge** commands move along the drawing's own X and Y, not the
  screen's.
- Smart-point guides and the grid snap run along the drawing's X and Y.

## Saved with the drawing

The rotation is kept in the file, so the plan opens turned as you left it. Saved views
keep it too (see [Saved views](saved-views.md)), as do Previous View and Next View.
Unrotated Plan is not kept; it lasts until you turn it off or close the drawing.

## Limits

- A viewport crop on a rotated plan clips to the turned box's extent, not the turned box
  itself.

## See also

- [The workspace](workspace.md): the View bar
- [Saved views](saved-views.md)
- [Viewports](viewports.md)
