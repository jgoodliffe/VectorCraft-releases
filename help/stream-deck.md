# Stream Deck and button controllers

[← Guide](README.md)

Run VectorCraft from a row of buttons. VectorCraft can listen for commands from your own
computer, so a button controller can run a menu command, switch the 3D view, recall a
saved view, step the Visualiser cue stack, play or pause it, and show or hide a layer or
class. VectorCraft works with the Elgato Stream Deck through a plug-in built on Elgato's
published plug-in SDK (in the `integrations/streamdeck` folder of the VectorCraft source).
Anything else that can send a web request can use the same commands.

This is for a show designer at the desk: a button for **Go**, buttons for the views you
always use, buttons to hide the rig while you work on the stage.

## Turn it on

1. **Tools ▸ Options ▸ VectorCraft Preferences… ▸ Remote Control**.
2. Tick **Allow a button controller to drive VectorCraft**. The pane says
   *Listening on 127.0.0.1:9760*. Change the port if another program uses it.
3. **Command list…** opens a window with every command and every menu command id.

It is **off** until you tick it, and off again after you untick it.

## Safe by design

- **This computer only.** It listens on `127.0.0.1`, so nothing on your network or the
  internet can reach it. Requests that carry a web page's `Origin` or a different host
  name are refused, so a web page open in your browser cannot press your buttons.
- **No files, no programs.** Nothing opens, saves, exports, imports or prints a file,
  runs a program, checks for updates, uses Project Sharing or any network service, closes
  drawings or quits. Those menu commands are refused.
- **Menu rules apply.** A command that is greyed in the menu is refused. Anything that
  changes the drawing is one undo step, so **Edit ▸ Undo** takes it back.
- There is no password because only programs on your own computer can connect. Do not
  forward the port.

## The commands

Send a JSON request to `http://127.0.0.1:9760/command` with
`Content-Type: application/json`. `GET /state` returns the state for button feedback and
`GET /commands` this table as JSON. The same table is in **Command list…** and at
`http://127.0.0.1:9760/` in a browser.

| Command | Arguments | What it does | Example |
|---|---|---|---|
| `state` | `id` (optional) A menu command id: its enabled, checked and label are returned as `menu` | Return the state for button feedback: active tool, view, render mode, current cue, playing, layers, classes and saved views. | `{"command":"state"}` |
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

Every answer is JSON: `"ok": true` with the state, or `"ok": false` with an `error`. The
state holds the active `tool` (and `tool_id`, a menu command id), the `view`, the
`render` mode, whether the Visualiser is open and `playing`, the current `cue` (number,
name, fade progress), `cue_count`, every layer and class with `visible`, the saved views
and the cues. Ask `state` with an `id` to get that menu command's `enabled`, `checked` and
`label` too.

### Menu command ids

`menu` takes the id of any menu command. The ids are listed with their menu in the
**Command list…** window, for example `Undo`, `Tool(Line)`, `Group`, `FitToObjects`.
An id is the command's name in VectorCraft and does not change between releases.

## The Stream Deck plug-in

The plug-in has these actions: **Run Command**, **Cue** (Go, Back, Release or go to a cue
number), **Set View** (standard view, render mode or saved view), **Toggle Layer** (a layer
or a class) and **Playback**. Buttons show state: a layer button is lit when
the layer is visible, a tool button when its tool is active, a cue button shows the
current cue number. It is built with Elgato's Stream Deck SDK and is not distributed
with VectorCraft's app; see `integrations/streamdeck/README.md` in the source for how to
build and install it.

## Limits

- Cue Go, Back and Release move the Visualiser's own cue stack; they do not send anything
  to a lighting console.
- Playback works on the Visualiser's clock. A drawing with nothing to play stays paused.
- Not tested with a physical Stream Deck here; the plug-in follows the published SDK.
