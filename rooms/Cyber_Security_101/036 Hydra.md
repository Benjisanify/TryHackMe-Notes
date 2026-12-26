# TryHackMe: Hydra
> Room URL: https://tryhackme.com/room/hydra
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Password‑Brute‑Force‑Hydra‑SSH‑Web‑POST‑Form‑Rockyou

## Room Goal
Learn and practise THC‑Hydra — popular online network login brute‑force tool. Perform brute‑force attacks against SSH service and a web‑based POST login form. Use the `rockyou.txt` wordlist to crack credentials for user `molly`. Retrieve two flags (one from web login, one from SSH shell). Understand online brute‑force concepts, wordlists, thread control, and `http‑post‑form` module syntax.

## Prerequisites
- Basic Linux command‑line knowledge
- Understand SSH and HTTP POST form authentication
- Lab: AttackBox (Hydra pre‑installed) + deployable target VM (`MACHINE_IP`). Wordlist path: `/usr/share/wordlists/rockyou.txt`.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Hydra Introduction
- Room overview: Hydra is an **online brute‑force login cracker**. It automates trying many password candidates from a wordlist against network services. Supports dozens of protocols: SSH, FTP, HTTP‑form‑login, RDP, MySQL and many more.
> Important real‑world lesson: Weak / default passwords are vulnerable to brute‑force attacks; always use strong unique passwords.
- Learning Objectives:
  - Understand what Hydra does and supported protocols
  - Use Hydra to brute‑force SSH logins
  - Use Hydra `http‑post‑form` module to attack web POST login page
  - Retrieve flags after obtaining valid credentials
- Read intro text; mark task finished.

### Task 2 — Using Hydra
Target VM runs two attack surfaces:
1. Web server on port 80: POST login form at `/login` for user `molly`. Failed login response contains string `Incorrect`.
2. SSH service port 22 for user `molly`.

Hydra core flags:
| Flag | Purpose |
|---|---|
| `-l username` | Single static username |
| `-L file` | List of usernames (multiple users) |
| `-P wordlist` | Password wordlist file (capital P) |
| `-p password` | Single static password (lowercase p) |
| `-t N` | Number of parallel threads (use `-t 4` for this lab to avoid rate‑limiting) |
| `-V / -v` | Verbose output, show each attempt |
| `-s port` | Specify non‑default service port |

#### 1) Brute‑force web POST‑form login (get flag 1)
Form details:
- Path: `/login`
- POST parameters: `username=^USER^&password=^PASS^`
- Failure indicator: `F=Incorrect` (string present in response for bad login)

Hydra command for web form:
```bash
hydra -l molly -P /usr/share/wordlists/rockyou.txt MACHINE_IP http-post-form "/login:username=^USER^&password=^PASS^:F=Incorrect" -V
```
- When found, use credentials to log‑in on web browser (`http://MACHINE_IP`) and collect **flag 1**.

#### 2) Brute‑force SSH login (get flag 2)
Hydra SSH syntax:
```bash
hydra -l molly -P /usr/share/wordlists/rockyou.txt MACHINE_IP -t 4 ssh
```
- After cracking SSH password, connect:
```bash
ssh molly@MACHINE_IP
```
- Once logged‑in read local flag file for **flag 2**.

> Lab notes:
> - AttackBox has `rockyou.txt` pre‑installed at `/usr/share/wordlists/rockyou.txt`.
> - `-t 4` lowers thread count; high thread values can trigger service rate‑limiting / lockouts.
> - `http‑post‑form` syntax breakdown: `path:post_parameters:F=failure_string`

- Perform both brute‑force attacks, capture flag 1 (web) and flag 2 (SSH); mark task complete.

## What I Learned
- **Hydra is an online brute‑force tool**: it sends real login attempts over network services, different from offline hash‑cracking tools like John‑the‑Ripper.
- Critical flags: `-l` single username, `-P` password wordlist, `-t` control parallel threads. Too many threads can trigger rate‑limiting or account lock‑out on target services.
- `http‑post‑form` module syntax for attacking web login pages: need login path, POST‑body template with `^USER^` / `^PASS^` placeholders, plus failure‑string marker `F=text`.
- `rockyou.txt` is classic real‑world password wordlist containing millions of common passwords.
- Online brute‑force prerequisites: you need to know either username or have username‑list; attack success heavily depends on password existing inside your wordlist.
- Two attack surfaces in lab: web application POST‑form login and SSH remote shell service. After cracking SSH you get interactive shell access on target host.

## Challenges & Observations
> - Distinguish `-p` (single password) vs `-P` (password wordlist file) — common typo mistake.
> - For web forms you must identify the exact failed‑login response string for `F=...` otherwise Hydra cannot tell success from failure.
> - High thread values (`‑t`) speed‑up brute‑force but risk triggering rate‑limits / brute‑force protections on target services.
> - Hydra works **online against live services**, not for cracking local hash‑files (use John‑the‑Ripper for offline hash cracking).

## Useful Notes
> Hydra Cheat‑Sheet
```bash
# FTP example
hydra -l user -P passlist.txt ftp://MACHINE_IP

# Lab: Web POST‑form login
hydra -l molly -P /usr/share/wordlists/rockyou.txt MACHINE_IP http-post-form "/login:username=^USER^&password=^PASS^:F=Incorrect" -V

# Lab: SSH brute‑force
hydra -l molly -P /usr/share/wordlists/rockyou.txt MACHINE_IP -t 4 ssh

# SSH connect after obtaining password
ssh molly@MACHINE_IP
```

**Flag hints (lab answers reference):**
- Flag 1: Retrieved from web browser after successful web‑form login as molly.
- Flag 2: Retrieved from remote shell after successful SSH login as molly.

> Important wordlist path (AttackBox / Kali): `/usr/share/wordlists/rockyou.txt`

> Common flags summary
| Flag | Meaning |
|---|---|
| `-l` | Single username |
| `-L` | Username wordlist |
| `-p` | Single password |
| `-P` | Password wordlist file |
| `-t` | Number of threads |
| `-V` | Verbose output |

## Personal Takeaways
> This room demonstrates real‑world online brute‑force attacks. Many systems are compromised simply because accounts use weak passwords present in common wordlists like rockyou. As a defender you should enforce strong password policies, enable account lock‑outs and rate‑limiting to mitigate online brute‑force risk. Important distinction: Hydra = online service brute‑force; John‑the‑Ripper = offline hash‑cracking.
