# Vectorworks libraries

[← Guide](README.md)

If Vectorworks is installed on the same computer, VectorCraft can browse the libraries
that came with it (lighting instruments, truss, furniture, hatches, line types and more)
and bring single resources into your drawing.

## When the Vectorworks tab appears

The **Vectorworks** tab of the **Resource Manager**, and the **Vectorworks** heading in
the **Resource Browser**'s source tree, appear only when a Vectorworks `Libraries` folder
with `.vwx` files is found. VectorCraft looks in:

| On | Application libraries | Your own libraries |
|---|---|---|
| Mac | `/Applications/Vectorworks <year>/Libraries` (and `~/Applications`) | `~/Library/Application Support/Vectorworks/<year>/Libraries` |
| Windows | `C:\Program Files\Vectorworks <year>\Libraries` | `%APPDATA%\Nemetschek\Vectorworks\<year>\Libraries` |

With more than one installation (two years, or the application's and your own
libraries), a menu at the top picks one; the newest comes first. Your own libraries are
listed as "Vectorworks `<year>` (User)".

## What it lists

Each `.vwx` file in the libraries can hold:

- **Symbols**, with their Resource Manager folders.
- **Hatches**, **Line Types** (including line types of geometry), **Gradients**,
  **Tiles** and **Image Fills**.
- **Text Styles**.
- **Record Formats**.

Symbols are shown as thumbnails, line types as a sample line and image fills as their
picture; other kinds show a small glyph. Each row gives the kind and the folder inside
the file.

## Browse a file

1. Open the **Resource Manager** and click the **Vectorworks** tab.
2. Pick a **Folder** (the folders of the `Libraries` folder, with how many files each
   holds). The lighting instruments folder is chosen first.
3. Pick a **File** in that folder.
4. Narrow the list with **Search by name** and the **All kinds** menu (Symbols, Hatches,
   Line Types, Gradients, Tiles, Image Fills, Record Formats).

The first time a file is opened, "Reading the file…" shows while its list is made.

## Search every file

1. Tick **All files**.
2. Type a name in **Search by name**, or pick a kind.

Every file of the installation is read in the background; "Reading … of … files…" shows
how far it has got, and results appear as they are found. Each row then also names the
file it is in. Up to 2,000 results are listed.

## Import a resource

1. Under **If the name is used**, choose what happens if your drawing already has a
   resource of that name: **Keep this file's**, **Replace**, or **Keep both (rename)**.
   This is the same choice as on the Other Files tab.
2. Click the resource.

It is copied into your drawing as one undo step:

- A **symbol** comes with what it needs: its classes, the symbols nested in it, and the
  fills, line types and record formats it uses. The Symbol Insertion tool is then ready
  to place it.
- A **hatch, line type, gradient, tile or image fill** is added to the drawing's
  resources. Choose it in the **Attributes** palette.
- A **record format** is added; attach it from **Object Info ▸ Data**.

The status bar says what was added, replaced or kept.

In the Resource Browser, click **Vectorworks Libraries** under the Vectorworks heading for
the same controls and list in the window's main area.

## Speed and the cache

Reading a library file for its list takes a moment, so the list of each file (names,
kinds and folders) is kept in VectorCraft's own cache folder
(`~/Library/Caches/VectorCraft/vectorworks-libraries` on a Mac). A file's list is read
again only when the file's size or modification time changes. After the first time,
browsing and searching are quick.

Symbol thumbnails and imports need the file itself; the last few files opened are kept
in memory while VectorCraft runs.

## What is never copied

The libraries are read from your own Vectorworks installation each time you use them.
VectorCraft does not ship, bundle or copy them: the cache holds only the lists of names,
and nothing reaches your drawing until you click a resource to import it. The note at the
foot of the tab says so.

## Limits

- The tab is offered only when Vectorworks is installed on the same computer; library
  files copied elsewhere can't be browsed here. (Open a `.vwx` file instead; see
  [Vectorworks files](vwx.md).)
- Resources are imported one at a time.
- Pictures inside Vectorworks tiles come in as a flat colour.

## See also

- [The Resource Manager](resource-manager.md)
- [Fills](fills.md) and [Line types](line-types.md)
- [Symbols](symbols.md)
- [Vectorworks files](vwx.md)
