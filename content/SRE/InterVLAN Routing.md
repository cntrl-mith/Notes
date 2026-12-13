---
aliases:
  - InterVLAN Routing
  - Router-on-a-Stick
  - Layer 3 Switch
  - Switched Virtual Interface (SVI)
draft: false
tags:
  - networking
---
## Inter-VLAN Routing Definition
Hosts in one VLAN cannot communicate with hosts in another VLAN unless there is a **router** or a **Layer 3 switch** to provide routing services.

**def:** Inter-VLAN routing is the process of forwarding network traffic from one VLAN to another. 

We have 3 methods of inter-vlan routing:
1. [[#Legacy Inter-VLAN Routing|Legacy]] (obsolete, doesn't scale)
2. [[#Router-on-a-Stick Inter-VLAN Routing|Router-on-a-Stick]]
3. [[#Layer 3 Switch Inter-VLAN Routing|Layer 3 Switch]] 


| Feature               | SVI (Switch Virtual Interface) | Router-on-a-Stick            |
| --------------------- | ------------------------------ | ---------------------------- |
| Where Routing Happens | Layer 3 Switch                 | Router                       |
| Performance           | High, hardware-based           | Low, CPU-based               |
| Scalability           | High                           | Limited to 50 VLANs          |
| Configuration         | Simple                         | More complex (subinterfaces) |
| Bottleneck            | Very Low                       | High (single trunk link)     |
| Cost                  | Higher                         | Lower                        |

## Legacy Inter-VLAN Routing
Relies on using a **router** with *multiple Ethernet interfaces*, each connected to a switch port in different VLANs. These interfaces then serve as the **default gateways** to the local hosts on the VLAN subnet.

Legacy inter-VLAN routing using physical interfaces works, but it's can't be scaled since routers have a ==limited number of physical interfaces==. One physical router interface per VLAN is not sustainable. 

>[!Info] Obsolete
>This method of inter-VLAN routing is no longer implemented in switched networks and is included for explanation purposes only.


## Router-on-a-Stick Inter-VLAN Routing
- Only requires **one physical Ethernet** to route between *multiple* VLANs.
- More cost-effective compared to [[#Layer 3 Switch Inter-VLAN Routing]].
- Limited to ==50 VLANs only==.
- Suitable for small networks and lab environments.

1. A Cisco IOS router Ethernet interface is configured as an [[VLAN#802.1Q|802.1Q]] trunk and connected to a [[VLAN#VLAN Trunks|trunk]] port on a Layer 2 switch. Specifically, the router interface is configured ==using subinterfaces to identify routable VLANs==.
2. The configured subinterfaces are **software-based virtual interfaces**, each associated with a single physical Ethernet interface. 
   
   Subinterfaces are configured in software on a router. Each subinterface is **independently** configured with an IP address and VLAN assignment. They're configured for *different subnets* that correspond to their VLAN assignment. This facilitates logical routing.
3. When VLAN-tagged traffic enters the router interface, it is forwarded to the VLAN subinterface. After a routing decision is made based on the *destination* IP network address, the router determines the exit interface for the traffic.
   
   If the exit interface is configured as an 802.1q subinterface, the data frames are VLAN-tagged with the *new* VLAN and sent back out the physical interface.
### Router-on-a-Stick Scenario
![[Router on a Stick InterVLAN Routing.png|350]]

In the figure, the R1 `G0/0/1` interface is connected to the S1 `F0/5` port. The S1 `F0/1` port is connected to the S2 `F0/1` port. These are [[VLAN#VLAN Trunks|trunk]] links that are required to forward traffic within and between VLANs.

In order to ==route between VLANs==, the R1 `G0/0/1` interface is logically divided into three subinterfaces:

| Subinterface | VLAN | IP Address      |
| ------------ | ---- | --------------- |
| `G0/0/1.10`  | 10   | 192.168.10.1/24 |
| `G0/0/1.20`  | 20   | 192.168.20.1/24 |
| `G0/0/1.30`  | 99   | 192.168.99.1/24 |
Assume that R1, S1, and S2 have initial basic configurations. 

Currently, PC1 and PC2 cannot ping each other because they are on **separate networks**. Only S1 and S2 can ping each other, but they're unreachable by PC1 or PC2 because they are also on different networks.
(So we have 3 separate networks: PC1, PC2, and S1 + S2)

To enable devices to ping each other, we must configure:
- the **switches** with [[VLAN]]s and trunking
- the **router** for inter-VLAN routing
### Switch VLAN & Trunking Configuration
Complete the following steps for S1 and S2 respectively:
1. Create and name the VLANs. (see [[T3 VLAN Configuration]])
2. Create the **management interface**.
3. Configure access ports.
4. Configure trunking ports.

``` 
en
config t

vlan 10
name LAN10
vlan 20
name LAN20
vlan 99
name Management

interface vlan 99
ip add 192.168.99.3 255.255.255.0
no shutdown

exit
ip default-gateway 192.168.99.1

interface fa0/18
switchport mode access vlan 20
no shutdown

interface fa0/1
switchport mode trunk
no shutdown

exit
end
```
### Router Subinterface Configuration
The router-on-a-stick method requires ==creating a subinterface for each VLAN== to be routed.


| Command                                      | Description                                                                                                                                                                                                                                                                                    | Example                             |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| `interface {interface-id} {subinterface-id}` | Creates the subinterface.                                                                                                                                                                                                                                                                      | `interface G0/0/1.10`               |
| `encapsulation dot1q {vlan-id} [native]`     | Configures the subinterface to respond to [[VLAN#802.1Q\|802.1Q]] encapsulated traffic from the specified `vlan-id`.<br><br>Without this, the subinterface would ignore the traffic and thus the connection would fail.<br><br>The `native` option sets the native VLAN to the specified VLAN. | `encapsulation dot1Q 10`            |
| `ip address {ip-address} {subnet-mask}`      | Configures the IPv4 address of the subinterface, typically also the **default gateway** of the specified VLAN.                                                                                                                                                                                 | `ip add 192.168.10.1 255.255.255.0` |

Repeat the process for **each VLAN** to be routed. Once all subinterfaces have been created, enable the **physical interface** using `no shutdown`. If the physical interface is disabled, all subinterfaces are disabled.

>[!Example] So doing the above for the scenario would mean:
>``` 
>int g0/1/1.10
>encapsulation dot1Q 10
>ip add 192.168.10.1 255.255.255.0
>
>int g0/1/1.20
>encapsulation dot1Q 20
>ip add 192.168.20.1 255.255.255.0
>
>int g0/1/1.99
>encapsulation dot1Q 99
>ip add 192.168.99.1 255.255.255.0
>
>interface g0/0/1
>no shutdown
>end
>```
### Verify Connectivity
The router-on-a-stick configuration should e done now. The configuration can be verified from the *hosts*, *router*, and *switch*.
#### Host
First, use `ipconfig` windows command to verify the host's ip addresses, subnet masks and default gateway.

If there's no issues, use `ping {ip-address}` to a host in another VLAN to verify connectivity. This will confirm whether inter-VLAN routing is working.
#### Routers & Switches
- `show ip route`
- `show ip interface brief`
- `show interfaces`
- `show interfaces trunk`
## Layer 3 Switch Inter-VLAN Routing
Normal switches only operate on Layer 2; Layer 3 switches, aka *multi-layer switches*, operate on **both Layer 2 & Layer 3**, which makes them effectively both a switch and a router.

This is helpful for *small to medium-sized companies* since they can just purchase a single layer 3 switch instead of a separate switch and router.

Layer 3 switches utilise [[#Switched Virtual Interface (SVI)]] to route traffic between VLANs. SVIs are created the same way that you configure the  [[Switch Configuration#Step 1 Configure the Management Interface|management VLAN interface]]. An SVI is created for ==each of the routable VLANs== that exists on the switch.
### Switched Virtual Interface (SVI)
- A **virtual interface** that is configured on a Layer 3 switch to allow for inter-VLAN routing.
- One *and only one* SVI is associated with a VLAN.
- Performs the same functions for the VLAN as a **router interface** would, including:
	- Acts as the VLAN's **default gateway**.
	- Provide **Layer 3 processing** of all packets sent to or from all switch ports associated with the VLAN. This converts a Layer 2 switchport into a Layer 3 interface (aka a *routed port*).
### Characteristics
- The **modern** method of performing inter-VLAN routing.
- More commonly implemented in a **campus LAN** than routers.
- Highly **scalable**.
- Route from one VLAN to another using multiple [[#Switched Virtual Interface (SVI)|SVI]]s.
- Convert a Layer 2 switchport to a **Layer 3 interface** (i.e., a routed port). A routed port is similar to a physical interface on a Cisco IOS router.
- Faster than [[#Router-on-a-Stick Inter-VLAN Routing|Router-on-a-Stick]] because everything is **hardware switched and routed**.
- No need for **external links** from the switch to the router for routing.
- Not limited to a single link becasue **Layer 2 Etherchannels** can be used as trunk links between the switches to increase bandwidth.
- Lower latency due to data **not needing to leave** the switch in order to be routed to a different network.
- Only disadvantage is that Layer 3 switches are **more expensive**.
### Layer 3 Switch Configuration
![[Layer 3 Switch Scenario.png|350]]

In the figure, the Layer 3 switch, D1, is connected to two hosts on *different* VLANs: PC1 is in VLAN 10 and PC2 is in VLAN 20.

To configure D1 with **VLANs and trunking**:
1. Create the VLANs.
``` 
vlan 10
vlan 20
```
2. Create the **SVI VLAN interfaces** for each VLAN. The IP address configured will be the default gateway for hosts in the respective VLAN.
``` 
interface vlan 10
ip add 192.168.10.10 255.255.255.0
no shutdown

interface vlan 20
ip add 192.168.20.10 255.255.255.0
no shutdown
```
3. Configure **access ports**. Assign the appropriate port to the required VLAN.
``` 
switchport access vlan 10
switchport access vlan 20
```
4. Enable **IP routing**. `ip routing` allows traffic to be exchanged between VLANs.
``` 
ip routing
```
5. **Verify connectivity** using `ping` and `ipconfig` windows host commands.
``` 
(PC1) ping 192.168.20.1 (this is PC2's ip address)
```
6. **SVI verification**.
``` 
show ip interface brief
show ip route
show vlan brief
```
### Routing on a Layer 3 Switch
Routing allows the VLANs on the layer 3 switch to be reachable by **other Layer 3 devices**. This requires:
- Advertised using *static* or *dynamic* routing.
- A configured **routed port**.

We can achieve this with two steps:
1. Create a routed port by **disabling the switchport** feature on a Layer 2 port connect to another Layer 3 device. The command is `no switchport`.
2. Configure the interface with **IPv4** to connect to a Layer 3 device.
#### Layer 3 Switch Routing Scenario
![[Layer 3 Switch Routing Scenario.png|500]]

The previously configured D1 Layer 3 switch is now connected to R1. R1 and D1 are both in an **Open Shortest Path First (OSPF)** routing protocol domain. 

Assume inter-VLAN has been successfully implemented on D1. The G0/0/1 interface of R1 has been configured and enabled. Additionally, R1 is using OSPF to advertise its two networks, 10.10.10.0/24 and 10.20.20.0/24.
#### Scenario Solution
Click on D1 Layer 3 Switch.
1. Configure the routed port.
``` 
int g1/0/1
no switchport
ip add {ip-address} {subnet-mask}
```
1. Enable Routing.
``` 
ip routing
```
1. Configure routing with an appropriate routing method.
   In this example, Single-Area OSPF is configured.
2. Verify routing with `show ip route`.
3. Verify connectivity using `ping`.
### Configure Trunking on MLS
 [[VLAN#Defining VLAN Trunks|Trunk]] configuration is a little different on a Layer 3 switch. The trunking interface needs to be encapsulated with the [[VLAN#802.1Q|dot1Q]] protocol, but we don't need to specify VLAN numbers, unlike when working with a router and subinterfaces.

Hence, we usually just need to:
1. Turn the port into a static trunk.
2. Set the native VLAN.
3. Ensure it encapsulates with the dot1q protocol.
``` 
int g0/1
switchport mode trunk
switchport trunk native vlan 99
switchport trunk encapsulation dot1q
```
See [[T5 Configure Layer 3 Switching and Inter-VLAN Routing#Configure Trunking]] for a demonstration.


