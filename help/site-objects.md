# Site objects: marquees, cabins, ground protection and fencing

[← Guide](README.md)

Four parametric objects for the site around a show. Each draws in plan and 3D, counts what it is made of, moves, turns and mirrors as one object, and each change is one undo step.

![Site objects in plan](../images/site-objects-plan.png)

![The same in 3D](../images/site-objects-3d.png)

## Place them

Use the **Site** tool set.

- **Marquee** and **Site Cabin**: click two opposite corners. The length runs along the longer side.
- **Ground Protection** and **Fence**: click each corner of the route and double-click or press Enter at the end. A fence takes **Add Gate** in Object Info, with where it starts along the path and its width.

Everything else is set in **Object Info**. Path objects list their points, which you can edit, add to and remove.

## What each one counts

- **Marquee**: pole, frame or clear-span style, width, length, eave height and roof rise, and a bay length. Object Info lists bays, poles or legs (and king poles), floor, roof and wall area, an approximate weight and ballast per leg.
- **Site cabin**: office, welfare unit, toilet block, container or generator housing, with a generic size and weight you can replace, units side by side and stacked.
- **Ground protection**: track mats or road plates along the path, across a strip width. Mats are counted on each straight run, so a corner counts its mats twice. The weight of a mat comes from thickness times density unless you enter it.
- **Crowd Barrier** (Site set): the Fence object laid as a **Crowd Barrier** or **Stage Barricade**. The mode bar sets the unit length, height and **foot depth**, and which side the feet reach to (**Audience side** or **Stage side**: draw the line with the stage on your left, the audience on your right). The plan shades each unit's foot footprint, and counts straight, corner and gate units. At a bend of more than 5° the feet of the two units meet on a mitre, so the outside of the corner is filled with no gap and the inside has no overlap, and the two units share one stand there in 3D; a gate beside the bend leaves that foot square. Corner units sit at bends over 5°. The Site Equipment report lists the units and warns when seats of a seating layout stand inside the feet.
- **Fence**: crowd barrier, stage barricade, temporary fence or pedestrian barrier. Panels are counted between gates and corners in equal lengths no longer than the panel length. Object Info lists panels, gates, runs, stands, clamps and ballast blocks.

## Rope and stanchion

The **Rope and Stanchion** tool (Site set) lays a line of posts on round bases for queues, foyers and VIP areas. Choose **Rope**, **Belt** or **Twin Belt** in the mode bar, then click each corner and double-click or press `Enter` at the end. Finish on the first post to close the line into a loop.

A post stands at every corner and end, with the rest spaced evenly and never further apart than **Most Between Posts**. In **Object Info** you can also set the post height, sizes, weight and colours, how far a rope sags, and use **Add Opening** to leave a gap to walk through. An opening can go round a corner.

Object Info counts the posts and the ropes or belts, with the longest one you need. The Site Equipment report lists them too.

## Site model

The **Site Model** tool (Site set) builds a simple terrain. In **Spot Heights** mode each click is a point at the **Height** in the mode bar; in **Contour** mode the clicks trace a contour line at that height, and the run is filled in every 2 m. Double-click or press `Enter` to finish. With a site model selected, the points are added to it (one undo step); otherwise a new model is made.

The points are joined into a triangulated surface (a Delaunay triangulation, heights straight between points). In plan it draws contour lines at the **Contour Every** interval (every fifth is heavier and labelled), the outline and the spot heights; in 3D it is a solid with the surface on top. Object Info lists and edits the points, shows the area and height range, and **Height At** gives the ground height at any X and Y. Tick **Stand on the site model** on any other site object to raise it in 3D to the ground under its anchor point; the **Site Equipment** report lists the model. Clicking inside a model leaves objects beneath it free to select: it is picked at its outline and contour lines. Heights between your points are estimates, not a survey.

## Property line

The **Property Line** tool (Site set) draws a site boundary. Click each corner; double-click or press `Enter` at the last one, or click the first corner to close it. Clicking the first corner closes that boundary only; **Closed** in the mode bar says whether the others close, and stays as you set it. It draws as a dashed line (choose Dashed, Dash-Dot, Dotted or Solid) and, with **Label bearings, lengths and area** on, writes each leg's bearing (as a quadrant bearing such as `N 45°30'15" E`) above it and its length below, and the area of a closed boundary at its middle. Plan north is up.

