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

---

# Checkpoint 2: Redundant Networks (STP and EtherChannel)

## PT: Complete the EtherChannel on SW1

![SW1 running-config: Gi0/2 has channel-group 1 mode desirable, Gi0/1 does not](img/cp2-pt-etherchannel-sw1-config.png)

### The task (from the PT Activity window)

> Interface GigabitEthernet0/1 on SW1 is connected to interface GigabitEthernet0/1 on SW2, and Interface GigabitEthernet0/2 on SW1 is connected to interface GigabitEthernet0/2 on SW2. EtherChannel is correctly configured on SW2 interfaces GigabitEthernet0/1 and GigabitEthernet0/2. Open the Terminal application on PC1 to access switch SW1 and examine the configuration of SW1.
>
> Which set of configuration commands issued on SW1 will successfully complete the EtherChannel link between SW1 and SW2?

### Topology

| SW1 | Connects to | SW2 |
|---|---|---|
| GigabitEthernet0/1 | cable | GigabitEthernet0/1 |
| GigabitEthernet0/2 | cable | GigabitEthernet0/2 |

SW2 is already done (PAgP, trunk). PC1 is the console into SW1.

### Steps

1. Click **PC1**, open **Desktop > Terminal**, click **OK**, and press Enter.
2. Type:
   ```
   enable
   show running-config          (look at GigabitEthernet0/1 and GigabitEthernet0/2)
   show etherchannel summary
   ```
3. Pick the choice that puts both ports in the same channel group with a mode that forms a channel with SW2, and makes them trunks.

### What SW1's config showed

- Gi0/1: `switchport mode trunk` only (missing the channel-group)
- Gi0/2: `switchport mode trunk` + `channel-group 1 mode desirable`

### Answer (confirmed correct)

Gi0/1 is the only port missing from the bundle:

```
interface GigabitEthernet0/1
channel-group 1 mode desirable
```

### Verified in the lab

![show etherchannel summary: Po1(SU) PAgP Gig0/2(P) Gig0/1(P)](img/cp2-pt-etherchannel-verified.png)

`Po1(SU)  PAgP  Gig0/2(P) Gig0/1(P)`: both ports bundled. The brief "Gig0/1 suspended: PAGP currently not enabled on the remote port" message is normal while it negotiates. Typos hit on the way: `GigabitEthedernet`, `dsirable` (use Tab completion).

### To break down in review

- PAgP modes: desirable starts, auto only answers, so auto + auto never forms
- Why active (LACP) can't pair with a PAgP side
- Member ports must match the other side's trunk/access mode

---

# Checkpoint 3: Available and Reliable Networks Exam (33 questions)

## Question 4: Stateless DHCPv6, fix PC0 so it can reach www.netacad.com

![Question 4 exam screen](img/cp3-q04-pt-question.png)
![Question 4 Packet Tracer activity](img/cp3-q04-pt-stateless-dhcpv6.png)

### The task (from the PT Activity window)

> - PC0 is unable to access the website www.netacad.com from the web browser.
> - The network is running IPv6 and PC0 should be using stateless DHCPv6 to configure its interface address as well as the default gateway and DNS server address.
> - Troubleshoot the router and PC to fix the problem. Access the website at www.netacad.com to discover the keyword.
>
> Note: The host may need to be changed to a static address and back to Autoconfig for any address changes to take effect. It may also take a few seconds for the website to respond the first time it is accessed.
>
> What is the keyword on the website at www.netacad.com?

Choices: networking, DHCP, Cisco, Router, IPv6, switch.

### Topology

| Device | Connects to |
|---|---|
| PC0 | Switch0 |
| Switch0 | Router0 G0/0 |
| Router0 G0/1 | Switch1 |
| Web Server (www.netacad.com), DNS Server | Switch1 |

### Steps

1. Router0 (hostname CoreRTR): `enable`, `show running-config`. Found:
   - `ipv6 unicast-routing` is on (router sends RAs).
   - `ipv6 dhcp pool CISCO` has only `dns-server 2001:DB8:1234:5678::10` (no addresses, so this is stateless).
   - `interface GigabitEthernet0/0` has `ipv6 address 2001:DB8:1234:ABCD::1/64` and `ipv6 dhcp server CISCO`, but is **missing the O flag**.
2. Fix the router:
   ```
   configure terminal
   interface GigabitEthernet0/0
   ipv6 nd other-config-flag
   end
   ```
3. PC0 > Desktop > IP Configuration: IPv6 was already Automatic and had a SLAAC address (2001:DB8:1234:ABCD:...) and the router's link-local gateway, but **DNS Server was blank** because it got its settings before the O flag was on.
4. Click Static, then Automatic again, so PC0 asks again and picks up the DNS server.
5. Web Browser > www.netacad.com > the keyword is shown.

Why O and not M: M = server hands out addresses (stateful). The pool has no addresses, only DNS, so the PC must make its own address (SLAAC) and get the **other** info from the server.
They first picked M; the "two light switches" table plus pointing at the empty pool fixed it.

### Answer

**DHCP**
