---
aliases:
  - DTP (Dynamic Trunking Protocol)
  - VLAN Trunks
  - Tag Protocol ID
  - 802.1Q
draft: false
tags:
  - Networking
---
**One Question in Final Exam will always be on VLAN.**
## VLAN Basics
### VLAN Definition
A VLAN (Virtual Local Area Network) is a **logical** grouping of devices, allowing them to behave ==like they're on the same local network== even if that's not the case.

- Each VLAN has their own **unique range** of IP addressing.
- Provides **device segmentation** using the same switch.
- **Isolate** broadcasts, multicasts and unicasts through individual VLANs.
### VLAN Benefits

| Benefits                    | Dscription                                                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Smaller Broadcast Domains   | Broadcasts domains don't go past VLANs, so dividing LANs reduces the number of broadcast domains.                                    |
| Improved Security           | Only users in the **same VLAN** can communicate with each other, reducing outside interference.                                      |
| Improved IT Efficiency      | VLAN can group together devices with **similar requirements**, like faculty vs student.                                              |
| Reduced Cost                | One switch can support **multiple** VLANs, so there's no need to buy multiple switches just for network segmentation.                |
| Better Performance          | Smaller broadcast domains reduce traffic, since there's less broadcasts happening that need to be rejected, improving bandwidth.     |
| Simpler Management          | Similar groups need similar applications and other network resources.                                                                |
### VLAN Types
#### Default VLAN
- Is always ==VLAN 1==.
- Is also the default [[#Native VLAN]] and default [[#Management VLAN]].
- Cannot be **deleted** or **renamed**.
- It's good practice to assign the default features to other VLANs.

![[VLAN 1.png|600]]
#### Data VLAN
- Dedicated to **user-generated traffic** (email & web traffic).
- **VLAN 1** is the default data VLAN, since all interfaces are assigned to it.
#### Native VLAN
- Special VLAN whose traffic is on the [[#802.1Q]] trunk *without* any VLAN tag. 
- It helps **support untagged frames**; without a native VLAN, untagged frames are dropped.
- Used for **[[#VLAN Trunks|trunk]] links** only.
- VLAN 1 is the native VLAN by default.
#### Management VLAN
- Used for the **[[Configuring Secure Remote Access|SSH/Telnet]] VTY traffic**.
- Shouldn't be carried with end user traffic.
- Typically, the Management VLAN is the **SVI (Switch Virtual Interface)** for the Layer 2 switch.
#### Voice VLAN
- A VLAN for **voice traffic**.
- It's *required* to be a separate VLAN because voice traffic needs:
	- High Quality of Service (QoS) priority
	- Assured Bandwidth
	- Ability to avoid congestion
	- delay < 150 ms from source to destination
- The *entire* network needs to be configured to support voice, see [[T3 VLAN Configuration]].
## VLANs in a Multi-Switched Environment
### Networks with VLANs
Without VLANs, all devices connected to the switches will receive **all** unicast, multicast, and broadcast traffic; it's just that they're rejecting it since the destination doesn't match, but this still leads to congestion.

With VLANs, unicast, multicast, and broadcast traffic is **confined** to a VLAN. Without a **Layer 3 device** to connect the VLANs, devices in different VLANs cannot communicate.
### VLAN Identification
The VLAN identifier is a ==tag== that is encapsulated with the data and identifies which VLAN it's a part of. ISL and [[#802.1Q]] are two types of encapsulation used to carry data from multiple VLANs over trunk links.[^2]

Generally, 802.1Q is used over ISL since it has less overhead. [^1]
#### Native VLAN Tagging
Tagging is usually done on **all** VLANs, but if you have devices that ==don't tag their frames== like a hub,or traffic that isn't coming out of a VLAN, those frames end up getting dropped.

A [[#Native VLAN]] is able to **handle untagged traffic** on the [[#802.1Q]] trunk link, ensuring network flexibiltiy & backward compatibility.

**Both ends** of a [[#VLAN Trunks|trunk]] link must be configured with the same native VLAN, since it'll detect and identify traffic coming from each end of a trunk link.

>[!Warning]  Native VLAN Mismatch
>Each trunk is configured *separately*, so it is possible to have a different native VLANs on separate trunks, resulting in a mismatch.
>
>A mismatch can lead to misrouted traffic and connectivity issues.

>[!Example] Legacy Hub Without VLAN
>If you have a **hub** (which doesn't support tagged frames) between two switches connected with a trunk and you have a PC connected to said hub, then you will definitely receive untagged frames on the trunk ports. 
>
>![[Native VLANs and 802.1Q Tagging.png|500]]
>
>Any frames sent by the PC will hit the trunk ports on the two switches *untagged*, so the switches ==can't identify them==. That's why we must configure the native VLAN, otherwise these frames will be dropped.
#### 802.1Q 
- 4 bytes (32 bits) long.
- IEEE standard.
- Inserted into an **Ethernet (Layer 2)** Frame, between the *Source Address* and the *Type/Length* fields.
- When the tag is created, the frame's been **modified** (encapsulation), so **FCS (Frame Check Sequence)** must be recalculated.
- When sent, the end device must remove the tag and recalculate FCS to its original number (deencapsulate).
![[802.IQ VLAN Identifier.png|400]]
![[802.IQ VLAN Identifier 2.png|400]]

| 802.1Q Tag Field                  | Function                                                                                                                                               |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Type                              | 16 bit field with hexadecimal **0x8100** called the **Tag Protocol ID (TPID)**, identifies the frame as 802.IQ.                                        |
| User Priority                     | 3 bits.<br>Also known as **Class of Service (CoS)**. This indicates the prioritization of traffic. The field can represent **8 levels** (0 through 7). |
| Canonical Format Identifier (CFI) | 1-bit.<br>if **1** then MAC address is a **non-canonical** format; 0 then canonical.                                                                   |
| VLAN Identifier (VID)             | 12 bits.<br>Unique identifies the VLAN the frame belongs to, supports up to 4096 VLANs (0 - 4095).                                                     |

>[!Info] MAC Address Bit-Reversed Notation
>The difference between MAC **canonical** and **non-canonical** format is that the bits within each byte are ==transposed==.
>
>The reason we have this is IEE 802.3 (Ethernet) and IEE 802.4 (Token Bus) sends the bytes with the *least* significant bit first, aka canonical.
>
>But IEEE 802.5 (Token Ring) and IEEE 802.6 (FDDI) sends bytes over the wire with the *most* significant bit first, aka non-canonical.
## Voice VLAN Mechanisms
#### Voice VLAN Tagging
The VoIP phone is a **three port** switch:
1. The switch uses **CDP (Cisco Discovery Protocol)** to inform the phone of the [[#Voice VLAN]].
2. The phone tags its own traffic (Voice) and can set Cost of Service, which is QoS for Layer 2.
3. The phone may or may not tag frames from the PC.
![[Voice VLAN Tagging.png]]


| Traffic     | Tagging Function                                                          |
| ----------- | ------------------------------------------------------------------------- |
| Voice VLAN  | Tagged with an appropriate Layer 2 Class of Service (CoS) priority value. |
| Access VLAN | Can also be tagged with  a L2 CoS priority value.                         |
| Access VLAN | Can't be tagged; no priority value.                                       |
#### Data and Voice VLANs
An access port may only be assigned to **one** data VLAN. 

That being said, it may *also* be assigned to one [[#Voice VLAN]] for when a phone and an end device are off of the **same switchport**, like the [[Data and Voice VLANs.png|image]] below.

![[Data and Voice VLANs.png|400]]

To do so, these commands need to be executed in **interface config** mode:

| Commands                  | Description                                                                                                   |
| ------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `mls qos trust cos`       | Enables Quality of Service (QoS), and the switch will trust the Class of Service (CoS) marking in the packet. |
| switchport voice vlan 150 |                                                                                                               |
After enabling QoS functionality, the switch by default ==doesn't trust== the CoS markings, which you can display using the `show mls qos interface {interface}` command. 

(In case you've forgotten, CoS is a 3 bit field within [[#802.1Q]].)

That's why we add `trust cos` to the command, which ensures the interface trusts the **CoS** value of all frames entering the interface, as well as overwrite the **DSCP** value of the packet according to the CoS-to-DSCP map.

See [[T3 VLAN Configuration#Data and Voice VLAN]] for precise configuration steps.

>[!info] Differentiated Service Code Point (DSCP)
>6 bit field in the **IP Header** (therefore layer 3) that gives network different priorities for Quality of Service (QoS).
>
>To simplify, DSCP and QoS are for Layer 3 priority, whereas CoS and User Priority are for Layer 2 priority.
#### Voice VLAN Verification
The `show interfaces fa0/18 switchport` command can show us both the data and voice VLANs assigned to the interface.

![[Voice VLAN Verification.png|500]]
## VLAN Configuration
### VLAN Ranges on Catalyst Switches
Catalyst switches **2960** and **3650** support up to 4095 VLANs, as implied by the VLAN identifier having 12 bits.

| Normal Range (1-1005)                                          | Extended Range (1006-4095)     |
| -------------------------------------------------------------- | ------------------------------ |
| used in small, medium businesses                               | used by **service providers**  |
| 1002-1005 are reserved for **legacy VLANs**                    | are in running-config          |
| 1, 1002-1005 are auto-created and cannot be deleted            | supports *fewer* VLAN features |
| stored in the *vlan.dat* file in flash                         |                                |
| **VTP (VLAN Trunk Protocol)** can synchronise between switches | requires VTP configuration     |
### VLAN Creation Commands
We can execute these commands in global config mode.

| Command            | Description                                 |
| ------------------ | ------------------------------------------- |
| `vlan {vlan_id}`   | Create a VLAN with a valid ID number.       |
| `name {vlan_name}` | Specify a unique name to identify the VLAN. |
>[!Question] What if I leave my VLAN a nameless orphan?
>Cisco IOS is not so cruel and gives it a default name of vlan and the four digits of the VLAN, so for VLAN 20 it'd be `vlan0020`.
### VLAn Port Assignment Commands
Before entering these commands, enter interface config mode using:
```
config t
interface {interface_id}
```

| Command                            | Description                                             |
| ---------------------------------- | ------------------------------------------------------- |
| `switchport mode access`           | `sw mo acc` for short.<br>Sets the port to access mode. |
| `switchport access vlan {vlan_id}` | Assigns the port to a VLAN.                             |
#### Switchport Modes
These are the different options available when configuring how [[VLAN#Dynamic Trunking Protocol|DTP]] interacts with the interface.

By default on many switches, switch ports are configured as **dynamic auto** which *passively* waits for someone else to try to negotiate a trunk, which only happens if their ==neighbour is in trunk or desirable== mode; otherwise, it's a normal access port.

**Dynamic desirable** instead will *actively* use DTP to negotiate a trunk with any neighbouring links; if that fails then it just functions like a normal access port.

**Access Mode**, aka access port, will not trunk under any circumstances, and thus can only be assigned one [[#Data VLAN]].

**Trunk Mode** will always form a [[VLAN#VLAN Trunks|trunk]].

Setting a switch to static trunk or access will ensure that there are no *negotiation issues*. Hence, it's **best practice** to only set interfaces to trunk or access and turn off DTP. 

This table helps show different scenarios where interfaces of various modes send packets to each other:

| |Dynamic Auto|Dynamic desirable|trunk|access|
|---|---|---|---|---|
|Dynamic Auto|access|trunk|trunk|access|
|Dynamic desirable|trunk|trunk|trunk|access|
|trunk|trunk|trunk|trunk|limited connectivity|
|access|access|access|limited connectivity|access|

#### Change VLAN Port Membership
Re-entering `switchport access vlan {vlan_id}` command changes the assigned port.

You can also enter `no switchport mode access vlan`, which sets it back to the [[#Default VLAN]].
#### Delete VLANs

| Command                                            | Description                  |
| -------------------------------------------------- | ---------------------------- |
| `no vlan {vlan-id}`                                | Deletes the specified VLANs. |
| `delete flash:vlan.dat`<br>OR<br>`delete vlan.dat` | Deletes all VLANs.           |
>[!Warning] Before deleting a VLAN, reassign all member ports to a different VLAN.

>[!Tip] Restore Factory Default
> To restore to factory default — unplug all data cables, erase the startup-configuration and delete the vlan.dat file, then reload the device.
### Verify VLAN Information
Use the `show vlan` command. The complete syntax is:
```
show vlan [brief | id  {vlan_id} | name {name} [ifindex] |summary| ifindex]
```

| Command Options | Description                                                                                                 |
| --------------- | ----------------------------------------------------------------------------------------------------------- |
| `brief`         | (optional) Display VLAN names, status, and associated ports only, one VLAN per line.                        |
| `id {vlan_id}`  | (optional) Display info about specific VLANs based on id.<br>(1-4095)                                       |
| `name {name}`   | (optional) Display info about specific VLANs based on name.<br>(1-32 long ASCII string)                     |
| `summary`       | (optional) Display a summary of VLAN info, like its number of existing VLANs, VTP VLANs and extended VLANs. |
| `ifiindex`      | (optional) Displays the VLAN's ifindex number.                                                              |
>[!info] Interface Index (ifindex)
>Commonly used identifier associated with a logical/physical interface in SNMP-based networks.
## VLAN Trunks
### Defining VLAN Trunks
A trunk is a **point-to-point link** between two network devices carrying traffic that belongs to *multiple* VLANs.
- Layer 2
- allows more than one VLAN
- extends the VLAN across the entire network
- supports **all** VLANs by default
- Supports [[#802.1Q]] trunking
### Trunk Configuration Commands
We can configure trunks from the **interface config** mode.


| Commands                                    | Description                                               |
| ------------------------------------------- | --------------------------------------------------------- |
| `switchport mode trunk`                     | Sets the port to [[#Switchport Modes\|trunk mode]].       |
| `switchport trunk native vlan {vlan-id}`    | Sets the [[#Native VLAN]] to something other than VLAN 1. |
| `switchport trunk allowed vlan {vlan-list}` | Specify the lists of VLANs allowed on the trunk list.     |
### Verify Trunk Configuration
Use `show interface {interface} switchport` command. 
The output'll look like this:

![[show interface switchport.png|500]]
### Reset the Trunk to Default State
We reset to **default trunk settings** using:
```
no switchport trunk allowed vlan
no switchport trunk native vlan
```

In this default state:

- all VLANs are allowed to pass traffic
- Native VLAN is VLAN 1

Reset the trunk to [[#Switchport Modes|Access Mode]] using `switchport mode access`. It'll show something like this:

![[switchport mode access.png|500]]

Notice that administrative and operational modes are **static access**.
## Dynamic Trunking Protocol
- proprietary Cisco protocol
- **On** by default on Catalyst *2960* and *2950* switches.
- [[#Switchport Modes|Dynamic-auto]] by default on the *2960* and *2950* switches.
- ==Disabled== using the `switchport nonegotiate` command, completely preventing the interface from generating DTP frames.
  This is only used if the switch is in either **access** or **trunk** [[#Switchport Modes|mode]].[^1]
- Turned ==back on== by setting the interface to dynamic auto `switchport mode dynamic auto`. 

Remember that setting a switch to static trunk or access mode will prevent any negotiation issues precisely because they don't care about DTP.

>[!Question] How does disabling DTP affect a trunk?
>The trunk still functions as a [[VLAN#VLAN Trunks|trunk]], but disabling DTP means that it won't try to negotiate things on its own; it only does what you tell it to.
>
>Obviously this is more *taxing* to the network admin but is also more *secure*, warding against **VLAN hopping attack**, where the attacker attempts to bypass VLAN segmentation and reach traffic on another VLAN.
>
>This also reduces any issues caused by adding *non-cisco devices*, since DTP is a proprietary Cisco protocol.

### Verify DTP Mode
Verify using `show dtp interface {interface}` command.

![[show dtp interface command.png|500]]


[^1]: [GeekforGeeks Dynamic Trunking Protocol](https://www.geeksforgeeks.org/computer-networks/dynamic-trunking-protocol-dtp/)

[^2]: [Cisco Format Inter-Switch Link and IEEE 802.1Q Frame](https://www.cisco.com/c/en/us/support/docs/lan-switching/8021q/17056-741-4.html)

[^3]: 
