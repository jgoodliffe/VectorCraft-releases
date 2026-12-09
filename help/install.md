# Install and update

[← Guide](README.md)

## What you need

- A Mac with Apple silicon (M1 or later)
- macOS 11 or later

There is no Intel Mac or Windows download yet.

## Install

1. Download `VectorCraft-vX.Y.Z-macOS.zip` from the
   [latest release](https://github.com/jgoodliffe/VectorCraft-releases/releases/latest).
2. Double-click the zip to unpack it, then drag **VectorCraft** into **Applications**.
3. Open VectorCraft.

## The first launch

From version 0.7.2 VectorCraft is signed and notarised by Apple. The first time, macOS
asks whether to open an app downloaded from the internet: click **Open**.

Versions 0.7.1 and earlier were not notarised, and macOS stops them with a message that
it can't check the app. If you have one of those, the simplest fix is to download the
latest version. Otherwise:

1. Click **Done** on the message.
2. Open **System Settings ▸ Privacy & Security** and scroll down to Security.
3. Next to the line about VectorCraft, click **Open Anyway**, then confirm.

## Updates

VectorCraft checks for new versions by itself and offers to install them.

- **VectorCraft ▸ Check for Updates…** checks now.
- **VectorCraft ▸ Preferences ▸ Session** sets how often it checks.

Updates are signed, and the app refuses one whose signature doesn't match.

> **Updating from 0.5.0 or earlier:** versions from 0.6.0 use a new update signing key,
> so older copies can't install them by themselves. Download the latest version by hand
> once and replace the app in Applications. Updates work normally from then on.

## Your settings

Preferences, workspaces and custom shortcuts are kept in
`~/Library/Application Support/VectorCraft/`. Deleting that folder returns the app to
its defaults. Your drawings are not stored there.

## Uninstall

Drag VectorCraft from Applications to the Trash, and delete the folder above if you want
the settings gone too.
