---
aliases:
  - DHCP
  - SLAAC
draft: false
tags:
  - networking
  - SRE
---
# DHCPv4
## DHCPv4 Operation
DHCP dynamically leases IP addresses and other network configurations. DHCPv4 and DHCPv6 assign IPv4 and IPv6 addresses respectively, the rest of this will focus on DHCPv4.

It functions on a **client/server** architecture: the clients leases the info from the server, which has a pool of addresses, until a certain period of time has passed or the client no longer needs it.

The lease mechanism ensures that clients who've powered off or moved ==avoid unnecessarily hoarding the address==, and expired leases can be reallocated.

- Administrators configure DHCP servers to set the leases to time out at different intervals, which be anywhere from 24 hours to a week or more.
- Clients must contact the DHCP server to extend the lease.
- Dedicated DHCP server is scalable and easy to manage.
- In a small branch or Small Office or Home Office (**SOHO**) location, a Cisco Router can be configured to provide DHCPv4 without a dedicated server.
### Steps to Obtain a Lease (DORA)
![[DHCPv4 Steps to Obtain a Lease.png|550]]

There are 4 steps, consisting of Discover, Offer, Request, Acknowledgement, meowmorise as DORA.

1. **DHCP Discover**
   Client uses a *broadcast* DHCPDISCOVER message with its own [[MAC Address]] to discover available DHCPv4 servers. 
   >[!Question] Why Broadcast?
   >Because the client has ==no valid IPv4 info== at bootup, it uses Layer 2 and Layer 3 broadcast addresses to communicate with the server.
   >The destination IP address is therefore `255.255.255.255`.
2. **DHCP Offer**
   When a DHCPv4 server receives a DHCPDISCOVER message, it reserves an available IPv4 address and creates an ARP entry consisting of the MAC address of the requesting client and the leased IPv4 address of the client.
   
   Then, it sends the binding DHCPOFFER message to the requesting client, as either *unicast* or *broadcast*.
   >[!Note] Multiple DHCPv4 Servers May Offer
   >As previously stated, the DHCPDISCOVER message is sent as broadcast, so multiple DHCPv4 servers can receive it and reply, resulting in many offers.
   
   >[!Important] DHCPOFFER Address
   >Remember that the client **doesn't have an IP address**, the whole point of this in the first place is to obtain one.
   >
   >The DHCPOFFER is therefore targeting the client's [[MAC Address]] when unicasting back (or it just sends a broadcast).
1. **DHCP Request**
   When the client receives DHCPOFFER, it *broadcasts* back a DHCPREQUEST message, used for both lease origination and renewal. It serves as a **binding acceptance notice** to the selected server for the parameters it's offered.
   >[!Question] Why is it Broadcast?
   >As previously mentioned, multiple servers can send offers, so the client broadcasts the request here as an **implicit denial** to those servers.
   >~~sending your ex a marriage invitation to turn down their offer to get back together lmao~~
2. **DHCP Acknowledgment**
   On receiving the DHCPREQUEST, the server may verify the request with an **ICMP ping** to that IPv4 address to ensure that it isn't being used already. It then creates a **new ARP entry** for the client lease, and replies by *broadcasting* or *unicasting* a DHCPACK message.
   
   Upon receiving the DHCPACK, the client logs the config info and may perform an **ARP lookup** for the assigned address. If there's no reply to the ARP, the client then knows for sure the address's valid and starts using it.
   >[!Info] DHCPACK Message
   >The DHCPACK message is a duplicate of the DHCPOFFER, except for a changei n the *message type* field.
### Steps to Renew a lease
![[DHCPv4 Steps to Renew a Lease.png]]

1. **DHCP Request**
   Before the lease expires, client sends a DHCPREQUEST message *unicast* directly to the DHCPv4 server that originally offered it. 
   
   If a DHCPACK isn't received within a specified amount of time, client *broadcasts* another DHCPREQUEST so that one of the other DHCPv4 servers can extend it instead.
   >[!Important]- Unicast instead of Broadcast
   >Note that for renewal, since the client only needs to ask the one DHCPv4 server, it uses Unicast as opposed to broadcast like in obtaining a lease.
2. **DHCP Acknowledgement**
   On receiving the DHCPREQUEST, the server verifies lease information by sending ack DHCPACK as either *broadcast* or *unicast*.
## Router as DHCPv4 Server
Once configured, a Cisco router can act as a DHCPv4 server that assigns and manages IPv4 addresses from specified address pools to DHCPv4 clients, which is great if we can't afford a dedicated server.
### 1. Exclude Ipv4 Addresses
The router will by default assign all IPv4 addresses in the pool.
Thus, we must exclude the static addresses assigned to **network devices** from the pool.
```
Router(config)# ip dhcp excluded-address {low-address} [high-address]
```
This command will exclude a range of addresses from the low-address to the high-address. The high address is optional, we can use this command multiple times if need be.

