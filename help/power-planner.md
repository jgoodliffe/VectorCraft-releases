# Power planner

[← Guide](README.md)

**Production ▸ Cable/Power Planning ▸ Power Planner…** plans where a show's power comes from and
goes to. It builds on the distributors described in [Cables and power](cables-power.md).

> The planner is a planning aid only. Have a qualified electrician check the power design
> before it is built. Every sheet it makes says so.

## Supplies

Choose a preset and **Place supply**: generators by kVA, single-pole connector supplies and
venue supplies, for UK or EU 230/400 V and US 120/208 V. A generator's kVA is checked against
its load. The ratings are generic, not any maker's.

## The kit library

The kit library holds your own distros and breakouts: name, standard, input connector and
rating, rows of output ways (count, connector, rating) and how many you own. It is saved in
the VectorCraft settings folder. **Import…** merges a library file; items with the same name
are replaced. **Export…** writes one. **Place selected** copies the item into the drawing and
places one, so the file stays complete without your library. Ways may differ in rating; a
way is overloaded against its own rating.

A **Breakout** also has a weight and the length of its tails. Breakouts from the library are in the **Breakout**
menu of a [cable](cables-power.md)'s Object Info, so one can be fitted to the end of a multicore and counted in the cable
inventory and the Electrical Kit List. The cable keeps the breakout as it was when you chose it.

## Power-patch

**Power-patch unpatched loads** puts each load that is not yet on a way onto a distro:

- Devices on one hanging position stay together on the nearest distro with room.
- A position too big for any one distro is split, each load going to the nearest with room.
- Each load goes on the least-loaded leg, so L1, L2 and L3 stay balanced.
- A rack is one load of all the devices in it. A signal device outside a rack is a load of its own, or none when it stands for something on the plan that has its own. Link the rack or device to the plan (**On Plan**) so the nearest distro is found.
- **Hoist motors** are loads once **Motor Voltage** and **Motor Current** are typed in Object
  Info. A three-phase motor goes only on a way that gives three phases, and nothing else is
  put there. Tick **3-phase** on a kit item's output row (the starter kit has an **8-way Motor
  Distro**), or **Three-phase outputs** on a distributor in Object Info. Every motor counts as
  running at once, and the starting current is an estimate.
- A network device is a load once its **Mains Power** is typed in Object Info. Leave it at 0 when the device runs over PoE.
- Loads with no wattage are skipped and listed as warnings. Dimmer racks and supplies are not used.

The whole patch is one undo step.

## Feeder lengths

A feeder's length is plan distance × factor + height difference + slack. Set the factor and
slack in the planner, and a distro's height in its feed point.

