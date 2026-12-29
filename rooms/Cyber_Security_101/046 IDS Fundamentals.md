# TryHackMe: IDS Fundamentals

> 
> Room URL: [https://tryhackme.com/room/idsfundamentals](https://tryhackme.com/room/idsfundamentals)
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Network‑Security‑IDS‑IPS‑Snort‑Signature‑Anomaly‑Detection‑NIDS‑HIDS
> Status: ✅ Completed
> Note: This is a **Premium‑only TryHackMe room**.

## Room Goal

Learn Intrusion Detection System (IDS) and Intrusion Prevention System (IPS) core concepts. Differentiate **HIDS / NIDS** deployment models and detection methodologies (signature‑based, anomaly‑based, hybrid). Work with **Snort**, the open‑source industry‑standard IDS/IPS. Cover Snort operating modes, rule syntax, configuration, CLI arguments. Hands‑on deployable Linux VM lab: write custom Snort rules, inspect live network traffic, analyse offline PCAP capture files, trigger alerts and retrieve the challenge flag. Builds on the Firewall Fundamentals room knowledge.

## Prerequisites

- Completed **Firewall Fundamentals**
- Basic TCP/IP networking understanding
- Lab: Deployable Linux VM with Snort pre‑installed; provides sample PCAP files for offline analysis.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — What Is an IDS

- Room overview
  - **IDS (Intrusion Detection System)**: Detects suspicious or malicious activity, generates security alerts; **does not block network traffic**.
  - **IPS (Intrusion Prevention System)**: Detects threats **and actively blocks** matching malicious traffic.
- Learning Objectives:
  - Distinguish IDS vs IPS
  - Understand HIDS / NIDS deployment types
  - Understand signature‑based, anomaly‑based, hybrid detection
  - Master Snort modes, rule syntax and command‑line usage
  - Complete practical lab with live traffic & PCAP analysis to obtain flag

> 
> Knowledge‑check answer: System that only detects threats without blocking: **IDS**

- Read introduction; mark task completed.

### Task 2 — Types of IDS

#### Deployment Types

1. **HIDS (Host‑based IDS)**
Runs on an individual endpoint host. Monitors local activity: file integrity changes, system logs, process execution.
2. **NIDS (Network‑based IDS)**
Positioned on network segment; inspects raw network packets traversing the wire.

#### Detection Methodologies

1. **Signature‑Based Detection**: Matches observed traffic against known threat signatures/rules. Fast and reliable for known threats; **cannot detect zero‑day / unknown attacks**.
2. **Anomaly‑Based Detection**: Creates baseline of normal behaviour; alerts when activity deviates from baseline. Can catch unknown threats, but generates higher volume of false positives.
3. **Hybrid‑Based Detection**: Combines signature‑based and anomaly‑based techniques for balanced detection capability.

> 
> Knowledge‑check answers:
> 1. Network‑segment deployed IDS: `NIDS`
> 2. Mixed signature + anomaly detection: `Hybrid`

- Review IDS types & detection approaches; mark task completed.

### Task 3 — IDS Example: Snort

Snort is popular open‑source IDS/IPS with three primary operating modes:

1. **Sniffer Mode**: Dump raw network packets directly to console output.
2. **Packet Logger Mode**: Write captured packets to disk as PCAP files.
3. **NIDS / IPS Mode**: Evaluate traffic against rule‑sets; generate alerts (NIDS) or drop packets (IPS prevention).

Key Snort file paths on Linux:

- Main configuration: `/etc/snort/snort.conf`
- Local custom rules: `/etc/snort/rules/local.rules`

**Snort rule syntax template**:

```
alert <protocol> <src_ip> <src_port> <> <dst_ip> <dst_port> (msg:"Alert‑Message"; sid:1000001; rev:1;)
```

Rule metadata fields inside parentheses:

- `msg`: Human‑readable alert text
- `sid`: Unique signature ID number
- `rev`: Rule revision version number

> 
> Knowledge‑check answers:
> 1. Print raw packets to console: `sniffer mode`
> 2. Rule revision field: `rev`

- Understand Snort modes & rule format; mark task completed.

### Task 4 — Snort Usage

Important Snort command‑line flags:

| Flag | Purpose |
| --- | --- |
| `-c <config>` | Load specified snort configuration file |
| `-i <interface>` | Listen for live traffic on target network interface |
| `-r file.pcap` | Read and analyse offline PCAP capture file |
| `-A console` | Print alerts directly to console |
| `-l <directory>` | Set log output directory |
| `-q` | Quiet mode; suppress startup banner |
| `-T` | Test / validate config and rules for syntax errors |

Example commands:

```
# Live monitoring on eth0
sudo snort -c /etc/snort/snort.conf -i eth0 -A console -q

# Analyse offline PCAP file
sudo snort -c /etc/snort/snort.conf -r sample.pcap -A console
```

> 
> Knowledge‑check answers:
> 1. Read PCAP file: `-r`
> 2. Validate rule‑set syntax: `-T`

- Study Snort CLI arguments; mark task completed.

### Task 5 — Practical Lab

Deploy the lab VM which comes pre‑configured with Snort and sample PCAP artifacts.

Lab workflow:

1. Edit `/etc/snort/rules/local.rules` to write custom Snort detection rules.
2. Validate rule syntax: `sudo snort -T -c /etc/snort/snort.conf`
3. Two lab exercises:
   - **Live traffic test**: Listen on loopback interface (`‑i lo`), generate test traffic (e.g ping), verify Snort triggers configured alerts.
   - **Offline PCAP analysis**: Load the provided sample PCAP file with `-r` flag; Snort processes historical capture and fires matching alerts.
4. Inspect generated alert output to locate and retrieve the challenge flag.

> 
> Lab tip: Always run syntax test (`‑T`) after editing custom rules to catch typos before running live monitoring.

- Complete both exercises, capture challenge flag; mark task completed.

### Task 6 — Conclusion

Recap:

- IDS detects threats and raises alerts only; IPS detects **and blocks** threats.
- Deployment: HIDS (host‑local monitoring) vs NIDS (network packet inspection).
- Detection methods: signature‑based (known threats), anomaly‑based (baseline deviation), hybrid combination.
- Snort 3 operating modes: sniffer, packet‑logger, NIDS/IPS rule‑based analysis.
- Snort rule structure, key configuration paths, essential CLI parameters.
- Hands‑on lab: write custom rules, validate syntax, inspect live traffic and analyse PCAP captures to retrieve flag.
- Reading‑only conclusion task; mark task completed.

## What I Learned

- **IDS**: detection‑only, generates alerts, does not drop traffic. **IPS**: detection + active blocking capability.
- **HIDS**: runs on individual host, monitors local files/logs/processes; **NIDS**: sits on network, inspects raw network packets.
- Detection techniques:
  - Signature‑based: matches known patterns, fast, blind to zero‑day attacks.
  - Anomaly‑based: baseline normal behaviour, detects unknown threats, higher false‑positive rate.
  - Hybrid: combines both approaches.
- Snort open‑source IDS/IPS three modes: sniffer, packet‑logger, NIDS/IPS rule evaluation mode.
- Snort rule components: action, protocol, source, destination ports/IPs plus metadata (`msg`, `sid`, `rev`).
- Critical CLI flags: `-c` config, `-i` interface, `-r` read pcap, `-T` syntax validation test.
- Practical lab workflow: edit local rules → test config → live traffic monitoring → offline PCAP analysis → extract challenge flag.

## Challenges & Observations
> - Always validate Snort rules with `-T`; one syntax error will prevent Snort from starting.
> - Signature‑based detection cannot catch brand‑new zero‑day attacks without updated rule‑sets.
> - Anomaly‑based detection produces many false positives and requires good baseline of normal environment behaviour.
> - NIDS sees only traffic visible to its network tap / span‑port; cannot inspect traffic encrypted end‑to‑end without decryption.
> - Room is premium‑only; requires deployable Linux VM for Task 5 lab work.

## Useful Notes

> 
> IDS Fundamentals Cheat‑Sheet

**Core definitions**

- IDS = Intrusion Detection System (alert‑only)
- IPS = Intrusion Prevention System (alert + block)
- HIDS = Host‑based IDS
- NIDS = Network‑based IDS

**Snort rule template**

```
alert <protocol> <src_ip> <src_port> <> <dst_ip> <dst_port> (msg:"Alert‑Message"; sid:1000001; rev:1;)
```

**Snort important commands**

```
# Test rule/config syntax
sudo snort -T -c /etc/snort/snort.conf

# Live traffic
sudo snort -c /etc/snort/snort.conf -i eth0 -A console -q

# Analyse pcap
sudo snort -c /etc/snort/snort.conf -r capture.pcap -A console
```
> 
> File paths
> - Config: `/etc/snort/snort.conf`
> - Local custom rules: `/etc/snort/rules/local.rules`

> 
> Lab note: Task 5 uses deployable Linux VM. Room is TryHackMe Premium‑only.

## Personal Takeaways

> This room gives solid practical introduction to IDS concepts using the industry‑standard Snort tool. Important distinction between detection‑only IDS and blocking‑capable IPS. Understanding signature vs anomaly detection shows strengths and weaknesses of each detection approach. Writing and validating Snort rules is foundational skill for blue‑team network‑defence work.
