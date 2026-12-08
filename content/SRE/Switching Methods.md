---
tags:
  - networking
draft: false
aliases:
  - egress
  - ingress
  - Store and Forward
  - Cut-Through
  - MAC Address Table
  - Learn and Forward
  - Frame Check Sequence (FCS)
  - Switching Methods
---
## Switching in Networking
Two terms are associated with frames entering or leaving an interface:
- **Ingress**: entering the interface
  ~~ingress deez nuts~~
- **Egress**: exiting the interface

A switch *forwards* based on the ingress interface and the destination MAC address.
A switch uses its [[#MAC Address Table]] to make forwarding decisions. 

> [!Info]
> A switch will never allow traffic to be forwarded out the **same** interface it received the traffic.
## MAC Address Table
A switch will use the *destination* [[MAC Address]] to determine the *egress* interface, that is, which interface to exit out of. But before making this decision, it must ==learn what **interface** the destination is located==.

That's why a switch builds a MAC address table, also known as a **Content Addressable Memory (CAM)** table, by recording the:
- *source* MAC address
- the ==port== it was received
## Switch Learn and Forward Method
1. **Learn**
	- examines *source* MAC address
	- if in table, resets the timeout settings back to 5 minutes.
	- if not in table, add the source MAC
2. **Forward**
	- examines *destination* MAC address.
	- if in table, forwarded out the specified port
	- if not in table, flooded out all interfaces *except* the one it was received through (the ingress port).
### Learn and Forward in Packet Tracer
We can see this happen in packet tracer by dragging a switch out and connecting it, then using the command `show spanning tree`.

![[Switch Learn and Forward Method.png|500]]

The `interface sts` above shows which phase of the learn and forward method the switch is in.

`LIS` means the interface is **listening**, when it just connected. `LRN` means it's moved on to the **learning** phase, and `FWD` means it's started **forwarding** packets.

## Switch Forwarding Methods
Switches use software on **application-specific-integrated circuits (ASICS)** to make very quick decisions.

We've sorted out that switches learn the MAC address and then forward in the [[#Switch Learn and Forward Method|learn and forward method]], but there are two ways they can forward packets:
- [[#Store-and-Forward Switching]]
- [[#Cut-through Switching]]
### Store-and-Forward Switching
- Receives the entire frame and ensures the frame is valid.
- Cisco’s *preferred* switching method.
- *Slower* than [[#Cut-through Switching]], but more error-free.
- **Error Checking**
  Checks the [[#Frame Check Sequence (FCS)|FCS]] field for [[#Cyclic Redundancy Check (CRC)|CRC]] errors. Bad frames will be discarded.
- **Buffering**
  The ingress interface buffers the frame while it checks the FCS. 
  This also allows the switch to ==adjust== to a potential difference in speeds between the ingress and egress ports.
- Used in general internet browsing, whatsapp messaging etc.
![[Store-and-Forward Switching.png|600]]

>[!Info] What exactly do we mean by a buffer?
>Simply put, buffering is a temporary memory storage that allows the computer (or the switch, in this case) to **actually process** stuff.
>
>Imagine you're holding a pen in your left hand, and want to switch it over to your right. You'd simply pass it over directly.
>
>But because computers are less dexterous, they have to set the pen down on a table then pick it up on their right. The table in this analogy is the buffer. Without the table, they can't switch the pen.
>
>Buffer size directly affects how the switch handles network pressure.[^1]
>
>Too *small*, and the switch starts **dropping packets** when there's too much loads — too many pens for the table.
>
>Too *big*, and then the packets start sitting in the queue longer than they need to, and it costs more.
#### Frame Check Sequence (FCS)
>[!Info] FCS won't come out in exams, this is my extra notes!

FCS is an extra **error-detecting code** added to a frame. It's basically hashing for frames.

When transmitting, the source calculates the FCS value based on the data. The destination upon receiving the frame can then use the data they received to *recalculate* the FCS value and cross-check it. 

If it matches, then there's no errors. If there's a mismatch, then the frame must be corrupted and thus **discarded**. 

Note that FCS is only for error-detection, *error-recovery* is instead entirely up to the transmission protocol. Ethernet doesn't take any actions for recovery, whereas TCP retransmits the corrupted frames.[^2]

There are a few **different techniques** used to calculate the FCS codes.
##### Simple Parity Check
A **parity bit** is added to the frame for error detection. There're two types — odd and even parity checking.

| Data contains:    | Odd Parity Check | Even Parity Check |
| ----------------- | ---------------- | ----------------- |
| Odd number of 1s  | parity bit = 0   | parity bit = 1    |
| Even number of 1s | parity bit = 1   | parity bit = 0    |
Here, parity bits form the part of the frame as FCS code.
##### Two-Dimensional Parity Check
Parity bits are calculated for *each row* and *each column* and appended to the data frame. Calculation of parity bits for individual rows or columns is similar to a [[#Simple Parity Check]]. 

In this technique, the combination of the parity bits of all rows and columns forms the FCS code.
##### Checksum
1. Data is divided into multiple segments.
2. All segments are added using **1's complement**.
3. The obtained sum is **complemented** to get the checksum.
4. The checksum is sent along with other segments to the destination. 

On the *receiver*'s end, the sum of all the segments is calculated using 1's complement and then obtained sum is complemented. If the **final result is zero** then the transmission is considered successful else the frame is discarded.

Sometimes, the checksum is considered as FCS code for the CRC error detection algorithm.
##### Cyclic Redundancy Check (CRC)
By far one of the ==most popular==, a sequence of *redundant* bits (CRC bits) is added to the end of the data unit so that the resulting data is **exactly divisible** by a predetermined binary number.

At the receiver end, data is divided by that predetermined number. If the **remainder comes out to be zero** then the frame is accepted, else it is discarded. 

In this algorithm, CRC bits and FCS bits are considered the same thing.
### Cut-through Switching
- Forwards the frame *immediately* after determining the destination MAC address of an incoming frame and the egress port.
- **Fragment (Frag) Free method**
  Checks the destination and ensures the frame is at least *64* bytes. This will eliminate runts.
- appropriate for switches that need ==<10 microseconds latency==
- **No Error-Checking**
  Doesn't check [[#Frame Check Sequence (FCS)|FCS]], can propagate errors, which may lead to bandwidth issues if there're too many.
- **Dies if Speed Diff**
  Can't support ports with differing speeds going from ingress to egress.
- Used for live streaming, live broadcasts etc.
- *Faster* than [[#Store-and-Forward Switching]], but more prone to errors.

![[Cut-through Switching.png|600]]

[^1]: [Network Switch Buffer Size Explained](https://www.come-star.com/blog/network-switch-buffer-size-explained/)

[^2]: [GeekforGeeks: What is Frame Check Sequence](https://www.geeksforgeeks.org/computer-networks/what-is-frame-check-sequence/)