To follow a real run instead, draw it with the
[Feeder Route tool](tools-cable-power.md#feeder-route). The planner then measures the drawn
cable: its route, the rise or drop at each end and its own slack. Reshape the cable and the
length follows. If the line is already in the drawing, select it (an open polyline) and the
distro, then **Draw feeder to … along selected polyline**. The distro needs its **Fed From** set
first.

Moving a distro leaves its feeder where it was, as with any cable. A warning lists feeders
with an end that is no longer at its distro. Routes set in a drawing by an earlier version are
still measured until a feeder is drawn in their place.

## Voltage drop and changes of voltage

Give each feeder's **size** (mm²) and **conductor** in the planner's *Voltage drop* table, or
in the fed distro's Object Info. The table shows, for each feeder, the current, the volts and
per cent lost along it, and the per cent lost all the way from the supply. A total over the
**Drop limit** (5 % unless you change it) is marked there, in the warnings, on the cable
schedule and on the one-line diagram.

A circuit is listed too when a power cable is drawn from its distro to its loads: its own
cables are added to the distro's total. The schedule only counts the circuits with no figure; the planner says why for
each. Each of those cables needs its size stated in Object
Info; **Confirm** accepts the usual size for that kind of cable.

A distro whose voltage differs from that of the one feeding it is worked as a transformer:
the power passes on, so the current in its feeder goes as the voltages (20 A at 115 V is
10 A at 230 V). A warning asks you to check that there really is one.

### A distro fed through a transformer

Tick **Transformer** in the fed distro's Object Info, whether or not it changes the voltage, and type what its plate or data sheet says:

| Row | What it is |
|---|---|
| Transformer Rating | kVA, all its phases together. |
| Impedance | Its impedance voltage, as a per cent (*uk* or *%Z*). |
| Full-Load Loss | Watts lost in its windings at its rated current (*Pk*). |
| No-Load Loss | Watts lost in its core whenever it is fed (*P0*). |

**Transformer Load** then shows how much of its rating it carries, its voltage drop and its losses. The drop is added to the total from the supply,
in the planner and on the cable schedule, and the losses to the load on everything that feeds it. Over its rating it is a warning, and
**Power-patch unpatched loads** won't fill it past that.

![A distro's transformer in the voltage drop table](../images/power-transformer-drop.png)

A figure that isn't given is never guessed: the drop needs the first three, and a warning says when it is left out.

There is no figure, and the reason is given, when a size is missing or is neither one that
IEC 60228 lists nor an American one (14 AWG to 500 kcmil), when aluminium is below 16 mm², when a three-phase
distro is fed from a single-phase one, or when the chain does not reach a supply. One missing
feeder leaves everything beyond it without a total. **≥** (*at least*, *min.* on sheets) means
a load on the way has no wattage.

How it is worked out, so you can check it:

- Resistance: IEC 60228's maximum d.c. resistance at 20 °C (flexible class 5 copper, class 2
  aluminium), taken to a conductor temperature of 70 °C. An American size is worked out as the
  [NBS copper wire tables](https://nvlpubs.nist.gov/nistpubs/Legacy/hb/nbshandbook100.pdf) do: from its area, with 2% for the twist of its strands.
- IEC 60364-5-52 annex G, with a reactance of 0.08 mΩ/m, which suits conductors laid
  together. Single cores laid apart drop more.
- The length is the stock length to lay, not the measured length.
- The power factor is the fed distro's. Loads further down with a lower one are not added in.
- A three-phase feeder counts its unbalanced neutral current, with the neutral the same size
  as the phases. The worst phase is shown, and totals add the worst of each cable.
- A transformer's drop is worked from its impedance and its full-load loss, at the load's current and power factor. Each phase is
  worked by itself; how a delta winding shares an unbalanced load between the lines feeding it isn't, nor is the current it takes to magnetise.
- Harmonics, joints, connectors and temperature above 70 °C are not counted.

## Warnings

The planner flags overloaded ways, overloaded legs, phase imbalance (percent between the
busiest and quietest leg), neutral current (percent of the phase rating; resistive estimate),
a generator over its kVA, fixtures without a wattage, loads on unknown ways, anything whose **Voltage** in Object Info its distributor doesn't give (blank is not checked, unless the library gives the light's, projector's or loudspeaker's), and more kit
used than owned. Thresholds are settable. Set **Load limit** under 100 % to be told when a way,
leg or generator carries more than that share of its rating, and to have circuits filled no
further. Click a warning to select what it is about; double-click to zoom to it.

## Power factors

**Power Factors and Diversity** lists each kind of equipment that draws power. Type the maker's power factor to work out its amps from
it: a 900 W light at 0.9 draws 4.35 A at 230 V. Its watts stay the same and its kVA goes up, all the way to the
generator. Left at **Distributor's**, it takes the power factor of the distributor it is on. Hoists aren't listed, as
their figures are already volts times amps.

## Diversity

Not everything runs at once. Under **Power Factors and Diversity**, set **Runs at Once** for a kind of equipment to ease what distributors, feeders and generators carry. Each output still counts all of what is on it, because any
one circuit can run flat out. A distributor eased this way gets a note of its running and connected kW. How far to go is for the
qualified person who checks the design.

## Sheets

**Place Power Sheet**, **Place Power Cable Schedule**, **Place Power One-Line Schematic** and **Place Electrical Kit List**
put live tables and a drawing on the active layer, which can be a sheet layer. The sheet has
each distro's leg amps, neutral, load (its busiest leg, or a generator's kVA, as a share of the rating), kW, ways used, totals and the kit list; the cable schedule
has each feeder, its length, the stock length to cut, its size, current and voltage drop, a
cut list and the circuits with drawn cables. The kit list has the distributors, breakouts, mains cables and feed adaptors to send,
with what you own and what is short. Feeders not drawn as cables are listed at their planned length, and circuits with no
drawn cable aren't counted.

The one-line schematic is a box per supply and distro. Under its name, leg amps and power, each
way in use has a line with a circuit breaker symbol, its number (the dimmer number on a rack),
its rating and tripping curve (*16 A C*, or a dimmer's kW), its phase (*3~* for a three-phase feed), what is on it
and its current. Loads on one hanging position are written together (*LX1 ×3*), and spare ways
are counted by rating. A feeder is drawn from its own breaker to the box it feeds, with its
connector, length and drop beside it. Overloaded ways are red.

- Circuit bars, drop boxes and kit breakouts have plain lines: their circuits are protected
  where they start.
- No tripping curve is given above 125 A, where the B, C and D curves of IEC 60898-1 don't apply.

## See also

- [Cables and power](cables-power.md)
- [Paperwork](paperwork.md)
