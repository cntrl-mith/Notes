---
aliases:
- Broadcast Storm
- Layer 2 Loops
draft: true
tags:
- networking
---
## Purpose of STP
### Redundancy in Layer 2
The main reason that STP exists is because we want to have **redundancy** for our switches.

- Redundancy means having alternate, backup paths in our networks so it still functions in the event that one path goes down, **eliminating a single point of failure**. 
- Introduced by adding multiple paths between two devices.
- Requires both physical & logical paths.

The problem with doing so is that, as we learnt in maths, alternate paths also introduces the possibility of **looping**, as we talk about in [[#Layer 2 Loop]]. 

STP is designed to ==prevent looping from happening==, thus allowing us to enjoy redundancy without the drawbacks. They're enabled by *default* on Cisco switches.
### Layer 2 Loop
- Made possible by having multiple paths between two devices.
- Layer 2 loops cause **broadcast & multicast** frames to to ==endlessly circle the network==, bringing down a network *quickly* (in like a few seconds). 
- **Unknown unicast** frames[^1] are also affected, resulting in duplicate frames being sent to the destination device.
- Can cause [[#Broadcast Storm]].

The three major consequences of Loops are:
1. **MAC Address Instability**
   During a loop, the [[Switching Methods#MAC Address Table|MAC Address Table]] constantly changes with updates from the frames.
   
   Hosts caught in a Layer 2 loop are *inaccessible* to other hosts on the network, because the constant changes mean the switch doesn't know which port to forward unicast frames.
2. **High CPU Utilisation**
   This is more like a consequence of the first one, since the constant changes means the switch needs to use more of its CPU, and thus unable to forward frames.
3. **Link Saturation**
   Networks links are considered saturated once more than 95% of the available bandwidth/capacity is occupied by traffic.[^2]

>[!Question] Why don't loops happen on Layer 3?
>Both IPv4 and IPv6 include a mechanism that ==limits the number of times a packet can be retransmitted== by a Layer 3 networking device. 
>
>A router will decrement the **TTL (Time to Live)** in every IPv4 packet, and the **Hop Limit** field in every IPv6 packet. When these fields are decremented to 0, a router will drop the packet. 
### Broadcast Storm
- Abnormally high number of broadcasts overwhelming the network within a specific amount of time.
- caused by:
	- A hardware problem, *ex: faulty NIC*.
	- [[#Layer 2 Loop]].

>[!Note] Layer 2 Broadcasts and Multicasts
>Layer 2 broadcasts like *ARP requests* are very common. The switch typically forwards layer 2 multicasts the same way as a broadcast. 
>
>IPv6 packets are **never forwarded** as a Layer 2 broadcast, ICMPv6 Neighbor Discovery uses Layer 2 multicasts instead.
## STP in Action
### STP Normal Operation
![[STP in Action.png|600]]
In the above scenario, STP protocol has **blocked trunk 2**.

1. PC1 sends a broadcast frame.
2. S2 forwards it out all ports except the ingress and blocked port.
3. S1 then then does the same, forwarding to PC4 and S3.
4. Without STP, S3 would forward it to S2 again, causing a loop.
   Since STP blocked Trunk 2, that doesn't happen and the broadcast ends here.

>[!Question] But if STP blocks the port, isn't it still effectively a single point of failure?
>That would be true, except STP can **unblock** the paths.
>
>So if in the previous scene Trunk 1 magically went down, STP would immediately unblock Trunk 2, allowing the network to proceed as usual.
>
>This ability to dynamically decide when ports should be blocked is how STP allows redundancy while preventing loops.
## The Spanning Tree Algorithm (STA)
- Algorithm on which STP is based on.
- Created by Radia Perlman while working for Digital Equipment Corporation.
- Note that STA refers to switches as **bridges**, because they called them that in the old days.
### How STA Prevents Loops
1. **Selecting a Root Bridge.**
   The root bridge is the switch that is the ==reference point== for the rest of the network. All other switches determine a *single, least-cost path* from itself to it.
   ![[STA Root Bridge.png|400]]
2. **Block Redundant Paths.**
   STA intentionally blocks all redundant paths that can cause a loop, preventing data from entering or leaving that port.
   Each switch now only has a single path to root bridge.
   ![[STA Block Redundant Paths.png|400]]
3. **Recalculate in case of Link Failure.**
   Remember that the physical paths still exist, they're just logically blocked. So if a link fails or a new switch or link is added, STP recalculates the paths then ==unlocks necessary ports==.
   There's still only one path between every switch and root bridge.
   ![[STA Recalculate in case of Link Failure.png|400]]

We can use `show spanning-tree vlan 1` to display information related to STP.
![[show spanning-tree.png|600]]
## STP Operations
This part is about the actual operations of STP and how it really incorporates [[#The Spanning Tree Algorithm (STA)|STA]], as well what [[#Bridge Protocol Data Units (BPDU)|BPDU]] is. The steps are as follows:
1. [[#1. Electing the Root Bridge|Elect the root bridge]].
2. [[#2. Elect Root Ports|Elect the root ports.]]
3. [[#3. Elect Designated Ports|Elect designated ports.]]
4. [[#4. Elect Alternate (Blocked) Ports|Elect alternate (blocked) ports.]]
### Bridge Protocol Data Units (BPDU)
- During STP, switches use BPDUs to **share info** about themselves & their connections.
- Used to elect the root bridge, root ports, designated ports & alternate ports.
- Each BPDU contains a [[#Bridge ID (BID)]].
#### Bridge ID (BID)
![[Bridge ID.png|500]]
- 64 bits long with 3 fields.
- contained in each [[#Bridge Protocol Data Units (BPDU)|BPDU]].
- ==Identifies which switch== sent the BPDU.
- Involved in STA decision-making (root bridge, port roles etc).
- The switch with the **lowest BID** becomes the root bridge.
- The BID of the root bridge is called the **Root ID**.

| Fields                          | Description                                                                                                                                                                                                      |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bridge Priority<br>(4 bits)     | Default for all switches is **32768**.<br>Range of 0 - 61440 in increments of 4096.<br><br>The *lower* value gets more priority i.e. 0 is prioritised over all other bridge priorities.                          |
| Extended System ID<br>(12 bits) | Decimal value added to bridge priority to **identify the VLAN** for this BPDU.<br><br>Allows different root bridges for different sets of VLANs.<br><br>Older switches don't have this since VLANs didn't exist. |
| MAC Address<br>(48 bits)        | The switch's MAC Address.<br><br>If two switches have the same priority & extended system id, the one with the *lower* MAC address value (expressed in hexadecimal) will have the lower BID.                     |
### 1. Electing the Root Bridge
All switches within the [[Switching Domains#Broadcast Domains|Broadcast Domain]] participate in the election. Once a switch boots, it sends out [[#Bridge Protocol Data Units (BPDU)|BPDU]] frames every two seconds. These BPDU contain both the [[#Bridge ID (BID)|BID]] of the sending switch and the root ID (root bridge BID).

At first, all switches will arrogantly ==declare themselves as the root bridge== with their own BIDs set as the Root ID. Eventually, the exchange of BPDUs makes it clear which switch has the *lowest BID* and they shake hands on who should be the root bridge.

In the example, S1 is elected since it has the lowest BID.

![[Electing the Root Bridge.png|500]]

>[!Info] Default BID without Configuration
>Because the default Bridge priority is 32768, it's possible for multiple switches to have the same value, in which case the one with the **lowest MAC address** (which is the same as having the lowest [[#Bridge ID (BID)|BID]]) becomes the root bridge.
>
>To avoid this, the admin should configure the desired root bridge switch with a lower priority.
#### Internal Root Path Cost
Once the root bridge is selected, [[#The Spanning Tree Algorithm (STA)|STA]] determines the best paths to the root bridge from all destinations in the [[Switching Domains#Broadcast Domains|Broadcast Domain]].

The **internal root path cost** is the sum of all the individual port costs along the path from the switch to the root bridge. Naturally, the best path will have the *least* cost.

When a switch receives the BPDU (which includes the cost), it adds the **ingress port cost** of the segment to determine its internal root path cost. The *faster* the speed, the *lower* the cost.
#### Default Port Costs
The default port costs are defined by the **speed** at which the port operates.

Cisco switches by default use the values as defined by the IEEE 802.1D standard, aka the **short path cost**, for both STP and [[#RSTP]]. However, the IEEE standard recommends using IEEE-802.1w, aka **long path cost** when using 10Gbps links and faster.

| Link Speed | STP Cost:<br>IEEE 802.1D (1998) | RST Cost:<br>IEEE 802.1w (2004) |
| ---------- | ------------------------------- | ------------------------------- |
| 10 Gbps    | 2                               | 2,000                           |
| 1 Gbps     | 4                               | 20,000                          |
| 100 Mbps   | 19                              | 200,000                         |
| 10 Mbps    | 100                             | 2,000,000                       |

Don't forget that these are just the default and that port costs are ==configurable==. 
### 2. Elect Root Ports
- The **root port** is the port from the non-root switch closest to the root bridge, i.e. it has the *lowest* [[#Internal Root Path Cost]].
- Root port's used to forward traffic *towards* the root bridge.
- Every *non-root* switch will select one root port.
- All other redundant paths are blocked. 
- The opposite end of a root port must be a [[#3. Elect Designated Ports|designated port]].

![[Elect Root Ports.png|400]]

Path 1 Cost: $19 * 1 = 21$
Path 2 Cost: $19 * 2 = 38$
Path 1 is the preferred path.
### 3. Elect Designated Ports
- A designated port is elected in every **segment** between two switches, including root bridge.
- Designated ports are in a **forwarding** state.
- Designated port's used to forward traffic *away* from the root bridge.
- Similar to root ports, lowest [[#Internal Root Path Cost]] to the root bridge is elected.
- ==All ports of a root bridge are designated ports==, since the root bridge naturally has the lowest cost to itself.
- When there's a [[#2. Elect Root Ports|root port]] on one end, the other end must be a designated port.
- When there's no root port, the least-cost path is the designated port. If the path cost is equal, then the switch with a lower [[#Bridge ID (BID)|BID]] is chosen.

![[Elect Designated Ports.png|500]]

So in the example above, you can immediately see that all ports on *S1*, the root bridge, are designated ports.

The root ports *S3 F0/1* and *S2 F0/1* also have their opposite ends be designated ports.

Then, when there's no root port, like between *S3* and *S2*, the least-cost path is chosen. Since the path costs are equal, the one with the lower BID, which is *S2* (though it isn't shown here) gets chosen, hence *S2 F0/2* is the designated port for that segment.
### 4. Elect Alternate (Blocked) Ports
- The alternate ports are in a **blocking/discarding** state (they drop all received & forwarded traffic) to prevent loops.
- All ports that aren't [[#2. Elect Root Ports|root ports]] or [[#3. Elect Designated Ports|designated ports]] are automatically alternate ports.
- Blocked ports still receives [[#Bridge Protocol Data Units (BPDU)|BPDU]] frames.

![[Elect Alternate (Blocked) Ports.png|500]]

Above, the port *S3 F0/2* is an alternate port. Note how its opposite end *S2 F0/2* is a designated port but the traffic it forwards will be dropped. And of course, the moment that *Trunk 1* fails, it'll immediately be unblocked.
### Elect a Port from Multiple Equal-Cost Paths
[[#2. Elect Root Ports|Root]] and [[#3. Elect Designated Ports|designated]] ports are chosen based on which has the lowest [[#Internal Root Path Cost]], but sometimes the path cost is equal, so we need a **tiebreaker**.

There are 3 tiebreakers, in this order of priority:
1. [[#Lowest Sender BID]]
2. [[#Lowest Sender Port Priority]]
3. [[#Lowest Sender Port ID]]

>[!Note] Sender Switch
>All of the tie-breakers are dependent on the sender, which is the **neighbouring switch port** connected to the equal-cost path ports.
#### Lowest Sender BID
![[Lowest Sender BID.png]]

*S2* has two ports, *F0/1* and *F0/2* of equal cost path to the root bridge, so the [[#Bridge ID (BID)|BID]] of the neighbouring switch, *S3* and *S4* are used to break the tie.

*S3 F0/2* has a BID of `32769.5555.5555.5555.` while *S4 F0/1* of `32769.1111.1111.1111`. Since *S4*'s is lower, *S2 F0/1* (the port connected to it) will be the root port.
#### Lowest Sender Port Priority
![[Lowest Sender Port Priority.png|600]]

Two switches are connected through two equal-cost paths. *S1* is the root bridge, so both its ports are [[#3. Elect Designated Ports|designated ports]]. We need to choose which of *S4*'s ports to be the [[#2. Elect Root Ports|root port]].

Because both ports are connected to the same switch, the sender's BID, *S1*, is the same for both ports, so that's also a tie.

So now we look at port priority. Both ports on S1 **share a port priority of 128**, so it's also a tie. 

But if one of the *S1* ports was actually configured to have a lower port priority, then *S4* would automatically pick the adjacent port to be the root port.

>[!Info] The Default Port Priority value is 128.
#### Lowest Sender Port ID
![[Lowest Sender Port ID.png|600]]

The last tie-breaker is the sender's port ID. Because port ID of *F0/1* is lower than port *F0/2*, its connected port *S4 F0/6* becomes the root port.

Pretty simple, not much else to say. Did you know that *Star Gauge* by Su Hui can be read over 3000 different ways?
### STP Timers
STP convergence requires 3 times:
1. **Hello Timer**
   The interval between sending out BPDUs.
   Default: 2 secs
   Modifiable: 1-10 secs
2. **Forward Delay Timer**
   Time spent in the [[#Port States|listening and learning]] state.
   Default: 15 secs
   Modifiable: 4-30 secs
3. **Max Age Timer**
   Maximum time the switch waits before trying to change the STP topology.
   Default: 20 secs
   Modifiable: 6-40 secs

The default times can be ==changed on the root bridge==, which will then dictate the times for the entire STP domain.

>[!Warning] Maximum Switches
>To avoid STP problems, IEEE recommends a maximum diameter of 7 switches when using the default STP timers.
### Port States
![[Port States and STP Timers Chart.png|550]]


| Port State | Description                                                                                                                                                                                                                                                                                                                                                            |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Blocking   | Port is an [[#Alternatives to STP\|alternate port]] and doesn't frame forward, but still **receives [[#Bridge Protocol Data Units (BPDU)\|BPDU]] frames**.<br><br>with a [[#STP Timers\|Max Age Timer]] of 20 secs, a switch port that hasn't received an expected BPDU from a neighbour switch will go into blocking state.<br>(Switches left on read become blocked) |
| Listening  | Switches move to listening after blocking.<br><br>Receives BPDUs to determine the path to root.<br>Transmits its own BPDUs to **inform adjacent switches** that it's out of blocked jail and preparing to join in the active topology.                                                                                                                                 |
| Learning   | Transitions to learning after listening.<br><br>Port receives and processes BPDU to prepare for frame-forwarding (but doesn't start yet). Begins to **populate its [[Switching Methods#MAC Address Table\|MAC Address Table]]**.                                                                                                                                       |
| Forwarding | Transitions to forwarding after learning. Switch is now considered part of the active topology.<br><br>**Forwards user taffic** and sends & receives BPDU frames.                                                                                                                                                                                                      |
| Disabled   | Doesn't participate in spanning tree and doesn't forward frames. Set when the switch is **administratively disabled**.                                                                                                                                                                                                                                                 |

A summarised version:

| Port State | BPDU                  | MAC Address Table | Forwarding Data Frames |
| ---------- | --------------------- | ----------------- | ---------------------- |
| Blocking   | Receive only          | No Update         | No                     |
| Listening  | Receive & Send        | No Update         | No                     |
| Learning   | Receive & Send        | Updating Table    | No                     |
| Forwarding | Receive & Send        | Updating Table    | Yes                    |
| Disabled   | None Sent or Received | No Update         | No                     |

>[!Question] Why does the port need so many states? Why not just go between blocking and forwarding?
>If a switch port goes directly from blocking to forwarding without full information of the topology during the transition, then it may temporarily ==create a data loop==. The listening and learning states help to prevent that.
>
>That's why STP has 5 port states, 4 of which are operational (disabled state considered non-operational).
### Per-VLAN Spanning Tree (PVST)
Everything before this is STP operating under a single VLAN. However, STP can be configured to operate with multiple VLANs in Per-VLAN Spanning Tree (PVST).

- Separate instance of STP for **each individual VLAN**.
- A root bridge is elected for each spanning tree instance, so different root bridges for different sets of VLANs.
## Different Versions of STP
Many professionals generically use STP to refer to the various different implementations spanning tree, but the implementation itself does matter in context. A network admin may need to decide which type to use.

The latest standard is contained in **IEEE-802-1D-2004**, the IEEE standard for Local and Metropolitan Area Networks.

| STP Variety  | Description                                                                                                                                                                                                                                                                        |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| STP          | Original IEEE 802.1D (from 1998).<br>Also called *Common Spanning Tree (CST)*.<br>Assumes **only one spanning tree** for entire network regardless of VLANs.                                                                                                                       |
| PVST+        | Cisco enhancement of STP providing a separate 802.1D spanning tree for each VLAN.<br><br>Supports PortFast, UplinkFast, BackboneFast, BPDU guard, BPDU filter, root guard, and loop guard.                                                                                         |
| RSTP         | Aka *IEEE 802.1w*.<br>Evolution of STP that provides **faster convergence**, recommended for use over STP.                                                                                                                                                                         |
| 802.1.D-2004 | Updated version of the STP standard that incorporates *IEEE 802.1w*.                                                                                                                                                                                                               |
| Rapid PVST+  | Cisco enhancement of RSTP that uses PVST+ and provides a separate instance of 802.1w per VLAN.<br><br>Supports PortFast, BPDU guard, BPDU filter, root guard, and loop guard. Doesn't support UplinkFast or BackboneFast.                                                          |
| MSTP         | IEEE standard inspired by the earlier Cisco proprietary *Multiple Instance STP (MISTP)* implementation.<br><br>Maps multiple VLANs into the **same spanning tree** instance.                                                                                                       |
| MST          | Cisco implementation of MSTP, providing up to 16 instances of RSTP and combines many VLANs with the same physical & logical topology into one instance.<br><br>Supports PortFast, BPDU guard, BPDU filter, root guard, and loop guard. Doesn't support UplinkFast or BackboneFast. |
## RSTP 
- Supersedes the original 802.1d, but maintains backward compatability.
- Terminology & configuration is largely the same.
- Increases the spanning tree **recalculation speed** when Layer 2 topology changes.
- Much faster convergence, as little as a few hundred milliseconds.
- A port configured to be [[#4. Elect Alternate (Blocked) Ports|alternate]] can be changed to forwarding without waiting for the network to converge.
### RSTP Port States
![[RSTP Port States and Roles.png|300x300]]

In RSTP, disabled, blocking and listening are merged into **discarding**.
### RSTP Port Roles
![[RSTP Port Roles.png|400]]

RSTP splits a blocked port into either a **backup** port or **alternate** port. 

![[Backup and Alternate Ports.png|400]]

To put it simply, alternate is a secondary path to the root bridge, whereas the backup is only a backup to a shared medium, like a hub.

Backup ports are rare, requiring an **unmanaged switch or a hub** and that you have **duplicate links** from one of the managed switches to it, like *S3* and the hub in the image.[^3]
### PortFast
When a device connects to a switch or a switch powers up, it takes ~30 secs to go through the [[#Port States|listening and learning states]] ([[#STP Timers|Default Forward Delay Timer]] means 15 secs each). This is a problem for *DHCP* clients trying discover a DHCP server, since it may timeout and the client doesn't get a valid IPv4 address.

>[!Note] ICMPv6
>Although this might happen to clients sending ICMPv6 Router Solicitation messages, the router **continues** to send ICMPv6 Router Advertisement messages so the device will know how to obtain its addressing info.

A switch port configured with PortFast will ==transition to forwarding state immediately==, avoiding the delay. They're typically used only on **access ports** that connect to end devices so they access networks immediately.

>[!Question] Why not use PortFast on all ports?
>Enabling PortFast on non-access ports risks creating a spanning tree loop.

![[PortFast.png|400]]
### BPDU Guard
In a valid [[#PortFast]] configuration, PortFast-enabled switch ports should **never receive [[#Bridge Protocol Data Units (BPDU)|BPDUs]]** because that would mean they're connected to another switch, potentially causing a spanning tree loop.

That's why PortFast is usually used in conjunction with BPDU Guard, a feature of Cisco switches that puts the switch port into **errdisabled** (error-disabled) state on receipt of any BPDUs. This protects against loops by effectively shutting down the port.

It's pretty unnecessary on a good configuration, but a good failsafe for invalid ones since the admin has to manually put the interface back up.
## Alternatives to STP
![[Pasted image 20261219023434.png]]



[^1]: An unknown unicast frame is when the switch doesn't have the destination MAC address in its [[Switching Methods#MAC Address Table|MAC Address Table]] and must forward the frame out **all ports**, except the ingress port.

[^2]: https://www.corero.com/understand-link-saturation-due-to-ddos-attacks/

[^3]: https://www.reddit.com/r/ccna/comments/4eqvx0/can_someone_clarify_the_difference_between_a/
