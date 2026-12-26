# TryHackMe: Networking Concepts
> Room URL: https://tryhackme.com/room/networkingconcepts
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Networking‑OSI‑TCPIP‑IP‑Subnet‑TCP‑UDP‑Telnet

## Room Goal
Learn foundational networking knowledge: ISO‑OSI 7‑layer model, TCP/IP 4‑layer stack, IPv4 addressing & private RFC1918 ranges, subnets & subnet masks, routing, TCP vs UDP transport‑layer protocols, packet encapsulation. Hands‑on lab using `telnet` to manually interact with TCP‑based services (echo, daytime, HTTP). This knowledge underpins SOC, IR, offensive security work.

## Prerequisites
- Basic familiarity with IP addresses and port numbers
- Use TryHackMe AttackBox for lab exercises
- Deploy lab VM; no credentials required for telnet testing, use `MACHINE_IP` target address

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: First room of the four‑part networking series. Build core networking fundamentals required for cybersecurity work.
- Learning Objectives:
  - Understand the 7‑layer ISO‑OSI conceptual networking model
  - Learn TCP/IP real‑world protocol stack and mapping against OSI
  - IPv4 addresses, subnets, subnet‑mask, routing and private IP ranges (RFC1918)
  - Compare connection‑oriented TCP and connection‑less UDP, port‑number ranges
  - Understand data encapsulation across network layers
  - Practical lab: use `telnet` to manually communicate with TCP‑services
- Read intro; mark task finished.

### Task 2 — OSI Model
**OSI (Open Systems Interconnection)** — ISO conceptual 7‑layer reference model for network communications, bottom‑up order Layer 1 to Layer 7.

| Layer # | Layer Name | Primary Purpose | Examples |
|---|---|---|---|
| 7 | Application | Services directly for end‑user applications | HTTP, HTTPS, FTP, DNS, SMTP |
| 6 | Presentation | Data encoding, compression, encryption | Unicode, MIME, JPEG/PNG |
| 5 | Session | Create / maintain / synchronise application‑level sessions | NFS, RPC |
| 4 | Transport | End‑to‑end process‑to‑process communication, segmentation | TCP, UDP |
| 3 | Network | Logical addressing & routing between different networks | IP, ICMP, IPSec |
| 2 | Data Link | Communication between nodes on same local segment | Ethernet(802.3), WiFi(802.11), MAC addresses |
| 1 | Physical | Raw physical transmission medium (bits as signals) | Copper cable, fibre, WiFi radio‑waves |

Mnemonic (bottom‑to‑top): **Please Do Not Throw Spinach Pizza Away**
- Layer 4 (Transport): end‑to‑end app communication
- Layer 3 (Network): routing packets across networks
- Layer 6 (Presentation): encode / decode application data
- Layer 2 (Data‑Link): transfer frames on same network‑segment
- Answer OSI knowledge‑check questions; mark task done.

### Task 3 — TCP/IP Model
Real‑world DoD‑developed protocol suite model (RFC 1122). Maps multiple OSI layers into single TCP/IP layers:

| TCP/IP Layer | Maps to OSI Layers | Protocols |
|---|---|---|
| Application | OSI 7 + 6 + 5 | HTTP, HTTPS, FTP, SSH, DNS |
| Transport | OSI 4 | TCP, UDP |
| Internet | OSI 3 | IP, ICMP, IPSec |
| Link | OSI 2 | Ethernet, WiFi |

> Note: RFC1122 TCP/IP model does **not** define a separate Physical (Layer 1). Some textbooks show expanded 5‑layer stack adding Physical layer at bottom.
- HTTP belongs to TCP/IP **Application layer**.
- TCP/IP Application layer covers **three OSI layers: 5,6,7**.
- Answer TCP/IP model questions; mark task complete.

### Task 4 — IP Addresses and Subnets
**IPv4**: 32‑bit address written as four decimal octets `A.B.C.D`, each octet `0‑255`.
- Network address: identifies subnet (e.g. `192.168.1.0`)
- Broadcast address: sends packet to *all hosts on subnet* (e.g. `192.168.1.255`)
- **Subnet Mask**: distinguishes network‑portion vs host‑portion of IP address. CIDR notation `/24` = `255.255.255.0`.

**RFC1918 Private IPv4 ranges (non‑routable on public internet, require NAT to go online):**
1. `10.0.0.0/8` → `10.0.0.0 – 10.255.255.255`
2. `172.16.0.0/12` → `172.16.0.0 – 172.31.255.255`
3. `192.168.0.0/16` → `192.168.0.0 – 192.168.255.255`

**Router (Layer 3 device):** forwards IP packets between different networks.

Useful commands:
- Linux: `ip a s` / `ifconfig` — show IP, netmask, broadcast
- Windows: `ipconfig`

> Invalid IPv4 octet value: cannot exceed 255 (example: `192.168.305.19` invalid).
- Answer IP/subnet lab questions; mark task finished.

### Task 5 — UDP and TCP (Transport Layer / Layer 4)
Port range: `1‑65535`; port 0 reserved.

**UDP (User Datagram Protocol)**
- Connection‑less: **no pre‑connection handshake**, no delivery‑guarantee, no acknowledgements. Fast, low‑overhead.
- Analogy: sending regular postal mail without delivery receipt.
- Unit of data: UDP datagram.

**TCP (Transmission Control Protocol)**
- Connection‑oriented: must establish connection via **Three‑Way Handshake**:
  1. Client → Server: `SYN`
  2. Server → Client: `SYN‑ACK`
  3. Client → Server: `ACK`