>[!Example] Excluded Addresses Example
>We should exclude addresses assigned to routers, servers, printers, and other devices that will be manually configured.
### 2. Define a DHCPv4 Pool Name
`ip dhcp pool {pool name}` command creates a pool with the specified name and puts the router in DHCPv4 configuration mode, as shown by the `(dhcp-config) #` prefix.
```
 Router(config)# ip dhcp pool pool-name    
 Router(dhcp-config)#
```
### 3. Configure the DHCPv4 Pool
`network` is necessary to define the **range** of available addresses.

`default-router` will assign the **default gateway**, which is typically the LAN interface of the router closest to the client devices. Only one gateway is required, but up to 8 can be configured for multiple gateways.

The other commands are optional. 

| Command                                                 | Description                            |
| ------------------------------------------------------- | -------------------------------------- |
| `network {network-number} [mask/prefix-length]`         | Define the address pool.               |
| `default-router {address} [address2... .address8]`      | Define the default router or gateway.  |
| `dns-server {address} [address2... .address8]`          | Define a DNS server.                   |
| `domain-name {domain}`                                  | Define the domain name.                |
| `lease {days [hours [minutes]] \| infinite}`            | Define the duration of the DHCP lease. |
| `netbios-name-server {address} [address2... .address8]` | Define the NetBIOS WINS server.        |

>[!Note]
>Microsoft recommends NOT deploying WINS, instead configure DNS for Windows name resolution and decommission WINS.
### Example Config
![[Router as DHCPv4 Server Example Config.png|500]]
```
R1(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.9
R1(config)# ip dhcp excluded-address 192.168.10.254
R1(config)# ip dhcp pool LAN-POOL-1
R1(dhcp-config)# network 192.168.10.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.10.1
R1(dhcp-config)# dns-server 192.168.11.5
R1(dhcp-config)# domain-name example.com
R1(dhcp-config)# end
R1#
```
### DHCPv4 Verification Commands

| Commands                              | Description                                                                    |
| ------------------------------------- | ------------------------------------------------------------------------------ |
| `show running-config \| section dhcp` | Displays the dhcpv4 commands cofigured on the router.                          |
| `show ip dhcp binding`                | Displays a list of all IPv4 to MAC address bindings provided by DHCPv4.        |
| `show ip dhcp server statistics`      | Displays count info regarding the number of DHCPv4 messages sent and received. |
| `ipconfig /all`                       | When issued on client device, displays the TCP/IP parameters.                  |
### DHCPv4 Verification Scenario
![[Router as DHCPv4 Server Verification Scenario.png|500]]
R1 is configured to provide DHCPv4, PC1 is powered off and therefore doesn't have an IP address.

**show running-config | section dhcp**
```
R1# show running-config | section dhcp
ip dhcp excluded-address 192.168.10.1 192.168.10.9
ip dhcp excluded-address 192.168.10.254
ip dhcp pool LAN-POOL-1
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.11.5
 domain-name example.com
```
**show ip dhcp binding**
```
R1# show ip dhcp binding
Bindings from all pools not associated with VRF:
IP address      Client-ID/              Lease expiration        Type       State      Interface
                Hardware address/
                User name
192.168.10.10   0100.5056.b3ed.d8       Sep 15 2019 8:42 AM    Automatic  Active     GigabitEthernet0/0/0
```
**show ip dhcp server statistics**
```
R1# show ip dhcp server statistics
Memory usage         19465
Address pools        1
Database agents      0
Automatic bindings   2
Manual bindings      0
Expired bindings     0
Malformed messages   0
Secure arp entries   0
Renew messages       0
Workspace timeouts   0
Static routes        0
Relay bindings       0
Relay bindings active        0
Relay bindings terminated    0
Relay bindings selecting     0
Message              Received
BOOTREQUEST          0
DHCPDISCOVER         4
DHCPREQUEST          2
DHCPDECLINE          0
DHCPRELEASE          0
DHCPINFORM           0
```
**ipconfig /all**
```
C:\Users\Student> ipconfig /all
Windows IP Configuration
   Host Name . . . . . . . . . . . . : ciscolab
   Primary Dns Suffix  . . . . . . . :
   Node Type . . . . . . . . . . . . : Hybrid
   IP Routing Enabled. . . . . . . . : No
   WINS Proxy Enabled. . . . . . . . : No
Ethernet adapter Ethernet0:
   Connection-specific DNS Suffix  . : example.com
   Description . . . . . . . . . . . : Realtek PCIe GBE Family Controller
   Physical Address. . . . . . . . . : 00-05-9A-3C-7A-00
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   IPv4 Address. . . . . . . . . . . : 192.168.10.10
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained  . . . . . . . . . : Saturday, September 14, 2019 8:42:22AM
   Lease Expires   . . . . . . . . . : Sunday, September 15, 2019 8:42:22AM
   Default Gateway . . . . . . . . . : 192.168.10.1
   DHCP Server . . . . . . . .. . .  : 192.168.10.1
   DNS Servers . . . . . . . .. . .  : 192.168.11.5
```
We can see that since PC1 is connected to the `192.168.10.0/24` network segment, it **automatically** received a:
- DNS suffix
- IPv4 address
- subnet mask
- default gateway
- DNS server address
### Disable DHCP
DHCPv4 service is enabled by default, but has no effect until parameters are configured.

