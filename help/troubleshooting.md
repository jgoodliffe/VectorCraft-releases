# Troubleshooting

[← Guide](README.md)

## macOS says it can't open VectorCraft

Versions before 0.7.2 weren't notarised. Download the
[latest version](https://github.com/jgoodliffe/VectorCraft-releases/releases/latest),
which is, or open **System Settings ▸ Privacy & Security**, scroll to the message about
VectorCraft and click **Open Anyway**. Full steps: [Install and update](install.md).

## It says the app is damaged, or won't run at all

- Check the Mac has Apple silicon (**Apple menu ▸ About This Mac** shows "Chip: Apple
  M…"). Intel Macs aren't supported yet.
- Download the zip again and unpack it with Finder; some unzip tools break the app's
  signature.

## Check for Updates finds nothing, or the update fails

Copies of 0.5.0 and earlier can't install later versions by themselves, because the update
signing key changed. Download the
[latest release](https://github.com/jgoodliffe/VectorCraft-releases/releases/latest)
by hand once.

## A Vectorworks file opens with things missing

Walls, hatches and label legends aren't read yet, and complex files can lose other
pieces. Two routes that often work better for now:

- Export **MVR** from Vectorworks for the rig and its data.
- Export **DWG** for the venue and set drawing.

## The 3D view looks wrong or is slow

- Try another render mode on the View bar; Shaded is the lightest solid mode.
- Four view panes each hold their own copy of the model on the graphics card. On a
  large file, use two panes or one.
- Lit (Showcase) casts shadows from the eight brightest lights only.

## A tool does nothing in a view pane

Tools work in the active pane, the one with the blue outline. Click the pane first.

## I've lost a palette

**Window ▸ Palettes** shows and hides each one. To return everything to the default
layout, switch workspace in **Tools ▸ Workspaces ▸ Manage Workspaces…**.

## I changed a shortcut and want the old one back

**Tools ▸ Workspaces ▸ Edit Current Workspace…** can set any key back.

## Start again from default settings

Quit VectorCraft and delete `~/Library/Application Support/VectorCraft/`. This removes
preferences, workspaces and custom shortcuts. It does not touch your drawings.

## I lost work

Look for a "VC Backup" folder next to the drawing: Autosave keeps dated copies there
when it is set to make backups (**VectorCraft ▸ Preferences ▸ Autosave**).

## Reporting a problem

[Open an issue](https://github.com/jgoodliffe/VectorCraft-releases/issues) with:

- what you did, what happened, and what you expected
- the version and build from **VectorCraft ▸ About**
- your macOS version and Mac model
- a screenshot if it's a drawing problem

A small file that shows the problem helps a lot, but only attach drawings you are free
to share publicly.
