---
aliases:
  - 
draft: false
tags:
  - networking
  - tutorial
---
### Summary
In this tutorial, we need to troubleshoot connectivity problems related to VLAN & inter-VLAN routing configuration.

Use commands like:
- `show running config`
- `show ip interface brief`
- `show interface g0/1.10`
- `show interface g0/1.30`
- `show interface trunk`

| Problems                                                                     | Solutions                                                           |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| PC3's Default Gateway is `172.17.10.1`.                                      | Change it to `172.17.30.1` in accordance with the addressing table. |
| S1's `G0/1` is in access mode, which can't carry traffic for multiple VLANs. | Change it to trunk mode with `switchport mode trunk`.               |
| R1's `G0/1.10` is administratively shutdown.                                 | Turn it back on with `no shutdown`.                                 |
| R1's `G0/1.10` and `G0/1.30` have incorrect encapsulations.                  | Remove the encapsulations and add them again properly.              |

>[!Warning] Exam Troubleshooting Questions
>Note that our exam may also have similar troubleshooting questions, where the question shows us the result of the `show running-config` command and we're asked to find the incorrect configuration.
### PC3's Incorrect Default Gateway
This one we can just discover when we check PC3's ip configuration, and directly change it.
### S1 G0/1 INcorrect Switchport Mode
If we used the command `show running-config`, we'll see that interface `G0/1` is configured to access mode, when it should be a [[VLAN#Defining VLAN Trunks|trunks]] in order to carry inter-VLAN traffic.

We just need to configure `G0/1` to be a trunk.
```
en
conf t
int g0/1
switchport mode trunk
```
### R1's G0/1 Incorrect Subinterfaces COnfiguration
Using `show running-config` again, we can see that `G0/1.10` and `G0/1.30`, which are connected to VLAN 10 and 30 respectively, are using the wrong encapsulation. 

`G0/1.10` has also been administratively shutdown and must be turned on again.

![[T6 show running-config.png]]

``` 
en
conf t
int G0/1.10
no encapsulation dot1q 30

int G0/1.30
no encapsulation dot1q 10

int G0/1.10
encapsulation dot1q 10
no shutdown

int G0/1.30
encapsulation dot1q 30
```
>[!Note] Removing Encapsulation Before Readding
>We have to remove the two encapsulations first before readding  them, otherwise we'll get the error message:
>![[T6 Same VID Error Message.png]]