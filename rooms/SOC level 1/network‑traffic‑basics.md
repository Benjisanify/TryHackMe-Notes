# TryHackMe: Network Traffic Basics
> Room URL: https://tryhackme.com/room/networktrafficbasics
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / Network‑Traffic‑Analysis‑NTA / Wireshark‑Prerequisite / SAL1 Prep

## Room Goal
Learn **Network Traffic Analysis (NTA)** core concepts for SOC analysts. Understand what NTA is, its use‑cases for detection / incident‑response, inspect observable data across TCP/IP stack layers, differentiate traffic sources (endpoint vs intermediary) and traffic flows (North‑South / East‑West). Cover data‑collection methods: logs, full‑packet‑capture (TAP / SPAN port‑mirroring), flow‑metadata (NetFlow / IPFIX). Includes embedded static‑site practical exercise uncovering flags from simulated HTTP/DNS packet captures. No deployable VM; uses browser‑based simulation.

## Prerequisites
- Completed Pre‑Security & Networking Essentials
- Basic TCP/IP stack understanding
- No VM required; Task 5 contains embedded static‑site simulation (click View Site button)

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Network Traffic Analysis (NTA) is the practice of capturing, inspecting, correlating network data to gain visibility into communications. **NTA ≠ Wireshark** — Wireshark is *one tool*; NTA is a full process combining logs, deep‑packet‑inspection and flow statistics. Critical skill for SOC‑L1 analysts to spot deviations from normal baseline behaviour.
- Learning Objectives:
  - Define Network Traffic Analysis (NTA)
  - Understand what observables exist at each TCP/IP stack layer
  - Learn methods to collect network‑traffic data
  - Differentiate traffic sources and traffic‑flow categories
- Read intro text, mark task finished.

### Task 2 — What is the Purpose of Network Traffic Analysis?
Scenario example: DNS tunneling beaconing alert from host `192.168.1.16`. Firewall DNS‑logs show query metadata (IP, domain, timestamp) **but not the actual query payload content**. Full packet inspection reveals base64‑encoded C2 commands inside DNS TXT replies.

General NTA purposes:
1. Monitor network performance
2. Detect network anomalies (spikes, slow‑downs)
3. Inspect content of suspicious internal/external communications (DNS exfiltration, malicious file downloads, lateral‑movement)

SOC‑specific NTA use‑cases:
- Detect suspicious / malicious activity
- Reconstruct attack timelines during incident‑response
- Validate / verify triggered security alerts

> Technique: **DNS Tunneling** — smuggle C2 commands or exfiltrate data inside DNS query/reply payloads.
- Answer knowledge‑check question for DNS tunneling; mark task done.

### Task 3 — What Network Traffic Can We Observe?
Walk‑through observables per TCP/IP stack layer; logs only capture partial header fields — full‑packet‑capture is required to get payload and complete header details.

1. **Application Layer**
    - Application‑level headers + actual payload data.
    - Example HTTP response shows `Content‑Length:10485760` for a ZIP file download. Firewall/proxy logs record request headers **but not the binary ZIP payload**.

2. **Transport Layer (TCP / UDP)**
    - TCP headers contain source/dest port, flags, **sequence numbers**.
    - Sequence‑number anomalies are used to detect **Session Hijacking** attacks. Logs often omit sequence‑number values.

3. **Internet Layer (IP)**
    - IP‑header: src/dst IP, TTL, fragment‑offset.
    - **IP Fragmentation Attacks**: Overlapping fragment offsets can be used to evade IDS detection.

4. **Link Layer**
    - MAC‑address headers. Needed to investigate ARP poisoning / ARP spoofing attacks; standard logs do not show conflicting gratuitous‑ARP frames.

> Key attack recap table:
> - Session Hijacking → inspect TCP **sequence numbers**
> - IDS evasion → IP fragmentation (overlapping fragments)
> - ARP poisoning → inspect link‑layer ARP frames

- Answer task questions: ZIP byte‑size, fragmentation attack, TCP sequence‑numbers; mark task complete.

### Task 4 — Network Traffic Sources and Flows
#### Two traffic‑source categories
1. **Intermediary devices**: Firewalls, switches, routers, IDS/IPS, proxies. Traffic *passes‑through* them; they generate comparatively little of total bandwidth.
2. **Endpoint devices**: Servers, workstations, IoT, mobile devices. **Generate majority of network traffic**.

#### Two traffic‑flow categories
1. **North‑South**: Traffic crossing LAN‑firewall boundary (ingress / egress). Examples: HTTPS, DNS, SSH, VPN, SMTP, RDP. Heavily monitored.
2. **East‑West**: Internal‑only LAN traffic (including cloud‑LAN). Often under‑monitored; attackers leverage this for lateral‑movement.
    - Identity: Kerberos / LDAP / RADIUS
    - File‑access: SMB/CIFS
    - SMB requires **Kerberos** for authentication before establishing session.
    - Internal DNS, database connections, syslog, NetFlow/IPFIX.

> TLS = Transport Layer Security.
- Answer questions: endpoint devices, Kerberos, TLS full‑form; mark task finished.

