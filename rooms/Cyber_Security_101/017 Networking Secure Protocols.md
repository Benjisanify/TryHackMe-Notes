# TryHackMe: Networking Secure Protocols
> Room URL: https://tryhackme.com/room/networkingsecureprotocols
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Networking‑TLS‑SSH‑VPN‑SFTP‑FTPS

## Room Goal
Fourth and final room of the TryHackMe networking series. Learn how to secure originally plain‑text application‑layer protocols. Covers TLS/SSL, HTTPS, encrypted email variants(SMTPS/POP3S/IMAPS), SSH (replaces insecure Telnet), SFTP vs FTPS, and VPN tunnelling. Understand the CIA triad (Confidentiality, Integrity, Authenticity) for network communications. Critical knowledge for SOC analysts reading encrypted‑protocol logs and evaluating secure remote‑access solutions.

## Prerequisites
- Completed **Networking Concepts, Networking Essentials, Networking Core Protocols**
- Knowledge of plain‑text protocols: HTTP, FTP, SMTP, POP3, IMAP, Telnet
- Deploy lab VM + AttackBox for hands‑on exercises.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Many original network protocols transmit data in plain‑text. Attackers on the network can eavesdrop, alter data or impersonate servers. Security goals are the CIA triad:
    1. **Confidentiality**: Data can only be read by intended parties.
    2. **Integrity**: Data cannot be modified in‑transit without detection.
    3. **Authenticity**: Verify you are communicating with the genuine remote server, not an imposter.
- Two major security approaches covered in this room:
    1. Wrap existing plain‑text protocols inside **TLS** (adding suffix‑S: HTTPS, SMTPS, POP3S, IMAPS).
    2. **SSH**: Secure remote‑access protocol replacing Telnet, also provides secure file transfer and tunnelling.
    3. **VPN**: Build encrypted virtual tunnel over untrusted public internet for site‑to‑site or remote‑user access.
- Learning Objectives:
  - Understand TLS purpose and how it provides CIA‑triad protections
  - Learn TLS‑wrapped secure variants of HTTP, SMTP, POP3, IMAP
  - SSH functionality, replace insecure Telnet; SFTP file transfers
  - Differentiate SFTP and FTPS secure file‑transfer protocols
  - Understand VPN encrypted tunnel concept and real‑world use‑cases
- Start AttackBox and lab VM; mark task finished.

### Task 2 — TLS (Transport Layer Security)
**TLS (Transport Layer Security)** — formerly SSL (SSL is deprecated, do not use). Operates above TCP, provides confidentiality, integrity, authenticity for upper‑layer application protocols.
- **Confidentiality**: Encrypts payload so eavesdroppers cannot read traffic contents.
- **Integrity**: Cryptographic hashing detects tampered data.
- **Authenticity**: Uses digital certificates to verify server identity, mitigate MITM impersonation attacks.

> Common pattern: Append **S (Secure)** to original protocol name for TLS‑wrapped version:
> HTTP → HTTPS; SMTP → SMTPS; POP3 → POP3S; IMAP → IMAPS.

> Important: SSL is old and insecure; modern systems use TLS 1.2 / TLS 1.3.
- Answer TLS concept knowledge‑check questions; mark task done.

### Task 3 — HTTPS
**HTTPS = HTTP over TLS**, TCP port 443 (plain‑HTTP port 80).
- All HTTP request/response content (cookies, form‑submissions, URLs) are encrypted on the wire.
- Web‑server presents TLS certificate; browser validates certificate chain to confirm server authenticity.
- Without TLS (plain HTTP): passwords and session cookies travel readable in network captures.
> Lab exercise: Interact with HTTPS service on lab VM from AttackBox.
- Answer HTTPS lab‑questions; mark task complete.

### Task 4 — SMTPS, POP3S, IMAPS
Email protocols wrapped in TLS encryption:

| Secure Protocol | Plain‑text equivalent | Common TLS Port | Purpose |
|---|---|---|---|
| SMTPS | SMTP | 465 / 587 | Encrypted email sending / relaying |
| POP3S | POP3 | 995 | Encrypted email download |
| IMAPS | IMAP | 993 | Encrypted multi‑device email synchronisation |

> Port 587 uses STARTTLS: upgrade existing plain‑text SMTP connection into encrypted TLS session, separate from port 465 direct SMTPS.
- Answer secure‑email protocol questions; mark task finished.

### Task 5 — SSH (Secure Shell)
**SSH (Secure Shell)** — secure remote‑administration protocol, **TCP port 22**. Replaces completely insecure plain‑text Telnet (port 23).

SSH key features:
1. **Confidentiality**: Full session encryption; passwords and commands are never sent plain‑text.
2. **Host key authentication**: Client verifies server identity on first‑connect to prevent MITM attacks; warns if server host‑key changes.
3. Multiple authentication methods: password‑based or public‑key (SSH‑keys, preferred for security).
4. Additional capabilities: file transfer (SFTP), port‑forwarding / SSH‑tunnelling for securing other plain‑text protocols.

Basic SSH syntax:
```bash
ssh username@MACHINE_IP
```
> Lab: Connect to lab VM using SSH from AttackBox terminal.
- Answer SSH knowledge‑check; mark task done.

