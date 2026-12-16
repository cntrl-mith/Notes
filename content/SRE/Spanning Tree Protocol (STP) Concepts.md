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
   The root bridge is the switch that is the reference point for the rest of the network. All other switches determine a *single, least-cost path* from itself to the root bridge.
   ![[STA Root Bridge.png|400]]
2. **Block Redundant Paths.**
   STA intentionally blocks all redundant paths that can cause a loop, preventing data from entering or leaving that port.
   Each switch now only has a single path to root bridge.
   ![[STA Block Redundant Paths.png|400]]
3. **Recalculate in case of Link Failure.**
   Remember that the physical paths still exist, they're just logically blocked. So if a link fails or a new switch or link is added, STP recalculates the paths then ==unlocks necessary ports==.
   There's still only one path between every switch and root bridge.
   ![[STA Recalculate in case of Link Failure.png|400]]
## STP Operations
## Different Versions of STP
## RSTP 
### RSTP Port States and Port Roles
### Portfast and BPDU Guard
## Alternatives to STP

[^1]: An unknown unicast frame is when the switch doesn't have the destination MAC address in its [[Switching Methods#MAC Address Table|MAC Address Table]] and must forward the frame out **all ports**, except the ingress port.

[^2]: https://www.corero.com/understand-link-saturation-due-to-ddos-attacks/
