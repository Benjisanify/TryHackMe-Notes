# TryHackMe: Networking Essentials
> Room URL: https://tryhackme.com/room/networkingessentials
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Networking‑DHCP‑ARP‑ICMP‑Routing‑NAT

## Room Goal
Second room in the TryHackMe networking series. Explore key supporting network protocols and technologies: DHCP automatic IP assignment, ARP (Layer3‑to‑Layer2 address resolution), ICMP for network troubleshooting, routing fundamentals, and NAT (Network Address Translation). Build upon knowledge from **Networking Concepts**. No VM required; uses embedded web‑based simulation. Essential background for analysing network logs and PCAPs in SOC / IR work.

## Prerequisites
- Completed **Networking Concepts** (OSI‑TCP/IP‑IP‑TCP‑UDP‑encapsulation)
- Understand IPv4 addressing, subnets, OSI layer‑2 / layer‑3 concepts

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: After learning core OSI/TCP‑IP, IP, TCP/UDP in Networking Concepts, this room covers auxiliary but critical network mechanisms: DHCP, ARP, ICMP, Routing, NAT. These protocols operate behind‑the‑scenes to make everyday internet communication function.
- Learning Objectives:
  - How DHCP dynamically assigns IP configuration to network hosts
  - ARP: resolve Layer3 IP addresses to Layer2 MAC addresses on local segment
  - ICMP purpose & common tools (`ping`, `tracert`) for network diagnostics
  - Understand routing tables & how packets traverse multiple networks
  - How NAT translates private RFC1918 IPs to public IP addresses
- Read introduction; mark task finished.

### Task 2 — DHCP: Give Me My Network Settings
**DHCP (Dynamic Host Configuration Protocol)** — Automatically delivers network‑configuration settings to clients so users do **not** need to manually set static IP, subnet‑mask, gateway, DNS.

DHCP four‑step DORA process:
1. **Discover**: Client broadcasts DHCPDISCOVER request, looking for DHCP server.
2. **Offer**: DHCP server replies with DHCPOFFER proposing an available IP address.
3. **Request**: Client sends DHCPREQUEST formally requesting the offered IP.
4. **Acknowledge**: Server sends DHCPACK confirming assignment, delivers full config: IP, subnet‑mask, default‑gateway, DNS servers, lease‑time.

> **Lease time**: Client only keeps assigned IP for lease duration; must renew lease before expiry. Static IP = manual configuration, no DHCP involvement.

Security note: Rogue DHCP servers (malicious device answering DHCP requests) can poison clients by handing‑out malicious DNS / gateway settings for man‑in‑the‑middle attacks.
- Answer DHCP knowledge‑check questions; mark task done.

### Task 3 — ARP: Bridging Layer 3 Addressing to Layer 2 Addressing
**ARP (Address Resolution Protocol)** — Resolve **Layer‑3 IPv4 address → Layer‑2 MAC address** on the same local network segment.

Workflow:
1. Host wants to talk to another device on same LAN, knows target IPv4 but not its MAC.
2. Send **ARP broadcast** (to FF:FF:FF:FF:FF:FF): “Who‑has this‑IP? Tell‑sender‑MAC”.
3. Target host replies with ARP unicast reply containing its own MAC address.
4. Sender stores mapping `IP → MAC` in local **ARP cache** table for reuse.

Useful commands:
- Windows: `arp -a` view ARP cache
- Linux: `arp -n` view ARP cache

> Threat: **ARP poisoning / ARP spoofing**: attacker sends fake ARP replies to manipulate victim ARP cache, perform MITM on local LAN.
- Answer ARP concept questions; mark task complete.

### Task 4 — ICMP: Troubleshooting Networks
**ICMP (Internet Control Message Protocol)** — Layer‑3 protocol for error reporting and diagnostics; does **not** carry application data.

Common ICMP message‑types:
- Echo Request / Echo Reply: used by `ping` utility to test host reachability & round‑trip‑time.
- Time Exceeded: packet TTL expired; leveraged by `tracert` / `traceroute` to discover network hops along path.
- Destination Unreachable: inform sender target cannot be reached (host/port/network down).

Tools built on ICMP:
1. `ping`: send ICMP echo‑request, await echo‑reply to verify host alive and measure latency.
2. `tracert`(Windows) / `traceroute`(Linux): increment TTL value to trigger Time‑Exceeded ICMP responses from intermediate routers, maps path from source to destination.

> Note: Many firewalls block ICMP echo‑requests; `ping` failure **does not always mean host is offline**.
- Answer ICMP / ping / tracert lab‑questions; mark task finished.

### Task 5 — Routing
Routing enables packets to travel across different networks. Each host and router maintains a **routing table**: list of network entries defining where to forward traffic.

