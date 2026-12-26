# TryHackMe: Nmap: The Basics
> Room URL: https://tryhackme.com/room/nmap
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Nmap‑Host‑Discovery‑Port‑Scanning‑Version‑Detection‑Timing‑Output

## Room Goal
Learn **Nmap**, the industry‑standard open‑source network scanner. Perform host‑discovery to find live machines on network, port scanning to find listening services, service‑version detection, adjust scan timing templates, and manage different output formats. Hands‑on deployable target VM, run scans from AttackBox. Nmap is heavily used by both red‑team recon and blue‑team asset auditing.

## Prerequisites
- Networking fundamentals (TCP/IP, ports, ICMP)
- Completed previous networking / tcpdump / wireshark rooms
- Lab setup: Start AttackBox + deploy target VM, note `MACHINE_IP`. No special credentials required for scanning.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Nmap ("Network Mapper") is free open‑source utility for network exploration & security auditing. Core capabilities: discover live hosts, scan open ports, fingerprint service versions, OS detection, script scanning.
- Learning Objectives:
  - Host discovery: Identify which IP hosts are alive on the network
  - Port scanning: Discover open / filtered / closed ports on target
  - Service‑version detection: get software & version info running on open ports
  - Use timing templates to adjust scan speed / aggressiveness
  - Configure different output formats for scan‑results
- Start AttackBox and lab VM; mark task finished.

### Task 2 — Host Discovery: Who Is Online
Host discovery (`-sn` flag, "ping scan") — determine which hosts are up **without port‑scanning**. Nmap sends multiple probe packets (ICMP echo‑request, TCP SYN to common ports etc) to test if host responds.

Common host‑discovery flags:
| Flag | Purpose |
|---|---|
| `-sn` | Ping‑scan only; host discovery **no port scan** |
| `-PE` | ICMP Echo Request ping (standard ping) |
| `-PR` | ARP ping (very effective on local LAN segment) |

Example commands:
```bash
# Ping‑scan target IP, no port scan
nmap -sn MACHINE_IP

# Scan entire subnet for live hosts
nmap -sn 10.10.10.0/24
```

> Note: Some hosts / firewalls block ICMP ping replies; Nmap uses additional probes to detect live hosts to avoid false negatives. ARP ping (`‑PR`) works great on local LAN.
Lab workflow:
1. Run `-sn` host‑discovery against lab target IP.
2. Scan small subnet to find live hosts.
- Answer host‑discovery lab‑questions; mark task done.

### Task 3 — Port Scanning: Who Is Listening
Port states Nmap reports:
1. **Open**: Port has service actively listening for connections.
2. **Closed**: Port responds, but no service listening.
3. **Filtered**: Firewall blocks probes; Nmap cannot determine state.
4. Unfiltered / Open|Filtered: special states for UDP scans.

Default Nmap scan: runs **SYN half‑open scan (`‑sS`)** (requires root/sudo). SYN scan sends SYN packet; if SYN‑ACK received → port open; does **not** complete full TCP three‑way handshake.

Common scan types:
| Flag | Scan Type | Notes |
|---|---|---|
| `-sS` | SYN (Half‑open) scan | Default, sudo/root required, stealthy |
| `-sT` | Connect scan | Full TCP handshake, no root needed |
| `-sU` | UDP scan | Scan UDP ports (slower) |

Port‑specification arguments:
```bash
# Scan top‑1000 most common ports (Nmap default)
sudo nmap MACHINE_IP

# Scan specific single port
sudo nmap -p 80 MACHINE_IP

# Scan port‑range
sudo nmap -p 1‑1000 MACHINE_IP

# Scan all 65535 ports
sudo nmap -p‑ MACHINE_IP
```

Lab workflow:
1. Run default SYN scan against target VM.
2. Specify custom port lists / port‑ranges.
3. Observe open / closed / filtered port results.
- Answer port‑scanning investigative questions; mark task complete.

### Task 4 — Version Detection: Extract More Information
**Version detection (`‑sV`)**: Once open ports are found, probe the listening service to determine service name, software version, product info. This recon data helps find known vulnerabilities for exposed services.

Flags:
- `-sV`: Enable service version detection
- `‑‑version‑intensity <0‑9>`: Higher number = more aggressive probes (default 7)

Example:
```bash
sudo nmap -sV MACHINE_IP
```
> Output example: `80/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))`
Lab workflow:
1. Run scan with `-sV` against lab target.
2. Extract service name and version string from output for answering lab questions.
- Answer version‑detection lab‑questions; mark task finished.

### Task 5 — Timing: How Fast is Fast
Nmap provides **timing templates (`‑T0` … `‑T5`)** to adjust scan speed / aggressiveness. Balances speed vs accuracy / IDS‑evasion.

