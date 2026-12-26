# TryHackMe: Networking Core Protocols
> Room URL: https://tryhackme.com/room/networkingcoreprotocols
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Networking‑DNS‑WHOIS‑HTTP‑FTP‑Email‑Protocols

## Room Goal
Third of four‑part networking series. Explore common application‑layer protocols: DNS, WHOIS, HTTP/HTTPS, FTP, and email protocols SMTP / POP3 / IMAP. Deployable lab VM + AttackBox for hands‑on practical exercises. Understand how these protocols function, typical ports, security‑relevant observations useful for threat‑hunting and incident‑response.

## Prerequisites
- Completed **Networking Concepts** and **Networking Essentials**
- Understand OSI / TCP‑IP model, TCP/UDP, port‑numbering
- Lab setup: Start AttackBox + deploy target VM, work from AttackBox terminal.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: This room covers widely‑used **application‑layer (TCP/IP application layer)** protocols. Many cybersecurity operations (recon, enumeration, threat hunting) interact directly with these protocols.
- Learning Objectives:
  - Understand DNS: domain‑name to IP resolution
  - Use WHOIS to gather domain registration metadata
  - Inspect HTTP / HTTPS web protocol behaviour
  - FTP for file transfers
  - Email protocols: SMTP (send mail), POP3 (download mail), IMAP (sync mail across devices)
- Boot AttackBox and lab VM; mark task finished.

### Task 2 — DNS: Remembering Addresses
**DNS (Domain Name System)** — human‑readable domain name ↔ machine‑readable IP address translation. Humans use `tryhackme.com`, computers use IP addresses.

Key DNS concepts:
1. **DNS Resolver**: Client‑side resolver that asks DNS servers for records.
2. Common DNS record‑types:
    | Record Type | Purpose |
    |---|---|
    | `A` | IPv4 address mapping (domain → IPv4) |
    | `AAAA` | IPv6 address mapping (domain → IPv6) |
    | `CNAME` | Canonical name; domain alias pointing to another domain |
    | `MX` | Mail exchange; email server for this domain |
    | `NS` | Name server; authoritative DNS server for zone |
    | `TXT` | Free‑form text records (SPF, DKIM security policies) |

3. DNS lookup utilities:
    - `nslookup`: basic DNS query tool
    - `dig`: flexible, detailed DNS query utility (preferred on Linux)

DNS process flow: Resolver → Recursive DNS server → Root server → TLD server → Authoritative nameserver → return answer back to client.

> Security relevance: DNS can be abused for data exfiltration / C2 (DNS tunneling). DNS poisoning / cache‑poisoning attacks redirect users to malicious sites.
- Answer DNS knowledge‑check questions; mark task done.

### Task 3 — WHOIS
**WHOIS**: Query protocol to retrieve domain‑name registration public metadata.
Information returned: domain registrar, registrant contact info, creation/expiry dates, authoritative name‑servers.

> Note: Many modern domains enable WHOIS privacy masking to hide personal contact details.
- Lab: run `whois <domain>` from AttackBox terminal.
- Answer WHOIS investigative questions; mark task complete.

### Task 4 — HTTP(S): Accessing the Web
**HTTP (Hypertext Transfer Protocol)** — unencrypted web traffic, **TCP port 80**.
**HTTPS**: HTTP wrapped inside TLS encryption, **TCP port 443**. Encrypts all traffic between client and web‑server.

Key HTTP concepts:
- HTTP methods (verbs): `GET` (retrieve resource), `POST` (submit data to server)
- Status‑codes:
  - 2xx: Success (`200 OK`)
  - 3xx: Redirection
  - 4xx: Client‑side error (`404 Not Found`)
  - 5xx: Server‑side error
- Headers: metadata in request / response (`Host`, `User‑Agent`, `Server` banner etc.)
- Telnet / netcat can manually craft raw HTTP requests (as practised in Networking Concepts room).

> Security note: HTTP sends everything plain‑text (cookies, form‑data). HTTPS TLS encryption prevents eavesdropping and MITM tampering. Web‑server banners reveal software‑version; valuable recon for attackers.
- Lab: perform manual HTTP inspection against lab VM web‑service; answer banner‑related questions; mark task finished.

### Task 5 — FTP: Transferring Files
**FTP (File Transfer Protocol)** — for uploading / downloading files to remote server.
- Default control port: **TCP 21**. Separate data‑channel for file transfers (active / passive modes).
- ⚠️ Standard FTP sends credentials and file content **unencrypted in clear‑text**.
- Secure alternative: **SFTP (SSH File Transfer Protocol, port 22)** or **FTPS (FTP over TLS)**.

> Security warning: Plain FTP is insecure; credentials can be captured in network captures.
- Lab: interact with lab VM FTP service; answer FTP‑related questions; mark task done.