### Task 6 — SFTP and FTPS
Two different secure file‑transfer protocols; **do not confuse them**:

1. **SFTP (SSH File Transfer Protocol)**
    - Runs **over SSH on TCP port 22**. Re‑uses existing SSH connection.
    - Built‑in as part of SSH suite, no extra firewall ports required.
    - Client command: `sftp user@MACHINE_IP`

2. **FTPS (FTP‑over‑TLS)**
    - Original FTP protocol wrapped inside TLS. Uses control‑port 21 plus additional dynamic data ports.
    - Requires opening multiple ports on firewalls, more complex for network administration.

> Plain‑FTP (port 21) sends credentials in clear‑text and should be avoided. Prefer SFTP in most operational scenarios.
- Answer SFTP vs FTPS comparison questions; mark task complete.

### Task 7 — VPN (Virtual Private Network)
**VPN = Virtual Private Network**: Creates an **encrypted logical tunnel** over untrusted public internet infrastructure. Two primary deployment patterns:
1. **Site‑to‑Site VPN**: Connect whole office‑network branches across internet. Remote branch network appears logically part of main corporate LAN.
2. **Remote‑Access VPN**: Individual end‑user client connects into corporate internal network from home / public WiFi.

VPN security notes:
- All traffic inside tunnel is encrypted; outside observers on public internet cannot read inner payload.
- Two distinct use‑cases:
  1. Business: safely access private internal company resources over internet.
  2. Privacy‑focused consumer VPN: your traffic exits at VPN server IP; ISP cannot inspect tunnel‑inside traffic.
- Caveats: Not all VPNs forward full internet traffic; some only give access to corporate internal subnets. IP/DNS leaks can compromise privacy guarantees.

Common implementations: IPsec, OpenVPN, WireGuard.
- Answer VPN concept‑check questions; mark task finished.

### Task 8 — Closing Notes
Recap three major strategies for securing network traffic:
1. **Wrap existing protocols with TLS**: gives us HTTPS, SMTPS, POP3S, IMAPS.
2. **SSH**: Secure remote‑access replacing Telnet; includes SFTP for secure file‑transfer plus tunnelling capability.
3. **VPN**: Build encrypted virtual tunnels across untrusted public networks for site‑to‑site or remote‑user access.

> Key takeaway: Plain‑text protocols (Telnet, HTTP, FTP, SMTP‑25 without STARTTLS) expose credentials and data to anyone performing network sniffing. Always prefer encrypted variants for production usage.
- Reading‑only closing notes; mark finished.

## What I Learned
- CIA security triad for network traffic: **Confidentiality(encrypt)**, **Integrity(tamper‑detection)**, **Authenticity(verify peer identity)**.
- **TLS** (successor to deprecated SSL) sits on top of TCP, adds CIA protections. Many old protocols gain secure variant by adding‑S suffix.
  - HTTPS: HTTP+TLS port 443, replaces plain‑HTTP port 80.
  - SMTPS/POP3S/IMAPS: encrypted email protocols.
- **SSH (port 22)**: Secure replacement for insecure Telnet(port 23). Supports password and public‑key auth, host‑key MITM protection. Also provides SFTP file transfer and port‑forwarding tunnels.
- Distinction SFTP vs FTPS:
  - SFTP runs over existing SSH port 22, simpler firewall handling.
  - FTPS is original FTP wrapped with TLS, requires multiple dynamic data ports.
- **VPN**: Encrypted tunnel over untrusted internet. Two modes: site‑to‑site for connecting office‑LANs, remote‑access for individual users. VPN does not automatically guarantee privacy; watch for IP/DNS leaks.

## Challenges & Observations
> - SSL is obsolete, always use TLS 1.2/1.3; do not accept SSL connections.
> - Easy to mix‑up SFTP and FTPS. SFTP rides on SSH port 22, which is operationally much easier for firewall rules.
> - STARTTLS (port 587 email) upgrades an existing plain‑text connection to TLS, different from direct SMTPS port 465.
> - VPN is an encrypted tunnel, but not all VPN clients route your entire internet traffic; you must validate for leaks when privacy is your goal.

## Useful Notes
> Secure Protocols Cheat‑Sheet

| Protocol | Description | Port(s) |
|---|---|---|
| HTTPS | HTTP + TLS | 443 |
| SMTPS | SMTP + TLS | 465 / 587(STARTTLS) |
| POP3S | POP3 + TLS | 995 |
| IMAPS | IMAP + TLS | 993 |
| SSH | Secure shell remote access | 22 |
| SFTP | SSH‑based secure file transfer | 22 (re‑uses SSH) |
| FTPS | FTP wrapped inside TLS | 21 + dynamic data ports |

```bash
# SSH connect syntax
ssh user@MACHINE_IP

# SFTP file‑transfer over SSH
sftp user@MACHINE_IP
```

> Insecure legacy plain‑text protocols to avoid: Telnet(23), plain‑FTP(21), unencrypted‑HTTP(80).

## Personal Takeaways
> Almost all modern production network services rely either on TLS‑wrapped protocols or SSH/VPN tunnels. As a SOC analyst you must recognise which protocols are encrypted vs plain‑text, understand what risk plain‑text protocols introduce when observed in network logs or PCAP captures. This completes the four‑part TryHackMe networking fundamentals module.
