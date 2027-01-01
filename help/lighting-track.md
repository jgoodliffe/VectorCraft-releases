# Lighting track runs

[← Guide](README.md)

A track run is one object laid along a path: a straight line, a polyline or an arc. It is cut from the stock lengths you list, joined, and fed from one or more feeds. Fixtures hung on it count toward the load of the circuit that feeds that part of the run.

![Track runs with fixtures in plan](../images/struct-track-plan.png)

![Track runs in 3D](../images/struct-track-3d.png)

## Place one

Choose **Production ▸ Structures & Grip ▸ Lighting Track (Line / Polyline / Arc)**. Set the length, polyline points or arc radius and sweep in **Object Info**. An arc is made of straight chords, each no longer than your longest stock length.

Tick **Curved** for track that bends: an arc then follows its true radius, and a polyline becomes one smooth line through its points. It has no corner joiners, and is cut by its length along the curve. Check with the maker that their track bends that tightly.

![A track bent through its points and one bent to an arc](../images/track-curved.png)

## Stock, joiners and the cut list

- **Stock Lengths**: the lengths you have (1, 2 and 3 m to start). Edit, add or remove them.
- The run is cut from the longest stock first, then the remainder from the shortest length that covers it. Object Info and the **Track Schedule** report list each stock length, what it is cut to and how many, with the waste.
- **End caps** close the ends with no feed in them.
- **Maker** and the **No.** fields hold the maker's part numbers. They go in the parts list and the **Track Schedule**, ready to order from. VectorCraft has no list of its own.
- **Straight joiners** go between pieces in a run, **corner joiners** between polyline legs and arc chords.

## Feeds and circuit loads

Each **Feed** has a circuit name, a rating in amps and the distance along the run where it enters. A feed powers the track from where it enters to the next feed; the first feed also powers the track before it.

Put a light down near the track, or drag it there, and it goes on the track at its height. Lights that stand on the floor or are fixed to a wall stay where they are, and a nearer pipe or truss takes the light instead.

A lighting device within **Fixture Reach** of the track counts as hung on it, and its wattage counts toward its circuit. For each circuit Object Info shows the fixtures, watts, **amps at 230 V or 120 V** (watts over volts) and the **percentage of the circuit's rating**. It warns **Near the limit** above the percentage you set (80% to start) and **Overload** above 100%.

Set **Circuits** to 2, 3 or 4 for a track that carries several side by side. Name each in the feed (`1, 2, 3`); one name gives `1-1`, `1-2` and so on. A light counts on the circuit in its **Circuit Number**, or on the first when it names none of them. **Share Circuits** fills those in along the track, in turn.

Set **Data Line** to **DALI** or **DMX** for a track that carries control beside its power. Object Info warns above 64 lights on a DALI line, and when a DMX line has lights from more than one universe. It takes the whole track as one line.

**Space Evenly** puts the lights within reach on the track, evenly apart and at its height. Lights that are locked or hung on another position stay where they are.

## Reports and worksheets

**Production ▸ Structures & Grip ▸ Track Schedule** places a report of every circuit and every cut list. A worksheet can read `PARAM('Length')`, `Pieces`, `Joiners`, `Feeds`, `Circuits`, `End Caps`, `Maker`, `Data`, `Weight`, `Voltage`, `Fixtures`, `Watts`, `Amps`, `Max Load` and `Overloaded`.

## Planning aids only

Stock lengths, weights, ratings and the load figures are generic and yours to edit. The amps assume a power factor of 1. A qualified electrician must size and sign off the real circuits.
