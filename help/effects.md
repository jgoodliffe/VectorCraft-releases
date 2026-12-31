# Water, flame and pyro effects

[← Guide](README.md)

> **Safety: this is a visual preview and a planning aid, not a safety calculation.** The
> [safety zones](#safety-zones) use generic placeholder distances that you set. VectorCraft does
> not work out fallout or splash zones, fuel or charge data, wind, or anything a regulation or
> a licensed operator would ask for. It does not compare against a real device. Do not use it
> to approve a water, flame or pyrotechnic design.

Three kinds of effect device let you put water jets, flame projectors and pyrotechnics in the
plan, patch them, and watch them in the [Visualiser](visualiser.md): water arcing and falling
under gravity, flames rising in plumes, and sparks and stars bursting. Flames and bursts also
light the scene around them.

## Place a device

**With a tool.** In the **Lighting** tool set choose one of the three tools:

| Tool | Key (Mac) | Key (other keyboards) |
|---|---|---|
| Water Jet | ⌥⇧F | Alt+Shift+F |
| Flame Projector | ⌥⇧G | Alt+Shift+G |
| Pyro | ⌥⇧P | Alt+Shift+P |

1. Click where the nozzle stands.
2. Click toward the way it leans. A second click within 5 cm of the first stands it upright.

**From the menu.** Choose **Production ▸ Effects ▸ Add Water Jet**, **Add Flame Projector** or
**Add Pyro**. The device follows the pointer, upright: click where it goes. It is then selected.

Either way it is one undo step. In plan each kind has its own symbol: ripples for water, a
flame for a projector, spokes for pyro. A device that leans draws a line the way it leans.

## Set it up in Object Info

| Row | What it does |
|---|---|
| **Type** | Water Jet, Flame Projector or Pyro. Changing it brings that kind's usual size. |
| **Model** | A name shown under the symbol |
| **X**, **Y**, **Nozzle Height** | Where it stands and how high the nozzle is above the layer |
| **Heading**, **Lean** | Which way it leans in plan, and how far from vertical (0 to 80°) |
| **Jet Height** / **Flame Height** / **Burst Height** | A jet's arc peaks at this height; a flame plume reaches it; pyro rises to it |
| **Spray** (water) | **Straight jet**, **Fan** (a flat sheet; it leans at least 15°) or **Mist** (a wide cone of fine droplets) |
| **Fan Angle** (fan) | The sheet's spread across the heading |
| **Burn Time** (flame) | The longest the flame burns for one fire command |
| **Pyro Type**, **Duration**, **Colour** (pyro) | **Gerb** (a fountain of sparks for the duration), **Comet** (a shell that climbs to the height and bursts into stars that fall for the duration) or **Mine** (one wide burst of stars); the spark colour |
| **Channel**, **Universe**, **DMX Address** | Its patch, if any |
| **DMX Mode** | The channels it takes (below) |
| **Exclusion Radius**, **Audience Distance** | Planning distances in metres ([below](#safety-zones)) |
| **Safety Zones** | Show the zones in plan and in the Visualiser |

## Safety zones

A planning aid only. Each device has an **Exclusion Radius** (nobody inside while it can run) and
an **Audience Distance** (the least distance to a seat or table), in metres from the nozzle in
plan. Until you edit them they show **generic default** placeholders: for a water jet the landing
range of its arc plus a metre, for a flame one and a half times its height (at least 3 m), for
pyro its burst height (at least 5 m), with twice that for an audience. These are not
manufacturer data. Set them from the device's own documentation, your method statement and the
local authority.

Turn on **Safety Zones** in Object Info to draw a red circle at the exclusion radius and a
dashed amber one at the audience distance in plan, and a ring with posts in the
[Visualiser](visualiser.md) (its **Effects safety** section has a **Safety zones** switch).
Object Info and the Visualiser flag a device with seats inside its exclusion radius or any seat
or table inside its audience distance. The check ignores scenery, walls and wind.

**Production ▸ Effects ▸ Effects Safety** places a table listing every device, both
distances, the nearest seat or table, and which seats and tables fall inside each distance. Like
the other safety reports it ends with the planning-aid line.

## DMX

| Kind | Channel | Function | Range |
|---|---|---|---|
| Water jet | 1 | Height | 0 to 255 = 0 to 100% of the jet height |
| | 2 | Valve | 0 to 127 closed, 128 to 255 open |
| Flame projector | 1 | Safety | 0 to 199 safe (never fires), 200 to 255 armed |
| | 2 | Fire | 0 to 127 off, 128 to 255 fire; 128 is half height, 255 full |
| Pyro | 1 | Fire | 0 to 127 off, 128 to 255 fire |

A flame cuts out after its **Burn Time** even if the fire channel is held. A pyro device fires
one burst each time its channel rises past 128.

Recorded DMX and live input drive patched devices. A patched device whose universe is not in
the data stays dark.

## Cues

Give a device a **Channel** name and the cue stack, fades and the plot drive it by that name,
like a lighting device. A jet's cue level sets its height and opens the valve; a flame or pyro
device fires when its level is 50% or more. A device the cue leaves out is off.

A device with **no** channel and no patch is not cued: water runs, and a flame or pyro device
repeats on a loop (it fires, rests two seconds, and fires again) so you can see it. The
Visualiser's **Master** dims the glow and **Blackout** turns every effect off.

## Wind

**Production ▸ Effects ▸ Effects Wind…** sets one steady wind for the whole drawing: a **Speed**
in m/s (0 to 40) and the direction it is **Blowing toward**, as a device's heading (0° toward the
bottom of the plan, 90° toward the right). **Calm** puts it back to zero. It is one undo step per
drag or typed value, and a drawing with no wind saves none.

While it blows, water, sparks and comet stars drift with the air and slow down against it, so a
mist is carried further than a tight jet and a jet's arc is a little lower than its set height.
With no wind there is no drag at all. Flames are not bent by it, it is uniform (no gusts), and the
[safety zones](#safety-zones) do not allow for it. It is a preview and a planning figure, not a
weather or safety calculation.

## Effects timeline

The Visualiser's **Effects timeline** (see [Lasers](lasers.md#effects-timeline)) also plays water,
flame and pyro. Choose **Add track** and pick a device, then **Add clip**. While the clip plays the
device runs, whatever the Source is, and stops when it ends. **Intensity** (a key, with the fades)
sets a jet's or flame's height; a pyro device fires at any level above zero. A flame still cuts out
after its **Burn Time**, and a gerb, comet or mine plays its burst from the clip's first frame.
The picture is the same whether you scrub, chase timecode or play. Only Intensity applies to these
clips, and a track drives one device.

## MVR

Effect devices go out in an MVR file as fixtures and come back as effect devices, with their
type, position, height, lean, channel and patch. VectorCraft also stores the spray, pyro type,
colour, durations and safety distances in the file, so those return when the MVR came from
VectorCraft. Another program's MVR that names one of VectorCraft's effect GDTF files comes in
with that kind's usual settings. See [GDTF and MVR](gdtf-mvr.md).

## What the Visualiser shows

Open the [Visualiser](visualiser.md) in its **Lit** view.

- **Water** flies on true parabolas under gravity (9.81 m/s²), with the speed chosen so the
  arc peaks at the set height at the set lean. There is no collision, and the
  water stops at the layer. With a [wind](#wind) blowing it also drifts and slows. A stream builds outward from the nozzle when the valve opens.
- **Flames** rise in a flickering plume, white-yellow at the burner through orange to dull red.
- **Pyro** sparks and stars fly on the same parabolas, white-hot at first, then their colour,
  fading out.
- **Light.** Flames and bursts throw warm light on the floor and scenery around them.

The picture is drawn from the clock alone, so the same moment always looks the same.

**Budget.** At most 1,024 particles per device and 4,096 per frame over all devices. When a stage
asks for more, every device is thinned in the same proportion, so a busy stage costs no more
than a full one. At most 8 glows light the scene.

## What is not here

No splash, fallout or flame-reach analysis (the zones are circles about the nozzle); no comparison with a
real device; no gusts or turbulence, and flames ignore wind; no keys but Intensity on its timeline clips; no
manufacturer GDTF profiles; only one DMX mode per kind.