| Command           | Description        |
| ----------------- | ------------------ |
| `no service dhcp` | Disables DHCPv4.   |
| `service dhcp`    | Re-enables DHCPv4. |
>[!Error]+ Duplicate IP Address
>Clearing the DHCP bindings or stopping & restarting DHCP services may result in duplicate IP addresses being temporarily assigned on the network.
## DHCPv4 Relay
In a more complex network, the enterprise server is usually located centrally, providing DHCP, DNS, TFTP and FTP services for the network. 

However, the network clients are typically **NOT on the sasme subnet** as those servers. This is a problem since clients use broadcasts to locate servers, but broadcasts don't go past the subnet. 

We can solve this problem by configuring routers to relay DHCPv4 broadcasts to the DHCPv4 Server, using the config-if command `ip helper-address {address}`, where the address is the DHCPv4 server's ip address.
>[!Question] Won't having a server on all of the subnets solve the issue?
>Yes, but it'd also increase administrative overhead and costs (servers aren't cheap).
### DHCPv4 Relay Troubleshooting Commands
![[DHCPv4 Relay.png|600]]

In the [[DHCPv4 Relay.png|figure]], PC1 is trying to find hot DHCPv4 servers near it, but the router is cockblocking because it can't forward broadcasts between networks.

**ipconfig /release**
PC1 is a Windows computer, the command releases all current IPv4 addressing information, so no address is shown.
```
C:\Users\Student> ipconfig /release
Windows IP Configuration
Ethernet adapter Ethernet0:
   Connection-specific DNS Suffix  . :
   Default Gateway . . . . . . . . . . . . . :                              
```
**ipconfig / renew**
This command renews the IPv4 addressing info, causing PC1 to send a DHCPDISCOVER message. Output shows that PC1 can't locate a DHCPv4 server.
```
C:\Users\Student> ipconfig /renew
Windows IP Configuration
An error occurred while renewing interface Ethernet0 : unable to connect to your DHCP server. Request has timed out.
```
**ip helper-address**
We can configure interface g0/0/0, which receives broadcasts from PC1, to relay the broadcast to the DHCPv4 server at `192.168.11.6`.
```
R1(config)# interface g0/0/0
R1(config-if)# ip helper-address 192.168.11.6
R1(config-if)# end
R1#
```
**show ip interface**
Verifies that the helper address is active.
```
R1# show ip interface g0/0/0
GigabitEthernet0/0/0 is up, line protocol is up
  Internet address is 192.168.10.1/24
  Broadcast address is 255.255.255.255
  Address determined by setup command
  MTU is 1500 bytes
  Helper address is 192.168.11.6
(output omitted)
```
**ipconfig /all**
Proves that PC1 can now obtain an IPv4 address from the server.
```
C:\Users\Student> ipconfig /all
Windows IP Configuration
  
Ethernet adapter Ethernet0:
   Connection-specific DNS Suffix  . : example.com
   IPv4 Address. . . . . . . . . . . : 192.168.10.10
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.10.1
```
### Other Services Broadcasts Relay
By default, the `ip helper-address` is also configured to relay these 8 UDP services:
- Port 37: Time
- Port 49: TACACS
- Port 53: DNS
- Port 67: DHCP/BOOTP server
- Port 68: DHCP/BOOTP client
- Port 69: TFTP
- Port 137: NetBIOS name service
- Port 138: NetBIOS datagram service
## Router as DHCPv4 Client
The router is set up as a DHCPv4 client in 2 circumstances:
1. You have access to DHCPv4 through an **internet Service Provider (ISP)**.
2. The router is in a small office or home office (**SOHO**) or branch site.

The method used varies based on the ISP, but at its simplest, the Ethernet interface is used to connect to a cable or DSL modem, which we configure as a DHCP client using `ip address dhcp`.

| Command           | Description                                         |
| ----------------- | --------------------------------------------------- |
| `ip address dhcp` | Configures the Ethernet interface as a DHCP client. |
### Configuration Example
![[Router as DHCPv4 Client.png]]

In the figure, assume that an ISP has been configured to provide select customers with IP addresses from the `209.165.201.0/27` network range after the G0/0/1 interface is configured with the **ip address dhcp** command.

