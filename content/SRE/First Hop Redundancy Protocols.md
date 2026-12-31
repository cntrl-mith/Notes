---
aliases:
  - FHRP
  - HSRP
  - Hot Standby Router Protocol
draft: false
tags:
  - SRE
  - networking
---
## FHRP Definition
### Default Gateway Limitations
You might recall that we can only ever configure a **single** IPv4 default gateway for a host, even if there's another router that can serve as the default gateway. This means that if the router interface acting as the default gateway goes down, the hosts of that internal network can ==🟣no longer forward traffic out of their local network segment==. That's what FHRP solves.

>[!Info] Outside Traffic may still Flow Inside
>Assuming that here's a redundant router, outside traffic can still be forwarded *into* the local network by that redundant router, but traffic from inside the network still gets sent to the broken default gateway and dropped.

![[Default Gateway Limitations.png|400]]

Let's use a more concrete example. *R1* serving as the default gateway fails, so it can't route traffic. 

While *R2* now routes packets from outside networks that would've gone through *R1*, traffic from within the network that has *R1* set as their default gateway still get sent to it and dropped.

Although *R2* can physically serve as a replacement default gateway, we have no way of dynamically reassigning the default gateway of the end devices. At least, not unless we implement FHRP.

>[!Note] IPv6 Default Gateway
>As we learnt in [[Dynamic Host Configuration Protocol#SLAAC and DHCPv6|DHCPv6]], The default gateway address actually is assigned dynamically from the ICMPv6 Router Advertisement (RA) messages. However, IPv6 devices still benefit from a **faster fallover** to the new default gateway by using FHRP.
### Router Redundancy
We can eliminate this default gateway single point of failure by implementing a **virtual router**. Like kids in a trenchcoat, we configure multiple routers to ==🟣share an IP and MAC address== in order to present the *illusion* of a single router to the hosts on the VLAN.

![[Router Redundancy.png|400]]

We configure the IP address of the virtual router as the default gateway for hosts. When frames are sent, the hosts use ARP to get the associated MAC address, which is still the virtual MAC address. 

The virtual MAC address that receives these frames are then **physically processed** by the active router in the router group, unless it goes down in which case the standby router takes over. Which router is active and which is standby is decided by the FHRP.

>[!Tip]+ Glossary of Terms
> - **Virtual Router**
> 	- Represents a set of routers working together.
> 	- Has a virtual MAC address and virtual IP address.
> 	- Hosts are configured with this virtual IP address as their default gateway.
> - **Active Router**
>   The physical router within the virtual router that forwards packets.
> - **Standby Router**
>   The alternate router that takes over if the active router fails.
> - **First Hop Redundancy**
>   The ability of a network to dynamically recover from the failure of a device acting as the default gateway.
> - **First Hop Redundancy Protocol (FHRP)**
>   The protocol that helps determine:
> 	- Which router should take the active role in forwarding traffic?
> 	- When the forwarding role must be taken over by a standby router?

>[!Info] Forwarding Router Transparency
>HSRP is "transparent", which here refers to the whole illusion of one router thing, so ==🟣hosts have no idea== that the active router failed and the standby router took over; they just conduct business as usual.
### Steps for Router Failover
![[Steps for Router Failover.png|400]]

When the router fails, the redundancy protocol transitions the standby router to the new active router role:
1. The standby router stops receiving **Hello** messages from the forwarding router.
2. The standby router assumes the role of forwarding router.
3. Because the new forwarding router assumes both the IPv4 and MAC address of the virtual router, the host devices see ==🟣no disruption in service==.
### FHRP Options

| FHRP Options                                          | Description                                                                                                                                                                                                                                        |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hot Standby Router Protocol (HSRP)                    | Cisco proprietary FHRP for transparent failover of an first-hop IPv4 device. <br><br>Selects an active and standby device; active routes packets, standby takes over when active fails or when pre-set conditions are met.                         |
| HSRP for IPv6                                         | HSRP but for IPv6. Has both a virtual MAC address and virtual IPv6 LLA derived from the MAC.<br><br>Periodic Router Advertisements (RAs) are sent for the LLA when the HSRP group is active. When inactive, the RAs stop after a final RA is sent. |
| Virtual Router Redundancy Protocol version 2 (VRRPv2) | Non-proprietary FHRP.<br><br>One router is elected as the virtual router master, with others acting as backup in case of failure.                                                                                                                  |
| VRRPv3                                                | Now supports both IPv4 and IPv6. Works in multi-vendor environments and more scalable than v2.                                                                                                                                                     |
| Gateway Load Balancing Protocol (GLBP)                | Cisco-proprietary FHRP.<br><br>Not only protects data traffic from a failed router like HSRP or VRRP, but also allows **load-balancing** between a group of redundant routers.                                                                     |
| GLBP for IPv6                                         | GLBP but for IPv6.                                                                                                                                                                                                                                 |
| ICMP Router Discovery Protocol (IRDP)                 | Legacy FHRP solution specified in RFC 1256.<br><br>Allows IPv4 hosts to locate routers that provide IPv4 connectivity to other (non-local) IP networks.                                                                                            |
## HSRP
- Cisco proprietary FHRP.
- *HSRP* is for IPv4, *HSRP for IPv6* is for IPv6.
- Selects an active device and a standby device.
	- Active device routes packets.
	- Standby device is kept in reserve until the active device fails, at which point it takes over. 
### HSRP Priority and Preemption
The HSRP election process is how the active and standby routers are determined. By default, the router with the **numerically highest IPv4 address** is crowned the active. However, it's always better to configure how the network operates rather than leave it to chance.

- **HSRP Priority**
  The router with the ==🟣highest priority becomes the active router==. By default, all routers have a HSRP priority value of **100**, with a range of 0 to 255. Configure using the `standby priority` interface command.
  
  It's only when the priority is equal that the active router is chosen based off the numerically higher IPv4 adddress.
- **HSRP Preemption**
  By default, after a router becomes the active router, it remains active even if a higher priority router comes online. 
  
  Once enabled using `standby preempt`, preemption ==🟣forces a reelection== to happen, so a higher priority router coming online immediately makes it the active.

>[!Note] Early Bird gets the Worm
>With preemption disabled, the first router to come online becomes the active router if there aren't any other online routers during the election process.

| Command            | Description                                                                                                                          |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `standby priority` | Configures the HSRP priority value, highest value becomes the active router, default value 100, range of 0 to 255.                   |
| `standby preempt`  | Enables preemption which forces a reelection of the active router to happen, allowing a higher priority router to become the active. |
#### HSRP Scenario
![[HSRP Priority and Preemption.png|500]]

*R1* has been configured with a priority of 150 while *R2* has the default 100. Preemption has been enabled on R1. Naturally, *R1* becomes the active router while *R2* becomes the standby router. 

Due to a power failure affecting only *R1*, *R2* assumes the role of active. When power comes back online, our king R1 returns. *R1* has a higher priority and preemption's enabled, so it'll force a reelection, resuming its active router role while *R2* goes back to standby.
### HSRP States and Timers
When HSRP is first enabled on a router or a router with an existing HSRP configuration becomes active, the router sends and receives **HSRP hello packets** to start determining which state it'll be.

| HSRP States | Description                                                                                                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Initial     | Entered when there's a configuration change or the interface first becomes available.                                                                                         |
| Learn       | Router hasn't determined the virtual IP address and hasn't seen a hello message from the active router.<br><br>The router in this state waits to hear from the active router. |
| Listen      | The router knows the virtual IP address, but is neither the active nor standby router.<br><br>It listens for hello messages from these routers.                               |
| Speak       | The router sends periodic hello messages and actively participates in the election of the active and/or standby router.                                                       |
| Standby     | The router is a candidate to become the next active router and sends periodic hello messages.                                                                                 |
| Active      | The router won the election.                                                                                                                                                  |
**Timers:**
- The active and standby HSRP routers send hello packets to the HSRP group multicast address every **3 seconds** by default.
- The standby router becomes the active router after not hearing from the active for **10 seconds** by default.

>[!Note] Lowering the Timers
>These timers can be lowered to speed up the preemption, but it's recommended to avoid setting the hello timer below 1 second or the hold timer below 4. This helps avoid **increased CPU usage** and **unnecessary standby state changes**. 