# HQ–Branch Enterprise Network (Cisco Packet Tracer)

A company network with a Head Quarter (HQ) and a Branch office, configured end to end in **Cisco Packet Tracer**.

## 1\. Network Topology

!\[Topology](topology.png)

### Architecture Overview

* **Edge Layer** (`HQ-Edge`): Internet edge router running **Static NAT** and **Dynamic NAT with PAT**, a static default route to the ISP distributed into **OSPF Area 0** (`default-information originate`), and **VTY access restriction** (`VTY-BLOCK`). Acts as the **DR** of the HQ segment.
* **HQ Layer** (`HQ-Server`, `HQ-User`, `HQ-Core-SW`): Three routers share the HQ segment `172.16.1.0/29`. `HQ-Server` is the gateway of the server zone (**DHCP Server** and internal web server). `HQ-User` is the gateway of the user LAN, with a **DHCP relay agent**, an **ACL** that blocks the server zone from the user LAN, and **Port Security** and **DHCP Snooping** on `HQ-User-SW`.
* **Branch WAN Layer** (`Branch-Wan`, `Branch-Admin`, `Branch-Office`): Three routers connected in a serial triangle, with `Branch-Wan` linked to `HQ-Edge`. Hello and dead timers are doubled (**20/80**) on the HQ link, and the OSPF cost of the link toward `Branch-Admin` is set to **50**.
* **Branch Office Access Layer** (`Branch-Office-SW1`, `Branch-Office-SW2`): Two switches carrying stretched **VLAN 55 (SALES)** and **VLAN 66 (ACCOUNTING)** across both switches, joined by an **LACP EtherChannel** trunk, running **Rapid-PVST+** (`SW1` is the root bridge), with **Router-on-a-Stick** inter-VLAN routing and **Extended ACL 101** on `Branch-Office(blocking HTTP TCP/80 from VLAN 66 to the HQ Web Server at 10.1.22.101)`.
* **Branch Admin Zone** (`Branch-Admin`, `Branch-Admin-SW`): Hosts the **TFTP Server**, used for router **IOS image backup**. `Branch-Admin` also takes its time from this server (**NTP**).

## 2\. IP \& VLAN Addressing Plan

### VLANs

|VLAN|Name|Subnet|Gateway|Location|
|-|-|-|-|-|
|33|HQ-USER|`10.1.33.0/24`|`HQ-User` (`10.1.33.1`)|HQ user LAN|
|55|SALES|`10.1.55.0/24`|`Branch-Office` (`10.1.55.1`)|Branch office, both switches|
|66|ACCOUNTING|`10.1.66.0/24`|`Branch-Office` (`10.1.66.1`)|Branch office, both switches|

### Links and Zones

|Network|Purpose|
|-|-|
|`172.16.1.0/29`|HQ segment (`HQ-Edge`, `HQ-Server`, `HQ-User`)|
|`172.16.1.8/30`|`HQ-Edge` to `Branch-Wan`|
|`172.16.1.12/30`|`Branch-Wan` to `Branch-Admin`|
|`172.16.1.16/30`|`Branch-Wan` to `Branch-Office`|
|`172.16.1.20/30`|`Branch-Admin` to `Branch-Office`|
|`10.1.22.0/24`|HQ server zone|
|`10.1.44.0/24`|Branch admin zone|
|`192.0.1.0/29`|ISP link|
|`203.0.1.0/24`|Internet (public range, NAT pool `203.0.1.236` to `203.0.1.238`)|

<details>
<summary><b>Full addressing table</b></summary>

|Device|Interface|IPv4 Address|Gateway|
|-|-|-|-|
|`HQ-Edge`|G0/0/0|172.16.1.1/29|N/A|
|`HQ-Edge`|S0/1/0|172.16.1.9/30|N/A|
|`HQ-Edge`|S0/1/1|192.0.1.2/29|N/A|
|`HQ-Server`|G0/0/0|10.1.22.1/24|N/A|
|`HQ-Server`|G0/0/1|172.16.1.2/29|N/A|
|`HQ-User`|G0/0/0|10.1.33.1/24|N/A|
|`HQ-User`|G0/0/1|172.16.1.3/29|N/A|
|`Branch-Admin`|G0/0/0|10.1.44.1/24|N/A|
|`Branch-Admin`|S0/1/0|172.16.1.21/30|N/A|
|`Branch-Admin`|S0/1/1|172.16.1.14/30|N/A|
|`Branch-Wan`|S0/1/0|172.16.1.17/30|N/A|
|`Branch-Wan`|S0/1/1|172.16.1.13/30|N/A|
|`Branch-Wan`|S0/2/0|172.16.1.10/30|N/A|
|`Branch-Office`|G0/0/1.55|10.1.55.1/24|N/A|
|`Branch-Office`|G0/0/1.66|10.1.66.1/24|N/A|
|`Branch-Office`|S0/1/0|172.16.1.18/30|N/A|
|`Branch-Office`|S0/1/1|172.16.1.22/30|N/A|
|`HQ-User-SW`|VLAN 33|10.1.33.11/24|10.1.33.1|
|`Branch-Office-SW1`|VLAN 55|10.1.55.11/24|10.1.55.1|
|`Branch-Office-SW2`|VLAN 66|10.1.66.11/24|10.1.66.1|
|DHCP Server|NIC|10.1.22.100/24|10.1.22.1|
|HQ Web Server|NIC|10.1.22.101/24|10.1.22.1|
|Branch TFTP Server|NIC|10.1.44.100/24|10.1.44.1|
|Sales laptop|NIC|DHCP|DHCP|
|Accounting PC|NIC|DHCP|DHCP|
|HQ client|NIC|DHCP|DHCP|
|Internet Web Server|NIC|203.0.1.234/24|N/A|