```
SOHO(config)# interface G0/0/1
SOHO(config-if)# ip address dhcp
SOHO(config-if)# no shutdown

Sep 12 10:01:25.773: %DHCP-6-ADDRESS_ASSIGN: Interface GigabitEthernet0/0/1 assigned DHCP address 209.165.201.12, mask 255.255.255.224, hostname SOHO
```
Verify with `show ip interface` command.
```
SOHO# show ip interface g0/0/1
GigabitEthernet0/0/1 is up, line protocol is up
	Internet address is 209.165.201.12/27
	Broadcast address is 255.255.255.255
	Address determined by DHCP
(output omitted)
```
### Home Router as DHCPv4 Client
Home routers are typically already set up to automatically receive IPv4 addressing info from the ISP, for ease of use.

![[Home Router as a DHCPv4 Client.png]]

The figure shows the default WAN setup page for a Packet Tracer wireless router, you can see that the network connection is set to **Automatic Configuration - DHCP**.
# SLAAC and DHCPv6
## IPv6 Host Configuration
Before anything else, we must first look at **global unicast addresses (GUAs)** and **link-local addresses (LLAs)**.
### IPv6 GUA

| Command                                | Description                                              |
| -------------------------------------- | -------------------------------------------------------- |
| `ipv6 address {address/prefix-length}` | Manually configure an IPv6 Global Unicast Address (GUA). |

![[IPv6 GUA Address Configuration.png|400]]

Since manually entering an IPv6 GUA is time-consuming and error-prone, an IPv6-enabled router by default ==advertises its IPv6 information==, allowing the host to dynamically acquire its IPv6 configuration, hence the "obtain an IPv6 address automatically" option.
### IPv6 Host Link-Local ADdress
The IPv6 link-local address is ==automatically generated== by the host when it boots and the Ethernet interface is active, as shown in the [[IPv6 Host Link-Local Address.png|figure]] below.

![[IPv6 Host Link-Local Address.png]]

Notice that the interface doesn't have an IPv6 GUA. This is because:
1. the network segment **doesn't have a router**  to provide network configuration instructions.
2. The host hasn't been configured with a **static IPv6 address**.

>[!Note] Zone ID/Scope ID
>Host Operating Systems sometimes show the a link-local address appended with a "%" and a number. This is the Zone ID/Scope ID, used by the OS to associates the LLA with a specific interface.
## IPv6 GUA Assignment
Dynamic IPv6 GUA assignment can happen via **3 methods**, which can be divided into either stateless or stateful services.

![[IPv6 GUA Assignment Chart.png]]

**Stateless** means that there's no server maintaining the network address information to know which IPv6 addresses are being used and which aren't.

**Stateful** is therefore the opposite, in which a DHCPv6 Server is required to manage the assignments.

Regardless of the method, the router suggests IPv6 configurations to the host through **ICMPv6 Router Advertisement (RA)** messages, sent every 200 seconds. A host can also send a **Router Solicitation (RS)** message requesting an IPv6-enabled router to send the host an RA.

>[!Note] The Router Suggests, not Commands
>Although the host operating system follows the suggestions of the RA, the host ultimately can choose to override the decision.
### RA Message Flags
The decision of how a client obtains an IPv6 GUA depends on the settings within the RA message, which has 3 flags:

| Flags                                     | Meaning                                                        |
| ----------------------------------------- | -------------------------------------------------------------- |
| A flag<br>(Address Autoconfiguration)     | Use SLAAC to create an IPv6 GUA.                               |
| O flag<br>(Other Configuration)           | Other information is available from a stateless DHCPv6 server. |
| M flag<br>(Managed Address Configuration) | Use a stateful DHCPv6 server to obtain an IPv6 GUA.            |

![[RA Message Flags.png|500]]

The flag combos for the 3 modes are:

| DHCPv6 Modes     | A   | O   | M   |
| ---------------- | --- | --- | --- |
| SLAAC Only       | 1   | 0   | 0   |
| Stateless DHCPv6 | 1   | 1   | 0   |
| Stateful DHCPv6  | 0   | 0   | 1   |

>[!Info] RA Flag Default
>Since the router defaults to SLAAC only, the A flag is 1 by default, the O and M flags are 0 by default.

The commands for changing the flags are:


| Commands                               | Description                 |
| -------------------------------------- | --------------------------- |
| `ipv6 nd prefix default no-autoconfig` | Changes A flag from 0 to 1. |
| `ipv6 nd other-config-flag`            | Changes O flag from 0 to 1. |
| `ipv6 nd managed-config-flag`          | Changes M flag from 0 to 1. |
These commands can be **reversed** by adding `no` to the front.
## Stateless Address Autoconfiguration (SLAAC)
SLAAC allows hosts to create their own unique IPv6 GUA ==without a DHCPv6 server==. It can deployed as either SLAAC only or SLAAC with DHCPv6.
### Enabling SLAAC
![[Enabling SLAAC.png|500]]


