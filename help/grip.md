# Grip: stands, flags, frames and overheads

[← Guide](README.md)

A grip setup is a stand with an optional head and arm and an optional frame: a flag held upright on a stand, or an overhead on two or four stands or hung from the rig. It estimates the sandbags the frame needs from a simple wind-load model, and lists everything in a grip list.

![Grip stands, a flag and an overhead in plan](../images/grip-plan.png)

![The same in 3D](../images/grip-3d.png)

## Place one

Choose **Production ▸ Structures & Grip ▸ Grip Stand / Grip Flag on Stand / Grip Overhead**. Everything else is set in **Object Info**, and each change is one undo step.

## Stands

**C-Stand**, **Combo Stand**, **Low Boy**, **Wind-Up Stand**, **Tower Lift**, **Baby Stand** and **Rolling Stand**, or a **Clamp** on its own at the height you type. Each starts from generic figures for its base span, height range and weight. They are not any maker's data. You can edit the **Height**, **Base Span** and **Stand kg** of every setup, and Object Info warns when the height is outside the generic range for the kind.

**Base Height** lifts the feet onto a step or a truck, and **First Leg Up** raises or lowers one leg on uneven ground.

Add a **Grip head** and an **Arm** (a length, a direction in plan and a weight per metre). A **Counterweight** hangs behind the head, opposite the arm. Type how many **Clamps**, **Magic arms**, **Extension arms** and **Extra grip heads** the stand has: they are listed and weighed, not drawn.

Type the maker's **Payload** for the stand, and Object Info warns when it holds more: its head, arm, frame, fittings, counterweight and equipment. Leave it at 0 if you don't know it.

## Put a light or camera on a stand

![Named flags, and lights on a baby stand, a rolling stand and an arm](../images/grip-held.png)

Place the light or camera near the stand's head, or the end of its arm, select the stand and click **Attach** in Object Info. Or select the light and choose the stand in **Goes With**. It moves to the head and goes to its height, then follows when the stand moves, turns or is raised. Projectors, loudspeakers, screens, lasers and effects can be attached too, and keep their own height.

Its weight counts towards the payload, and towards the sandbags when it is out on an arm. **Release** lets it go.

## Frames

Tick **Flag, frame or overhead** and choose its **Kind**: a plain **Frame**, or a **Flag**, **Cutter**, **Floppy**, **Cookie** or **Bounce board**, each with its usual size. A floppy's **Flap** hangs below it when it is down. The kinds are named in the Grip List.

Then choose a size: **4 × 4, 6 × 6, 8 × 8, 12 × 12 or 20 × 20 ft**, or **Custom** with a width and height. Choose the **Fabric** (solid, diffusion, net or open frame, each catching a different share of the wind), how it is **Held**, and the weight per square metre. **Tilt** leans an upright frame, or an overhead from flat.

- **On a stand**, with a bottom height.
- **Overhead on two stands**, or **on four stands**. On four, a tilted frame's stands are raised to different heights.
- **Flown on four lines** of the **Line Length** you type, from **Height**. Where the lines meet a truss or pipe, the frame's weight is in that position's load, and Object Info says which.

![A tilted overhead, one on four stands and one flown](../images/grip-overheads.png)

In 3D and Final renders a net or diffusion lets part of the light through and the rest are solid. How much is a generic figure, and diffusion doesn't soften the light.

## Sandbag estimate: a planning aid only

The estimate takes the wind force on the frame as half the air density times the speed squared times a force coefficient times the area times the share of it the fabric catches. An upright frame is held against tipping about the edge of the stand's base, with the weight of the frame hanging out on the arm. An overhead is held against lift, shared between its stands, and a tilted one against being pushed along too. A flown frame has no wind estimate: tie it off. The sandbags are what the stand's own weight does not already cover, with a **Safety Factor**, rounded up to whole bags of the **Sandbag kg** you set.

Set the **Wind m/s**, the **Force Coefficient**, the **Safety Factor**, the **Sandbag kg** and the **Max Bags / Stand** where the estimate is flagged as impractical. A big frame in even a moderate wind needs more ballast than a stand can sensibly take: Object Info says so, and the answer is a different support, tying it off or taking it down.

The model ignores gusts, shielding, sloping ground and the strength of the stand. It is not a rigger's or engineer's calculation. Every figure needs a rigger's or an engineer's sign-off, and frames come down when the wind rises.

## Grip List and worksheets

**Production ▸ Structures & Grip ▸ Grip List** places a report with a row for every setup (stand, frame, fabric, wind, sandbags, weight) and totals for each kind of stand, each frame size and the sandbags. A worksheet can read `PARAM('Stand')`, `Stands`, `Height`, `Frame`, `Area`, `Wind`, `Sandbags`, `Ballast`, `Weight`, `Payload` and `Held`.
