# Project Sharing

[← Guide](README.md)

Project Sharing lets several people work on one drawing at the same time. Each person
works in their own working file and checks out the layers (or single objects) they are
changing; committing sends that work to the shared project, and refreshing brings in
everyone else's.

## What you need

- **A folder everyone can reach**: a shared network drive, or a folder kept in step by a
  file-sync service. There is no server to set up and no account to make.
- **VectorCraft on each computer.** Everyone opens the same project folder.

The project is a folder ending in `.vcproject`. Inside it are the shared drawing
(`project.vcd`), the list of who has what checked out and the history (`project.json`),
and, for a moment during each check-out, release, commit or refresh, a lock file
(`.lock`). Don't edit these by hand.

## Set your name

Your name is shown beside everything you check out and in the history. It is the
computer's login name unless you set another:

- in the **Your name** field at the top of the **Project Sharing** window, or
- in **VectorCraft Preferences ▸ Project Sharing** (see [Preferences](preferences.md)).

Set it before you make or join a project: a working file keeps the name it joined with.
Everyone in a project needs a different name.

## Make a project from a drawing

1. Open the drawing you want to share.
2. Choose **File ▸ Project Sharing ▸ Project Sharing…**.
3. Click **Create Project from This Drawing…**.
4. Choose where to keep the project, somewhere everyone can reach. VectorCraft adds
   `.vcproject` to the name.
5. VectorCraft asks where to save your working file, suggesting your Documents folder
   and a name like "Show - Ann.vcd". Keep it on your own computer, not inside the project
   folder. The drawing is now the project's first working file, saved there. (If you
   cancel, it is saved beside the project.)

VectorCraft refuses to make a project in a folder that already holds one.

## Join a project

1. Choose **File ▸ Project Sharing ▸ Project Sharing…** and click **Join a Project…**.
2. Pick the `.vcproject` folder.
3. Choose where to save your working file, as when making a project.

The working file opens in a new tab, so a drawing you have open stays as it is (an empty,
untouched tab is reused).

Each person who joins is given their own block of object numbers, so objects drawn in
different working files never clash.

When you open a saved working file later, VectorCraft reconnects it to its project and
the status bar says "A project working file: Refresh to bring in others' work". If the
project folder can't be reached (the drive isn't mounted, say), the status bar says so
and the drawing opens as an ordinary file.

## Check out what you will change

The Project Sharing window lists every layer with who has it checked out:

| Column | Shows |
|---|---|
| **Layer** | The layer's name; sheet layers are marked "(sheet)" |
| **Checked out by** | The holder's name, "(you)" for yours, or "—" when nobody has it |
| Button | **Check Out** when the layer is free, **Release** when it is yours |

The last row, **Resources (classes, symbols, records…)**, is everything in the drawing
that isn't on a layer: classes, symbols, record formats and the rest. Check it out to
change any of them.

A layer you haven't checked out is read-only. If you change something on it, the change
is put back at once and the status bar says the layer "isn't checked out to you". Layers
you make yourself are yours.

VectorCraft refuses a check-out that someone else holds and names them.

### Check out single objects

When two people need to work on the same layer, each can check out just the objects they
are changing:

1. Select the objects.
2. Choose **Modify ▸ Check Out…**, or click **Check Out Selected** in the Project Sharing
   window.

**Modify ▸ Release…** (or **Release Selected**) gives them back. The window shows how many
objects are yours and how many are others'. Objects can only be checked out on a layer
nobody has whole, and nobody can take a whole layer while someone has objects on it
checked out. New objects need the whole layer (or a layer of your own): on a layer where
you hold only some objects, anything new is put back.

## Commit and refresh

| Command | Does |
|---|---|
| **Commit** (window) | Sends your checked-out layers, objects and (if yours) the resources to the project with the **Note** you typed, then brings in everyone else's work. You keep what you had checked out. |
| **Commit and Release** (window) | The same, then releases everything you have checked out. |
| **File ▸ Project Sharing ▸ Save and Commit** | Commits (keeping your check-outs) with the note in the window, then saves your working file. |
| **Refresh** (window) or **File ▸ Project Sharing ▸ Refresh from Project** | Brings in everyone else's committed work. Your checked-out layers and objects stay as you have them. |

Each commit is one undo step in your working file. Deleting a layer you have checked out
and committing deletes it from the project.

VectorCraft looks at the project every few seconds. When someone else commits, the status
bar says "Others have committed to the project: Refresh to bring their work in", and the
window shows the same in orange until you refresh.

**Releasing throws away uncommitted changes.** When you release a layer or objects,
anything you changed on them since your last commit goes back to how the project has it.
Commit first.

## History

The foot of the window lists the latest 30 commits, newest first: how long ago, who, their
note, and the layers they sent. The project keeps the last 500.

## When two people commit at once

Every project action holds the lock file while it reads and writes the project. If
someone else is committing, VectorCraft waits a few seconds; if the project is still busy
it says "Someone else is committing to the project: try again in a moment". A lock left
behind by a crash is taken over after a minute.

## Leave a project

**Leave Project** in the window makes the working file an ordinary drawing again. What you
have checked out stays checked out to you, so others can't take it: release everything
first (**Commit and Release**).

## Limits

- No server: the lock only protects the project when everyone sees the same folder at the
  same moment. With a file-sync service, let each commit finish syncing before someone
  else commits.
- There is no way to take back someone else's check-out from your computer: they must
  release it.
- Changes on one layer are not merged: a layer (or object) belongs to one person at a time.
- The history is a record only: you can't go back to an earlier commit.
- The resources (classes, symbols, record formats and so on) are checked out as one item.

## See also

- [Preferences](preferences.md)
- [Layers and classes](layers-classes.md)
- [References](references.md): bring another file's layers in, read-only, without a
  shared project
