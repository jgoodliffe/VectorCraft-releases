# Text

[← Guide](README.md)

Put notes, titles and labels on the drawing, style them a character at a time, and keep
fonts consistent with text styles. This page covers the Text tool, the **Text** menu and
how fonts behave on screen, in PDF and in files from other computers.

## Type text in the drawing

Click on the drawing to type text in place.

1. Pick the **Text** tool (`1`, in the Basic palette).
2. Click where the text should start. A text cursor appears in the drawing.
3. Type. Press **Return** for a new line. The drawing updates with each key.
4. Click somewhere else, or press **Esc**, to finish.

To change existing text, click on it with the Text tool, or double-click it with the
Selection tool, and type. The whole edit is one undo step. Text you leave empty is
removed (a new, empty text leaves nothing to undo).

If the plan is shown rotated ([plan rotation](plan-rotation.md)), new text is still typed
level on screen.

## Style text while you type

While the Text tool is active, or while you are typing into text, the **Tool bar** shows
the text bar:

| Control | What it does |
| --- | --- |
| **Font** | The family (Sans Serif, Serif, Monospace) or any font installed on the Mac |
| **Size** | The printed size in points |
| **B** / **I** / **U** | Bold, italic, underline |
| Colour swatch | The colour of the characters (× goes back to the text's own colour) |

Select some characters in the text you are typing and the text bar, or the **Text**
menu, styles just those characters. They show styled in the editor as you work. The
styling stays on its characters as you type around them, and through Find and Replace.

With no characters selected, a font, size, style or colour applies to what you **type
next**, and the text bar shows the style at the caret. Moving the caret first drops the
choice. To style the whole text, press ⌘A, or finish typing (the text stays selected) and
then choose the style.

With no text selected and nothing being typed, the text bar and the Text menu set the
style for the **next** text you draw.

![The Text tool's text bar on the Tool bar](../images/text-tool-bar.png)

The **Text** group on the View bar has the same font, size, bold, italic, underline and
alignment controls, so you can style the selection without opening a menu.

## The Text menu

Every command acts on the selected text objects. While you are typing, Font, Size and Font
Style act on the characters selected, or on what you type next. With no text selected,
Font, Size, Font Style and Alignment set the defaults for the next text.

| Command | What it does |
| --- | --- |
| **Text ▸ Font ▸** | Sans Serif, Serif or Monospace |
| **Text ▸ Size ▸** | 6 to 48 pt (the printed size; the layer scale enlarges it on the drawing) |
| **Text ▸ Font Style ▸** | Plain, Bold (⇧⌘B), Italic (⇧⌘I), Underline (⇧⌘U) |
| **Text ▸ Alignment ▸** | Left, Center, Right |
| **Text ▸ Spacing ▸** | Single, 1½ Spacing, Double |
| **Text ▸ Capitalization ▸** | UPPERCASE, lowercase, Title Case, Sentence case |
| **Text ▸ Format Text…** (⇧⌘T) | Font, size, style, alignment and line spacing in one dialog |
| **Text ▸ Check Spelling…** | Checks the spelling of the selected text, or all text |
| **Text ▸ Find-Replace Text…** | Finds text across the drawing and replaces it |
| **Text ▸ Convert Text to Polylines** | Turns the selected text into filled letter outlines |
| **Text ▸ Text Along Path** | Sets a text along a line, arc, polyline or shape |
| **Text ▸ Font Mapping…** | Chooses installed fonts for fonts this Mac doesn't have |
| **Text ▸ Redlines ▸** | Review mark-up kept apart from the drawing |

![The Text menu](../images/text-menu.png)

### Format Text

**Text ▸ Format Text…** opens one dialog with **Font**, **Size**, **Style** (Bold,
Italic, Underline, Plain), **Alignment** and **Line spacing** (Single, 1½, Double). Each
change applies straight away, as its own undo step, as if you had chosen it from the Text
menu. With no text selected the dialog says so, and its settings are for the next text.

![The Format Text dialog](../images/text-format-dialog.png)

### Change capitals

Select one or more text objects and choose **Text ▸ Capitalization ▸** and a case. Title
Case capitalises every word; Sentence case capitalises the first letter of each sentence.

### Check spelling

1. Select the text objects to check, or select nothing to check all the drawing's text.
2. Choose **Text ▸ Check Spelling…**.
3. For each word the checker doesn't know, the **Check Spelling** window shows it with
   suggestions. Pick a suggestion or type a word in **Change to**, then:
   - **Change** replaces it (one undo step per change);
   - **Skip** leaves this one;
   - **Ignore All** leaves this word everywhere for the rest of the check;
   - **Done** stops.

![Check Spelling with suggestions for a misspelt word](../images/text-spelling.png)

The check uses the Mac's own spelling checker. If none is available it falls back to the
system word list. The status bar says how many words were checked.

### Find and replace text

**Text ▸ Find-Replace Text…** opens **Find and Replace Text**.

1. Type what to look for in **Find**, and the new text in **Replace with**.
2. Tick **Match case** or **Whole words** if you need them.
3. Under **Look in**, choose where to search: **Text, notes and names**, **Device
   fields** and **Records**.
4. Tick **Only the selected objects** to limit the search to the selection.
5. Click **Find All** to select every object with a match, or **Replace All** to replace
   them (one undo step).

### Turn text into shapes

**Text ▸ Convert Text to Polylines** replaces the selected text with its letter outlines
as filled shapes, with the holes in letters such as O and A kept. Use it for signage or
for files that will be opened where the font isn't available. The result is no longer
editable as text.

## Set text along a path

1. Select one text object and one line, arc, polyline or shape.
2. Choose **Text ▸ Text Along Path**.

The text is set character by character along the path, reading left to right, with its
styled runs kept. In **Object Info**, **Along Path** has:

- **start**: how far along the path the text begins;
- **Other side**: puts the text on the other side of the path;
- **Release**: sets the text straight again.

The text moves, turns and exports with its path.

![A title set along an arc](../images/text-along-path.png)

## Text in Object Info

Select a text object to see its settings in the **Object Info** palette (⌘I):

| Field | What it does |
| --- | --- |
| **Text Style** | The text style it uses, or the class's (see below) |
| X, Y, **Size**, **Rotation** | Where it is, how big and at what angle |
| **Align** | Left, Center, Right |
| **Font** | The family. "Mixed" when its characters differ |
| **Face** | An installed font, or (Text's Own) |
| **Style** | B, I, U. A dimmed button means some characters have it and some don't |
| **Characters** | Shown when characters differ in size or colour |
| **Line Spacing** | Any spacing, in single lines (1 single, 1.5, 2 double) |
| **Paragraph Space** | Extra space **before** and **after** each paragraph, in single lines |
| **Background** | **Box behind the text**: fills a box behind it so it reads over the drawing |
| **Along Path** | Only for text set along a path (see above) |
| **Rich Runs** | The styled spans of the text, one row each |

A font, face or style chosen in Object Info goes on every character of the text.

### Rich runs

Each row of **Rich Runs** is a span of characters with its own styling: **s:** and
**e:** are the first and last character positions, then B, I, U, a size (0.5× to 3×) and
a colour. **×** removes the span. **+ Add Span** adds one (bold, over the first word to
start with). Styling characters while typing makes these rows for you; the list is there
to fine-tune them.

### Line and paragraph spacing

**Text ▸ Spacing ▸** sets Single, 1½ Spacing or Double. Object Info's **Line Spacing**
takes any value, and **Paragraph Space** adds space before and after each paragraph (a
paragraph starts after a Return). The text is laid out the same way on screen, in PDF,
SVG, DXF and DWG, and its selection box follows. While you type, the lines show as far
apart as they will draw.

### Background box

Tick **Box behind the text** to fill a box behind the text with its fill colour, or
white when it has no fill. It shows on screen and in SVG and PDF output.

## Text styles

A text style is a named set of font, size, style and colour, kept in the file as a
resource. Five starter styles come with every new drawing: Title, Heading, Body Notes,
Dimensions & Labels and Monospace Technical.

Text styles apply to text, dimensions, callouts and other annotations, data tags and
report tables. Change a style and everything using it changes.

### Make or edit a text style

1. Open the **Resource Manager** (**Window ▸ Palettes ▸ Resource Manager**) and expand
   **Text Styles**.
2. Click **+ New Text Style…**, or **Edit…** beside a style. **Dup** duplicates it and
   **×** deletes it (objects using it become unstyled).
3. Set:
   - **Name**;
   - **Family**: Sans Serif, Serif or Monospace;
   - **System Font**: an installed font, or (Family Default);
   - **Style**: B, I, U;
   - **Printed Size** in mm (0 mm keeps each object's own size);
   - **Colour**: tick **Override** to give the style its own colour.
4. Save.

Text styles also show in the **Resource Browser** (⌘R) under Text Styles, where they can
be edited, renamed, duplicated, deleted and filed in folders. See
[Resource Manager](resource-manager.md).

### Apply a text style

Select the objects and pick the style from **Text Style** at the top of Object Info.

### Class text styles

A class can carry a text style. In the **Navigation** palette's class tree, right-click
a class, open **Attributes** and choose its **Text Style**. Text in that class with no
style of its own takes the class's; Object Info shows it as **Class Style (name)**. See
[Layers and classes](layers-classes.md).

## Fonts

### Installed fonts

Besides the three built-in families, every TrueType and OpenType font installed on the
Mac is listed in the font menus (the text bar, the View bar, Object Info's **Face**, Format
Text and the text style editor). A single text can mix fonts.

### Fonts in PDF

PDF export embeds the installed fonts your text uses, keeping only the characters used,
so the text looks right on any computer and can still be searched and copied. Text in a
font that can't be embedded (not found, or missing characters) uses the nearest standard
PDF font. See [PDF and images](pdf-images.md).

### Fonts this Mac doesn't have

A file from another computer may name fonts that aren't installed here. Those texts draw
in the nearest of sans serif, serif and monospace until you map them.

1. Choose **Text ▸ Font Mapping…**.
2. The window lists each **Face in the drawing** that isn't installed, and what it
   **Draws in**.
3. Pick an installed font for each, or **Nearest built-in**.

The mapping is one undo step and is used on screen and in PDF and SVG output. The text
keeps its own font names, so it shows in the original font again on a computer that has
it. Fonts in imported Vectorworks files also come in through text styles; see
[Vectorworks files](vwx.md).

## Redlines

**Text ▸ Redlines ▸** keeps review mark-up apart from the drawing. Redlines live in a
**Redlines** class drawn in red, made the first time it is needed.

| Command | What it does |
| --- | --- |
| **Add Redline Note…** | Type a note; it goes in a red cloud in the middle of the view |
| **Redline Selection** | Copies the selected objects into the Redlines class as mark-up |
| **Show Redlines** | Shows or hides the redlines |
| **Accept Redlines** | Makes the redlines part of the drawing, in the active class |
| **Clear Redlines** | Deletes all the redlines |

Each is one undo step.

## Limits

- Text colours from Vectorworks files are not read.
- Line and paragraph spacing are not read from or written to Vectorworks, DXF or DWG
  files.
- Convert Text to Polylines can't be turned back into text.

## See also

- [Dimensions and notes](dimensions-notes.md)
- [Attributes](attributes.md)
- [Resource Manager](resource-manager.md)
- [Tool set: Basic](tools-basic.md)