| Commands                          | Description                                                                |
| --------------------------------- | -------------------------------------------------------------------------- |
| `show ipv6 interface {interface}` | Displays IPv6 addressing information.                                      |
| `ipv6 unicast routing`            | Adds the router to the IPv6 all-routers group, which enables Ipv6 routing. |


1. **Verify IPv6 Addresses**
   We use the command `show ipv6 interface`.
   
   ![[SLAAC show ipv6 interface.png|400]]
   
   As highlighted, R1 has these addresses:
	- *Link-local address* - fe80::1
	- *GUA and subnet* - 2001:db8:acad:1::1 and 2001:db8:acad:1::/64
	- *IPv6 all-nodes group* - ff02::1 
2. **Enable IPv6 Routing**
   Although the router interface has an IPv6 config, it still hasn't been enabled to send RAs to hosts using SLAAC. 
   
   We can enable that using global config command `ipv6 unicast-routing`, which adds the router to the IPv6 all-routers group.
   
   ![[SLAAC ipv6 unicast-routing.png|300]]
3. **Verify SLAAC is Enabled**
   The IPv6 all-routers group responds to the Ipv6 multicast address `ff02::2`. We can use the command `show ipv6 interface | section to verify SLAAC by checking for that address.
   
   ![[SLAAC verify enabled.png|300]]
   
   An IPv6-enabled Cisco router sends RA messages to the IPv6 all-nodes multicast address ff02::1 every 200 seconds.
### SLAAC Only Method
![[SLAAC Only Method.png|400]]

- SLAAC only is enabled by default on `ipv6 unicast routing` command.
- RA Message includes the:
	- prefix & prefix-length
	- DNS server
	- MTU
	- default gateway information
- [[#RA Message Flags]]:
	- A flag: 1
	  Suggests the client creates its own IPv6 GUA using the advertised prefix,  as detailed in [[#Host Process to Generate an Interface ID|a future section]].
	- O flag & M flag: 0
	  Instructs the client to use **only the RA message's info**, ignore DHCPv6 servers.

![[SLAAC Only ipconfig.png]]

PC1 performs SLAAC only. The default gateway address is the source IPv6 address of the RA message, which is the **Router's LLA**.
>[!Info] Default Gateway
>The default Gateway can only be obtained from the RA message, a DHCPv6 server can't provide that information.
### ICMPv6 RS Messages
A router routinely sends out an RA message every 200 seconds, but it'll also send one if it receives a **Router Solicitation (RS)** messsage.

When a client is configured to obtain its addressing info automatically, it sends an RS to the IPv6 all-routers multicast address of `ff02::2` so it can immediately get an RA message.

![[ICMPv6 RS Message.png]]
### Host Process to Generate an Interface ID
In SLAAC, the host acquires the 64-bit IPv6 subnet information from the router RA, then generates the remainder 64-bit **interface identifier (ID)** using 1 of 2 methods:
1. **Randomly Generated**
   The client's operating system randomly generates the interface ID. This method's used by Windows 10 hosts.
2. **Extended Unique Identifier Method (EUI-64)**
   The host creates an interface ID using its **48-bit MAC address**. 
   
   The host inserts the hex value of fffe in the middle of the address, AND flips the seventh bit of the interface ID, which changes the value of the 2nd hexadecimal digit of the interface ID.

>[!Warning] EUI-64 Privacy Concern
>Many OSs default to Randomly Generated over EUI-64 because 

>[!Note] 
>Windows, Linux, and MAC OS allows the user to choose which method to use.
### Duplicate Address Detection (DAD)
SLAAC doesn't keep track of the IPv6 addresses the way a server does, yet it must ensure that the address is *unique* on the network, so there's DAD.

DAD is implemented using **ICMPv6**. The host sends an ICMPv6 **Neighbour Solicitation (NS)** message with a specially constructed multicast address, called a solicited-node multicast address. This address duplicates the last 24 bits of the host's IPv6 address.

If no other device responds with a NA message, then the address is virtually guaranteed to be unique. Otherwise, the OS goes back to the drawing board and [[#Host Process to Generate an Interface ID|generates a new address]].

>[!Note] DAD is not Mandatory
>DAD is not mandatory because a 64-bit interface provides **18 quintillion possibilities**, so the odds of getting a duplicate address are low (but never zero!).
>
>THe Internet Engineering Task Force recommends that DAD is used on all IPv6 addresses regardless if the method is SLAAC only or not.

## DHCPv6
DHCPv6 utilises a ==🟣DHCPv6 server==. It can be either stateless or stateful. Stateless DHCPv6 uses parts of [[Dynamic Host Configuration Protocol#Stateless Address Autoconfiguration (SLAAC)|SLAAC]] to ensure all necessary info is sent to the host, while stateful does not.

- Defined in **RFC 3315**.
- The host begins the DHCPv6 client/server communications after receiving the RA message which indicates DHCPv6.
- *Server to client* DHCPv6 messages: UDP destination port **546**.
- *Client to server* DHCPv6 messages: UDP destination port **547**.

>[!Info] DHCPv4 and DHCPv6
>While they both provide a very similar service, the way they work are completely independent.

### DHCPv6 Operation Steps (SAIR)
![[DHCPv6 Operation Steps.png|500]]

1. **The host sends an RS message.**
   PC1 sends it to all IPv6-enabled routers on the network.
2. **The router responds with an RA message.**
   R1 responds with an RA that indicates the host should go talk to the DHCPv6 server.
3. **The host sends a DHCPv6 SOLICIT message.**
   PC1, now a DHCPv6 client, sends a DHCPv6 SOLICIT message to the reserved IPv6 multicast all-DHCPv6-servers address of `ff02::1:2`. This address has **link-local scope**, meaning routers don't forward the message to other networks.
4. **The DHCPv6 server responds with an ADVERTISE message.**
   One or more DHCPv6 servers respond with a DHCPv6 ADVERTISE message, informing PC1 that the server's available ~~and ready to mingle~~.
5. **The host responds to the DHCPv6 server.**
   PC1's response depends on if it's a stateful or stateless client.
	- **Stateless**
	   PC1 generates an IPv6 address using the RA message's prefix and self-generated interface ID (like in [[#Stateless Address Autoconfiguration (SLAAC)|SLAAC]]).
	   
	   Then, it sends a INFORMATION-REQUEST message to the server for additional configuration parameters (like DNS server address).
	- **Stateful**
	  The client sends a REQUEST message to the server to obtain all IPv6 configuration parameters.
6. **The DHCPv6 server sends a REPLY message.**
   Server sends back a REPLY *unicast* message to PC1, the content varies depending on if it's responding to a INFORMATION-REQUEST or REQUEST.

>[!Note] Default Gateway Address
>The client always uses the source IPv6 Link-local address of the RA message's router as its default gateway, provided by the RA message.
>
>A DHCPv6 server never provides that information.
### Stateless DHCPv6
- Stateless DHCPv6 server provides **configuration parameters**, not IPv6 addresses.
- The information sent is ==identical all devices==, such as the IPv6 address of a DNS server.
- "Stateless" because the server doesn't maintain any client state information (a list of available and allocated IPv6 addresses).

![[Stateless DHCPv6.png|500]]
#### Enable Stateless DHCPv6 on an Interface
We enable stateless DHCPv6 by changing the [[#RA Message Flags]] with the command `ipv6 nd other-config-flag`, which sets the O flag to 1 (A flag is already 1 by default).

![[Enable Stateless DHCPv6 on an Interface.png]]

The highlighted portions confirm that the RA will tell the host to use stateless autoconfigure (A flag = 1) and contact a DHCPv6 server to obtain more config info (O flag = 1).
### Stateful DHCPv6
Stateful is the most similar to [[#DHCPv4]]. The RA tells the client to obtain ==🟣all addressing information== from a stateful DHCPv6 Server (other than default gateway).
- The DHCPv6 server maintains IPv6 state information.
- The A flag and O flag are 0, M flag is 1.

![[Stateful DHCPv6.png|500]]

>[!Warning] Manually set A flag = 0
>If A=1 and M=1, some operating systems like Windows creates an IPv6 address using SLAAC then gets a whole ass different address from the stateful DHCP server.
>
>For that reason, it's recommended to manually set the A flag to 0 when doing stateful.

#### Enable Stateful DHCPv6 on an Interface

| Command                                | Description                                         |
| -------------------------------------- | --------------------------------------------------- |
| `ipv6 nd managed-config-flag`          | Enables stateful DHCPv6 by setting the M flag to 0. |
| `ipv6 nd prefix default no-autoconfig` | Disables SLAAC by setting the A flag to 0.          |


![[Enable Stateful DHCPv6 on an Interface.png]]

Highlighted part confirms the RA will tell the host to get an address from DHCPv6 server.
## DHCPv6 Server Configuration
We can configure a router to act as a stateless DHCPv6 server or client, or as a stateful DHCPv6 server or client.
### Stateless DHCPv6 Server
![[DHCPv6 Server Configuration.png|500]]

In this example, R1 provides *both* SLAAC services for the host IPv6 configuration as well as DHCPv6 services. There are 5 steps:

1. **Enable IPv6 Routing.**
   `ipv6 unicast-routing` does the job.
2. **Define a DHCPv6 pool name.**
   `ipv6 dhcp pool {pool-name}` creates the DHCPv6 pool. 
   >[!TIp] Uppercase the Pool Name
   >The pool name doesn't have to be uppercase, but that does help make it easier to see in a configuration.
3. **Configure the DHCPv6 pool.**
   Provide additional DHCP info like DNS server address and domain name.
4. **Bind the DHCPv6 pool to an interface.**
   The DHCPv6 pool has to be bound to the interface using `ipv6 dhcp server`. The router responds to stateless DHCPv6 requests on this interface using the information from the pool.
   
   The [[#RA Message Flags|O flag]] needs to be manually changed from 0 to 1 using `ipv6 nd other-config-flag`. The A flag is already 1 by default.
1. **Verify that the hosts have received IPv6 addressing info.**
   Use `ipconfig /all` command to verify. Notice in the [[DHCPv6 Server Configuration ipconfig.png|output]] that PC1 created the GUA using the `2001:db8:acad:1::/64` prefix.
   
   Also, the default gateway is the IPv6 link-local address of R1, confirming that PC1 derived its IPv6 configuration from the RA message of R1.
   
   The highlighted parts confirm that PC1 learnt the domain name and DNS server address info from the stateless DHCPv6 server (which is R1).

``` 
R1(config)# ipv6 unicast-routing
R1(config)#ipv6 dhcp pool IPV6-STATELESS
R1(config-dhcpv6)# dns-server 2001:db8:acad:1::254
R1(config-dhcpv6)# exit
R1(config)# interface GigabitEthernet0/0/1
R1(config-if)# description Link to LAN
R1(config-if)# ipv6 address fe80::1 link-local
R1(config-if)# ipv6 addresss 2001:db8:acad:1::1/64
R1(config-if)# ipv6 nd other-config-flag
R1(config-if)# ipv6 dhcp server IPV6-STATELESS
R1(config-if)# no shutdown
R1(config-if)# end
R1#
```

![[DHCPv6 Server Configuration ipconfig.png|500]]
### Stateless DHCPv6 Client
![[Stateless DHCPv6 Client.png|500]]

1. **Enable IPv6 Routing.**
   Use `ipv6 unicast-routing`.
2. **Configure the client router to create an LLA.**
   Client router must have an LLA. Recall that an LLA is automatically created once a GUA is configured. However, it can also be created ==🟣without GUA== using `ipv6 enable` command. Cisco IOS uses EUI-64 for it.
3. **Configure the client router to use SLAAC.**
   Use `ipv6 address autoconfig`.
``` 
R3(config)# ipv6 unicast-routing
R3(config)# interface g0/0/1
R3(config-if)# ipv6 enable
R3(config-if)# ipv6 address autoconfig
R3(config-if)# end
R3# 
```

4. **Verify that the client router is assigned a GUA.** 
   Use `show ipv6 interface brief`. The highlighted parts confirm that  the G0/0/1 interface on R3 was assigned a valid GUA.
   
   ![[Stateless DHCPv6 Client show ipv6 interface brief.png|300]]
5. **Verify that the client router received other necessary DHCPv6 information.**
   `show ipv6 dhcp interface` confirms that the DNS and domain name were also learnt by R3.
   
   ![[Stateless DHCPv6 Client show ipv6 dhcp interface.png|300]]


| Commands                                | Description                                                                       |
| --------------------------------------- | --------------------------------------------------------------------------------- |
| `ipv6 enable`                           | Creates an LLA without the need of a GUA.                                         |
| `ipv6 address autoconfig`               | Configures the router to use SLAAC.                                               |
| `show ipv6 dhcp interface {interface}`  | Displays the DHCP details of the interface, including DNS server and domain name. |
| `show ipv6 interface brief {interface}` | Displays the IPv6 settings and operational status for that interface.             |
### Stateful DHCPv6 Server
Configuring a stateful server is pretty similar to stateless, with the main difference being that the server also include the IPv6 addressing info, similar to [[#DHCPv4]].

![[Stateful DHCPv6 Server.png|500]]

1. **Enable IPv6 Routing.**
   Use `ipv6 unicast-routing`.
2. **Define a DHCPv6 pool name.**
   Use `ipv6 dhcp pool`.
3. **Configure the DHCPv6 pool.**
   We configure R1 to provide IPv6 addressing via `address prefix`.
   Then, like stateless, we throw in `dns-server` and `domain-name` to provide the DNS server address and the domain name.
4. **Bind the DHCPv6 pool to an interface.**
   Bind using `ipv6 dhcp server {pool-name}`. But first, manually change the flags:
	- M from 0 to 1 using `ipv6 nd managed-config-flag`.
	- A from 1 to 0 using `ipv6 nd prefix default no-autoconfig`.
```
R1(config)# ipv6 unicast-routing

