# Workspaces and the Workspace Editor

[← Guide](README.md)

A workspace is how VectorCraft is laid out for you: where the palettes are, your keyboard
shortcuts, which menu commands and tools show, and any menus of your own. Save several
under names and switch between them, for drafting, lighting or a laptop screen.

## What a workspace holds

- The palette layout: which palettes show, docked or floating, collapsed or to an edge
  tab, and where.
- Tools shown as icons or as a list with names (**Window ▸ Palette Options…**).
- Your keyboard shortcuts.
- Menu commands left out of the menus, and menus of your own.
- Tools left out of the tool palettes.

**Default** contains the standard layout and keyboard shortcuts. It
can't be changed or deleted, so save your own under a new name.

Workspaces are kept with your preferences (`Preferences.json` in VectorCraft's settings
folder: `~/Library/Application Support/VectorCraft` on the Mac), so each person on a
computer has their own. See [Preferences](preferences.md#settings-folder).

## Save, switch and delete workspaces

![The Workspaces window](../images/workspaces-window.png)

**Tools ▸ Workspaces ▸ Workspaces…** and **Tools ▸ Workspaces ▸ Save Workspace As…** both
open the **Workspaces** window.

- **Save**: type a **Name** and click **Save Current Layout**. It keeps the palettes as they
  are now, your keys, menus and tools, and becomes the current workspace. Saving under a
  name that exists replaces it.
- **Update**: **Update "name" with the current layout** saves what you have now into the
  current workspace.
- **Switch**: click **Switch** beside a workspace. Palettes show, hide, float and dock as
  it saved them, and its keys apply.
- **Delete**: click **Delete** beside it.
- **Export…** saves a workspace to a file for another computer, and **Import Workspace…** adds
  one from a file. Importing never replaces a workspace you have. Scripts in its menus come
  by name only, so copy those yourself.

The current workspace has a tick. You can also switch from the foot of the
**Tools ▸ Workspaces** menu, which lists Default and every saved workspace.

**Changes aren't kept in a workspace until you save them.** Moving palettes, changing keys
in the Workspace Editor or hiding tools changes what you have now (and VectorCraft
remembers it for next time), but switching to another workspace replaces it. To keep
them, use **Update** or **Window ▸ Save Palette Positions to Workspace** first.

## Palette positions

On the **Window** menu:

| Command | Does |
|---|---|
| **Palette Options…** | Shows tools as icons or as a list with names, lists every palette with a tick to show or hide it and whether it is Docked, Floating or an Edge tab, and has **Reset to Default** and **Reset to Workspace** |
| **Save Palette Positions to Workspace** | Saves the current layout (and keys, menus and tools) into the current workspace. With Default current, it opens the Workspaces window to name a new one |
| **Reset Palette Positions to Default** | VectorCraft's own layout |
| **Reset Palette Positions to Workspace** | The layout the current workspace saved |

See [Palettes](palettes.md) for docking, floating and edge tabs.

## The Workspace Editor

**Tools ▸ Workspaces ▸ Edit Current Workspace…** opens the **Workspace Editor**, with three
tabs: **Keyboard**, **Menus** and **Tools**. Changes apply at once. **Help ▸ Keyboard
Shortcuts** has a **Customize…** button that opens it too.

### Keyboard

Every menu command and tool is listed under its menu, with *Other Commands* (commands that
have no menu, such as Edit Symbol, the snaps and the report windows) and a
group for each tool set.

1. Type in **Search** to find a command by name or by its key.
2. Click the command's key (or "—" if it has none). It reads "Press a key…".
3. Press the new key, with any of ⌘ ⇧ ⌥. `Esc` cancels.

If another command already has that key, the editor says which and asks: **Replace** gives
the key to this command and takes it from the other, **Cancel** leaves both alone. Edit
Group and Edit Symbol share `⌘[` (and Exit Group and Exit Symbol `⌘]`) on purpose: the one
that applies runs.

Beside each key, **None** takes the key away and **Default** restores the original
shortcut. The footer shows how many keys you've changed; **Restore Defaults** puts them all
back.

Single keys (no ⌘) work while the drawing has the keyboard; keys with ⌘ work everywhere.
Your keys show in the menus, in tool tips and in **Help ▸ Keyboard Shortcuts**.

### Menus

- Untick a command to leave it out of the menus. Its key still works. A submenu left with
  nothing in it goes too. **Show all commands** puts them all back.
- **New Menu** makes a menu of your own ("My Menu 1"); type its **Title**. Click **+** beside
  any command in the list above to add it to the menu you are editing, then order the
  commands with **▲** and **▼**, or remove one with **✕**. **Delete Menu** removes the menu.

Your own script commands are at the end of the list, under **Script Commands**, once they are
[on the menu](scripts.md#commands-on-the-menu). A menu of yours keeps a script by name, so it
works in every drawing that has a script of that name on its menu, and leaves it out of the
others. If you rename a script, add it again.

Your menus appear after the standard ones, once they hold a command.

### Tools

Each tool set lists its tools. Untick a tool to leave it out of the tool palettes; its key
still reaches it. **Show all tools** puts them all back.

## Limits

- You can't rename the standard menus, move commands between them or change the order of
  the tool palettes.
- Script commands can't be put on a palette.

## See also

- [Keyboard shortcuts](shortcuts.md)
- [Palettes](palettes.md)
- [Preferences](preferences.md)
