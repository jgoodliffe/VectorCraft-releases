# Site objects: marquees, cabins, ground protection and fencing

[← Guide](README.md)

Four parametric objects for the site around a show. Each draws in plan and 3D, counts what it is made of, moves, turns and mirrors as one object, and each change is one undo step.

![Site objects in plan](../images/site-objects-plan.png)

![The same in 3D](../images/site-objects-3d.png)

## Place them

Use the **Site** tool set.

- **Marquee** and **Site Cabin**: click two opposite corners. The length runs along the longer side.
- **Ground Protection** and **Fence**: click each corner of the route and double-click or press Enter at the end. For ground protection over an area, click round its edge, then set **Covers** to **Area** in Object Info. A fence takes **Add Gate** in Object Info, with where it starts along the path and what it is **For**.

Everything else is set in **Object Info**. Path objects list their points, which you can edit, add to and remove.

## What each one counts

- **Marquee**: a [style](#tents-and-marquees), width, length, eave height and roof rise, and a bay length. Object Info lists bays, poles or legs (and king poles), floor, roof and wall area, an approximate weight and ballast per leg.
- **Site cabin**: office, welfare unit, toilet block, shower unit, dressing room, accommodation, container or generator housing, with a generic size and weight you can replace, units side by side and stacked. The same tool places a single toilet, fuel and water bowsers, waste bins, skips and lighting towers. Bowsers, bins and skips have no weight until you enter one, since it depends on what is in them.
- **Ground protection**: track mats, road plates, walkway tiles or grass mats, along a path across a strip width or over an area. A right-angle corner is laid once; at any other bend mats overlap, and a warning says so. **Product** picks a maker's panel, from eps or GL events, and sets its size and weight, with the rating the maker gives; change either and it's generic again. An area lies along its longest side unless you change **Laid At**, and lists how many mats go over its edge. **Smaller Mats** uses a second size round the edges where a whole mat would hang over. The weight of a mat comes from thickness times density unless you enter it, and a smaller one weighs by its size.
- **Crowd Barrier** (Site set): the Fence object laid as a **Crowd Barrier** or **Stage Barricade**. The mode bar sets the unit length, height and **foot depth**, and which side the feet reach to (**Audience side** or **Stage side**: draw the line with the stage on your left, the audience on your right). The plan shades each unit's foot footprint, and counts straight, corner and gate units. At a bend of more than 5° the feet of the two units meet on a mitre, so the outside of the corner is filled with no gap and the inside has no overlap, and the two units share one stand there in 3D; a gate beside the bend leaves that foot square. Corner units sit at bends over 5°. The Site Equipment report lists the units and warns when seats of a seating layout stand inside the feet.
- **Fence**: crowd barrier, stage barricade, temporary fence, pedestrian barrier or steel security fence. Panels are counted between gates and corners in equal lengths no longer than the panel length. Tick **Curved** to run a smooth line through the points. Click the first corner again, or tick **Closed**, to fence off an area: Object Info gives the ground it encloses and warns when it has no gate. A gate is for people on foot, vehicles or an emergency exit, or a row of **Turnstiles** with the **Lanes** you set, and each is counted apart. **Stays Every** puts a brace behind the fence at that spacing and at both sides of a gate. Object Info lists panels, gates, runs, stands, clamps, stays and ballast blocks.

![Site units, a curved steel fence with stays and gates, and mats over an area](../images/site-units.png)

## Tents and marquees

![A hip-roofed marquee, a walkway, two pagodas, an entrance tent and numbered gazebos](../images/new-tents.png)

Draw one with the **Marquee** tool, then set it in **Object Info**.

- **Style**: Pole, Frame and Clear-span marquees, a **Pagoda** or **Pop-up gazebo** made in square units with a roof over each, a **Walkway** and an **Entrance**, both open at the ends. Choosing a style sets its usual bay, roof and frame weight.
- **Roof**: Ridge, Hip, Pyramid or Peak. A pyramid or peak stands over each bay.
- **Walls** fits or takes off all of them. Under it is a button for each bay of each side: click one to go from solid (**S**) to window (**W**), entrance (**E**) and open (**–**). Shift-click sets the whole side.
- **Floor**: boards, carpet or carpet on boards.
- **Lining** hangs a lining under the roof and inside the solid walls, in the colour you pick.
- **Guy Lines** run from the eaves at each bay line down to pegs, two at each corner. They start as far out as the eaves are high: type another distance from the walls beside the tick. They show in plan and 3D, and Object Info gives the number of pegs, the angle of the lines and the ground the tent takes with them.

The fill in the Attributes palette colours the cover. Object Info counts the windows and entrances, and adds the floor and lining to the weight at estimates of 15 kg/m² for boards, 1 kg/m² for carpet and 0.15 kg/m² for lining. They are left out of the ballast sum, since they don't hold the tent down. So are guy lines: what a peg holds depends on the ground. The frame's weight is an estimate too: change **Section kg/m** to your supplier's.

### Number pitches

Select the tents, cabins or tables of a market or camp site and choose **Production ▸ Event ▸ Number Pitches…**. Type a prefix and the first number, choose the order, and press **Number**. Rows follow the way the first one is turned. Each gets its number as its name, shown on the plan and in the Site Equipment report. **Name on Plan** in Object Info shows or hides it. Locked ones are left out.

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

## Order and price the site

![The Site Order window with spares and prices](../images/site-order.png)

**Production ▸ Event ▸ Site Order…** lists what the drawing's site equipment comes to by kind and size: tents, cabins, mats, fence panels with their stands, clamps, stays and blocks, gates, ramps, posts, dance floor panels and furniture.

- **Spares** adds a percentage of the loose parts, rounded up. Tents, cabins, gates and tables get none.
- Type a price **Per Day** or **Per Week** for anything you hire. The total is for the **Hire period**, and says how many lines have no price. Prices are kept in the drawing's price list, with the truss and hoist prices.
- **Place in Drawing** adds the **Site Order Sheet** report, which follows the drawing. **Export CSV…** saves the same list.

No prices come with VectorCraft. The Truss Inventory's hire total doesn't include the site.

## Ballast

The marquee sum is uplift (wind pressure `½ρv²` times a factor over the plan area) less the marquee's own weight, shared over its legs, times a safety factor. The fence sum is overturning about the downwind foot against the weight of panel and blocks, times a safety factor. Stays aren't counted in it. You set the wind speed, the factors, the foot arm and the block weight.

## Worksheets

A worksheet reads any of them with `PARAM('Count')`, `Length`, `Weight`, `Ballast`, `Type` and `Name`; marquees add `Bays`, `Width`, `Poles`, `Area`, `Style`, `Roof`, `Floor`, `Windows`, `Entrances`, `Lining` (m²), `Guys`, `Ground length` and `Ground width` (out to the pegs); cabins `Units` and `Area`; ground protection `Mats`, `Area` and `Mat kg`; fences `Panels`, `Gates`, `Corners`, `Straight`, `Foot depth`, `Stands`, `Clamps` and `Blocks`; cable ramps `Pieces`, `Channels`, `Width` and `Height`; rope and stanchion `Posts`, `Ropes`, `Openings`, `Longest rope`, `Height` and `Style`.

In a drawing in inches or feet, Object Info and the Site Equipment report give sizes in feet and inches, areas in square feet and weights in pounds. Worksheets always read mm, m² and kg.

## Planning aids only

Every size, weight and wind figure is a generic value you edit, not maker data. The ballast numbers are a rough free-standing estimate; clamps, bracing, anchors, ground and local rules all change the real answer. They need an engineer's or the supplier's sign-off before anything is built.
