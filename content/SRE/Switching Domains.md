---
tags:
  - networking
draft: false
aliases:
  - Broadcast Domain
  - Collision Domain
---
## Switching Domains
### Collision Domains
- part of a network where **packet collisions** can occur
- **collision:** two devices send a packet at the same time, corrupting the packet

When drawing collision domains, just remember that:
1. collisions are often in a ==hub== environment, because hub operates on **layer 1 (physical)**, each port on a hub is on the *same* collision domain.
2. By contrast, each port on a bridge, switch or router is in a *separate* collision domain.

![[Collision Domains.png|400]]

#### Switches and Collision Domains
Switches help eliminate collision domains and reduce congestion. **Full duplex** on a link *eliminates* the collision domains.

One or more devices in **half-duplex** leads to contention for the bandwidth, making collisions possible, *creating* a collision domain.

Most devices, including Cisco and Microsoft use **auto-negotiation** as the default setting for duplex and speed

![[Switches and Collision Domains.png|400]]
#### Hubs and Collision Domains
Each port on a hub is on the same collision domain, because it always floods messages received to all ports other than [[Switching Methods#Switching in Networking|ingress]].

In the example below, PC0 sends a message meant for PC3, but the Hub broadcasts it to PC1, PC2 and PC3. So, the packets sent to those 3 can collide with each other as they're sent out.

![[Hub and Collision Domains.png|400]]
### Broadcast Domains
- domain in which a broadcast is forwarded
- contains all devices that can reach each other at the **data link layer** using broadcast

When ==drawing broadcast domains==, just remember that:
1. All ports on a *hub* or *switch* are, by default, in the **same** broadcast domain.
2. All ports on a *router* are in **different** broadcast domains, and routers don't forward broadcasts from one domain to another.
#### Broadcasts and Congestion
Too many broadcasts may cause **congestion** and **poor network performance**. Increasing devices at Layer 1 or layer 2 will *expand* the broadcast domain.

Think of it as going to class, and it's just you and the lecturer. You can pay full attention to what he's teaching.

Now imagine there are three people sitting behind you chatting about pokemon go while a fourth is starting up clash of clans at full volume. Naturally you'll be distracted.

So, the more broadcasts there are, the more distracted the device will be, and the harder it'll be for it to accept the packets it's meant to receive.

![[Broadcast Domain.png|600]]

>[!Warning] Don't let it Overlap!
>In exams, it's incorrect to draw the broadcast domains as perfect circles that overlap each other.
#### Switches and Broadcast Domains
A broadcast domain extends across all **Layer 1 or Layer 2** devices on a LAN.
Only a **layer 3** device (router) will *break* the broadcast domain.

When the layer 2 switch receives the broadcast, it will flood it out *all* interfaces except for the ingress interface. 
### Alleviated Network Congestion
Switches use the [[Switching Methods#MAC Address Table|MAC Address Table]] and full-duplex to eliminate collisions and avoid congestion.
Features of the switch include:

| Protocol                | Function                                                                                                                |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Fast Port Speeds           | Depending on the model, switches may have up to 100Gbps port speed                                                      |
| Fast Internal Switching | This uses fast internal bus or shared memory to improve performanc                                                      |
| Large Frame Buffers     | Allows for temporary storage while processing large quantities of the frames.                                            |
| High Port Density          | Provides many ports for devices to connect to LAN with less cost. Also provides for more traffic with less congestion.  |

## Domain Drawing Exercises
### Exercise 1
The black is broadcast, the blue is collision.

![[Switching Domains Exercise 1.png]]
### Exercise 2
The black is collision, the blue is broadcast.
![[Switching Domains Exercise 2.png]]
### Exercise 3
The black is broadcast, the blue is collision.

![[Switching Domains Exercise 3.png]]