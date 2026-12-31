# Mirror ball

[← Guide](README.md)

A mirror ball or half ball, flown or on the floor, with its motor. Its weight goes to the truss it
hangs from.

## Place one

1. In the **Lighting** tool set choose the **Mirror Ball** tool.
2. In the mode bar set the **Diameter**, **Full Ball** or **Half Ball**, and **Flown** or **On the
   Floor**. **Drop** is from what it hangs on to the top of the ball.
3. Click a truss or pipe to hang it there. Click anywhere else to place it at its own height.

It moves with what it hangs on. Use **Hung On** in Object Info to hang it on something else.

## Set it up

In Object Info:

| Setting | What it does |
| --- | --- |
| Facet Size, Finish | The mirrors. Very small ones are drawn larger, and still counted. |
| Ball kg | The maker's weight. Left at 0, it is estimated from the ball's surface. |
| Motor | Its model, speed, weight and watts, and the most it may carry. |
| Motor DMX | The channels its controller takes, with its **Universe** and **First Channel**. It is in the DMX Patch as **Motor**. |
| Circuit Name, Circuit No. | A motor with watts is a load on the power plan. |

It warns when the motor's limit is missing or too low for the ball. Nothing here checks the fixings
or the safety bond: have those done by whoever rigs it.

## Limits

The ball doesn't turn in the live picture or throw spots of light round the room, and live DMX doesn't
move it.
In a `.vwx` file it goes as plain drawing.