R1(config)# ipv6 dhcp pool IPV6-STATEFUL

R1(config-dhcpv6)# address prefix 2001:db8:acad:1::/64
R1(config-dhcpv6)# dns-server 2001:4860:4860::8888
R1(config-dhcpv6)# domain name example.com
R1(config-dhcpv6)# exit

R1(config)# interface GigabitEthernet0/0/1
R1(config-if)# description Link to LAN
R1(config-if)# ipv6 address fe80::1 link-local
R1(config-if)# ipv6 address 2001:db8:acad:1::1/64
R1(config-if)# ipv6 nd managed-config-flag
R1(config-if)# ipv6 nd prefix default no-autoconfig
R1(config-if)# ipv6 dhcp server IPV6-STATEFUL
R1(config-if)# no shut
R1(config-if)# end
R1#
```

5. **Verify the hosts have received IPv6 addressing info.**
   Use command `ipconfig /all` to display the settings on PC1. The highlighted output confirms that PC1 received its GUA from a stateful server.
   
   ![[Stateful DHCPv6 Server ipconfig all.png]]
### Stateful DHCPv6 Client
![[Stateful DHCPv6 Client.png]]

1. **Enable IPv6 Routing.**
   Use `ipv6 unicast-routing`.
2. **Configure the client router to create an LLA.**
   We use `ipv6 enable` on the interface to create an IPv6 LLA without a GUA.
3. **Configure the client router to use DHCPv6.**
   `ipv6 address dhcp` configures R3 to solicit its IPv6 addressing info from a DHCPv6 server.
   ``` 
   R3(config)# ipv6 unicast-routing
   R3(config)# interface g0/0/1
   R3(config-if)# ipv6 enable
   R3(config-if)# ipv6 address dhcp
   R3(config-if)# end
   R3# 
   ```
   
4. **Verify that the client router is assigned a GUA.**
   Use `show ipv6 interface brief` on R3 to verify. 
   
   ![[Stateful DHCPv6 Client show ipv6 interface brief.png|250]]
   
5. **Verify that the client router received other necessary DHCPv6 info.**
   Use `show ipv6 dhcp interface` to confirm the DNS server address and domain name were correctly learnt on R3.
   
   ![[Stateful DHCPv6 Client show ipv6 dhcp interface.png|350]]


| Command             | Description                                                                     |
| ------------------- | ------------------------------------------------------------------------------- |
| `ipv6 address dhcp` | Configures the router to solicit its IPv6 addressing info from a DHCPv6 server. |

### DHCPv6 Server Verification Commands

| Command                  | Description                                                                                                                                                                                                                                    |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `show ipv6 dhcp pool`    | Verifies the name of the DHCPv6 pool and its parameters, as well as number of active clients.                                                                                                                                                  |
| `show ipv6 dhcp binding` | Displays the IPv6 *link-local address (LLA)* and *global unicast address (GUA)* of the client that were assigned by the server.<br><br>This information is maintained by a [[#Stateful DHCPv6]] server, stateless wouldn't maintain this info. |

In this example, the command shows the *IPv6-STATEFUL* pool currently has 2 clients, which reflects PC1 and R3 receiving their IPv6 GUAs from this server.

![[show ipv6 dhcp pool.png|604]]

Here, we see the current stateful binding on R1. The first client in the output is PC1 and the second client is R3.
![[show ipv6 dhcp binding.png|400]]
### DHCPv6 Relay
If the DHCPv6 server is on a **different network** than the client, then we need to configure the IPv6-enabled router as a DHCPv6 relay agent, similar to the [[#DHCPv4 Relay]].

![[DHCPv6 Relay.png]]

In this scenario, once R1 is configured as a relay agent, the client, PC1, can reach the server, R3.

| Command                                                                        | Description                                                                                                                                                                                                                                |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ipv6 dhcp relay destination {ipv6-address} [interface-type interface-number]` | Specifies the DHCPv6 server address and egress interface to reach the server. The egress interface is only required if the next-hop address is an LLA.<br><br>This command must be configured on the interface *facing* the DHCPv6 client. |
``` 
R1 (config)# interface gigabitethernet 0/0/1
R1 (config-if)# ipv6 dhcp relay destination 2001:db8:acad:1::2 G0/0/0
R1 (config-if) exit
R1 (config)# 
```

We can then verify on the router using `show ipv6 dhcp interface` and `show ipv6 dhcp binding`, as well as `ipconfig /all` on the Windows host to ensure they received it.

![[DHCPv6 Relay show ipv6 dhcp interface.png|302]]

Notice that a client LLA has been assigned an IPv6 GUA, we can assume that's PC1.

![[DHCPv6 relay show ipv6 dhcp binding.png|397]]

Our assumption is confirmed if we use `ipconfig /all` on PC1.

![[DHCPv6 Relay ipconfig all.png|484]]
