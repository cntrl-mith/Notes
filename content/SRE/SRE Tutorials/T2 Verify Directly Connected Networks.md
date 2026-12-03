---
aliases:
- 
draft: false
tags:
- tutorial
- networking
---
Dual-stack means it supports both IPv4 and IPv6. You can see that the left side uses IPv4 addresses, while the right has IPv6. There're 7 networks.
### Verify IPv4 Interfaces
First, click on `R1` and check the **status of the interfaces** by filtering the output. (the password is `cisco`, privileged password is `class`)
``` 
show ip interface brief | exclude unassigned
```

This displays all the assigned interfaces.

You'll see that `GigabitEthernet0/0/0` is administratively down, so we'll change that.

``` 
config t
interface gi 0/0/0
no shutdown
```
You'll see that the link lights (assuming you turned them on) are now green.

Next, do `show interface | include desc|address|protocol`

You'll see that the **subnet mask** for `Serial 0/1/0` is `255.255.255.248`, when instead it should be `255.255.255.252` according to the addressing table.

``` 
config t
int se 0/1/0
ip add 209.165.200.225/30
```

Save the configuration.

``` 
copy run start
```

Now click `PC1` and `PC2` to check their ip config and if it **matches** the addressing table.
### Verify Ipv6 Interfaces
Similarly, in R2 we'll use this command.
``` 
show ipv6 interface brief
```
>[!info] IPv6 Commands Don't Filter
>If you're wondering why we didn't use `| exclude unassigned`, it's because IPv6 commands currently don't work with filters.

Notice that `G0/0/1`'s ip address on the addressing table **doesn't match** the output; we'll have to fix that.
```
config t
interface gi 0/0/1
no ipv6 address 2001:DB8:C0DE:14::1/64
ipv6 address 2001:DB8:C0DE:13::1/64
```
We've removed the existing address and added the proper one. Now we're done, remember to save.

``` 
copy run start
```

