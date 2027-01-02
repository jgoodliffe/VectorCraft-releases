# Walls, doors and windows

[← Guide](README.md)

Draw the venue: walls that join themselves at corners, doors and windows set into them,
and wall and door styles kept as resources. The tools are in the **Building Shell** tool
set: **Wall** (`9`), **Door** (⌥⇧D) and **Window** (⌥⇧W).

![A wall with a glazed entrance and a window, in 3D](../images/walls-entrance-3d.png)

## Draw walls

1. Pick the **Wall** tool (`9`).
2. On the **Tool bar**, choose **Straight**, and either a **Style** or (Unstyled) the
   **Components**, **Thickness** and **Height**.
3. Click where the wall starts, then click each corner. Each click ends one wall and
   starts the next.
4. Double-click or press **Return** to finish.

Hold **Shift** to keep each wall to set angles, and press **Tab** to type an exact length
and angle in the [data bar](data-bar.md). ⌫ takes back the last click.

### Curved walls

Choose **Arc** on the Tool bar, then:

1. click the start of the curved wall;
2. click its end;
3. click a point the curve passes through (up to a half circle).

The next curved wall starts where this one ended. A curved wall's **Curve** in Object
Info sets how far it bows, and **Radius** shows the radius.

### How walls join

Walls on the same layer join as you draw them, and stay joined as either one moves:

- walls whose ends meet mitre into an **L**; three or more meeting at a point share it;
- a wall that ends on another wall's side butts against its face in a **T**, and the face
  is opened there;
- walls that cross mid-span open each other's faces in an **X**.

The lines inside a join aren't drawn, so joined walls read as one outline. Curved walls
join end to end too (mitred along the curve), and a wall can butt onto a curved wall's
face or a tapered wall's slanted face.

![A curved wall joined between two straight walls](../images/walls-curved-join.png)

### Join two walls that don't meet

Select the two walls and choose **Modify ▸ Join** (⌘J). Their ends move to where their
centre lines meet: a wall whose end is near the crossing (or short of it) ends there, and
a wall the crossing is well inside carries on through, so they meet in an L or a T. The
status bar says which. If they already cross, they are
already joined as an X.

## Change a wall

Select a wall to see it in **Object Info** (⌘I):

| Field | What it does |
| --- | --- |
| **Wall Style** | The style it follows, or Unstyled |
| **Start X/Y**, **End X/Y**, **Length** | Where its ends are. A curved wall keeps its shape when its length changes |
| **Curve** | How far the wall bows (0 is straight) |
| **Thickness** | Its thickness (worked out from the components when it has them) |
| **Tapered** | Straight walls: **Thinner or thicker at the end**, with **Thickness at End** |
| **Curtain Wall** | **Glass in a grid of mullions**: **Mullions Every** along it, **Transoms Every** up it |
| **Ends** | Straight walls: **Round caps** finish free ends in a half circle |
| **Cap Angles** | Straight walls without round caps: start and end cut askew, up to 75° from square |
| **Height**, **Bottom Z** | How tall it is and where its base is |
| **Top** | Straight walls: **Level**, **Sloping** or **Gable** (see below) |
| **Components** | The layers it is built from (see below) |
| Doors and windows | Each opening's settings, with **Add Door** and **Add Window** |

You can also reshape a wall by its handles like any object.

### Sloping and gabled tops

A straight wall's **Top** can be:

- **Level**: flat at **Height**;
- **Sloping**: from **Height** at the start to **Height at End** at the end;
- **Gable**: rising to **Peak Height** at **Peak Along** (a percentage of its length).

The top is cut to match in 3D.

### Components

Components are the layers a wall is built from, such as board, stud and board. They draw
as parallel bands, each with its own fill.

- Pick a ready-made set from **Components** in Object Info (or **None**).
- Each row has a name, a thickness, a **Fill this layer** tick with its colour, an **Its
  own line colour** tick, and **−** to remove it.
- **Add Component** adds a layer on the wall's right face.

The wall's thickness is the sum of its components.

## Wall styles

A wall style holds a height, thickness and components under a name. Walls linked to a
style change when the style changes.

New drawings come with a few starter styles, including **Stage Flat (50mm)**.

### Use a wall style

- For new walls: pick it from **Style** on the Wall tool's Tool bar, or click it in the
  Resource Manager's **Wall Styles** list.
- For existing walls: select a wall and pick it from **Wall Style** in Object Info.

### Make or edit a wall style

1. In the **Resource Manager**, expand **Wall Styles**.
2. Click **+ New Wall Style…**, or **Edit…** beside a style. **Dup** duplicates one and
   **×** deletes it (its walls become unstyled).
