# Troubleshooting

[← Guide](README.md)

Fixes for the problems people run into most, and how to report one that isn't here.

## macOS says it can't open VectorCraft

Versions before 0.7.2 weren't notarised. Download the
[latest version](https://github.com/jgoodliffe/VectorCraft-releases/releases/latest),
which is, or open **System Settings ▸ Privacy & Security**, scroll to the message about
VectorCraft and click **Open Anyway**. Full steps: [Install and update](install.md).

## It says the app is damaged, or won't run at all

- Check your Mac is one the download is built for. Current releases are universal (Apple
  silicon and Intel). An older release may say "Apple silicon only" in its notes.
  **Apple menu ▸ About This Mac** shows "Chip: Apple M…" on Apple silicon.
- VectorCraft needs macOS 11 or later.
- On an Intel Mac, versions 0.9.40, 0.9.41 and 0.9.42 do not open. Download 0.9.43 or later
  by hand.
- Download the zip again and unpack it with Finder; some unzip tools break the app's
  signature.

## Check for Updates finds nothing, or the update fails

- **VectorCraft ▸ Check for Updates…** works only in the installed Mac app. How often it
  checks by itself is set in **VectorCraft Preferences ▸ General** (see
  [Preferences](preferences.md#undo-and-updates)).
- Copies of 0.5.0 and earlier can't install later versions by themselves, because the
  update signing key changed. Download the
  [latest release](https://github.com/jgoodliffe/VectorCraft-releases/releases/latest)
  by hand once.

## A Vectorworks file won't open, or opens with things missing

- **"This file was saved by … which VectorCraft can't read yet"**: VectorCraft reads `.vwx`
  files saved by Vectorworks 2024 or later. Open the file in Vectorworks 2024 or later,
  save it, and try again.
- Walls (with their doors, windows and wall styles), hatches, gradients, tiles, image
  fills, line types and label legends now come in. Some things still don't: textures and
  render styles, viewport graphic overrides, and the containers, rotation, alignment,
  fonts and colours inside label legends, among others. [Vectorworks files](vwx.md) has
  the full list.
- If a rig or venue still comes in badly, two routes often work better: export **MVR**
  from Vectorworks for the rig and its data, and **DWG** for the venue and set drawing.

Check an imported drawing before relying on it.

## A drawing behaves oddly

Run **Tools ▸ Check File Health**. It counts objects with broken coordinates, lines with no
length, empty groups, devices hung on positions that no longer exist, hoists linked to
missing objects, objects sharing an id, and unused classes. **Fix** puts right the ones it
can, as one undo step. See [Preferences](preferences.md#check-file-health).

A drawing that has grown large may also be helped by **Tools ▸ Purge…** (unused classes,
symbols, record formats and empty layers) and **Tools ▸ Compress Images…**. For heavy imported
models, use [**Tools ▸ Optimise Models…**](preferences.md#optimise-models).

## The 3D view is slow

- Try another render style (**View ▸ Render Style**, or the View bar). Wireframe and Shaded
  are the lightest; Lit (Live Preview) is the heaviest.
- In Lit (Live Preview), up to 1,024 lights are drawn, and as many as 512 of those that reach the picture cast
  shadows. Turning off **View ▸ Show ▸ Show Light Beams** saves work.
- Show less: **View ▸ Layer Options ▸ Active Only** (`⌥⌘3`), or hide layers and classes
  you don't need in 3D.
- If the view's caption says **finest detail left out**, the drawing has more than one view can
  hold (some three and a half million triangles, or about 450 detailed lights). Its smallest
  faces are missing; everything else is there. Hide layers you don't need to see the rest.
- Each view pane keeps its own copy of the model on the graphics card. On a large file use
  one pane or two, not four (**View ▸ Multiple View Panes**).
- Lower **Curve resolution** in **VectorCraft Preferences ▸ Display**.
- For a slow 3D view of a big rig, set **Light detail** to Medium or Low in **VectorCraft Preferences ▸ 3D views**.

## The Visualiser is choppy, or lights are missing

- Set **Playback quality** to **Auto** or **Performance** and the target to 30 fps, and
  turn **Shadows** and **Beams** off. Pause to see full detail. See [The Visualiser](visualiser.md#playback-quality-and-speed).
- It draws at most 1,024 lights, and up to 512 of those that reach the picture cast shadows. Gobo
  streaks in haze are drawn for rigs of up to 32 lights.
- The Visualiser needs GPU 3D. If your Mac can't start it, the plain 3D views still work.

## Live DMX, timecode or video isn't arriving

Work through the tables in [Live DMX](live-dmx.md#if-it-doesnt-work),
[Cue stack and timecode](cue-stack.md#if-it-doesnt-work) and
[Video and media](media-video.md#if-it-doesnt-work). The usual causes are a console sending
to a different network, an unpatched or differently patched fixture, a frame-rate mismatch,
and a refused camera or microphone permission (**System Settings ▸ Privacy & Security**).
NDI can't be used in the signed download.

## The 3D view looks wrong, or the drawing is very slow everywhere

VectorCraft draws plan and 3D views on the graphics card. If it can't use the graphics
card, it draws on the processor instead: everything still works, but large drawings are
much slower. Quit other apps that use the graphics card heavily and restart VectorCraft.
If it stays slow, report it with your Mac model.

## A tool does nothing in a view pane

Tools work in the active pane, the one with the blue outline. Click the pane first.

## A layer won't change in a shared project

In a [Project Sharing](project-sharing.md) working file, layers you haven't checked out
are read-only: changes are put back and the status bar says the layer "isn't checked out
to you". Check it out in **File ▸ Project Sharing ▸ Project Sharing…**.

## I've lost a palette

**Window ▸ Palettes** shows and hides each one. **Window ▸ Reset Palette Positions to
Default** puts everything back where VectorCraft first had it; **Reset Palette Positions
to Workspace** goes back to your saved workspace. See [Workspaces](workspaces.md).

## I changed a shortcut and want the old one back

**Tools ▸ Workspaces ▸ Edit Current Workspace…**: click **Default** beside the key, or
**Restore Defaults** for all of them.

## A command or tool has gone from the menus

It may have been left out in the Workspace Editor. Open **Tools ▸ Workspaces ▸ Edit
Current Workspace…** and click **Show all commands** on the **Menus** tab or **Show all
tools** on the **Tools** tab. **Tools ▸ Quick Search…** finds any command meanwhile.

## Where settings live

Preferences, workspaces and custom shortcuts are kept in one file, `Preferences.json`, in:

- Mac: `~/Library/Application Support/VectorCraft/`
- Windows: `%APPDATA%\VectorCraft\`

**VectorCraft Preferences ▸ Files** shows the folder, with **Show in Finder**.
Settings kept in a drawing (Document Settings) are saved in the drawing itself.

## Start again from default settings

Quit VectorCraft and delete the settings folder above. This removes preferences,
workspaces, custom shortcuts and backups of untitled drawings. It does not touch your
saved drawings or their "VC Backup" folders.

To reset just one pane of the preferences, click **Reset** in that pane.

## I lost work

- Look for a "VC Backup" folder next to the drawing. Autosave keeps dated copies there
  ("Plot Backup 2026-12-06 143005.vcd") unless it is set to overwrite the file or to use
  another folder (**VectorCraft Preferences ▸ Files**).
- Backups of drawings that were never saved are in the `Backups` folder inside the
  settings folder above.
- Autosave is on by default, every 15 minutes, keeping three backups.

## Reporting a problem

VectorCraft doesn't keep a log file: its messages appear in the status bar at the foot of
the window. When reporting a problem,
[open an issue](https://github.com/jgoodliffe/VectorCraft-releases/issues) with:

- what you did, what happened, and what you expected
- the version and build from **VectorCraft ▸ About VectorCraft**
- your macOS version and Mac model
- any message the status bar showed
- a screenshot if it's a drawing problem
- if VectorCraft quit, the report macOS offers afterwards

A small file that shows the problem helps a lot, but only attach drawings you are free
to share publicly.

## See also

- [FAQ](faq.md)
- [Install and update](install.md)
- [Preferences](preferences.md)
