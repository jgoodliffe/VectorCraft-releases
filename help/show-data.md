# Show data as JSON

[← Guide](README.md)

**File ▸ Export ▸ Show Data (JSON)…** writes the drawing's equipment, and what connects it, as one text file that a
script, a database or another program can read. It is for passing data on: VectorCraft doesn't read it back.

![Exporting the show data](../images/show-data.png)

**What to export** works as it does for the [other formats](files.md#export-options). Lines, text, walls and other plain
drawing stay behind.

## What is in it

| Name | What it holds |
|---|---|
| `format`, `version` | `vectorcraft-show-data` and `1` |
| `units` | Lengths and positions in mm, weights in kg, angles in degrees, whatever the drawing's own units |
| `show` | Name, venue, designer and date from the drawing's details |
| `equipment` | Lights, screens, projectors, speakers, truss, hoists, stages, distributors, network and signal devices |
| `cables` | Each drawn cable: number, type, both ends, its run and the length needed with slack, and its route |
| `signals` | Each line of the signal flow diagram, with the device and port at both ends |
| `network` | `links` between network ports, and `vlans` |
| `powerFeeds` | Which output of which distributor feeds each other distributor |
| `ledWalls` | Each LED wall's cabinets, with their pixels, ports and positions, as in its [pixel map](led-walls.md) |

## Each piece of equipment

Every one has an `id`, a `kind`, a `family` and a `position` across and up the plan. The `id` is the object's own and stays the same from one
export to the next, and in MVR files, so a program can match what it read before. Cables, signals and links give the `id` of what is
at each end.

Where it is known, it also has `name`, `model`, `layer`, `class`, `height`, `weight`, `watts` and `circuits`. A light adds its
`hangingPosition`, `unit`, `channel`, `universe`, `address`, `footprint`, `mode`, `purpose`, `colour`, `gobos` and `focus`. Network
devices list their `ports`; distributors give their phases, volts and outputs.

**Something that isn't known is left out**, not written as nought. A new version of VectorCraft may add names; `version`
changes only if one comes to mean something else.

```json
{
  "id": "6F1C0D52-6C0B-4B53-9B0B-0A9B5F0C7A11",
  "kind": "Lighting Device",
  "family": "Lighting",
  "position": [1000.0, 2000.5],
  "height": 6000.0,
  "channel": "101",
  "universe": 3,
  "address": 41
}
```

## See also

- [File formats at a glance](files.md)
- [GDTF and MVR](gdtf-mvr.md)
