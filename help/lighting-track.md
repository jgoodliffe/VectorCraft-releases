# Lighting track runs

[← Guide](README.md)

A track run is one object laid along a path: a straight line, a polyline or an arc. It is cut from the stock lengths you list, joined, and fed from one or more feeds. Fixtures hung on it count toward the load of the circuit that feeds that part of the run.

![Track runs with fixtures in plan](../images/struct-track-plan.png)

![Track runs in 3D](../images/struct-track-3d.png)

## Place one

Choose **Production ▸ Structures & Grip ▸ Lighting Track (Line / Polyline / Arc)**. Set the length, polyline points or arc radius and sweep in **Object Info**. An arc is made of straight chords, each no longer than your longest stock length.

## Stock, joiners and the cut list

- **Stock Lengths**: the lengths you have (1, 2 and 3 m to start). Edit, add or remove them.
- The run is cut from the longest stock first, then the remainder from the shortest length that covers it. Object Info and the **Track Schedule** report list each stock length, what it is cut to and how many, with the waste.
- **Straight joiners** go between pieces in a run, **corner joiners** between polyline legs and arc chords.

## Feeds and circuit loads

Each **Feed** has a circuit name, a rating in amps and the distance along the run where it enters. A feed powers the track from where it enters to the next feed; the first feed also powers the track before it.

A lighting device within **Fixture Reach** of the track counts as hung on it, and its wattage counts toward its circuit. For each circuit Object Info shows the fixtures, watts, **amps at 230 V or 120 V** (watts over volts) and the **percentage of the circuit's rating**. It warns **Near the limit** above the percentage you set (80% to start) and **Overload** above 100%.

## Reports and worksheets

**Production ▸ Structures & Grip ▸ Track Schedule** places a report of every circuit and every cut list. A worksheet can read `PARAM('Length')`, `Pieces`, `Joiners`, `Feeds`, `Weight`, `Voltage`, `Fixtures`, `Watts`, `Amps`, `Max Load` and `Overloaded`.

## Planning aids only

Stock lengths, weights, ratings and the load figures are generic and yours to edit. The amps assume a power factor of 1. A qualified electrician must size and sign off the real circuits.
