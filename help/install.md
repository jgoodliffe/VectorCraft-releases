# Install and update

[← Guide](README.md)

How to get VectorCraft onto your Mac, keep it up to date, and remove it again.

## What you need

- A Mac with Apple silicon (M1 or later) or an Intel processor. The download is one
  universal build that runs natively on both.
- macOS 11 (Big Sur) or later.

## Install

1. Download `VectorCraft-vX.Y.Z-macOS.zip` from the
   [latest release](https://github.com/jgoodliffe/VectorCraft-releases/releases/latest).
2. Double-click the zip to unpack it, then drag **VectorCraft** into **Applications**.
3. Open VectorCraft from Applications or Launchpad.

## The first launch

Releases are signed and notarised by Apple. The first time you open the app, macOS asks
whether to open an app downloaded from the internet: click **Open**.

If macOS says instead that it can't check the app for malicious software, you have an
old, un-notarised copy (0.7.1 or earlier). Download the latest version. If you must run
the old one:

1. Click **Done** on the message.
2. Open **System Settings ▸ Privacy & Security** and scroll down to Security.
3. Next to the line about VectorCraft, click **Open Anyway**, then confirm.

![The splash screen over the window at launch](../images/install-splash.png)

At launch the splash screen shows the version and build for a moment, then fades. A
click or any key dismisses it at once. To stop it showing, turn off **Show the splash
screen at launch** in **VectorCraft ▸ Settings…** (⌘,), **General** pane.

Behind it is an empty, untitled drawing. To start somewhere else, choose
**Window ▸ Home Screen** (new drawing, open a file, the sample plot or a template) or
see [Getting started](getting-started.md).

## Which version you have

**VectorCraft ▸ About VectorCraft** shows the version, the build and the Mac it runs on,
with the file types it opens, imports and exports. Its buttons:

- **Acknowledgements**: the open-source parts and data VectorCraft uses.
- **Licence**: the GNU Affero General Public License, version 3, with VectorCraft's extra
  permissions.
- **Terms**: the [Licence and terms](terms.md) page of this manual.
- **Release Notes**: opens the releases page in your browser.
- **Check for Updates…**: the same as the menu command below.
- **Copy Version**: copies a one-line version and system description. Paste it into a
  bug report.

## What's new

The first time you open a new version, **What's New** shows its main new features, with a picture of each and how to use it. **Next** and **Back** turn the pages, and **Read More…** opens the feature's page in this manual.

Open it again at any time with **Help ▸ What's New**. To stop it coming up by itself, untick **Show after updates** in the window, or **Show what's new after an update** in **VectorCraft ▸ Settings…**, **General** pane.

## Updates

VectorCraft uses Sparkle, the standard Mac updater, to find and install new versions.

- **VectorCraft ▸ Check for Updates…** checks now. Sparkle's own window says whether there
  is a newer version and, if so, shows its notes and installs it when you agree.
- By default VectorCraft checks once a day by itself. To change that, open
  **VectorCraft ▸ Settings…**, choose the **Session** pane and set **Check for updates**
  to Never, Daily, Weekly or Monthly.

Each update is signed. Sparkle checks the signature against a key built into the app and
refuses a download that doesn't match.

Check for Updates… is greyed out when VectorCraft runs outside the app bundle (for
example a copy built from source), and the Session pane then says that updates are
checked in the installed app.

> **Updating from 0.5.0 or earlier:** versions from 0.6.0 use a new update signing key,
> so older copies can't install them by themselves. Download the latest version by hand
> once and replace the app in Applications. Updates work normally from then on.

## Your settings folder

VectorCraft keeps its own files in `~/Library/Application Support/VectorCraft/`:

| What | Where in the folder |
|---|---|
| Preferences, palette layout, workspaces, custom shortcuts and menus | `Preferences.json` |
| Templates saved with **File ▸ Save as Template…** | `Templates/` |
| Autosave backups of drawings that have never been saved | `Backups/` |
| The library folder and files added to the Resource Manager's other files | `libraries.json` |
| The script library | `Script Library/` |
| Your GDTF Share sign-in and its list of fixtures | `GDTF Share/` |

To see the folder, open **VectorCraft ▸ Settings…**, choose **User Folders** and click
**Show in Finder**.

Your drawings are not stored here. They are wherever you save them.

To go back to the default settings, quit VectorCraft and move `Preferences.json` to the
Trash. To reset only one pane of the preferences, click **Reset** at the bottom of that
pane.

## Uninstall

1. Quit VectorCraft.
2. Drag **VectorCraft** from Applications to the Trash.
3. If you want the settings, templates and backups gone too, move
   `~/Library/Application Support/VectorCraft/` to the Trash. Check `Backups/` first:
   it may hold the only copy of an untitled drawing.

The updater also keeps a small preferences file,
`~/Library/Preferences/io.github.jgoodliffe.vectorcraft.plist`, which you can delete.

## Limits

- There is no Windows download on the releases page. Windows builds are not yet checked
  on a real system.
- Updates are offered only to the installed app; a copy built from source can't update
  itself.

## See also

- [Getting started](getting-started.md)
- [Preferences](preferences.md)
- [Troubleshooting](troubleshooting.md)