3. Set the **Name**, **Height** and **Components**. **+ Add Layer** adds a component; each
   has a thickness, fill, line colour and a class (or the wall's class).
4. Save. The status bar says how many walls were updated.

Wall styles are also in the **Resource Browser** (⌘R), where **Draw Walls** picks the
Wall tool with that style.

## Put in doors and windows

1. Pick the **Door** tool (⌥⇧D) or the **Window** tool (⌥⇧W).
2. Set it up on the Tool bar:
   - **Style**: a door or window style, or Unstyled;
   - **Width** and **Height**;
   - doors: **Hinge at start** or **Hinge at end**, and **Double** for a pair of leaves;
   - windows: **Sill** height.
3. Move over a wall: a preview shows where it will go.
4. Click. For a door, click on the side of the wall the door should open to.

![The same entrance in plan: door swing, sidelight glazing and window](../images/walls-entrance-plan.png)

The door or window is cut out of the wall in plan and 3D: a door with its leaf and swing
arc, a window with its frame and glazing. If it doesn't fit (too wide, or it overlaps
another opening), the status bar says why.

Doors and windows belong to their wall. Select the wall to change them in Object Info,
where each is listed as Door 1, Window 1 and so on, with **Remove** beside it.

### Door and window settings

| Field | Doors | Windows |
| --- | --- | --- |
| **Style** | ✓ | ✓ |
| **Centre from Start** (along the wall), **Width**, **Height** | ✓ | ✓ |
| **Sill** | | ✓ |
| **Swings to** (Left or Right), **Hinge** (Start side or End side) | ✓ | casement, awning |
| **Double** / **Pair** | ✓ | casement |
| **Sidelights**: glazed panels of this width either side | ✓ | |
| **Panes**: how many across and up, divided by glazing bars | | ✓ |
| **Opens**: Fixed, Casement, Awning, Double-Hung or Sliding | | ✓ |
| **Open (3D)**: how far the leaf or sash stands open in 3D | degrees | degrees or % |
| **Transom**: a glazed panel of this height across the top | ✓ | ✓ |
| **Frame**: the frame's width | ✓ | ✓ |

In plan the frames, sidelight glazing and mullions are drawn, and a casement shows its
swing. In 3D a door's leaf stands open at its angle. Each window sash has its own frame
round its glass and turns or slides open by the amount set: casement and awning by an
angle, double-hung and sliding by a percentage.

![Window sashes: casement, awning, double-hung and sliding, open in 3D](../images/walls-sashes.png)

### Doors and windows on their own

A door or window can also stand on its own, in no wall (for example, from an imported
Vectorworks file). It draws as it would in a wall as thick as its **Jamb Depth**. Its
Object Info has **Style**, **Width**, **Height**, **Sill** (windows), **Jamb Depth**,
**Z**, **Rotation**, and **Swings to**, **Hinge** and **Double** for doors and casement
windows.

## Door & Window Styles

A door or window style holds a size, sill, leaves, sidelights, transom, frame, panes and
sash. Doors and windows of a style change with it but keep their own place, swing, hinge
and opening angle.

New drawings come with a catalogue of 13 common doors and windows, from Single Door 826
and Double Door 1626 to Casement 600, Double-Hung 900 and Picture Window 2400.

- **Pick a style**: from **Style** on the Door or Window tool's Tool bar, or in a door's
  or window's Object Info.
- **Make a style**: choose **New Style from This…** at the foot of the same **Style**
  pop-up. The door or window's current settings become a new style, linked to it.
- **Unlink**: choose **Unstyled**. Changing any of a styled door's settings in Object
  Info also unlinks it, keeping the new settings.
- **Manage styles**: in the **Resource Manager**, expand **Door & Window Styles**. Rename
  a style by typing in its name, change its width, height and (windows) sill, or click
  **Duplicate** or **Delete**. Deleting a style leaves its doors and windows with their
  settings, unstyled.

## Vents, panels and wall plates

A symbol set to **Goes in walls** becomes part of the wall you place it on, and can cut an
opening in it. See [Symbols that go in walls](symbols.md#symbols-that-go-in-walls).

## Make a room from a shape

**Production ▸ Event ▸ Create Room…** builds a room's walls round the selected shape (or
a typed size), with a **Room name**, **Walls** (a wall style or Plain wall with a
**Thickness**), **Ceiling height** and an optional **Floor slab** and **Ceiling**. The walls can stand on,
inside or outside the line. See
[Event design](event-design.md).

**Modify ▸ Create Objects from Shapes…** can also put walls along selected lines,
polylines and rectangles. See [Modify menu](modify.md).

## Schedules

A **Door and Window Schedule** lists the drawing's doors and windows. Place it on the
active layer with **Production ▸ Lighting Reports ▸ Place Report on Layer ▸ Door and
Window Schedule**; see [Paperwork](paperwork.md).

## Limits

- The Door and Window tools only place into walls; they can't place a door or window on
  its own.
- Sloping and gabled tops, tapered walls, round caps and angled caps are for straight
  walls only.

## See also

- [Tool set: Building Shell](tools-building-shell.md)
- [Event design](event-design.md)
- [3D views](3d.md)
- [IFC](ifc.md)
