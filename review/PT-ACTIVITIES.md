# Checkpoint Review: Packet Tracer activities

Checkpoint exam: Switching Concepts, VLANs and Inter-VLAN Routing (33 questions).
Each Packet Tracer question gets the photo, the task, every step, and the answer.
We go through all of these together once the exam is done.

---

## Question 6: VLAN trunk to the router

![Question 6 Packet Tracer activity](img/q06-pt-vlan-trunk.jpeg)

### The task (from the PT Activity window)

> PC1 is on VLAN 5 and connected to interface FastEthernet 0/5 of switch SW1.
> Server1 is on VLAN 10 and connected to interface FastEthernet 0/10 of switch SW1.
> Router R1 interface GigabitEthernet 0/0/0 is connected to switch SW1 interface GigabitEthernet 0/1.
>
> Open the Terminal application on PC1 to access switch SW1 and examine the configuration of SW1.
> Issue the appropriate interface configuration command on switch SW1 to enable communication between PC1 and Server1.
>
> Which message is displayed when 10.10.10.1 is entered into the PC1 Web Browser address bar?

### Topology

| Device | Connects to | VLAN |
|---|---|---|
| PC1 | SW1 Fa0/5 | 5 |
| Server1 (10.10.10.1) | SW1 Fa0/10 | 10 |
| R1 G0/0/0 | SW1 G0/1 | needs to carry both VLANs (trunk) |

### What's wrong

PC1 and Server1 are on different VLANs, so their traffic has to go through R1 (router-on-a-stick).
R1 has one subinterface per VLAN and expects **tagged** frames.
SW1 G0/1 isn't a trunk yet, so it can't carry both VLANs to the router.

### Steps

1. Click **PC1**, open **Desktop > Terminal**, click **OK**, and press Enter.
2. Type:
   ```
   enable
   show running-config          (look at interface GigabitEthernet0/1)
   configure terminal
   interface gigabitEthernet 0/1
   switchport mode trunk
   end
   ```
   If it asks for a password, try `cisco` or `class`.
3. On PC1, open **Desktop > Web Browser**, type `10.10.10.1` and click **Go**. If it times out, wait a few seconds and try again.
4. Match the message on the page to an answer choice.

### Answer

- Fix: `switchport mode trunk` on SW1 G0/1
- Message displayed: _(fill in after the lab)_

### To break down in review

- Why router-on-a-stick needs a trunk, and what 802.1Q tagging does
- Access vs trunk ports
- How to spot the problem from `show running-config` or `show interfaces trunk`
