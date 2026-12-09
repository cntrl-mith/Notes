---
aliases:
  - 
draft: true
tags:
  - networking
---
## Inter-VLAN Routing Definition
Hosts in one VLAN cannot communicate with hosts in another VLAN unless there is a **router** or a **Layer 3 switch** to provide routing services.

**def:** Inter-VLAN routing is the process of forwarding network traffic from one VLAN to another.

3 inter-VLAN routing options:
1. [[#Legacy Inter-VLAN Routing]]
   This is a *legacy* solution. It doesn't scale well.
2. **Router-on-a-Stick**
   This is an *acceptable* solution for a small to medium-sized network.
3. **Layer 3 switch using switched virtual interfaces (SVIs)**
   This is the most *scalable* solution for medium to large organizations.
## Legacy Inter-VLAN Routing
Relies on using a **router** with *multiple Ethernet interfaces*, each connected to a switch port in different VLANs. These interfaces then serve as the **default gateways** to the local hosts on the VLAN subnet.

Legacy inter-VLAN routing using physical interfaces works, but it's can't be scaled since routers have a ==limited number of physical interfaces==. One physical router interface per VLAN is not sustainable. 

>[!Info] Not Implemented Anymore
>This method of inter-VLAN routing is no longer implemented in switched networks and is included for explanation purposes only.
## Router-on-a-Stick Routing
Only requires ==one physical Ethernet== to route between *multiple* VLANs.

1. A Cisco IOS router Ethernet interface is configured as an 802.1Q trunk and connected to a [[VLAN#VLAN Trunks|trunk]] port on a Layer 2 switch. Specifically, the router interface is configured using subinterfaces to identify routable VLANs.