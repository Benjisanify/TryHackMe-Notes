# TryHackMe: Tcpdump: The Basics
> Room URL: https://tryhackme.com/room/tcpdump
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Tcpdump‑CLI‑Packet‑Capture‑BPF‑Filters‑PCAP‑Analysis

## Room Goal
Learn `tcpdump` — the classic command‑line packet capture tool built on the `libpcap` library. Perform live traffic capture, read saved `.pcap` files, apply BPF (Berkeley Packet Filter) filters, control output display options. Hands‑on deployable Linux VM with pre‑supplied `traffic.pcap` for lab exercises. Critical skill for SOC / IR analysts working on headless Linux servers without GUI Wireshark.

## Prerequisites
- Completed Networking series + Wireshark: The Basics
- Understand TCP/IP protocols, TCP flags, ports, IP addressing
- Lab VM credentials:
  - Username: `user`
  - Password: `THM123`
- Connect over SSH or use in‑browser terminal. Root/sudo privileges required for packet capture.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: `tcpdump` is lightweight CLI packet analyser for Unix‑like systems; foundation library `libpcap` is also used by Wireshark. Great for capturing / inspecting traffic on headless servers where no GUI is available.
- Learning Objectives:
  - Capture live network packets and write output to `.pcap` save‑files
  - Construct BPF filter expressions to select traffic of interest
  - Use command‑line flags to customise how packet data gets displayed
- Start lab VM; mark task finished.

### Task 2 — Basic Packet Capture
Core essential `tcpdump` flags:
| Flag | Purpose |
|---|---|
| `-i <iface>` | Select network interface for capture (`eth0`, `lo`) |
| `-w file.pcap` | **Write** captured packets to pcap file (no screen output) |
| `-r file.pcap` | **Read** existing saved pcap file for analysis |
| `-c N` | Capture / process only N packets then exit |
| `sudo` | Packet capture requires root privileges! Cannot run as regular‑user without sudo.

Basic example commands:
```bash
# Live capture on eth0 interface
sudo tcpdump -i eth0

# Capture and save packets to pcap file
sudo tcpdump -i eth0 -w capture.pcap

# Read‑back existing pcap file for analysis
tcpdump -r traffic.pcap

# Read only first 10 packets from pcap
tcpdump -r traffic.pcap -c 10
```

> Important: `-w` writes raw packet bytes to disk; you will **not see human‑readable output in terminal** while capturing. Use `-r` to read and inspect saved captures.
Lab workflow:
1. Practice live capture on VM interfaces.
2. Write capture to pcap file, then read it back.
3. Work with the pre‑provided `traffic.pcap` lab file.
- Answer basic capture lab‑questions; mark task done.

### Task 3 — Filtering Expressions (BPF Filters)
Berkeley Packet Filter (BPF) syntax used by tcpdump for selecting traffic. Filters can be applied for **live capture OR when reading existing pcap files**.

Common primitive filters:
```bash
# Protocol filters
tcpdump icmp -r traffic.pcap
tcpdump arp -r traffic.pcap
tcpdump udp -r traffic.pcap
tcpdump tcp -r traffic.pcap

# Host filters
tcpdump host 10.10.10.5 -r traffic.pcap
tcpdump src host 10.10.10.5    # source IP
tcpdump dst host 10.10.10.6    # destination IP

# Port filters
tcpdump port 53 -r traffic.pcap
tcpdump src port 22
tcpdump dst port 80
```

**Logical operators**:
- `and` / `&&`
- `or` / `||`
- `not` / `!`

Example combined filter:
```bash
# Show DNS traffic coming from 192.168.1.10
tcpdump -r traffic.pcap 'host 192.168.1.10 and port 53'
```
> Complex filter expressions are best wrapped inside single quotes `' '`.
Lab workflow:
1. Apply protocol, host, port filters on `traffic.pcap`.
2. Combine multiple filter conditions with logical operators.
3. Count matching packets piping output into `| wc -l`.
- Answer filtering investigative lab‑questions; mark task complete.

### Task 4 — Advanced Filtering
1. **Packet size filtering**
    - `greater <len>`: match packets whose length >= given value
    - `less <len>`: match packets whose length <= given value
    ```bash
    tcpdump -r traffic.pcap greater 15000
    ```

2. **TCP Flag filtering** — access raw TCP header bits with `tcp[tcpflags]`
    Flag constants available: `tcp‑syn`, `tcp‑ack`, `tcp‑rst`, `tcp‑fin`, `tcp‑push`

    - `==` strict equality: **only this single flag is set, no others**
    - `&` bitwise AND: at‑least this flag bit is present (other flags may also be on)

    Examples:
    ```bash
    # Packets with ONLY RST flag set
    tcpdump -r traffic.pcap "tcp[tcpflags] == tcp‑rst"

    # Any packet where SYN flag is present
    tcpdump -r traffic.pcap "tcp[tcpflags] & tcp‑syn != 0"
    ```