- Guarantees delivery, re‑transmits lost segments, sequence‑numbering, flow‑control.
- Unit of data: TCP segment.

> Three‑way handshake exclusive to TCP protocol. Ports total ~65 thousand (65535).
- Answer transport‑protocol questions; mark task done.

### Task 6 — Encapsulation
**Encapsulation**: Each layer adds its own header (sometimes trailer) to incoming data and passes it down to the next lower layer. On receiving host, process reverses (decapsulation), stripping headers upwards.

Encapsulation chain sending application data:
1. Application → Transport: add TCP/UDP header → **TCP segment / UDP datagram**
2. Transport → Internet(Network): add IP header → **IP packet**
3. Network → Link: add layer2 header/trailer → **Ethernet / WiFi frame**

Definitions:
- WiFi/Ethernet: data unit = **frame**
- UDP: data unit = **datagram**
- TCP: data unit = **segment**
- IP: data unit = **packet**

> Life‑of‑a‑packet walk‑through: browser HTTP request → TCP segment → IP packet → Ethernet frame → routed across internet, decapsulated at destination.
- Answer encapsulation questions; mark task complete.

### Task 7 — Telnet Practical Lab
Use `telnet` from AttackBox to open raw TCP connections to target VM services.
> ⚠️ Telnet sends all traffic in clear‑text; insecure for real remote‑administration, but excellent manual TCP testing tool.

Three test services on lab VM:
1. **Echo Server port 7**: echoes back whatever text you send
2. **Daytime Server port 13**: returns current date‑time then closes connection
3. **HTTP web‑server port 80**: web service, manually craft HTTP request

Telnet operation notes:
- Escape sequence `Ctrl + ]` → then `quit` to close telnet session.

Manual HTTP/1.1 request example inside telnet session:
```http
GET / HTTP/1.1
Host: telnet.thm

```
> HTTP 1.1 **requires Host header**; blank final line terminates request. HTTP 1.0 does not require Host header.

Lab workflow:
1. Start AttackBox and lab VM, note `MACHINE_IP`.
2. Test `telnet MACHINE_IP 7` echo service.
3. Test `telnet MACHINE_IP 13` daytime service.
4. Connect port 80, send manual HTTP GET request, extract web‑server banner and flag from response page.
- Answer telnet lab investigative questions; mark task finished.

### Task 8 — Conclusion
- Recap:
  - 7‑layer OSI conceptual reference model vs real‑world TCP/IP 4‑layer stack.
  - IPv4 addressing, CIDR subnets, RFC1918 private IP ranges, routing by layer‑3 routers.
  - Layer4: TCP(connection‑oriented three‑way‑handshake, reliable) vs UDP(connection‑less, fast no‑guarantees). Port numbers 1‑65535.
  - Encapsulation: each layer adds headers, data‑unit names: segment / datagram / packet / frame.
  - `telnet` for manual raw‑TCP interaction with network services.
- Reading‑only conclusion task; mark finished.

## What I Learned
- The OSI seven‑layer model is a conceptual reference, while TCP/IP is the real‑world implemented protocol suite used by the internet.
- OSI layer responsibilities: Layer 1 physical media; Layer 2 local‑segment frames & MAC addresses; Layer 3 IP routing between networks; Layer 4 transport (TCP/UDP); Layer5‑6‑7 session‑presentation‑application.
- IPv4 is 32‑bit four‑octet addresses; RFC1918 private address ranges cannot route on public internet and need NAT. Subnet masks / CIDR separate network‑part and host‑part of address.
- **TCP**: connection‑oriented, three‑way‑handshake, reliable delivery, re‑transmission, segments.
- **UDP**: connection‑less, no handshake, no delivery guarantee, low‑latency datagrams.
- Encapsulation: each layer adds headers as data travels down stack; receiving host decapsulates upwards. Know terminology: frame / packet / segment / datagram.
- `telnet` can create raw TCP connections to interact manually with any TCP port; it transmits everything plain‑text and is not fit for production remote‑admin, but great for security lab investigation and banner‑grabbing.

## Challenges & Observations
> - Confusing OSI vs TCP‑IP mapping; TCP/IP Application layer merges OSI Session, Presentation and Application layers all together.
> - Private RFC1918 IP addresses cannot traverse public internet directly — NAT translates private‑to‑public IP.
> - Remember data‑unit names: frame(L2), packet(L3‑IP), segment(TCP), datagram(UDP).
> - HTTP/1.1 mandates `Host` header, otherwise you get 400 Bad Request error in manual telnet‑based web‑requests.

## Useful Notes
> Networking Concepts Cheat‑Sheet
```bash
# Linux show network config
ip a s
ifconfig

# Windows show network config
ipconfig

# Manual TCP connect with telnet
telnet MACHINE_IP 7
telnet MACHINE_IP 13
telnet MACHINE_IP 80
# Escape telnet: Ctrl+], then type quit
```
> RFC1918 Private IPv4 ranges
- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

> OSI mnemonic (Layer 1‑7 bottom‑up): Please Do Not Throw Spinach Pizza Away

| Layer | Data‑Unit Name |
|---|---|
| L2 Data‑Link | Frame |
| L3 Network(IP) | Packet |
| L4 TCP | Segment |
| L4 UDP | Datagram |

## Personal Takeaways
> These networking fundamentals are absolute prerequisites for cybersecurity work. Every IDS/IPS, firewall, SIEM alert works based on these models. Understanding TCP three‑way‑handshake, encapsulation and private IP addressing helps you interpret PCAP captures and network logs during incident‑response.