**From Bearings…** in the mode bar types a boundary instead: a **Start** corner, then one leg per line as a bearing, a comma and a distance (`N 45°30'15" E, 120.5`). Bearings are quadrant bearings (N or S, degrees, minutes and seconds written with `°'"`, dashes or spaces, then E or W) or azimuths clockwise from north (`135.5`); distances read in the drawing's units, or with a unit (`120.5 ft`, `36.7 m`). The dialog shows the misclosure and area as you type. If a closed boundary's last leg returns to the start, the repeated corner is dropped. **Edit Legs…** in Object Info opens the legs of a drawn boundary as text; Apply rewrites the corners from the same start (one undo step).

The corners are plain reshape handles too. The labels print at the Text size and follow the layer scale. This is a drafting aid for typed or clicked bearings, not a survey adjustment.

## Stake

The **Stake** tool (Site set) marks a survey point: click it and it draws a ringed cross with the stake's **Name** above and its elevation (`EL 1.25m`) below. The name counts on with each stake (`ST-1`, `ST-2`…). The elevation is the typed **Elevation** in the mode bar, or, with **Elevation from site model**, the model's ground height under the click (the typed value is used where no model covers the point).

With **Set site model** on, each stake also adds its height at that point to the site model: the selected one, else the first in the drawing, else a new one (it needs three points before it has a surface). A stake on a point already in the model moves that point instead of adding another. The stake and its model point are one undo step. In Object Info, **Read From Site Model** takes the model's height at the stake's position and **Set Site Model** writes the stake's elevation into the model. See [Site model](#site-model).

## Cable ramps

The **Cable Ramp** tool (Cable/Power Planning set) lays cable protectors along a route: a flat top over one to eight channels, with a sloped edge each side. Pieces are counted on each straight run; at each bend of more than 5° (and up to 150°) a mitred **corner piece** joins the two runs, and each run stops short of the bend by half the ramp's width on the floor times the tangent of half the turn. The corner counts as one piece in the total (Object Info and the report show straight and corner pieces separately; a worksheet reads `Straight` and `Corners`), and a warning shows when a run between two bends is too short for its corner pieces. The plan shows each piece with its channels; the 3D body slopes at the edges. Object Info lists the cables on the floor that cross the ramp, and warns when the edges are steeper than 20°.

## Cable trays

The **Cable Tray** tool (Cable/Power Planning set) is described in [Cable/Power Planning tools](tools-cable-power.md#cable-tray). It is a path object like the others and reads in worksheets as `Sections`, `Supports`, `Width`, `Elevation` and `Style`.

## Site Equipment report

The **Site Equipment** report ([Paperwork](paperwork.md#place-a-report-in-the-drawing)) lists every site object with its count (bays, units, mats, panels, pieces, tables), length, weight and notes, then a total for each type.

## Ballast

The marquee sum is uplift (wind pressure `½ρv²` times a factor over the plan area) less the marquee's own weight, shared over its legs, times a safety factor. The fence sum is overturning about the downwind foot against the weight of panel and blocks, times a safety factor. You set the wind speed, the factors, the foot arm and the block weight.

## Worksheets

A worksheet reads any of them with `PARAM('Count')`, `Length`, `Weight`, `Ballast`, `Type` and `Name`; marquees add `Bays`, `Width`, `Poles`, `Area` and `Style`; cabins `Units` and `Area`; ground protection `Mats`, `Area` and `Mat kg`; fences `Panels`, `Gates`, `Corners`, `Straight`, `Foot depth`, `Stands`, `Clamps` and `Blocks`; cable ramps `Pieces`, `Channels`, `Width` and `Height`; rope and stanchion `Posts`, `Ropes`, `Openings`, `Longest rope`, `Height` and `Style`.

## Planning aids only

Every size, weight and wind figure is a generic value you edit, not maker data. The ballast numbers are a rough free-standing estimate; clamps, bracing, anchors, ground and local rules all change the real answer. They need an engineer's or the supplier's sign-off before anything is built.
