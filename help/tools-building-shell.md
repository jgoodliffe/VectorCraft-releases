# Building Shell tools

[← Guide](README.md)

The **Building Shell** tool set draws the venue's walls and puts doors and windows in them. Open it from the set switcher at the bottom of the **Tool Sets** palette. The whole workflow (wall styles, joins, components, editing in Object Info) is in [Walls](walls.md).

`U` `I` `O` `P` `[` `]` step the Tool bar's mode groups; the button at the right of the Tool bar opens the tool's preferences. These tools work in Top/Plan.

## Wall (`9`)

![Wall Tool Preferences](../images/tools-building-shell-wall-prefs.png)

Draws walls, one segment per click, joined where they meet.

- **Straight:** click to start, then click each corner; double-click or press `Enter` to finish.
- **Arc:** click the start of the curved wall, then its end, then a point its curve passes (up to a half circle). The next wall starts at its end.

| Group | Modes |
|---|---|
| 1 | Straight · Arc |

**Style** on the Tool bar picks the wall style for new walls, or **Unstyled**.

Preferences:

- With a style: its thickness and height, for reference.
- Unstyled: **Components** (None, or a build-up such as Stud partition, Plastered block or Cavity wall), **Thickness** (shown, not set, when a build-up is chosen, as the build-up decides it) and **Height**.

Walls that meet join by themselves. To join two that don't, select both and choose **Modify ▸ Join** (`⌘J`), or **Join Walls** from the right-click menu.

## Door (`⌥⇧D`)

Click on a wall, on the side the door should open to. The door goes in at the point clicked; change its swing afterwards in Object Info.

**Style** on the Tool bar picks a door and window style, **Unstyled**, or **New Style from This…** to save the current settings as a style.

| Group | Modes |
|---|---|
| 1 Hinge | Hinge at start · Hinge at end |
| 2 | Double (on/off): a pair of leaves |

Preferences: **Width** and **Height**.

## Window (`⌥⇧W`)

Click on a wall to put a window in it there. **Style** on the Tool bar works as for the Door. No mode groups. Preferences: **Width**, **Height** and **Sill** (height of the bottom of the window).

On Windows and Linux the Window tool's key is `⇧D`.

## Limits

- Walls, doors and windows are placed in Top/Plan only.

## See also

[Walls](walls.md) · [Resource Manager](resource-manager.md) · [Basic tools](tools-basic.md)