### Task 5 — How Can We Observe Network Traffic?
Three primary data‑collection sources for NTA:
1. **Logs**: Vendor‑dependent partial event records (Syslog, Apache CLF logs). No universal logging standard. Syslog / SNMP used to forward logs to collectors. Limitation: logs do **not** contain full packet payload.

2. **Full Packet Capture (FPC)** — two capture methods:
    - **Network TAP**: Physical inline hardware, copies raw electrical/optical signals. Zero‑performance impact; no IP/MAC address required for the tap device.
    - **Port Mirroring (Cisco: SPAN)**: Switch software copies traffic from source‑port to monitoring‑destination‑port. Can also be done on virtual‑switches / cloud VPC traffic‑mirroring. Warning: high‑volume traffic may impact switch performance.

> FPC operational considerations: placement, massive storage‑requirements (1 Gbps ~10.8 TB/day), physical‑TAP vs SPAN performance trade‑offs.

Tools for full‑packet analysis: Wireshark, tcpdump, Snort, Suricata, Zeek.

3. **Network Flow Metadata** (no full‑packet payload; only flow metadata):
    - **NetFlow**: Cisco‑origin flow‑metadata protocol.
    - **IPFIX**: Vendor‑neutral IETF successor to NetFlowv9. Collects src‑ip, dst‑ip, ports, packet‑/byte‑counts without packet content. Used to spot C2, exfiltration, lateral‑movement.

**Embedded static‑site practical exercise**:
1. Click **View Site** button to open simulation lab.
2. Place TAP hardware in correct network‑position for two scenarios.
3. Extract two flags: one from simulated HTTP traffic, second from DNS traffic.
> Flags follow format `THM{xxxx}`.
- Submit flags; mark task complete.

### Task 6 — Conclusion
- Recap NTA fundamentals: NTA is a process, not only Wireshark tooling. TCP/IP layers expose different observables. Collect evidence from logs, full‑packet‑capture (TAP / SPAN mirroring), or flow‑metadata (NetFlow / IPFIX). Distinguish endpoint/intermediary sources, North‑South / East‑West flows.
- Next room introduces hands‑on Wireshark practice. Mark task finished.

## What I Learned
- **NTA definition**: Network Traffic Analysis is the end‑to‑end process of capturing, correlating and inspecting network‑data; Wireshark is only one tool within NTA.
- DNS Tunneling: Threat actors embed C2/exfiltration data inside DNS query / reply payloads; firewall DNS logs alone are insufficient for detection.
- Each TCP/IP stack layer provides distinct observables; regular logs capture only partial header fields, full‑packet‑capture needed for payload and complete headers.
  - Session hijacking → inspect TCP sequence‑numbers
  - IDS evasion → overlapping IP fragment‑offset attacks
  - ARP poisoning → requires link‑layer ARP frame inspection
- Traffic sources: **Endpoints generate most network bandwidth**; intermediaries pass traffic but produce little volume.
- Flow types:
  - North‑South: cross‑firewall ingress / egress traffic.
  - East‑West: internal LAN traffic, frequent lateral‑movement attack ground, often poorly monitored. SMB sessions require Kerberos authentication.
- Three NTA data‑collection methods:
  1. Logs: partial metadata, vendor‑specific formats.
  2. Full‑Packet Capture: physical TAP (zero‑perf impact) vs port‑mirroring / SPAN (software copy). Storage requirements are very high for high‑speed links.
  3. Flow‑metadata: NetFlow / IPFIX; record conversation‑metadata without full packet payload.
- TLS = Transport Layer Security.

## Challenges & Observations
> Fill‑in personal notes here
> - Logs give you partial visibility only. To inspect actual payload you need full‑packet capture.
> - East‑West internal traffic is often under‑monitored, attackers abuse this for lateral‑movement.
> - Physical network TAP has no IP address, copies raw layer‑2 signals, no performance penalty unlike SPAN port‑mirroring under heavy load.
> - NetFlow / IPFIX give conversation metadata but **never the actual packet payload content**.

## Useful Notes
> Key terminology quick‑reference
| Item | Meaning |
|---|---|
| NTA | Network Traffic Analysis (process, not single tool) |
| DNS Tunneling | Hide C2/exfiltration inside DNS payloads |
| SPAN | Cisco name for port mirroring (software packet copy) |
| Network TAP | Physical inline hardware for zero‑impact full‑packet capture |
| NetFlow | Cisco‑origin flow‑metadata protocol |
| IPFIX | Open‑standard vendor‑neutral flow‑metadata (NetFlow successor) |
| North‑South | Traffic crossing LAN firewall boundary |
| East‑West | Internal LAN‑only traffic (lateral‑movement domain) |

## Personal Takeaways
> Network traffic analysis is a core SOC‑L1 skill. You must understand what visibility logs give you — and crucially what they **cannot show**.
> Different collection approaches (logs, full‑packet‑capture, flow‑metadata) each have trade‑offs for visibility, storage‑cost and performance.
> Real‑world detection often combines multiple data sources.
> 
