# Scripts, plug-ins and node scripts

[← Guide](README.md)

Automate repetitive work with short scripts, add your own tools, and make parametric plug-in objects that redraw from their Object Info fields. Scripts are written in a small Python-style language or wired together as nodes, much as with Marionette in Vectorworks.

## The Scripts window

Choose **Tools ▸ Plug-ins ▸ Scripts…** to open the **Scripts** window. Scripts are saved in the drawing.

![The Scripts window with the sample's Riser plug-in object](../images/scripts-window.png)

The list on the left shows the drawing's scripts; a ◆ marks one that draws a plug-in object. Below it:

| Button | What it does |
|---|---|
| **New Command** | A script that runs once over the drawing. |
| **New Plug-in Object** | A script that draws an object from its parameters. |
| **New Node Script** | A command built from nodes (see [Node scripts](#node-scripts)). |
| **New Node Plug-in** | A plug-in object drawn by nodes. |
| **Delete** | Removes the selected script. |
| **Save to Library** | Copies the script into the shared script library. |

On the right you edit the script: its **Name**, its parameters, the code, and **Save**. A command has **▶ Run** (saves, then runs it as one undo step); a plug-in object has **Place in Drawing** (saves, then places one at the centre of the view). Anything the script prints, and any error with its line number, appears in the output pane. Open **Reference** at the bottom for a summary of everything a script can call.

New scripts start with a working example, so you can press **▶ Run** or **Place in Drawing** straight away and change it from there.

If you rename a plug-in object script, the objects already placed from it follow the new name.

## Commands on the menu

Tick **On the menu** beside a command and click **Save** to list it in **Tools ▸ Script Commands**. **Tools ▸ Quick Search…** finds it there too.

- To give it a shortcut, click the box after **Key** and press the keys, then click **Save**. Use a key with `⌘` (`Ctrl` on Windows) or a function key. **Clear** takes the key away.
- A key VectorCraft or another script already uses is refused, and the window says what has it. If you later give that key to one of VectorCraft's own commands, the script loses it.
- For a command you want in every drawing, save it to the library and tick **Menu** beside it in the **Library** list. It runs without being added to the drawing. If the drawing has a command of the same name on its menu, that one is listed instead.
- To run it from a button, open the [Script Palette](palettes.md#script-palette).
- To put it in a menu of your own, use the **Menus** tab of the [Workspace Editor](workspaces.md#menus).
- When the **Scripts** window is closed, the last line a command prints shows in the status bar.

## The language

Scripts look like Python. Indentation marks blocks, and `#` starts a comment.

- Values: numbers, `'text'` or `"text"`, `True`, `False`, `None`, and lists `[1, 2, 3]`. `pi` is π.
- Statements: `if` / `elif` / `else`, `while`, `for x in list:`, `def name(a, b=1):` with `return`, `break`, `continue`, `pass`. A short body can sit on the same line: `if x > 0: n += 1`.
- Assignment: `=`, `+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=`. You can assign to a list item: `xs[0] = 5`.
- Operators: `+ - * / // % **`, `== != < <= > >=`, `in`, `not in`, `and`, `or`, `not`. Indexes count from 0; a negative index counts from the end.
- Built-in functions: `print`, `len`, `range`, `str`, `int`, `float`, `bool`, `abs`, `round`, `floor`, `ceil`, `sqrt`, `sin`, `cos`, `tan`, `atan2`, `hypot`, `min`, `max`, `sum`, `sorted`, `type`. Angles are in degrees.
- List methods: `.append` `.extend` `.pop` `.insert` `.sort` `.reverse` `.index` `.count`.
- Text methods: `.upper` `.lower` `.strip` `.split` `.join` `.replace` `.startswith` `.endswith`.

Lengths are in millimetres and angles in degrees, anticlockwise. Text sizes are in printed millimetres.

### Drawing

Every script can draw:

| Call | Draws |
|---|---|
| `line(x1, y1, x2, y2)` | A line. |
| `rect(x, y, w, h, rot=0)` | A rectangle from its corner. |
| `circle(x, y, r)` | A circle. |
| `oval(x, y, rx, ry, rot=0)` | An ellipse. |
| `arc(x, y, r, start, sweep)` | An arc. |
| `poly([x1, y1, x2, y2, …], closed=False)` | A polyline or polygon; points may also be `[[x, y], …]`. |
| `text(x, y, 'words', size=None, rot=0)` | Text. |

Set the attributes for what follows with `pen(r, g, b)` or `pen('#RRGGBB')` (`pen(None)` for no line), `fill(r, g, b)` or `fill(None)`, `weight(mm)`, `dashed(True)` (or `'dotted'`, `'dashdot'`, `False`), `text_size(mm)` and `align('left')` (or `'center'`, `'right'`).

### Working with the drawing (commands only)

| Call | What it does |
|---|---|
| `objects()`, `objects('Rectangle')` | Ids of the objects on the design layers, or those of one kind. |
| `devices()` | Ids of every lighting device. |
| `selection()`, `select(ids)` | The selected ids; select a list of ids. |
| `kind(id)` | The object's type, such as `'Lighting Device'`. |
| `get(id, field)` | `'name'`, `'class'`, `'layer'`, `'kind'`, `'x'`, `'y'`, `'width'`, `'height'`, a lighting device field such as `'Channel'`, or `'Record.Field'`. |
| `set(id, field, value)` | Sets a name, class, lighting device field or `'Record.Field'`. |
| `bounds(id)`, `position(id)` | `[x0, y0, x1, y1]`; `[x, y]`. |
| `move(ids, dx, dy)`, `rotate(ids, angle, x, y)`, `delete(ids)` | Edit existing objects. |
| `device(x, y, 'Fresnel', channel='1', …)` | Adds a lighting device; named arguments set its fields. |
| `plugin('Name', x, y, rot=0, width=…)` | Places a plug-in object; named arguments set its parameters. |
| `set_layer('name')`, `set_class('name')` | Where new objects go (a missing layer or class is created). |
| `layers()`, `classes()`, `units()` | Names of the layers and classes; the drawing's units. |

A run is one undo step, so **Edit ▸ Undo** takes back everything a script did.

### Example: number the selected devices

This command asks for a starting channel, then numbers the selected lighting devices in turn:

```python
# Dialog input: "Start Channel", default 101
n = start_channel
for id in selection():
    if kind(id) == 'Lighting Device':
        set(id, 'Channel', n)
        n += 1
print('Numbered', n - start_channel, 'devices')
```

1. Click **New Command**, name it "Number Selection" and paste the code.
2. Under **Dialog Inputs (prompted on Run)**, click **Add Parameter**, name it `Start Channel` and set its value to `101`. The grey name beside it, `start_channel`, is the variable the script uses.
3. Select some devices and click **▶ Run**. Type the first channel in the **Run** dialog and click **▶ Run**.

Devices are numbered in the order they were added to the drawing, not by position.

## Dialog parameters

A command with parameters shows a **Run "name"** dialog before it runs, with one field per parameter, pre-filled with its default. Each parameter becomes a variable: its name in lower case with spaces and punctuation turned into `_` ("Row Count" becomes `row_count`). A value that reads as a number is a number; `True`/`Yes` and `False`/`No` are booleans; anything else is text.

## Script tools

Set **Clicks** (0–20) on a command to turn it into a tool. When you run it, the status bar asks you to click that many points in the drawing (snapped as with drawing tools; `Esc` cancels). The script then runs with the points in the list `points`, as `[[x, y], …]`:

```python
# Clicks: 2
line(points[0][0], points[0][1], points[1][0], points[1][1])
```

## Plug-in objects

A plug-in object is drawn by its script each time it is shown. Its **Parameters (name, default)** become fields in **Object Info**, and the script reads them as variables (or with `param('Leg Width')`). `scale` holds the layer scale. Draw around 0, 0: the object's position, rotation and mirroring are applied afterwards, and its class and attributes set the starting pen.

1. Click **New Plug-in Object**. It starts with Width, Depth and Label parameters and a script that uses them.
2. Edit the script and parameters, then click **Place in Drawing**.
3. Select the object. **Object Info** shows its **Script** (with **Edit…** to open it), **Rotation** and each parameter. Change a value and it redraws.

If the script is deleted, Object Info says "Its script is missing."

In worksheets and data tags a plug-in object's parameters read like a record named after its script; see [Records](records.md).

### 3D plug-ins

A plug-in object script can also build solids, shown in 3D views:

| Call | Solid |
|---|---|
| `extrude([points], z, height)` | A prism from a closed outline. |
| `box3d(x, y, w, d, z, h)` | A box. |
| `cylinder(x, y, r, z, h)` | An upright cylinder. |
| `sphere(x, y, z, r)` | A sphere. |

`z` is the height of the base above the layer. For example, a riser with a top:

```python
rect(-width / 2, -depth / 2, width, depth)
box3d(-width / 2, -depth / 2, width, depth, 0, 400)
```

## The script library

The library is a folder of scripts that every drawing can use. It lives in VectorCraft's settings folder, under `Script Library`, one file per script.

- To keep a script there, select it and click **Save to Library**. A script of the same name is replaced.
- The **Library** list shows what is in it. Click **Add** to copy a script into this drawing, or **Update** to replace the drawing's copy with the library's. Plug-in objects already placed redraw with the new version.
- Tick **Menu** to list a command in **Tools ▸ Script Commands** in every drawing (see [Commands on the menu](#commands-on-the-menu)).

## In the Resource Manager

The drawing's scripts are also listed in the **Resource Manager** under **Scripts & Plug-ins**, with **Run** beside each command (it asks for dialog inputs first), **Place** beside each plug-in object, and **Edit…** to open the Scripts window on it. They also appear as Scripts & Plug-ins in the Resource Browser, where you can open or delete them. See [Resource Manager](resource-manager.md).

## Custom Tool/Attribute

**Tools ▸ Plug-ins ▸ Custom Tool/Attribute…** saves a tool together with the class it draws in.

![Custom Tool/Attribute](../images/scripts-custom-tool.png)

1. Enter a **Name**, choose the **Tool** and a **Class** (or **Active class**), and click **Save**.
2. Later, click the saved tool's button to pick that tool and make its class active.
3. **Delete** removes it.

Custom tools are saved in the drawing.

## Create Plug-in Style

Select one plug-in object and choose **Tools ▸ Plug-ins ▸ Create Plug-in Style…**. Enter a name: the style keeps the object's script and parameter values. A style of the same name is replaced.

To use a style:

- **On an object:** select a plug-in object. **Object Info** has a **Style** pop-up listing the styles of its script; choose one to give the object that style's values. The pop-up shows the style whose values the object has, or **Unstyled**.
- **When placing:** in the Scripts window, a plug-in with styles has a **Style** pop-up beside **Place in Drawing**. New objects, placed from there or with **Place** in the Resource Manager, take that style's values. **Unstyled** places them with the script's defaults.

Changing a style's values later doesn't change objects that already use it.

## Node scripts

A node script is built by wiring boxes together instead of typing code. Click **New Node Script** (a command) or **New Node Plug-in** (a plug-in object, which starts with Width and Depth parameters) in the Scripts window. The node editor opens; for an existing node script click **Edit Nodes…**.

![The node editor: a row of labelled circles](../images/scripts-nodes.png)

- **Add Node ▾** lists the nodes by group.
- Drag a node's title to move it; drag empty canvas to pan.
- Drag from a node's output ● to another node's input to wire them. Click a wired input to unwire it.
- An input that isn't wired has a field for its value.
- Click × on a node's title to delete it.
- Click **Apply** to turn the nodes into the script they run as. Errors show at the top of the editor.

A node script's code is shown in the Scripts window but made from its nodes, so edit it in the node editor. It then runs, places and goes into the library like any other script.

### Lists

When a list arrives at an input, the node runs once for each item; if two inputs have lists of different lengths, the shorter one wraps round. So a **Series** wired into a **Circle**'s x draws a row of circles.

### Node kinds

| Group | Nodes |
|---|---|
| Values and Lists | Value, Parameter, Series, Range, Count, Item, Sum, Filter, Sort, Reverse, Slice, Repeat, Join Lists, First Item, Last Item |
| Maths | Add, Subtract, Multiply, Divide, Min, Max, Modulo, Sine, Cosine, Square Root, Absolute, Round, Distance, Angle, Power, Tangent, Arc Tangent, Floor, Ceiling, Negate, Pi, Average, Interpolate |
| Logic and Text | Less Than, Equal, If, Join Text, Greater Than, Not Equal, And, Or, Not, Text Length, Upper Case, Lower Case, Replace Text, Split Text, Number to Text, Text to Number |
| Drawing | Line, Rectangle, Circle, Arc, Oval, Polygon, Text, Lighting Device, Box (3D), Cylinder (3D), Sphere (3D) |
| Objects | Objects, Selection, Get Field, Set Field, Move, Rotate, Delete, Select |
| Wrappers | Wrapper Input, Wrapper Output |

Logic nodes give 1 for true and 0 for false. **Parameter** reads a plug-in parameter by name. **Lighting Device** works in commands only; the 3D nodes work in plug-in objects only.

### Object nodes

**Objects** gives every object on the design layers (or those of the kind you type), and **Selection** the selected ones. **Get Field** and **Set Field** read and write the same fields as `get` and `set` (name, class, layer, kind, x, y, width, height, lighting device fields and `Record.Field`). **Move**, **Rotate** and **Delete** edit them, **Select** selects them, and **Filter** keeps the items of a list whose test is true.

### Wrappers

To tidy a graph, ⇧-click the titles of the nodes you want to group, then click **Wrap**. They become one node: wires coming in become its inputs (each a Wrapper Input node inside), and the value going out leaves by its Wrapper Output node. Double-click a wrapper to open it; give it a **Name** there, and click **◀ Back** to come out. Wrappers can sit inside wrappers and are saved with the script.

## Limits

- The language is a subset of Python: there are no dictionaries, tuples, slices, string formatting, classes, `import`, `try`/`except` or `lambda`. Python and Vectorscript files from Vectorworks don't run.
- A run stops with an error after 5,000,000 steps or 200 nested calls, so a script that never ends can't hang the app. Output is limited to 10,000 lines.
- Scripts can't open dialogs of their own beyond the dialog inputs, or read and write files. Apart from choosing (or creating) the active layer and class, they don't edit layers, sheets or viewports.
- The node library covers the groups above, not all of Marionette's: there are no points or vectors as values and few object, 3D or data nodes.

## See also

- [Records](records.md)
- [Worksheets](worksheets.md)
- [Resource Manager](resource-manager.md)
- [Lighting devices](lighting-devices.md)
