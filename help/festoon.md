# Festoon

[← Guide](README.md)

Hang strings of lamps: swags between supports, straight runs, drops and whole canopies, with
their lamps counted and their load on the power plan.

![A string of lamps on posts and a star canopy](../images/new-festoon.png)

## Hang a string

1. In the **Lighting** tool set choose the **Festoon** tool.
2. In the mode bar choose what to hang, its height, and its lamps:
   - **String**: click each support, then double-click or press Enter at the last. Finish on the
     first to make a loop.
   - **Drop**: click once. It hangs straight down, **Drop** long, to the height you set.
   - **Canopy**: click two opposite corners. **Rows** run side by side across the shorter way,
     **Zigzag** is one string back and forth, and **Star** goes from the middle to the edge.

Each is one undo step. A canopy's strings are separate objects, so you can change one.

## Set it up

In Object Info:

| Setting | What it does |
| --- | --- |
| Support … Higher By | How far each support is above **Height**, for a slope or a drop. |
| Sag | How far it hangs in the middle, as a share of the gap between supports. 0 is pulled straight. |
| Lamps Every | Measured along the cable, so a deeper swag takes more lamps. The first is half a space from the end. |
| Lamp Shape, Lamp | The glass, and tungsten, LED, RGB or RGBW. Changing the lamp sets its usual power. |
| Watts Each, Lamp kg, Cable kg/m, Post kg | Usual figures to start with: enter your supplier's. |
| Pendant | Hangs each lamp below the cable. |
| Uneven By | Moves lamps off their even places, for a looser look. |
| Posts | Stands a post under each support, counted in the weight. |

**Totals** gives lamps, watts, cable, weight and how low the lowest lamp hangs.

**Pull on Supports** is the most it pulls sideways from its own weight. A tight string pulls much
harder than a loose one. Wind, ice and tensioning come on top, so have supports and anchors checked.

A support without a post that is on a truss or pipe, or within 300 mm above or below it, hangs from it. **Hangs From** says
what it adds there, and that is in the position's hoist loads, structural analysis and load list. Where one end is higher, that
end carries more. The sideways pull is not in those checks. Moving the truss leaves the string where it is.

## Power

A festoon is a load like any other: choose **Production ▸ Cable/Power Planning ▸ Assign Selected
Loads to Distributor Circuits**, or type its circuit in Object Info.

## DMX

1. In Object Info type **DMX per Address**: the channels each address takes, often 3 for RGB and 4 for RGBW.
2. Type **Universe** and **First Channel**. The rest follow in order along the string, and none is
   split across two universes.
3. Where several lamps in a row share an address, type how many in **Lamps per Address**.

**Addresses** shows how many it takes and where they end. They are in the DMX Patch with the lights, as
**Lamps 1**, **Lamps 2** and so on, where you can move one and see anything that shares its channels.
Lamps added when a string gets longer carry on from the last.

## Limits

Live DMX doesn't change the lamps' colour. In a `.vwx` file they go as plain drawing.