### Task 6 — SMTP: Sending Email
**SMTP (Simple Mail Transfer Protocol)** — used **to send / relay email messages between mail servers**. Default port **TCP 25**.
- Mail client submits outgoing mail to SMTP server, server relays message to recipient’s mail‑server.
- Extensions: SMTPS (SMTP over TLS for encryption, ports 465 / 587).

> Recon note: Some SMTP servers support `VRFY` command to enumerate valid usernames on mail server.
- Answer SMTP concept‑check questions; mark task complete.

### Task 7 — POP3: Receiving Email
**POP3 (Post Office Protocol v3)** — retrieve emails **from mail‑server down to local client**. Port **TCP 110** (plain‑text); POP3S over TLS port 995.
Typical workflow: Download messages to local device; by default messages get **deleted from mail‑server** after download. Good for single‑device mail access.
- Answer POP3 knowledge‑check; mark task finished.

### Task 8 — IMAP: Synchronizing Email
**IMAP (Internet Message Access Protocol)** — synchronise email between multiple client devices and mail‑server. Port **TCP 143** plain‑text; IMAPS TLS port 993.
- Emails **remain stored on mail‑server**. Changes (read / delete / flag) sync across all connected devices (phone, laptop, webmail). Preferred modern email protocol over POP3 for multi‑device usage.

| Email Protocol | Purpose | Default Plain‑Text Port | TLS‑Encrypted Port |
|---|---|---|---|
| SMTP | Send / relay mail | 25 | 465 / 587 |
| POP3 | Download mail to client | 110 | 995 |
| IMAP | Sync mail across devices | 143 | 993 |

- Answer IMAP comparison questions; mark task done.

### Task 9 — Conclusion
- Recap covered application‑layer protocols:
  - DNS: domain‑name ↔ IP resolution; record‑types A,AAAA,CNAME,MX,NS,TXT; tools `dig` / `nslookup`.
  - WHOIS: query public domain registration metadata.
  - HTTP(80) / HTTPS(443): web protocol; request methods, status‑codes, headers; HTTPS adds TLS encryption.
  - FTP(21): file transfer, plain‑text insecure; use SFTP/FTPS instead.
  - Email suite: SMTP send mail, POP3 download‑and‑delete mail, IMAP keep‑mail‑on‑server multi‑device sync.
- Reading‑only conclusion task; mark finished.

## What I Learned
- **DNS**: Translate human‑readable domain‑names to machine‑IP addresses. Important record‑types A, AAAA, CNAME, MX, NS, TXT. Tools: `dig`, `nslookup`. Threats include DNS tunneling, cache poisoning.
- **WHOIS**: Retrieve public domain registration metadata (creation date, registrar, name‑servers). Privacy masks often hide personal registrant details.
- **HTTP / HTTPS**: HTTP port 80 plain‑text; HTTPS port 443 TLS encrypted. Know request methods and HTTP status‑code classes. Server banners are useful recon data.
- **FTP**: TCP 21 for file transfers; plain‑text FTP transmits passwords unencrypted. Secure alternatives SFTP / FTPS.
- Email protocols:
  - SMTP (25): sending / relaying email.
  - POP3 (110): download mail locally, typically deletes copy from server.
  - IMAP (143): synchronise emails across multiple devices, mails stay stored on mail‑server.
  - TLS‑encrypted variants exist for all three email protocols on alternate ports.

## Challenges & Observations
> - Do not confuse SFTP with FTPS: SFTP runs over SSH port 22; FTPS is FTP wrapped in TLS.
> - POP3 deletes mail from server by default, IMAP leaves mail on server for multi‑device sync.
> - DNS is not just browsing web; adversaries abuse DNS for C2 and data exfiltration (DNS tunneling).
> - Old SMTP `VRFY` command can enumerate valid user accounts on mail servers; many servers disable it today.

## Useful Notes
> Core Application‑Layer Protocols Cheat‑Sheet
```bash
# DNS lookup tools
dig tryhackme.com
nslookup tryhackme.com

# WHOIS lookup
whois tryhackme.com
```

| Protocol | Primary Function | Plain‑Text Port | TLS‑Port |
|---|---|---|---|
| DNS | Domain‑IP resolution | UDP 53 | — |
| HTTP | Web unencrypted | TCP 80 | — |
| HTTPS | Web TLS encrypted | — | TCP 443 |
| FTP | File transfer | TCP 21 | — |
| SMTP | Send / relay email | TCP 25 | 465 / 587 |
| POP3 | Download email | TCP 110 | 995 |
| IMAP | Sync email multi‑device | TCP 143 | 993 |

## Personal Takeaways
> Application‑layer protocols are where most user‑level network activity happens. As a SOC analyst you will regularly encounter DNS, HTTP, and email protocol logs during investigations. Knowing port numbers, protocol behaviour and security weaknesses helps you spot anomalies and malicious activity in logs and PCAP captures.
