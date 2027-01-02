# Stream Deck and button controllers

[← Guide](README.md)

Run VectorCraft from a row of buttons. VectorCraft can listen for commands from your own
computer, so a button controller can run a menu command, switch the 3D view, recall a
saved view, step the Visualiser cue stack, play or pause it, show or hide a layer or
class, select equipment and check the drawing. VectorCraft works with the Elgato Stream Deck through a plug-in built on Elgato's
published plug-in SDK (in the `integrations/streamdeck` folder of the VectorCraft source).
Anything else that can send a web request can use the same commands.

This is for a show designer at the desk: a button for **Go**, buttons for the views you
always use, buttons to hide the rig while you work on the stage.

## Turn it on

1. **Tools ▸ Options ▸ VectorCraft Preferences… ▸ Remote Control**.
2. Tick **Allow a button controller to drive VectorCraft**. The pane says
   *Listening on 127.0.0.1:9760*. Change the port if another program uses it.
3. **Command list…** opens a window with every command and every menu command id.

![Remote Control in VectorCraft Preferences](../images/new-remote.png)

It is **off** until you tick it, and off again after you untick it.

## Safe by design

- **This computer only**, until you [let others in](#control-it-from-another-computer). It listens on
  `127.0.0.1`, so nothing on your network or the internet can reach it. Requests that carry a web page's `Origin` or a different host
  name are refused, so a web page open in your browser cannot press your buttons.
- **No files, no programs.** Nothing opens, saves, exports, imports or prints a file,
  runs a program, checks for updates, uses Project Sharing or any network service, closes
  drawings or quits. Those menu commands are refused.
- **Menu rules apply.** A command that is greyed in the menu is refused, and so is one that
  would touch the drawing while a dialog is open or something is being dragged. Anything that
  changes the drawing is one undo step, so **Edit ▸ Undo** takes it back.
- Programs on your own computer need no password. Other computers always need the key. Do not
  forward the port.

## The commands

Send a JSON request to `http://127.0.0.1:9760/command` with
`Content-Type: application/json`. `GET /state` returns the state for button feedback and
`GET /commands` this table as JSON. The same table is in **Command list…** and at
`http://127.0.0.1:9760/` in a browser.

| Command | Arguments | What it does | Example |
|---|---|---|---|
| `state` | `id` (optional) A menu command id: its enabled, checked and label are returned as `menu` | Return the state for button feedback: active tool, view, zoom, render mode, what is selected, unsaved changes, current cue, playing, layers, classes and saved views. | `{"command":"state"}` |
| `menu` | `id` A menu command id, such as `Undo` or `Tool(Line)` (see the list in the window) | Run a menu command as if it was chosen from the menu bar. Commands that open or write files, print, quit, or use the network are refused. | `{"command":"menu","id":"Tool(Line)"}` |
| `view` | `name` A standard view: `Top/Plan`, `Front`, `Right Isometric` and so on (spaces and case are ignored) | Switch the standard view. | `{"command":"view","name":"Right Isometric"}` |
| `render` | `name` A render mode: `Wireframe`, `Hidden Line`, `Shaded`, `Lit` and so on | Switch the 3D render mode. | `{"command":"render","name":"Shaded"}` |
| `saved_view` | `name` The name of a saved view (or its id as a number) | Restore a saved view: its layers, classes, pan, zoom and 3D camera. | `{"command":"saved_view","name":"FOH"}` |
| `cue.go` | none | Go: start the next cue in the Visualiser cue stack (the first when none has started). | `{"command":"cue.go"}` |
| `cue.back` | none | Back: start the cue before the current one, or release when on the first. | `{"command":"cue.back"}` |
| `cue.release` | none | Release: forget every manual Go and return to the start. | `{"command":"cue.release"}` |
| `cue.goto` | `number` A cue number, such as 12 or 12.5 | Go to the cue with this number. | `{"command":"cue.goto","number":12}` |
| `playback` | `state` `play`, `pause`, `toggle` or `rewind` | Set the Visualiser playback state. | `{"command":"playback","state":"toggle"}` |
| `layer` | `name` A layer's name; `visible` (optional) `true` or `false`; leave out to toggle | Show, hide or toggle a layer by name (one undo step). | `{"command":"layer","name":"Rig","visible":false}` |
| `class` | `name` A class's full name, such as `Lighting-Devices`; `visible` (optional) `true` or `false`; leave out to toggle | Show, hide or toggle a class by name (one undo step). | `{"command":"class","name":"Lighting-Devices"}` |
| `show` | `what` `beams`, `focus lines`, `guides`, `redlines`, `view cube`, or a kind of object from the state's `kinds`; `visible` (optional) `true` or `false`; leave out to toggle | Show, hide or toggle something drawn over the drawing, or every object of a kind for this session. | `{"command":"show","what":"focus lines","visible":true}` |
| `layer.active` | `name` A layer's name | Make a layer the active one (one undo step). | `{"command":"layer.active","name":"Rig"}` |
| `class.active` | `name` A class's full name | Make a class the active one (one undo step). | `{"command":"class.active","name":"Lighting-Devices"}` |
| `select` | `type` (optional) Lights of this type, by its name or part of it; `position` (optional) Only what hangs on the position with this name; `add` (optional) `true` to keep what is already selected | Select equipment by type, position or both. The answer's `found` is how many matched. | `{"command":"select","type":"Wash","position":"LX 1"}` |
| `zoom` | `to` A percentage such as 100, or `in`, `out`, `objects` or `page` | Zoom the drawing. | `{"command":"zoom","to":"objects"}` |
| `pan` | `right` (optional) How far, in widths of the view: 0.25, or -0.25 for left; `up` (optional) How far, in heights of the view | Move the view across the drawing. | `{"command":"pan","right":0.25}` |
| `check` | `what` (optional) `rig`, `power`, `network` or `signal`; leave out for all of them | Check the drawing. The answer has `errors` and `warnings`, counted, and `issues`, the first 100, each with its `area`, `severity` and `text`. | `{"command":"check","what":"power"}` |

Every answer is JSON: `"ok": true` with the state, or `"ok": false` with an `error`. The
state holds the active `tool` (and `tool_id`, a menu command id), the `view`, the
`render` mode, whether the Visualiser is open and `playing`, the current `cue` (number,
name, fade progress), `cue_count`, every layer and class with `visible` and `active`, the
saved views and the cues. It also has the `zoom` in percent, how many objects and lights are
`selected` and `selected_lights`, the `file` name, whether there are `unsaved` changes, and
`busy`, the reason commands are waiting, if they are. `suits` lists up to 16 menu commands that suit the selection, each with its `id` and a short `label`, the likeliest first. `kinds` lists the kinds of object drawn and whether each is
`visible`, and `last` is how the last command went, whichever program sent it. Ask `state` with an `id` to get that menu command's `enabled`, `checked` and
`label` too.

`GET /events` stays open and sends the state each time it changes, at most ten times a second, as
server-sent events (`event: state`, then `data:` with the JSON). Up to eight programs can listen at once.

Reports and worksheets are worked out from the drawing whenever they are shown, so there is no command to
refresh them.

### Menu command ids

`menu` takes the id of any menu command. The ids are listed with their menu in the
**Command list…** window, for example `Undo`, `Tool(Line)`, `Group`, `FitToObjects`.
An id is the command's name in VectorCraft and does not change between releases.

## Control it from another computer

For a controller or a copy of Companion on another machine:

1. In **Preferences ▸ Remote Control**, tick **Let other computers on this network connect**. It is off until you do.
2. **Copy** the key, and have the other program send it with every request as a header:
   `Authorization: Bearer` and the key.
3. Use the address shown after *Listening on*, such as `http://192.168.1.20:9760/command`. macOS or Windows may ask
   whether to let VectorCraft accept connections.

Only computers on a private network, such as the show's own, are answered. A request without the key is refused with
401, and can't even read the command list. **New Key** stops the old one at once. Requests and the key are not
encrypted, so anyone who can watch the network's traffic can read them: use it only on a network you trust. OSC and
the Stream Deck plug-in still work on this computer only.

## Companion, QLab and other OSC programs

Tick **Listen for OSC too** under **Remote Control** to send the same commands as Open Sound Control
messages, over UDP to `127.0.0.1` and the same port. In Bitfocus Companion, use its generic OSC
connection. It has to run on the same computer.

The address is `/vectorcraft/` and the command. Its arguments follow in the order of the table above:

| To do this | Address | Arguments |
|---|---|---|
| Go | `/vectorcraft/cue.go` or `/vectorcraft/cue/go` | none |
| Front view | `/vectorcraft/view` | `Front` |
| Hide a layer | `/vectorcraft/layer` | `Rig`, `0` |
| Select the washes on LX 1 | `/vectorcraft/select` | `Wash`, `LX 1` |

- To leave out an optional argument before one you want, send an empty text.
- A button that sends 1 when it goes down and 0 when it comes up works: after a command's own arguments,
  a 0 is ignored.
- Each message is answered with `/vectorcraft/reply`: the command, 1 if it worked or 0 if not, and what
  was wrong. It goes to the port the message came from.
- `/vectorcraft/state` also sends back `/vectorcraft/state/cue`, `playing`, `view`, `render`, `selected`
  and `unsaved`, for buttons to show.
- Messages in a bundle run at once, whatever time it gives.

## The Stream Deck plug-in

This is a **beta**: it hasn't been tried on a real Stream Deck yet. Please
[say how it goes](https://github.com/jgoodliffe/VectorCraft-releases/issues).

1. Download `app.vectorcraft.streamdeck.streamDeckPlugin` from the
   [download page](https://github.com/jgoodliffe/VectorCraft-releases/releases/latest). It needs the Stream Deck app 7.1 or newer.
2. Open the file to install it.
3. Turn on **Remote Control** in VectorCraft, then drag an action from **VectorCraft** in Stream Deck's list onto a key or dial.

| Action | On a | What it does |
|---|---|---|
| **Run Command** | key | Any menu command by its id. Lit while it's ticked, such as the tool in use; dim when it can't run. |
| **Cue** | key | Go (with the current cue's number), Back, Release, or go to a cue number. |
| **Set View** | key | A standard view, a render mode or a saved view. |
| **Toggle Layer** | key | Shows or hides a layer or class. Lit while it's visible. |
| **Playback** | key | Plays, pauses or rewinds the Visualiser. |
| **Selected** | key | How many objects or lights are selected. Press to zoom to them, or to clear the selection. |
| **For Selection** | key | Turns into a command that suits what's selected. Put several side by side and each takes the next one. |
| **Dial** | dial | Zooms, moves the view, or steps through layers, standard views or cues. Press it, or tap the strip, for what the strip says. |

### Keys that follow the selection

Drag **For Selection** onto as many keys as you like. Select some lights and they become **Edit Light**, **Focus**,
**Select by Type** and so on. Select a truss and the first is **Change Trim Height**. With nothing selected they offer
**Undo**, **Select All** and the like.

![For Selection keys with lights selected](../images/streamdeck-suits.png)

- They fill along each row of the page. To keep a key to one place in the list, choose it under **Command** in the key's settings.
- In a mixed selection, the commands are for whatever there is most of.
- A key does what it says on it. It never becomes **Cut** or **Delete**.
- They need VectorCraft 0.9.51 or newer. With an older one they stay blank.

Each key takes your own title and its own colour when lit. A key that can't do its job turns red for three
seconds and says why. **offline** means VectorCraft isn't open, or **Remote Control** isn't ticked.

## Limits

- Cue Go, Back and Release move the Visualiser's own cue stack; they do not send anything
  to a lighting console.
- Playback works on the Visualiser's clock. A drawing with nothing to play stays paused.
- The plug-in was tested with VectorCraft and a stand-in for the Stream Deck app, not yet with a real Stream Deck.
- OSC was tested with messages made here to the published OSC 1.0 layout, not with Companion or QLab.