> This is extremely useful for hunting TCP handshake / reset behaviour in IR investigations.
Lab workflow:
1. Filter packets by size thresholds.
2. Write filters matching specific TCP flag combinations on lab pcap.
- Answer advanced‑filter lab‑questions; mark task finished.

### Task 5 — Displaying Packets
Output formatting flags to change what tcpdump prints to terminal:

| Flag | Function |
|---|---|
| `-n` | **No DNS resolution**: show raw IP addresses (avoids slow DNS lookups) |
| `-nn` | No DNS + no port‑name resolution (show raw port numbers only) |
| `-e` | Include layer‑2 Ethernet header (shows MAC addresses) |
| `-X` | Print packet payload as **hex + ASCII** (great for reading plain‑text payloads) |
| `-XX` | Hex+ASCII including full Ethernet header |
| `-v` / `-vv` / `-vvv` | Increase verbosity level for richer protocol‑header details |
| `-S` | Show absolute TCP sequence numbers (instead of default relative numbers) |

Example combined flags:
```bash
# Read pcap, no DNS lookup, show hex/ascii payload, only first 20 packets
tcpdump -r traffic.pcap -nX -c 20
```

> Best‑practice habit: always use `-n` for analysis work to avoid delays caused by DNS lookups.
Lab workflow:
1. Experiment with different display‑flags on lab `traffic.pcap`.
2. Use `-X` to inspect plain‑text payload content inside captured packets.
- Answer display‑option lab‑questions; mark task done.

### Task 6 — Conclusion
Recap of room key points:
- `tcpdump` is CLI packet capture built on libpcap; **sudo/root required** for live capture.
- Core flags: `-i` interface, `-w` write pcap, `-r` read existing pcap, `-c` stop after N packets.
- BPF filter expressions: filter by protocol, host IP, port, packet size, raw TCP‑header flags. Use logical `and / or / not`.
- Display formatting flags: `-n/-nn` turn off name resolution; `-e` ethernet headers; `-X` hex+ASCII payload view; `-v/vvv` verbosity; `-S` absolute TCP sequence numbers.
- Works well on headless Linux servers where Wireshark GUI cannot run.
- Reading‑only conclusion task; mark finished.

## What I Learned
- `tcpdump` needs root/sudo for live packet capture; `-w` saves raw packets to `.pcap` file, `-r` reads saved capture for offline analysis.
- BPF filter syntax lets you select traffic by protocol, source/destination host, port, packet size. Complex filters wrap inside single quotes. Logical operators `and / or / not`.
- Advanced filtering: match packet size (`greater` / `less`); inspect TCP flags via `tcp[tcpflags]` bitwise operations; strict equality `==` vs bitwise AND `&`.
- Display‑control flags:
  - `-n` disables DNS resolution, speeds up analysis.
  - `-X` prints hexadecimal plus ASCII payload to inspect packet content.
  - `-e` shows layer‑2 MAC addresses from ethernet header.
  - `-v / -vv / -vvv` increases verbosity of protocol headers.
  - `-S` shows absolute TCP sequence numbers instead of relative values.
- Great tool for IR on Linux servers without GUI; pcap files created by tcpdump can later be opened in Wireshark for GUI‑based deep‑dive analysis.

## Challenges & Observations
> - Do not forget sudo! Without root privileges tcpdump cannot capture live network traffic.
> - `-w` writes raw packet bytes to disk; you get no human‑readable output in terminal while capturing, must use `-r` to read file afterwards.
> - Always add `-n` during analysis; DNS resolution can slow down output and pollute results.
> - Distinguish `==` (exact match only this flag) vs `&` (at‑least this flag bit present) for TCP‑flag filtering, easy source of mistakes.

## Useful Notes
> Tcpdump Cheat‑Sheet
```bash
# Live capture
sudo tcpdump -i eth0
sudo tcpdump -i eth0 -w capture.pcap

# Read saved pcap
tcpdump -r traffic.pcap
tcpdump -r traffic.pcap -c 15

# Basic filters
tcpdump -r traffic.pcap icmp
tcpdump -r traffic.pcap host 10.0.0.1
tcpdump -r traffic.pcap port 53
tcpdump -r traffic.pcap 'host 10.0.0.1 and port 80'

# Advanced filters
tcpdump -r traffic.pcap greater 1500
tcpdump -r traffic.pcap "tcp[tcpflags] == tcp‑rst"

# Display flags examples
tcpdump -r traffic.pcap -n
tcpdump -r traffic.pcap -nXe
tcpdump -r traffic.pcap -nnvS
```
> Lab VM SSH credentials
- User: `user`
- Password: `THM123`

## Personal Takeaways
> Tcpdump is essential for incident‑response on headless Linux infrastructure where there is no desktop environment to run Wireshark GUI. BPF filter syntax is shared between many tools (tcpdump, Wireshark capture‑filters, suricata IDS). Mastering tcpdump complements Wireshark knowledge and expands options for network evidence analysis during IR investigations.
