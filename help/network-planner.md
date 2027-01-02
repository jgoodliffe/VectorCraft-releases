# Network planner

[← Guide](README.md)

**Production ▸ Cable/Power Planning ▸ Network Planner…** plans the show's network: which
devices there are, how they are cabled, what addresses they have and which DMX universe comes
out of which node port. It sits beside the [Power planner](power-planner.md).

> The planner is a planning aid only. Check addresses, VLANs and cable runs on the real
> network before the show. Every sheet it makes says so.

## Network devices

Choose a device and **Place device**. Each kind lists generic ones first (for example a 24-port
PoE switch with 370 W, or a 4-port DMX node), then makers' models with their published ports,
PoE, size, weight and power. The same models are in the Resource Manager's **Libraries** tab
under **Network Devices**, where you can add [your own](video.md#your-own-equipment). The kinds
are switch, DMX node or gateway, console, media server, tracking system, timecode/MIDI
interface, wireless access point, video device, lighting processing unit, pixel controller, show
controller and media converter.

A device that can run from PoE is placed as if it does, with no mains power. Type its
**Mains Power** when it is plugged in instead.

A device is an object like any other: move, rotate, copy and undo it, and it draws in plan
(with its cables) and as a box in 3D. Select it and use Object Info to edit:

- name, type, maker, model, position, connection height, location and weight;
- whether a switch is **Managed**: one that isn't gets no address, and the checks warn when it
  joins more than one VLAN;
- a switch's **PoE budget**, or the PoE a device draws;
- a node's protocol (Art-Net or sACN);
- its **ports**: name, medium (Cat6, Cat6 PoE, fibre multimode or singlemode, DMX, wireless),
  IP address, mask and VLAN, and for a DMX port the universe it outputs.

### Hang a device on a truss

Pick a pipe or truss under **Hung On** in Object Info, for a DMX node or splitter clamped to it, say. The device hangs
beneath the nearest point and goes with the position when it moves. Its **Weight** counts in the hoist loads and the
[Load Overview](rigging.md#load-overview). A device in a rack
can't hang by itself, but [its rack can](tools-signal-flow.md#a-rack-on-the-plan).

## IP scheme and addresses

Pick **10.x.x.x / 8**, **2.x.x.x / 8**, **192.168.1.x / 24** or a custom network. **Assign
addresses to all** gives each device the next address in its category's range (switches
.1-.19, consoles .20-.39, media servers .40-.59, tracking .60-.79, timecode/MIDI .80-.99,
access points .100-.119, video .120-.139, DMX nodes .140-.219, processing units .220-.229, pixel controllers .230-.239, show
controllers .240-.247). Media converters take none. A switch takes one management
address on its first port; DMX ports take none. **Assign missing** keeps the addresses already
there. When a range is used up, the next free address of the network is taken.

Each port in Object Info is **Auto**, **Fixed** or **DHCP**. An address you type makes the port
Fixed, and **Assign addresses to all** leaves it alone. A DHCP port gets its address from a server
on the network, so the plan gives it none.

**Reserved** lists addresses not to give out, such as "10.0.0.1, 10.0.0.50-60".

## VLANs

The VLAN list starts with lighting control, sACN, Art-Net, video, audio, show control, tracking,
internet and management. Edit, add or remove them; ports pick from the list in Object Info.

**Carries** says what a VLAN is for. It goes on the Network Sheet with the VLAN's network, and a DMX
node set to sACN on a VLAN that carries Art-Net, or the other way round, is listed under Checks.

A VLAN can have its own **Network**, such as 10.20.0.0/16, and a **Gateway**. Its ports then take
their addresses from it, and the gateway's isn't given out. Left empty, it uses the IP scheme.

A port's **…** button in Object Info has the VLANs tagged on it as well as its own, for a link that
carries several. **Match VLANs** in the planner sets them all: each switch port goes on the VLAN of
what is plugged in, and links between switches carry every VLAN in use.

The same button has the port's **Speed** and what the device **Sends** from it. The planner adds up
what could cross each link, as if everything sent went everywhere, and warns when that is more than
its speed. Links in a loop aren't added up.

### Link groups

Two or more cables side by side between two switches are a loop unless the switches treat them as one link (link aggregation, a LAG or an
EtherChannel). **Group Links** in the planner groups the cables between two managed switches that have the same speed, medium and VLANs. Or give the
ports the same **Link Group** number behind their **…** button, at both ends.

A group counts as one link, as fast as its cables together. Checks lists a group that isn't grouped at the other end, goes to two devices, or has
ports of different speeds or VLANs. A single stream still goes over only one of the cables, so it can't be faster than that one.

### Multicast

sACN, Dante and tracking data go to many devices at once. A switch sends them only to those that ask (IGMP snooping), and something has to keep
asking who is listening. Tick **IGMP Querier** in one switch's Object Info, and give that switch an address. Checks lists a VLAN that carries one of
these with no switch set to ask. If a router does it, leave it as it is.

### Primary and secondary networks

For a device with a port on each of two networks, set each port's **Path** behind its **…** button. **Auto-connect**
then sends the secondary to a different switch from the primary. Checks lists a device whose two paths share a switch,
two networks joined on one VLAN, a primary cabled to a secondary, and a path left without a cable. Give each network its
own VLAN, or its own switches.

## Cables

Choose two ports and **Connect**, or **Auto-connect** to send each device without a cable to
the nearest switch with a free port (a PoE device to a PoE port). A port takes one cable. A
cable's length is the plan distance times a factor, plus the height difference, plus slack; or,
with a polyline selected, **Route** uses the drawn line's length instead. Cables are drawn in
plan coloured by medium, with their length.

## DMX universes

The planner lists the universes patched in the drawing with their address:

- **Art-Net**: Net:Sub-Net:Universe from the port-address, where universe 1 is port-address 0
  (0:0:0), universe 17 is 0:1:0 and universe 257 is 1:0:0. Turn on **Art-Net counts from 1** if your
  console sends universe 1 on port-address 1. That changes the addresses listed here and on the
  Network Sheet, not what live DMX listens to.
- **sACN**: the multicast group 239.255.hi.lo, where hi and lo are the high and low bytes of
  the universe (universe 513 is 239.255.2.1).

**Node port** lists every port a universe comes out of. Nodes on both protocols give a universe a
row for each.

**Patch universes to node ports** puts each universe that is not yet on a node on the free DMX
port nearest to what is patched on it: lights, LED tape and anything else that takes DMX.

## Equipment and the signal diagram

A network device can belong to something else on the plan, such as a console, a media server or a screen. Choose
**Goes With ▸ Choose…** in its Object Info and click the equipment. The two then move together. It can go with a stage
instead, or with a console that itself goes with a stage.

A device in the [signal flow diagram](tools-signal-flow.md) linked to that equipment, or to the network device itself,
is then the same device in both. Checks lists what a Network or Fibre circuit of the diagram joins and the plan's
cables don't, by way of any switches. **From Diagram** in the planner cables them on the first free ports.

## Checks

- copper links over 100 m;
- fibre longer than its usual reach: singlemode 10 km; multimode 550 m up to 1 Gb/s, 300 m on OM3 or 400 m on OM4 at
  10 Gb/s, 100 m or 150 m at 40 Gb/s, and 70 m or 100 m at 25, 50 and 100 Gb/s (choose OM3 or OM4 under Cables; check
  your own transceivers);
- a DMX node on a VLAN that carries the other DMX protocol;
- a fibre cable to a port that has no fibre;
- a DMX port cabled to anything but DMX, and a cable on a wireless port;
- a switch with more of its ports in use than the threshold (80 % by default);
- a PoE budget exceeded;
- duplicate addresses, addresses outside their VLAN's network, at either end of it, or reserved;
- different masks on one VLAN, VLANs whose networks overlap, and a gateway outside its network;
- a switch port on another VLAN than what is plugged in, and a VLAN that doesn't get to every switch it is used on;
- a link group that doesn't match at both ends, and a multicast VLAN with no IGMP querier;
- loops between switches, links slower than what could cross them, and 10 Gb/s on Cat6 over about 55 m;
- universes with no node port;
- node ports outputting a universe nothing is patched on.

Click a line to select what it is about; double-click to zoom to it.

## Switch configuration

1. In the planner, click **Switch Configuration…** under **Checks**. It opens on the switch you have selected.
2. Choose the **Commands**: **Cisco IOS**, or **NETGEAR managed** for its M4250 and M4300 families.
3. Set what the switch calls its **Copper Ports** and **Fibre Ports**, with `#` for the number. Some switches number ports `0/1` where
   others have `1/0/1`, so check this on yours.
4. Click **Copy** or **Save As…**, and paste the text into the switch's command line.

![A switch's VLANs and ports as commands](../images/switch-configuration.png)

It sets up the VLANs in use, and each port's own VLAN and tagged VLANs. What is plugged in goes beside each port as a comment. Ports without a VLAN
are left as they are. It doesn't set addresses, passwords or PoE, or save the switch's settings.

For Cisco it also puts ports in their link groups (by LACP), turns on IGMP snooping for the VLANs that carry multicast, and sets the switch as the
querier if it is one. For NETGEAR these are only comments saying what to set in the switch's own pages.

The commands follow the makers' published guides but haven't been tried on a real switch. Check them first, and send them from a port
whose VLAN doesn't change, so that you don't lose the connection.

## Sheets

![A network schematic](../images/new-network.png)

**Place Schedule** puts one of these [reports](paperwork.md) in the drawing. **Save As…** in its Object Info writes it
to Excel or CSV.

- **Switch Port Schedule**: every switch port with its speed, VLANs, link group, what is plugged in and its PoE load.
- **Network Cable Schedule**: every cable with both ends, speed and length.
- **Network Universes**: every universe with its address and node ports.
- **IP Schedule**: every port with its VLAN, network, address, mask and gateway.

**Place Network Sheet** lists devices and ports with IPs and VLANs, then the VLANs, universes
and cables. **Place Network Schematic** draws devices in columns by kind with cables coloured
by medium and their lengths. With more than four kinds, similar ones share a column, so it fits across an A3 sheet. Place either on a sheet layer; both update as the drawing changes.

To lay the schematic out yourself, select it and drag the handle on top of a box. The box stays there when devices or cables are added, and its cables follow. It goes in line with a box it is nearly level with. **Boxes ▸ Arrange** in Object Info puts them all back in columns. Every network schematic in the drawing has the same layout.

![A network schematic with boxes moved by hand](../images/network-layout.png)