| Template | Mode | Description |
|---|---|---|
| `-T0` | Paranoid | Very slow, stealthy (IDS evasion) |
| `-T1` | Sneaky | Slow scan |
| `-T2` | Polite | Moderately slow, minimise network load |
| `-T3` | Normal | **Default timing template** |
| `-T4` | Aggressive | Fast, assumes good reliable network |
| `-T5` | Insane | Very fast; may lose accuracy / trigger alerts |

> Security note: `-T4` / `-T5` are fast but noisy; may trigger firewall / IDS alerts or miss results on lossy networks.
Lab workflow:
1. Test different timing templates against lab VM.
- Answer timing‑template knowledge‑check; mark task done.

### Task 6 — Output: Controlling What You See
Nmap supports multiple output formats to save scan results to file.

| Flag | Output format | Purpose |
|---|---|---|
| `-oN file.nmap` | Normal human‑readable text output | For reading by humans |
| `-oX file.xml` | XML output | Importable to tools like Metasploit, Zenmap |
| `-oG file.gnmap` | Grep‑able output | Easy for bash/grep parsing |
| `-oA basename` | All formats | Saves `.nmap`, `.xml`, `.gnmap` all at once |

Example commands:
```bash
# Save normal output
sudo nmap MACHINE_IP -oN scan_results.nmap

# Save ALL output formats
sudo nmap MACHINE_IP -oA target_scan
```
Lab workflow:
1. Run scan and save output using different format flags.
2. Locate saved output files on AttackBox filesystem.
- Answer output‑format lab‑questions; mark task complete.

### Task 7 — Conclusion and Summary
Recap room topics:
- `-sn`: Host discovery ping‑scan without port scanning.
- Port scanning: SYN scan `-sS` (root default), connect scan `-sT`, specify ports with `-p`. Port states: open / closed / filtered.
- `-sV`: Service version detection to enumerate software versions on open ports.
- Timing templates `-T0` to `-T5` adjust scan speed / aggressiveness; `-T3` Normal is default.
- Output flags: `-oN` normal, `-oX` XML, `-oG` grepable, `-oA` all formats.
- Reading‑only conclusion task; mark finished.

## What I Learned
- Nmap is a multi‑purpose network mapper for host discovery, port scanning, service fingerprinting.
- Host discovery: `-sn` ping‑scan finds live hosts without port scanning; ARP ping works well on local LAN. Firewalls may block ICMP ping.
- Port scanning:
  - SYN half‑open scan `-sS` is default (requires sudo/root); does not complete full TCP handshake.
  - `-sT` connect scan for environments without root privileges.
  - Port states: `open`, `closed`, `filtered`. Use `-p` to specify ports/ranges; `-p‑` scans all 65535 ports.
- `-sV` version detection probes open ports to retrieve service software versions for vulnerability recon.
- Timing templates `-T0`(Paranoid) up to `-T5`(Insane). Default `-T3 Normal`. Faster templates (`‑T4`/`‑T5`) are noisy and risk missing results.
- Output formats: normal `.nmap`, XML `.xml`, grep‑able `.gnmap`; `-oA` saves all three formats at once for further tool processing.

## Challenges & Observations
> - SYN scan (`‑sS`) requires root / sudo privileges; without root Nmap automatically falls back to connect scan `-sT`.
> - `-T5 Insane` is very fast but can cause missed results on congested networks.
> - Saving output as XML (`‑oX`) allows importing scan results into many security tools.
> - Firewalls may filter ping probes; host‑discovery may miss hosts that block ICMP.

## Useful Notes
> Nmap The Basics Cheat‑Sheet
```bash
# Host discovery (ping scan no port scan)
nmap -sn MACHINE_IP
nmap -sn 10.10.10.0/24

# Default SYN port scan (root/sudo required)
sudo nmap MACHINE_IP

# Specific ports
sudo nmap -p 80,443 MACHINE_IP
sudo nmap -p 1‑1000 MACHINE_IP
sudo nmap -p‑ MACHINE_IP

# Version detection
sudo nmap -sV MACHINE_IP

# Timing template example
sudo nmap -T4 MACHINE_IP

# Output formats
sudo nmap MACHINE_IP -oN scan.nmap
sudo nmap MACHINE_IP -oA target
```

## Personal Takeaways
> Nmap is fundamental tool for both red‑team reconnaissance and blue‑team asset inventory. Understanding host‑discovery, port states, version detection, timing and output formats is essential. Scan output can be saved in multiple formats for manual review or ingestion by other security tools. Always consider noise level when selecting timing templates in real‑world environments.
