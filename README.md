# Multi-LAN Network Segmentation & Routing (Cisco Packet Tracer)

A hands-on Cisco Packet Tracer lab designing, addressing, and verifying a segmented two-LAN office network bridged by a single router, complete with cross-subnet routing and DNS resolution checks.

## Project Requirements
1. Each area operates on its own LAN through its own dedicated switch.

2. Both LANs connect to a single router via separate physical interfaces.

3. Every device is assigned a valid IPv4 address, subnet mask, and default gateway.

4. Every device on each LAN can successfully ping every device on the other LAN.

## Network Topology
* **LAN 1 (Front Desk & Reception):** 2 PCs (`PC0`, `PC1`), 1 Printer (`Printer0`), and 1 Cisco 2960 Switch (`Switch0`) — `192.168.1.0/24`

* **LAN 2 (Control Room):** 3 Laptops (`Laptop0`, `Laptop1`, `Laptop2`), 1 PC (`PC2`), 1 Server (`Server0`), and 1 Cisco 2960 Switch (`Switch1`) — `192.168.2.0/24`

* **Core Routing:** 1 Cisco 1941 Router (`Router0`) with dedicated GigabitEthernet interfaces for each subnet.

![Network Topology](screenshots/topology.png)


## Key Troubleshooting Lessons
* **Layer 1 vs. Layer 3 Readiness:** Green switch link lights only confirm physical connectivity (Layer 1). Router interfaces require proper IP assignment and `no shutdown`—verified via `show ip interface brief`—before cross-subnet routing (Layer 3) works.

* **Default Gateway Discipline:** Missing or mismatched default gateways (especially on non-PC endpoints like `Printer0` and `Server0`) break return traffic across subnets while leaving same-LAN pings working.

* **DNS Server Assignment:** Clients fail hostname lookups if their DNS field is left blank (`0.0.0.0`) or pointed at the router gateway instead of `Server0` (`192.168.2.10`).

* **Initial ARP Timeouts:** The first ping across a router hop may time out while ARP resolves IP-to-MAC mappings; running a second pass confirms steady `0% loss`.

## Verification Summary
* **Router Interfaces:** Both `GigabitEthernet` interfaces verified `up / up` via `show ip interface brief`.

* **Cross-LAN Reachability:** Verified bidirectional pings between LAN 1 and LAN 2 devices.

* **DNS Resolution:** Verified `nslookup` from LAN 1 clients against `Server0`'s DNS A Record (`192.168.2.10`).