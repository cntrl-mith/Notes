---
aliases:
  - 
draft: false
tags:
  - networking
  - tutorial
---

## Configure Layer 3 Switching
### 1. Created Routed Port
We'll configure *G0/2* port on the MLS switch as a **routed port**, by turning off switchport and giving it an IPv4 and IPv6 address.
``` 
en
config t
int g0/2
no switchport
ip add 209.165.200.225 
ipv6 add 2001:db8:acad:a::1/64
```
### 2. Verify Routed Port
Now, we'll verify that the routed port works by **pinging another Layer 3 address**, which in this case is the Cloud.
``` 
^Z (press control + z)
ping 209.165.200.226
```
Your 1st attempt will probably have a 50% success rate, but your 2nd and future ones should get 100%.
## Configure Inter-VLAN Routing
### 3. Create VLANs
First, add the VLANs to the *MLS* according to the table:
(case sensitive so ensure names are typed exactly)

| VLAN Number | VLAN Name |
| ----------- | --------- |
| 10          | Staff     |
| 20          | Student   |
| 30          | Family    |
```
conf t

vlan 10
name Staff
vlan 20
name Student
vlan 30
name Family
```
### 4. Configure SVI on MLS
Next, we'll configure & activate the SVIs for VLANs 10,20,30 and 99 according to the addressing table. Remember to enable Iv4 & IPv6 routing.

| Device | Interface | IP Address / Prefix    |
| ------ | --------- | ---------------------- |
| MLS    | VLAN 10   | 192.168.10.254 /24     |
|        |           | 2001:db8:acad:10::1/64 |
|        | VLAN 20   | 192.168.20.254 /24     |
|        |           | 2001:db8:acad:20::1/64 |
|        | VLAN 30   | 192.168.30.254/24      |
|        |           | 2001:db8:acad:30::1/64 |
|        | VLAN 99   | 192.168.99.254/24      |
|        | G0/2      | 209.165.200.225        |
|        |           | 2001:db8:acad:a::1/64  |
| PC0    | NIC       | 192.168.10.1           |
| PC1    | NIC       | 192.168.20.1           |
| PC2    | NIC       | 192.168.30.1           |
| PC3    | NIC       | 192.168.10.2/24        |
| PC3    |           | 2001:db8:acad:10::2/64 |
| PC4    | NIC       | 192.168.20.2/24        |
| PC4    |           | 2001:db8:acad:20::2/64 |
| PC5    | NIC       | 192.168.30.2           |
| PC5    |           | 2001:db8:acad:30::2/64 |
| S1     | VLAN 99   | 192.168.99.1           |
| S2     | VLAN 99   | 192.168.99.2           |
| S3     | VLAN 99   | 192.168.99.3           |
``` 
conf t

int vlan 10
ip add 192.168.10.254 255.255.255.0
ipv6 add 2001:db8:acad:10::1/64
no shutdown

int vlan 20
ip add 192.168.20.254 255.255.255.0
ipv6 add 2001:db8:acad:20::1/64
no shutdown

int vlan 30
ip add 192.168.30.254 255.255.255.0
ipv6 add 2001:db8:acad:30::1/64
no shutdown

int vlan 99
ip add 192.168.99.254 255.255.255.0
no shutdown
```
## Configure Trunking
### 5. COnfigure Trunking on MLS
Go to *MLS*, and we'll change `g0/1` to be a static trunk with vlan 99 as its native vlan. Then, we'll encapsulate the link with the dot1q protocol.
```
conf t
int g0/1
switchport mode trunk
switchport trunk native vlan 99
switchport trunk encapsulation dot1q
```
### 6. Configure Trunking on S1
Now, do the same for *S1* (without the encapsulation).
``` 
en
conf t
int g0/1
switchport mode trunk
switchport trunk native vlan 99
copy run start
```
## Enable Routing
### 7. Enable Ipv4 and IPv6 Routing
If you used the `show ip route` commands, there won't be any active routes, since routing still **isn't enabled**. 

Let's fix that, go to *MLS*.

``` 
en
conf t
ip routing
ipv6 unicast-routing

copy run start
```
### 8. Verify IPv4 Routing
On *MLS*, use the `show ip route` command. You should see:
![[T5 Verify IPv4 Routing.png]]

We can also verify **end-to-end connectivity** through pings:
- PC0 ping PC3 or MLS verifies VLAN 10.
- PC1 ping PC4 or MLS verifies VLAN 20.
- PC2 ping PC5 or MLS verifies VLAN 30.
- S1 pinging S2, S3, or MLS verifies VLAN 99.
- Ping devices outside the sender's VLAN to verify inter-VLAN routing, like PC0 to PC1.
- From any device, ping the Cloud (209.165.200.226).
### 9. Verify IPv6 Routing
On *MLS*, use the `show ipv6 route` command. You should see:
![[T5 Verify IPv6 Routing.png]]

PC3, PC4, and PC5 all have IPv6 addresses.
We can also verify **end-to-end connectivity** through pings:
- PC3 ping MLS verifies VLAN 10.
- PC4 ping MLS verifies VLAN 20.
- PC5 ping mLS verifies VLAN 30.
- Pinging between PC3, PC4, and PC5 verifies inter-VLAN routing.
- From PC3, ping the address inside Cloud, 2001:db8:acad:a::2.