Key routing‑table entries:
- Destination network subnet
- Gateway (next‑hop router IP)
- Network interface to use

**Default route (0.0.0.0/0)**: catch‑all entry; any destination that does **not** match more‑specific routes forwards to this default gateway router.

When host sends a packet:
1. Check destination IP against routing table.
2. If destination is on local subnet: use ARP to get MAC and send directly.
3. Else: forward packet to next‑hop gateway router; router repeats routing‑lookup until packet reaches target network.

Commands to view routing table:
- Windows: `route print`
- Linux: `ip route` / `route -n`
- Answer routing‑table knowledge‑check; mark task done.

### Task 6 — NAT
**NAT (Network Address Translation)** — Most commonly performed on home / office border‑router. Translates private RFC1918 source IP addresses from internal LAN to router’s single public IP address for internet‑bound traffic.

**PAT / NAPT (Port Address Translation)** — The real‑world variant of NAT (almost always what people mean when saying “NAT”). Uses source port numbers to keep track of many internal hosts sharing one public IP.
- Router rewrites packet source‑IP and source‑port; maintains translation table mapping `internal‑IP:port ↔ public‑IP:new‑port`.
- Replies coming back from internet are looked‑up in translation table and forwarded back to correct internal private host.

Benefits of NAT:
1. Conserves scarce public IPv4 address space (hundreds of internal devices share one public IP).
2. Provides implicit basic security: external internet hosts cannot initiate inbound connections to private LAN devices by default.

Limitations: Breaks some protocols that embed IP addresses inside payload; complicates port‑forwarding for exposing internal services publicly.
- Answer NAT / PAT concept‑questions; mark task complete.

### Task 7 — Closing Notes
- Recap room topics:
  - DHCP DORA four‑step process dynamically assigns IP config; lease time, rogue‑DHCP risk.
  - ARP resolves Layer3 IP to Layer2 MAC on local LAN; ARP cache, ARP‑poisoning MITM threat.
  - ICMP for network diagnostics: `ping`(Echo), `tracert`(Time‑Exceeded); firewalls may block ICMP.
  - Routing tables & default‑gateway decide packet forwarding between networks.
  - NAT / PAT translates private‑IP → public‑IP, conserves IPv4 addresses, provides implicit inbound‑block.
- Reading‑only closing notes; mark task finished.

## What I Learned
- **DHCP**: DORA sequence (Discover‑Offer‑Request‑Ack) dynamically hands‑out IP, subnet, gateway, DNS, lease time. Rogue DHCP servers are a LAN attack vector. Static IP skips DHCP.
- **ARP**: Resolve IPv4 (L3) to MAC (L2) for same‑segment communication; results stored in ARP cache. ARP spoofing/poisoning enables LAN man‑in‑the‑middle attacks.
- **ICMP**: Layer‑3 diagnostic/error protocol. `ping` uses Echo‑Request/Reply; `tracert/traceroute` leverages Time‑Exceeded ICMP messages. Firewalls frequently filter ICMP traffic.
- **Routing**: Routing tables contain destination subnets, next‑hop gateways, egress interfaces. Default route `0.0.0.0/0` sends all non‑matching traffic to default gateway router.
- **NAT / PAT(NAPT)**: Border‑router translates private RFC1918 addresses to public IP using port‑tracking. Saves public IPv4 pool, implicitly blocks unsolicited inbound connections from internet. Port‑forwarding required to expose internal services externally.

## Challenges & Observations
> - `ping` failing is not definitive host‑down proof — many sysadmins block ICMP at firewalls.
> - ARP only works **on same local broadcast domain**. ARP cannot resolve MAC for hosts on remote different networks; traffic goes via gateway instead.
> - PAT (Port Address Translation) is what real‑home‑routers run; plain NAT without port tracking is rarely deployed.
> - Rogue DHCP server is a powerful local‑network attack vector, handing‑out malicious DNS/gateway to all DHCP‑clients.

## Useful Notes
> Networking Essentials Cheat‑Sheet
```bash
# View ARP cache
arp -a          # Windows
arp -n          # Linux

# View routing table
route print     # Windows
ip route        # Linux

# ICMP diagnostic tools
ping target
tracert target      # Windows
traceroute target   # Linux
```
> DHCP DORA: Discover → Offer → Request → Acknowledge
> ARP: L3 IP → L2 MAC (local‑segment only)
> NAT‑PAT: private‑IP:port ↔ public‑IP:port translation table

## Personal Takeaways
> These behind‑the‑scene protocols are frequently seen in PCAP captures and network logs for SOC analysts. Understanding DHCP, ARP, ICMP, routing and NAT helps you reconstruct network activity and spot suspicious behaviour such as ARP‑poisoning or rogue DHCP servers during IR investigations.
