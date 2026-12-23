# Grip: stands, flags, frames and overheads

[← Guide](README.md)

A grip setup is a stand with an optional head and arm and an optional frame: a flag held upright on a stand, or an overhead held flat by two stands. It estimates the sandbags the frame needs from a simple wind-load model, and lists everything in a grip list.

![Grip stands, a flag and an overhead in plan](../images/grip-plan.png)

![The same in 3D](../images/grip-3d.png)

## Place one

Choose **Production ▸ Structures & Grip ▸ Grip Stand / Grip Flag on Stand / Grip Overhead**. Everything else is set in **Object Info**, and each change is one undo step.

## Stands

**C-Stand**, **Combo Stand**, **Low Boy**, **Wind-Up Stand** and **Tower Lift**. Each starts from generic figures for its base span, height range and weight. They are not any maker's data. You can edit the **Height**, **Base Span** and **Stand kg** of every setup, and Object Info warns when the height is outside the generic range for the kind.

Add a **Grip head** and an **Arm** (a length, a direction in plan and a weight per metre).

## Frames

Tick **Flag, frame or overhead** and choose a size: **4 × 4, 6 × 6, 8 × 8, 12 × 12 or 20 × 20 ft**, or **Custom** with a width and height. Choose the **Fabric** (solid, diffusion, net or open frame, each catching a different share of the wind), whether it is **On a stand** (with a bottom height) or **Overhead on two stands**, and the weight per square metre.

## Sandbag estimate: a planning aid only

The estimate takes the wind force on the frame as half the air density times the speed squared times a force coefficient times the area times the share of it the fabric catches. An upright frame is held against tipping about the edge of the stand's base, with the weight of the frame hanging out on the arm. An overhead is held against lift, shared between its two stands. The sandbags are what the stand's own weight does not already cover, with a **Safety Factor**, rounded up to whole bags of the **Sandbag kg** you set.

Set the **Wind m/s**, the **Force Coefficient**, the **Safety Factor**, the **Sandbag kg** and the **Max Bags / Stand** where the estimate is flagged as impractical. A big frame in even a moderate wind needs more ballast than a stand can sensibly take: Object Info says so, and the answer is a different support, tying it off or taking it down.

The model ignores gusts, shielding, sloping ground and the strength of the stand. It is not a rigger's or engineer's calculation. Every figure needs a rigger's or an engineer's sign-off, and frames come down when the wind rises.

## Grip List and worksheets

**Production ▸ Structures & Grip ▸ Grip List** places a report with a row for every setup (stand, frame, fabric, wind, sandbags, weight) and totals for each kind of stand, each frame size and the sandbags. A worksheet can read `PARAM('Stand')`, `Stands`, `Height`, `Frame`, `Area`, `Wind`, `Sandbags`, `Ballast` and `Weight`.
