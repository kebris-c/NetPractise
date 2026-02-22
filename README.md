NetPractice - Short Networking Guide
===================================

Reference: this guide is based on the `en.subject(NetPractice).pdf` project brief.

Goal
----
In NetPractice, each level shows a broken network. You must fill the editable fields
(IP, mask, route, gateway) so hosts on required networks can communicate.

Core ideas
----------
- **IP address**: unique address of an interface (host NIC, router port, etc.).
- **Mask (subnet mask)**: tells which part is network bits and host bits.
- **Subnet/network**: group of addresses that share the same network bits.
- **Host**: end device (PC/server) inside a subnet.
- **Switch**: connects devices inside the same subnet (Layer 2), no routing.
- **Router**: connects different subnets (Layer 3), routes packets between networks.
- **Default gateway**: router IP used by a host when destination is outside local subnet.

How to decide if 2 hosts are in same subnet
--------------------------------------------
1. Compute `network = IP AND mask` for each host.
2. If networks are equal, they are in same subnet (no router needed).
3. If networks differ, traffic must go through a router.

Example:
- Host A: `192.168.1.10/24` -> network `192.168.1.0`
- Host B: `192.168.1.80/24` -> network `192.168.1.0` (same subnet)
- Host C: `192.168.2.20/24` -> network `192.168.2.0` (different subnet)

Subnetting quick table (common masks)
-------------------------------------
- `/24` = `255.255.255.0` -> 256 addresses, 254 usable hosts
- `/25` = `255.255.255.128` -> 128 addresses, 126 usable hosts
- `/26` = `255.255.255.192` -> 64 addresses, 62 usable hosts
- `/27` = `255.255.255.224` -> 32 addresses, 30 usable hosts
- `/28` = `255.255.255.240` -> 16 addresses, 14 usable hosts
- `/29` = `255.255.255.248` -> 8 addresses, 6 usable hosts
- `/30` = `255.255.255.252` -> 4 addresses, 2 usable hosts (great for router-to-router links)

Remember:
- First address of subnet = network address (not assignable to host)
- Last address of subnet = broadcast address (not assignable to host)

How to connect different networks correctly
-------------------------------------------
1. Put each router interface in the subnet it is connected to.
2. Give hosts an IP in the correct subnet with the same mask as neighbors.
3. Set each host's default gateway to the router interface on its local subnet.
4. Add routes on routers when destination is behind another router:
   - Destination network + mask + next hop
5. Validate there is no overlap/duplicate IP/mask mismatch.

Minimal routing logic
---------------------
- If destination is local subnet -> send directly (ARP + switch forwarding).
- Else -> send to default gateway.
- Router checks routing table:
  - Known destination network -> forward to next hop/interface.
  - Unknown destination -> use default route if present.

Common mistakes in NetPractice
------------------------------
- Host gateway not in same subnet as host.
- Two interfaces sharing same IP (duplicate IP conflict).
- Wrong mask causing hosts to appear local when they are not (or opposite).
- Router interfaces in wrong networks.
- Missing static route between routers.
- Using network/broadcast address on host interface.

Practical workflow for each level
---------------------------------
1. Identify all subnets from given masks.
2. Label which links are host LANs and which are router links.
3. Assign/verify valid IPs on each interface.
4. Configure host default gateways.
5. Configure router static routes (or default route if topology allows).
6. Use "Check again", read logs, fix one error at a time.
7. Export with "Get my config" and keep one file per level at repo root.

Submission reminder from subject
--------------------------------
- Complete 10 levels.
- Export 1 config file per level using "Get my config".
- Place all 10 files at repository root.
- Enter your login in the interface before exporting.
