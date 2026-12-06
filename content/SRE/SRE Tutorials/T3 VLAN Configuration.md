---
aliases:
  - 
draft: false
tags:
  - networking
  - tutorial
---
Similar to how we can split a hardware disk into separate logical disks, [[VLAN]] helps to partition networks into logical groups. Note that we configure VLAN on **switches**.
## Ping Testing
Try to ping:
- PC1 to PC4
- PC2 to PC5
- PC3 to PC6

They should all work. But if you tried something like PC1 to PC6, then it'd fail, because they're in **different networks**.

>[!Question] If they're already in separate networks and cannot ping each other, why're we adding VLAN?
>Every time you ping or transfer any files, the switch will still **broadcast** to other networks.
>
>So when you tried to ping PC1 to PC6, it won't work because of the separate network, but the switch ==still sends a request== that has to be rejected.
>
>Those rejections take up a lot of bandwidth and makes the network slower. By using VLAN, we ==won't send any traffic== to the other networks in the first place, reducing network congestion and making it faster. 
>
>Think of it this way: instead of me driving all the way to your house just for you to tell me no, we're having a phone call where you tell me no.
>
>The VLAN partitions also means ==stronger security==, since there won't be any repetitive declining requests to outside devices.
>
>It also lets us have multiple virtual networks using a single switch, saving on the cost of purchasing multiple switches.
## Show VLAN
First, click `S1`, we'll show all the VLANs.
``` 
en
show vlan
```
You'll see `VLAN 1`, since that's the **default/native** vlan, which has all the ports grouped. We won't use VLAN1 since it's the first place a hacker would look and thus insecure.

>[!Info] VLAN 1002-1005
>You'll also see 1002 - 1005 VLANs of `fddi-default`, `token-ring-default`, `fddinet-default` and `trnet-default`.
>
>These used to be in use, but are now ==obsolete==.

## Create and Name VLAns
Now we need to create VLANs, remember it's **case-sensitive**.
``` 
config t
vlan 10
name Faculty/Staff
vlan 20
name Students
vlan 30
name Guest(Default)
vlan 99
name Management&Native
vlan 150
name VOICE
```
Do this exact same thing for the other two switches as well. Completion should be **68%** once you do.

>[!Tip] VOICE Priority
>Voice calls need to have ==better connection== than normal data, since a 10-second delay on a voice call is unusable but tolerable on data. We're separating voice into its own VLAN to get it higher priority.
## Assign VLANs to Ports
Now we're assigning which interfaces should belong to which VLANs.

Click on `S2` and run:
``` 
config t
int fa 0/11
switchport mode access
switchport access vlan 10
int fa 0/18
sw mo acc
sw acc vlan 20
int fa 0/6
sw mo acc
sw acc vlan 30
```
Then click on `S3` and do it again.
## Data and Voice VLAN
Now, since S3's FastEthernet 0/11 connects to the phone, it must support *user* traffic to PC4 using **VLAN 10** and *voice* traffic to the IP phone using **VLAN 150**.

``` 
config t
interface f0/11
mls qos trust cos
switchport voice vlan 150
```
- `qos` stands for quality of service
- `cos` stands for class of service

So, `mls qos trust cos` basically says to enable quality of service and trust the class of service values assigned by the IP phone.
## Verify Connection Loss Then Reconnect
Try to ping PC1 to PC4. It doesn't work.

This happens because `G0/1` and `G0/2` connecting S2 to S1 and S1 to S3 are still the default VLAN 1, which cannot access F0/11's VLAN 10.

Click on S1. 
``` 
config t
int range gi 0/1-2
switchport mode trunk
```
- `int range` lets us select multiple interfaces to configure.
- `switchport mode trunk` allows for multiple VLAN access

Now try and ping PC1 to PC4 again. It works.

Make sure to save all three switches at the end.
```
copy run start
```

Warren Buffett also passed away recently btw



