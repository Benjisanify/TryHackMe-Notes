# TryHackMe: Wireshark: The Basics
> Room URL: https://tryhackme.com/room/wiresharkthebasics
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Wireshark‑PCAP‑Packet‑Analysis‑Filters

## Room Goal
Get started with Wireshark, the industry‑standard GUI packet‑capture / PCAP analysis tool. Learn Wireshark UI layout, dissect packet layers, navigate captured traffic, and apply display filters. Work with pre‑provided PCAP capture files. This skill is essential for SOC and IR analysts investigating network evidence from packet captures.

## Prerequisites
- Completed the full four‑part Networking series (Concepts, Essentials, Core Protocols, Secure Protocols)
- Understand OSI/TCP‑IP layers, common network protocols
- Lab: Use TryHackMe AttackBox; Wireshark is pre‑installed, PCAP files provided inside the room.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Wireshark is open‑source packet analyser. You can capture live network traffic or load saved PCAP capture files to inspect every individual network frame/packet. For cybersecurity practitioners PCAP files are critical evidence during incident‑response investigations.
- Learning Objectives:
  - Become familiar with Wireshark main user‑interface layout
  - Dissect packet contents across multiple OSI layers
  - Navigate through large PCAP capture files
  - Use Wireshark display filters to isolate relevant traffic
- Read intro text; mark task finished.

### Task 2 — Tool Overview
Wireshark main UI has 5 primary panes:
1. **Filter Bar**: Input display filter expressions to show only matching packets.
2. **Packet List Pane**: Summary table of every captured packet; columns include No., Time, Source, Destination, Protocol, Length, Info.
3. **Packet Details Pane**: Layer‑by‑layer hierarchical breakdown for the *currently selected packet*. Expand each layer (Frame, Ethernet, IP, TCP, Application‑layer protocol).
4. **Packet Bytes Pane**: Raw hexadecimal + ASCII dump of the actual packet bytes.
5. **Status Bar**: Shows capture file statistics, total packets, filtered‑packet count, profile info.

Important file operations:
- Open saved capture: `File → Open` to load `.pcap` / `.pcapng` files.
> Difference: **Capture filter** (applied while capturing live traffic) vs **Display filter** (only hides packets in GUI, does not remove data from loaded PCAP file). This room focuses on **display filters**.
- Explore UI layout with sample PCAP; answer knowledge‑check questions; mark task done.

### Task 3 — Packet Dissection
Each captured packet contains multiple nested layers matching the OSI / TCP‑IP stack:
1. **Frame**: Physical / file metadata for the captured frame
2. **Ethernet (Layer2)**: Data‑link layer, source & destination MAC addresses
3. **IPv4 (Layer3‑Network)**: Source‑IP, destination‑IP, TTL, ID, flags
4. **TCP/UDP (Layer4‑Transport)**: Source port, destination port, sequence/ack numbers, flags(SYN, ACK etc.)
5. **Application Layer**: HTTP / DNS / TLS etc. application protocol payload.

Lab workflow:
1. Select a single packet inside Packet List pane.
2. Expand layers inside Packet Details pane to inspect each protocol header values.
3. Observe raw hex view in Packet Bytes pane.
4. Extract values such as source IP, destination port from packet details to answer investigative questions.
> Note: You can click a field value in Packet‑Details; the corresponding bytes will highlight in the hex‑bytes pane.
- Complete packet‑dissection lab‑questions; mark task complete.

### Task 4 — Packet Navigation
Working with large PCAP files; ways to navigate packets:
1. Scroll up / down in Packet List pane.
2. Go to specific packet number: `Edit → Go to Packet` or hotkey `Ctrl+G`, enter packet number.
3. Time‑based navigation: jump to time offset.
4. Follow TCP Stream: Right‑click TCP packet → `Follow → TCP Stream`. Reassembles full conversation between client and server as readable text (very useful for HTTP plain‑text sessions).

> `Follow TCP Stream` reassembles all related packets, reconstructs the full application‑level conversation flow. Works great for plain‑text protocols like HTTP, FTP.
Lab workflow:
1. Use `Ctrl+G` jump to specific packet numbers.
2. Use Follow TCP Stream to reconstruct HTTP conversation.
3. Extract information from reassembled stream to answer questions.
- Answer navigation‑related lab‑questions; mark task finished.

