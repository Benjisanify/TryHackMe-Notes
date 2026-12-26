# TryHackMe: Gobuster: The Basics
> Room URL: https://tryhackme.com/room/gobusterthebasics
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Web‑Recon‑Gobuster‑Dir‑DNS‑Vhost‑Wordlists‑SecLists

## Room Goal
Learn **Gobuster**, a fast Go‑based brute‑force enumeration tool for web reconnaissance. Master three primary operating modes:
1. `dir`: Directory & file brute‑force discovery on web servers
2. `dns`: Brute‑force DNS subdomains
3. `vhost`: Brute‑force virtual hosts (HTTP Host header scanning)

Hands‑on lab VM; AttackBox has Gobuster + SecLists wordlists pre‑installed. Learn wordlist selection, core command‑line flags, filter scan results, and practical enumeration workflows for penetration‑testing recon phase.

## Prerequisites
- Completed **Web Application Basics**
- Basic understanding of HTTP, DNS, virtual hosts
- Lab: AttackBox + deployable target VM (`MACHINE_IP`). SecLists path: `/usr/share/seclists/`

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Reconnaissance is critical early‑phase activity in web security assessments. Gobuster performs forced‑brute browsing to discover resources that are **not linked from public web pages**.
> Important distinction: Gobuster does **not find vulnerabilities**, it discovers attack‑surface (directories, files, subdomains, vhosts) for further manual testing.
- Learning Objectives:
  - Understand enumeration concept and wordlist usage
  - Use `dir` mode to brute‑force web directories/files
  - Use `dns` mode for subdomain discovery
  - Use `vhost` mode to brute‑force virtual hosts
  - Understand important command‑line flags for filtering scan output
- Read intro; mark task finished.

### Task 2 — Environment and Setup
- Gobuster pre‑installed on AttackBox / Kali Linux.
- Install command for Debian/Ubuntu: `sudo apt install gobuster`
- Wordlists location:
  - Directory lists: `/usr/share/seclists/Discovery/Web‑Content/`
  - DNS subdomain lists: `/usr/share/seclists/Discovery/DNS/`
- Deploy lab VM, note `MACHINE_IP`.
> Core concept: **Wordlist quality heavily impacts scan results**. Bigger ≠ always better; pick wordlist matching your target scenario.
- Prepare lab environment; mark task done.

### Task 3 — Gobuster: Introduction
Gobuster operates in distinct **modes**; you must specify mode as first argument.
Three primary modes covered in this room:
1. `dir` — Directory / file brute‑force against web‑server
2. `dns` — DNS subdomain brute‑force via DNS‑queries
3. `vhost` — Virtual‑host brute‑force by manipulating HTTP `Host` header

Common global flags (valid for most modes):
| Short | Long | Purpose |
|---|---|---|
| `-w` | `--wordlist` | Path to wordlist file (**mandatory**) |
| `-u` | `--url` | Target URL (must include `http://` / `https://`) |
| `-t` | `--threads` | Concurrent threads count |
| `-o` | `--output` | Save scan results to output file |
| `-q` | `--quiet` | Suppress startup banner |

> Important: Gobuster **does not auto‑recurse**. Finding `/admin` will **not** automatically scan `/admin/*`; you need to launch separate scan pointing to discovered sub‑path.
- Review modes & global flags; mark task complete.

### Task 4 — Use Case: Directory and File Enumeration (`dir` mode)
`dir` mode: Brute‑force paths against target web‑server URL, detect existing directories and files by HTTP status‑codes (200,301,302 etc).

Critical `dir`‑mode specific flags:
| Flag | Description |
|---|---|
| `-x` | File extensions e.g `php,txt,html,bak` to brute‑force file names |
| `-r` | `--follow‑redirect`; follow HTTP redirect responses |
| `-k` | `--no‑tls‑validation`; skip SSL certificate checks (self‑signed certs) |
| `-c` | Add cookies to every HTTP request (for authenticated areas) |
| `-H` | Add custom HTTP headers |

Basic dir‑mode syntax example:
```bash
# Basic directory scan
gobuster dir -u http://MACHINE_IP -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-small.txt

# Scan for .php,.txt,.html files with -x extension flag
gobuster dir -u http://MACHINE_IP -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-small.txt -x php,txt,html
```

Lab workflow:
1. Run `dir` mode scan against lab target IP.
2. Note discovered directories / files; visit interesting paths in browser to retrieve flag.
> Common pitfall: Always include protocol (`http://`), scan will fail if you supply bare IP without scheme.
- Perform directory brute‑force, retrieve flag from discovered resource; mark task finished.

### Task 5 — Use Case: Subdomain Enumeration (`dns` mode)
`dns` mode: Perform DNS queries to brute‑force **DNS‑registered subdomains** for given base‑domain.
> Note: This queries DNS servers; it does **not** send HTTP web‑requests.

Important dns‑mode flags:
| Flag | Description |
|---|---|
| `-d` | `--domain` base target domain e.g `tryhackme.thm` |
| `-i` | `--show‑ips` display resolved IP addresses for discovered subdomains |
| `-r` | Custom DNS resolver server |

Syntax example:
```bash
gobuster dns -d lab.thm -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -i
```

> Difference: DNS subdomains exist in public DNS records; virtual‑hosts (`vhost` mode) are web‑server configuration only and may have zero public DNS entries.
Lab workflow: Run dns‑mode scan against lab domain, enumerate subdomains, collect answers for room questions.
- Complete dns‑mode lab exercise; mark task done.

