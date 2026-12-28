---
aliases:
  - PAgP
  - LACP
draft: false
tags:
  - networking
  - SRE
---
In [[Spanning Tree Protocol (STP) Concepts|STP]], we learnt about how Spanning Tree Protocol presents an elegant solution to loops by pruning the links until there's only a single one between two given devices, and unblocking a spare link whenever we actually need it.

But what if we need multiple links between two devices up at the **same time**, but don't want loops? 

Well, that's the problem that EtherChannel solves.
## EtherChannel Definition
### Link Aggregation
EtherChannel is a **link aggregation** technology that allows redundant links between devices without being blocked by STP.

When configured, EtherChannel aggregates a bunch of physical links into a single logical one. The resulting virtual interface is called a **port channel**.

![[Link Aggregation.png|400]]

>[!Question] How does EtherChannel prevent loops?
>[[Spanning Tree Protocol (STP) Concepts#Layer 2 Loop|Layer 2 Loops]] happen because of multiple logical links that continue to forward frames to each other.
>
>Thus, EtherChannel resolves the issue by **combining multiple physical links** into a single logical link. And you don't forward a frame to yourself, so loops are solved.

>[!Info] Multiple EtherChannels Still Get Blocked
>When there's a 2nd EtherChannel between two devices, then STP will block one of the EtherChannels, which blocks all physical links within the EtherChannel.

### Advantages
- Configuration done on the EtherChannel interface will apply to all physical interfaces, ensuring configuration consistency.
- Utilises existing switch ports to improve bandwidth rather than upgrading the link, which would be costlier.
- Allows for **load balancing** between links of the same EtherChannel, where network traffic is distributed so no single link gets overloaded.
	- Depending on the hardware, one or more load balancing methods can be implemented.
	- *Source MAC and Destination MAC* load balancing.
	- *Source IP and Destination IP* load balancing.
- Provides **redundancy** since the overall link is seen as one logical connection. 
	- Loss of a single physical link does NOT create a change of topology, so **no STP recalculation is needed**.
	- As long as there's at least one physical link, the EtherChannel remains functional albeit with reduced bandwidth.
### Implementation Restrictions
1. Interface types **can't be mixed**.
   So Fast Ethernet and Gigabit Ethernet can't be part of one EtherChannel.
2. Each EtherChannel can have **up to 8 ports**.
   Full duplex bandwidth, 800Mbps (for Fast) or 8Gbps (for Giga).
3. Cisco Catalyst 2960 supports up to **6 EtherChannels**.
   This will probably scale up in the future for new devices.
4. Individual EtherChannel group member port configuration must be **consistent on each device**.
   If the physical port on one side is configured as trunk, the other must be too.
5. Each EtherChannel has a **logical port channel interface**.
   All changes applied there are applied to all the physical ports within the channel.

![[EtherChannel Logical Port Interface.png|500]]
## AutoNegotiation Protocols
There are two protocols that help create and manage EtherChannels by allowing similar ports to form a channel through **dynamic configuration**.
1. [[#PAgP Operation|Port Aggregation Protocol (PAgP)]]
2. Link Aggregation Control Protocol (LACP)

>[!Note] AutoNegotation Protocols aren't absolutely necessary
>These protocols help us dynamically and automatically configure EtherChannels, which are more convenient, but we can still configure static or unconditional EtherChannels without them.
### PAgP Operation
PAgP packets are sent between EtherChannel-capable ports to negotiate forming the channel. Once matched Ethernet links are identified, it groups them into an EtherChannel, which is added to the Spanning Tree as a single port.

- Cisco-proprietary protocol.
- PAgP packets are sent **every 30 secs**.
- Checks for **configuration consistency**; ensures all ports in an EtherChannel has same config.
- Manages link additions and failures.

### LACP Operation
Similar to [[EtherChannel#PAgP Operation|PAgP]], sends LACP packets to negotiate forming the EtherChannel.

- Originally defined as **IEEE 802.3ad**, but now defined in the newer **IEEE 802.1AX standard** for local and metropolitan area network.
- Since it's not a dirty proprietary protocol, it can be used in **multivendor** environments. Cisco devices support both.
- Allows for **8 active links**, and **8 standby links**, which only become active if a current active link fails.

### PAgP/LACP Modes
**PAgP Modes:**

| Mode      | Description                                                                                          |
| --------- | ---------------------------------------------------------------------------------------------------- |
| On        | Forces the interface to channel *without* autonegotiation protocol, so it doesn't send PAgP packets. |
| desirable | Active state where it tries to initiate negotiations.                                                |
| auto      | Passive state, will become EtherChannel if initiated by other port, but won't initiate itself.       |

**LACP modes are identical**, it's just that desirable and auto are reskinned to **active** and **passive** respectively.

The modes must be *compatible* (not necessarily match) on each side to form an EtherChannel.

| S1        | S2                                     | Channel Establishment |
| --------- | -------------------------------------- | --------------------- |
| On        | On                                     | Yes                   |
| On        | Desirable/Active<br>OR<br>Auto/Passive | No                    |
| Desirable | Desirable/Active                       | Yes                   |
| Desirable | Auto/Passive                           | Yes                   |
| Auto      | Desirable/Active                       | Yes                   |
| Auto      | Auto/Passive                           | No                    |
>[!Info] Disabling EtherChannel
>If no mode is configured or all modes are disabled using the **no** command, then EtherChannel is disabled.
## EtherChannel Configuration
### Configuration Guidelines
- **EtherChannel Support**
  The interface has to support EtherChannel.
- **Speed & Duplex**
  All interfaces must be configured to operate at the same speed and duplex mode.
- **VLAN Match**
  All interfaces must either be assigned to the same VLAN or configured as trunk.
- **Range of VLAN**
  All interfaces must support the same allowed range of VLANs in a trunking EtherChannel, otherwise no EtherChannel is formed.
### Configuration Example
``` 
interface range Fa 0/1 - 2
channel-group 1 mode active
exit
interface port-channel 1
switchport mode trunk
switchport trunk allowed vlan 1,2,20
```
**Explanation:**
1. Specify the interfaces that compose the EtherChannel group.
2. Create the port channel interface.
3. Change settings on the port interface, like configure as trunk and allowed vlans.
## Checking EtherChannel
### Verify EtherChannel
**show interfaces port-channel**
Displays *general* status of the port channel interface.
``` 
S1# show interfaces port-channel
Port-channel1 is up, line protocol is up (connected)
  Hardware is EtherChannel, address is c07b.bcc4.a981 (bia c07b.bcc4.a981)
  MTU 1500 bytes, BW 200000 Kbit/sec, DLY 100 usec,
     reliability 255/255, txload 1/255, rxload 1/255
(output omitted)
```
**show etherchannel summary**
When *several* port channel interfaces are configured on the same device, it displays one line of info per port channel.
```
S1# show etherchannel summary
Flags:  D - down        P - bundled in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      N - not in use, no aggregation
        f - failed to allocate aggregator
        M - not in use, minimum links not met
        m - not in use, port not aggregated due to minimum links not met
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port
        A - formed by Auto LAG
Number of channel-groups in use: 1
Number of aggregators:           1
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP      Fa0/1(P)    Fa0/2(P)
```
**show etherchannel port-channel**
Displays info about a *specific* port channel.
```
S1# show etherchannel port-channel
                Channel-group listing:
                ----------------------
Group: 1
----------
                Port-channels in the group:
                ---------------------------
Port-channel: Po1    (Primary Aggregator)
------------
Age of the Port-channel   = 0d:01h:02m:10s
Logical slot/port   = 2/1          Number of ports = 2
HotStandBy port = null
Port state          = Port-channel Ag-Inuse
Protocol            =   LACP
Port security       = Disabled
Load share deferral = Disabled
Ports in the Port-channel:
Index   Load   Port     EC state        No of bits
------+------+------+------------------+-----------
  0     00     Fa0/1    Active             0
  0     00     Fa0/2    Active             0
Time since last port bundled:    0d:00h:09m:30s    Fa0/2
```
**show interfaces etherchannel**
Provide information about the role of the physical interface member within the EtherChannel.
```
S1# show interfaces f0/1 etherchannel
Port state    = Up Mstr Assoc In-Bndl
Channel group = 1           Mode = Active          Gcchange = -
Port-channel  = Po1         GC   =   -             Pseudo port-channel = Po1
Port index    = 0           Load = 0x00            Protocol =   LACP
Flags:  S - Device is sending Slow LACPDUs   F - Device is sending fast LACPDUs.
        A - Device is in active mode.        P - Device is in passive mode.
Local information:
		                            LACP port     Admin     Oper       Port       
Port      Flags   State     Priority          Key       Number  State
Fa0/1     SA      bndl      32768           0x1          0x1         0x102       0x3D
Partner's information:
                  LACP port                            Admin  Oper   Port    Port
Port      Flags   Priority  Dev ID                 Age    key    Key    Number  State
Fa0/1     SA      32768  c025.5cd7.ef00  12s       0x0     0x1     0x102   0x3Dof the port in the current state: 0d:00h:11m:51sllowed vlan 1,2,20
```
### Common Issues
1. Interfaces have different speed or duplex mode.
2. Ports in the EtherChannel aren't part of the same [[VLAN]]. Ports with different [[VLAN#Native VLAN|native vlan]] can't form EtherChannel.
3. [[VLAN#VLAN Trunks|Trunking]] wasn't configured on all ports. 
4. Allowed range of VLANs is not the same.
5. [[#PAgP/LACP Modes]] aren't compatible.
### TroubleShooting EtherChannel
1. **show etherchannel summary**
```
S1# show etherchannel summary
Flags:  D - down        P - bundled in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      N - not in use, no aggregation
        f - failed to allocate aggregator
        M - not in use, minimum links not met
        m - not in use, port not aggregated due to minimum links not met
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port
        A - formed by Auto LAG
Number of channel-groups in use: 1
Number of aggregators:           1
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SD)         -      Fa0/1(D)    Fa0/2(D)
```
*D* flag indicates the EtherChannel is down.

2. **show run | begin interface port-channel**
```
S1# show run | begin interface port-channel
interface Port-channel1
 switchport trunk allowed vlan 1,2,20
 switchport mode trunk
!
interface FastEthernet0/1
 switchport trunk allowed vlan 1,2,20
 switchport mode trunk
 channel-group 1 mode on
!
interface FastEthernet0/2
 switchport trunk allowed vlan 1,2,20
 switchport mode trunk
 channel-group 1 mode on
!======================================
S2# show run | begin interface port-channel
interface Port-channel1
 switchport trunk allowed vlan 1,2,20
 switchport mode trunk
!
interface FastEthernet0/1
 switchport trunk allowed vlan 1,2,20
 switchport mode trunk
 channel-group 1 mode desirable
!
interface FastEthernet0/2
 switchport trunk allowed vlan 1,2,20
 switchport mode trunk
 channel-group 1 mode desirable
```
The running-config reveals that on *S1*, the channel group mode is **on** whereas on *S2* it's **desirable**, which is incompatible.

3. **no interface port-channel 1** (correct misconfiguration)
We change the PAgP mode on *S1* to **desirable**.
```
S1(config)# no interface port-channel 1
S1(config)# interface range fa0/1 - 2
S1(config-if-range)# channel-group 1 mode desirable
Creating a port-channel interface Port-channel 1
S1(config-if-range)# no shutdown
S1(config-if-range)# exit
S1(config)# interface port-channel 1
S1(config-if)# switchport mode trunk
S1(config-if)# end
S1# 
```
>[!Warning] STP and EtherChannel must Interoperate
>The **order** in which EtherChannel-related commands are entered is important, which is why we first remove interface Port-Channel then re-add it with the `channel-group` command, rather than directly changing it.
>
>If we did the latter, **STP errors** cause the associated ports to go into blocking or errdisabled state.

4. **show etherchannel summary**
EtherChannel is now active, as per the *U* flag.
```
S1# show etherchannel summary
Flags:  D - down        P - bundled in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      N - not in use, no aggregation
        f - failed to allocate aggregator
        M - not in use, minimum links not met
        m - not in use, port not aggregated due to minimum links not met
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port
        A - formed by Auto LAG
Number of channel-groups in use: 1
Number of aggregators:           1
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         PAgP      Fa0/1(P)    Fa0/2(P)
```