</details>

<details>
<summary><b>Device name mapping</b></summary>

|Original|Name used|Role|
|-|-|-|
|R1|`HQ-Edge`|HQ edge router, NAT, Internet|
|R2|`HQ-Server`|Gateway of the HQ server zone|
|R3|`HQ-User`|Gateway of the HQ user LAN|
|R4|`Branch-Admin`|Gateway of the Branch admin zone|
|R5|`Branch-Wan`|Branch WAN router|
|R6|`Branch-Office`|Gateway of the Sales and Accounting VLANs|
|SW0|`HQ-Core-SW`|HQ core switch|
|SW2|`HQ-Server-SW`|HQ server zone switch|
|SW3|`HQ-User-SW`|HQ user LAN switch|
|SW4|`Branch-Admin-SW`|Branch admin zone switch|
|SW5|`Branch-Office-SW1`|Branch office switch 1|
|SW6|`Branch-Office-SW2`|Branch office switch 2|

</details>

## 3\. Verification

|Check|Command|Evidence|
|-|-|-|
|OSPF adjacency (HQ)|`show ip ospf neighbor` on `HQ-Edge`|[screenshot](screenshots/ospf-neighbor-HQ-Edge.png)|
|OSPF adjacency (Branch)|`show ip ospf neighbor` on `Branch-Wan`|[screenshot](screenshots/ospf-neighbor-Branch-Wan.png)|
|Routes and default route|`show ip route` on `HQ-User`|[screenshot](screenshots/routing-table.png)|
|VLAN and EtherChannel|`show etherchannel summary` on `Branch-Office-SW1`|[screenshot](screenshots/vlan-etherchannel.png)|
|DHCP|`ipconfig` on the HQ client|[screenshot](screenshots/dhcp.png)|
|NAT|`show ip nat translations` on `HQ-Edge`|[screenshot](screenshots/nat-translations.png)|
|ACL counters|`show access-lists` on `Branch-Office`|[screenshot](screenshots/acl.png)|
|ACL web test|VLAN 66 (`ACCOUNTING`) HTTP blocked to `http://10.1.22.101`, ICMP allowed|[screenshot](screenshots/acl-http-test.png)|
|Internet access|HQ client ping `203.0.1.234`|[screenshot](screenshots/ping-internet.png)|

## 4\. Repository Structure

```
├── README.md
├── topology.png
├── HQ–Branch Enterprise Network.pkt          # Packet Tracer file 
├── configs/         # device configurations (passwords removed)
└── screenshots/     # verification output
```

## 5\. How to Run This Lab

1. **Prerequisites:** Install **Cisco Packet Tracer** (version 8.2 or newer recommended).
2. **Clone or download** this repository to your computer.
3. **Open the topology:** Launch Packet Tracer and open the `.pkt` file (`ENSA Final Exam-github.pkt` or `lab.pkt`).
4. **Wait for convergence:** Click **Fast Forward Time** (bottom-left toolbar) a few times so OSPF Area 0, Rapid-PVST+, and LACP EtherChannel finish converging.
5. **Verify DHCP leases:** Open the **HQ client**, **Sales laptop**, and **Accounting PC** → **Desktop → Command Prompt** → run `ipconfig /renew` if they have not yet received IP addresses from the central DHCP Server (`10.1.22.100`).
6. **Run verification checks:**

   * Ping `203.0.1.234` from the HQ client to verify NAT/PAT and Internet reachability.
   * Open the **Web Browser** on the **Accounting PC** (VLAN 66) and browse to `http://10.1.44.100` to verify **ACL 101** blocks HTTP traffic to TFTP Server 3 while ICMP ping still succeeds.
   * Check `show ip ospf neighbor`, `show ip route`, `show etherchannel summary`, and `show access-lists 101` on the respective routers and switches.