### Task 6 — Use Case: Vhost Enumeration (`vhost` mode)
Virtual‑host brute‑force: Send HTTP requests to target IP, brute‑force different values inside the HTTP `Host:` header. Many web‑servers host multiple websites on single IP address via virtual hosts; these sites may **not have public DNS records**.

Important vhost‑mode flags:
| Flag | Description |
|---|---|
| `--domain` | Base domain name to append |
| `--append‑domain` | Append base‑domain to each wordlist entry (almost always required) |
| `--exclude‑length` | Filter false‑positive responses by response body‑length (critical filter) |

Syntax example:
```bash
gobuster vhost -u http://MACHINE_IP -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt --domain lab.thm --append-domain --exclude-length 220-280
```

> Lab note: Discovered vhost entries need to be added into `/etc/hosts` file on AttackBox before you can browse them in browser.
Lab workflow:
1. Run `vhost` mode scan on lab target.
2. Identify valid virtual host from filtered output.
3. Add entry to `/etc/hosts` and browse vhost website to retrieve final flag.
- Complete vhost enumeration lab steps, capture flag; mark task complete.

### Task 7 — Conclusion
Recap room topics:
1. **`dir` mode**: Brute‑force web directories/files; `-x` for file extensions, `-r` follow redirects, **no automatic recursion**.
2. **`dns` mode**: Brute‑force DNS registered subdomains via DNS lookups (`-d` for base domain).
3. **`vhost` mode**: Brute‑force HTTP Host header for web‑server virtual‑hosts; use `--append‑domain` and `--exclude‑length` for filtering noise/false positives.
- Wordlist selection is key to successful recon; SecLists collection is standard resource for web recon wordlists.
- Output can be saved to file using `-o` flag for later review.
- Gobuster is noisy tool, generates many log entries on target server; for real‑world engagements use `--delay` to slow down requests.
- Reading‑only conclusion task; mark finished.

## What I Learned
- Gobuster is fast brute‑force enumeration tool for web recon, three major modes: `dir`, `dns`, `vhost`. It discovers attack‑surface (paths/subdomains), it does **not find vulnerabilities**.
- `dir` mode: brute‑force directories/files on web‑server; `-x` specify file extensions; **no auto‑recursion**, must manually rescan discovered sub‑directories. Always include full URL scheme `http://` / `https://`.
- `dns` mode: brute‑force DNS subdomains via DNS‑queries (no HTTP traffic). Use `-i` flag to show resolved IP addresses.
- `vhost` mode brute‑forces HTTP `Host` header to find virtual‑host websites hosted on same IP that may lack public DNS records. Use `--append‑domain` and `--exclude‑length` to filter massive amounts of false‑positive noise. Discovered vhost names need `/etc/hosts` entry to browse.
- Wordlist quality determines recon results; SecLists is standard wordlist repository for security testing.
- Key global flags: `-w` wordlist, `-u` url, `-t` threads, `-o` save output file, `-q` quiet mode.
- Gobuster generates large volume of requests, very noisy on target logs; use `--delay` for slower rate in real‑world assessments.
- Critical distinction: **DNS subdomains (DNS records) vs Virtual‑Hosts (web‑server config, may not exist in DNS)**.

## Challenges & Observations
> - `gobuster dir` will **not recurse into found directories automatically**. If you find `/admin`, you must launch new scan pointing at `‑u http://ip/admin`.
> - `vhost` mode produces huge amount of false‑positives; always use `--exclude‑length` filtering to eliminate noise.
> - For vhost results you **must add hostname‑to‑IP mapping into /etc/hosts** before you can browse discovered virtual‑host website.
> - Don’t forget protocol scheme (`http://`) for `-u` argument; scan will immediately fail on bare IP address.
> - `dns`‑mode makes DNS queries only; it will **not make HTTP connections** to discovered subdomains.

## Useful Notes
> Gobuster Cheat‑Sheet
```bash
# dir mode — directory/file brute‑force
gobuster dir -u http://MACHINE_IP -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-small.txt
gobuster dir -u http://MACHINE_IP -w wordlist.txt -x php,txt,html,bak -r -k

# dns mode — subdomain brute‑force
gobuster dns -d lab.thm -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -i

# vhost mode — virtual host brute‑force
gobuster vhost -u http://MACHINE_IP -w subdomain-wordlist.txt --domain lab.thm --append-domain --exclude-length 200-300

# global: save output to file
gobuster dir -u http://MACHINE_IP -w wordlist.txt -o scan‑results.txt
```

> Important paths (AttackBox/Kali):
> - Web‑content wordlists: `/usr/share/seclists/Discovery/Web‑Content/`
> - DNS subdomain wordlists: `/usr/share/seclists/Discovery/DNS/`

> Mode quick‑reference
| Mode | Purpose |
|---|---|
| `dir` | Web directories & files brute‑force (HTTP requests) |
| `dns` | DNS subdomain brute‑force (DNS‑queries only) |
| `vhost` | Virtual‑host brute‑force (manipulate HTTP Host header) |

## Personal Takeaways
> Gobuster is a foundational web‑recon tool used in the early reconnaissance phase of web‑app penetration‑testing. Understanding difference between `dir` / `dns` / `vhost` modes is critical, especially distinguishing DNS‑registered subdomains from web‑server virtual‑hosts which may have zero public DNS records. Always remember Gobuster discovers potential attack‑surface; you must manually investigate every finding for actual vulnerabilities. Be mindful that brute‑force scanning is noisy and will trigger logs on target systems.
