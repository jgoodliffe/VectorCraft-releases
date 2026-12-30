# Network planner

[← Guide](README.md)

**Production ▸ Cable/Power Planning ▸ Network Planner…** plans the show's network: which
devices there are, how they are cabled, what addresses they have and which DMX universe comes
out of which node port. It sits beside the [Power planner](power-planner.md).

> The planner is a planning aid only. Check addresses, VLANs and cable runs on the real
> network before the show. Every sheet it makes says so.

## Network devices

Choose a preset and **Place device**. The categories are switch, DMX node or gateway,
console, media server, tracking system, timecode/MIDI interface, wireless access point and
video device. Presets are generic (for example a 24-port PoE switch with 370 W, or a 4-port
DMX node), not any maker's.

A device is an object like any other: move, rotate, copy and undo it, and it draws in plan
(with its cables) and as a box in 3D. Select it and use Object Info to edit:

- name, type, position, connection height and location;
- a switch's **PoE budget**, or the PoE a device draws;
- a node's protocol (Art-Net or sACN);
- its **ports**: name, medium (Cat6, Cat6 PoE, fibre multimode or singlemode, DMX, wireless),
  IP address, mask and VLAN, and for a DMX port the universe it outputs.

## IP scheme and addresses

Pick **10.x.x.x / 8**, **2.x.x.x / 8**, **192.168.1.x / 24** or a custom network. **Assign
addresses to all** gives each device the next address in its category's range (switches
.1-.19, consoles .20-.39, media servers .40-.59, tracking .60-.79, timecode/MIDI .80-.99,
access points .100-.119, video .120-.139, DMX nodes .140-.254). A switch takes one management
address on its first port; DMX ports take none. **Assign missing** keeps the addresses already
there. When a range is used up, the next free address of the network is taken.

Each port in Object Info is **Auto**, **Fixed** or **DHCP**. An address you type makes the port
Fixed, and **Assign addresses to all** leaves it alone. A DHCP port gets its address from a server
on the network, so the plan gives it none.

**Reserved** lists addresses not to give out, such as "10.0.0.1, 10.0.0.50-60".

## VLANs

The VLAN list starts with lighting control, sACN, Art-Net, video, audio and management. Edit,
add or remove them; ports pick from the list in Object Info.

A VLAN can have its own **Network**, such as 10.20.0.0/16, and a **Gateway**. Its ports then take
their addresses from it, and the gateway's isn't given out. Left empty, it uses the IP scheme.

## Cables

Choose two ports and **Connect**, or **Auto-connect** to send each device without a cable to
the nearest switch with a free port (a PoE device to a PoE port). A port takes one cable. A
cable's length is the plan distance times a factor, plus the height difference, plus slack; or,
with a polyline selected, **Route** uses the drawn line's length instead. Cables are drawn in
plan coloured by medium, with their length.

## DMX universes

The planner lists the universes patched in the drawing with their address:

- **Art-Net**: Net:Sub-Net:Universe from the port-address, where universe 1 is port-address 0
  (0:0:0), universe 17 is 0:1:0 and universe 257 is 1:0:0.
- **sACN**: the multicast group 239.255.hi.lo, where hi and lo are the high and low bytes of
  the universe (universe 513 is 239.255.2.1).

**Patch universes to node ports** puts each universe that is not yet on a node on the free DMX
port nearest its fixtures.

## Checks

- copper links over 100 m;
- a fibre cable to a port that has no fibre;
- a switch with more of its ports in use than the threshold (80 % by default);
- a PoE budget exceeded;
- duplicate addresses, addresses outside their VLAN's network, at either end of it, or reserved;
- different masks on one VLAN, VLANs whose networks overlap, and a gateway outside its network;
- universes with no node port;
- node ports outputting a universe nothing is patched on.

## Sheets

The **IP Schedule** [report](paperwork.md) lists every port with its VLAN, network, address, mask and gateway. **Save
As…** in its Object Info writes it to Excel or CSV.

**Place Network Sheet** lists devices and ports with IPs and VLANs, then the VLANs, universes
and cables. **Place Network Schematic** draws devices in columns by kind with cables coloured
by medium and their lengths. Place either on a sheet layer; both update as the drawing changes.
