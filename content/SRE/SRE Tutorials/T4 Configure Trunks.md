---
aliases:
- 
draft: false
tags:
- networking
- tutorial
---
## Verify Connectivity Loss
This is essentially a continuation of [[T3 VLAN Configuration]]. Click on *S1* and type:

```
en
show vlan
```
You'll see that the VLAN has been configured the same way as last tutorial's. And just like last time, try to ping PC1 to PC4; it won't work since Gig0/1 and Gig0/2 are still VLAN 1.
## Configure Trunks
Trunk ports are by default members of **all VLANs**, meaning it can carry traffic from PC1 to PC4. We'll configure trunk on *S1*.

``` 
config t
interface range gi 0/1-2
switchport mode trunk
```
[[VLAN#Dynamic Trunking Protocol|DTP (Dynamic Trunking Protocol)]] means that trunking one side will also trunk the other side. While convenient, a bad actor can use it to scan all the VLANs. 

For us, it means that DTP will automatically do trunking with S1 on S2 and S3. Now, execute:
```
switchport trunk native vlan 99
```
This makes it so *S1*'s native VLAN is 99. However, this causes errors, saying `inconsistent peer vlan`. This happens because *S2* and *S3* are ==still using VLAN 1== as the default VLAN, leading to a mismatch.

Save S1's configuration.
``` 
copy run start
```
## Solving the Native VLAN Mismatch
First, click on *S2*.
``` 
en
conf t
interface gi 0/1
switchport trunk native vlan 99
copy run start
```
Now it'll display a message saying "port consistency restored". Do it for *S3* as well:

``` 
en
conf t
interface gi 0/2
switchport trunk native vlan 99
copy run start
```

Now the completion should display 100%. Try to ping PC1 to PC4 and it should work.