### Task 5 — Packet Filtering
**Display Filters**: Enter expressions in filter bar; press apply (green arrow). Only packets matching your expression are shown in GUI. The original PCAP file remains unchanged; packets are just hidden from view, not deleted.

Common filter syntax examples:
```wireshark
# Filter by IP address
ip.addr == 10.10.10.5

# Filter by source IP
ip.src == 10.10.10.5

# Filter by destination IP
ip.dst == 10.10.10.100

# Filter by TCP destination port
tcp.dstport == 80

# Show only HTTP traffic
http

# Logical operators: && AND, || OR, ! NOT
ip.addr ==10.10.10.5 && http
!dns
```

> Quick tip: Right‑click a field in Packet‑Details → `Apply as Filter` to auto‑generate filter expressions.
Lab workflow:
1. Write / apply display filters to reduce large PCAP down to only relevant packets.
2. Combine multiple conditions with boolean operators.
3. Isolate target traffic to answer investigative lab questions.
- Complete filtering lab‑questions; mark task done.

### Task 6 — Conclusion
- Recap room topics:
  - Wireshark five main UI panes: Filter‑bar, Packet‑List, Packet‑Details, Packet‑Bytes, Status‑bar.
  - Packet dissection: inspect each OSI layer headers in Packet‑Details pane; hex‑byte view.
  - Navigation: `Ctrl+G` jump‑to‑packet‑number; Follow TCP‑Stream reassembles full conversation.
  - Display filters: filter traffic for investigation; filters do **not** modify original loaded pcap file. Syntax for IP, port, protocol and boolean operators.
- Reading‑only conclusion task; mark finished.

## What I Learned
- Wireshark is primary open‑source tool for PCAP/packet analysis; can analyse live capture or saved `.pcap`/`.pcapng` files.
- Understand the five main UI panes and their purpose. Distinguish **display filter (post‑capture GUI‑only)** vs capture‑filter (applied during live recording).
- Dissect individual packets layer‑by‑layer: Frame → Ethernet → IP → TCP/UDP → Application protocol. Packet‑Bytes pane shows raw hex+ASCII of the frame.
- Navigation shortcuts: `Ctrl+G` jump to packet number; Follow TCP‑Stream reconstructs full plain‑text application conversation between two hosts.
- Display filter syntax: match IP addresses (`ip.addr`, `ip.src`, `ip.dst`), ports (`tcp.dstport`), protocol names (`http`, `dns`). Use boolean `&&` (AND), `||` (OR), `!` (NOT). Right‑click fields to auto‑generate filter statements.
- Display filters only hide packets in GUI; they never delete data from your original PCAP file.

## Challenges & Observations
> - Don’t confuse display‑filters with capture‑filters! Display filters do not alter the underlying pcap file.
> - Follow TCP Stream is extremely valuable for reading plain‑text HTTP/FTP sessions without manually scrolling hundreds of individual packets.
> - Double‑check filter syntax; Wireshark filter bar turns red when your expression contains syntax errors.
> - Selecting a value inside Packet‑Details pane highlights its corresponding bytes in the Packet‑Bytes hex view.

## Useful Notes
> Wireshark The Basics Cheat‑Sheet
```wireshark
# Common display‑filter examples
ip.addr == 10.10.10.1
ip.src == 10.0.0.5
ip.dst == 10.0.0.10
tcp.dstport == 80
http
dns

# Boolean logic
ip.addr == 10.10.10.1 && http
!dns
```
> Hot‑keys:
> - `Ctrl+G` → Go to packet number
> - Right‑click packet → Follow → TCP Stream
> File formats: `.pcap` / `.pcapng`

## Personal Takeaways
> PCAP analysis is a core IR / SOC skill. Wireshark lets you inspect raw network evidence. Mastering display‑filters and TCP‑stream reassembly allows you to extract meaningful information from huge packet capture files without manually inspecting every single packet. Knowledge builds directly upon the earlier networking‑concepts rooms.
