# TryHackMe: Search Skills
> Room URL: https://tryhackme.com/room/searchskills
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / OSINT‑Research‑Skills / Specialized‑Security‑Search‑Tools

## Room Goal
Build practical cybersecurity research and internet‑search skills, used by both offensive and defensive security practitioners. Work through embedded browser‑based simulations for Shodan (TryScanMe), VirusTotal (TryDetectMe), CVE vulnerability database, Linux man‑page docs, and GitHub. Learn to use specialised security platforms, look‑up vulnerabilities, read official technical documentation, and assess open‑source PoC code repositories. No deployable VM; all exercises use built‑in “View Site” web simulations.

## Prerequisites
- Completed **Defensive Security Intro** room
- No advanced technical background required
- All practical labs run via embedded web simulations inside the room page.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Effective searching and research is a core cybersecurity skill, used for both offensive and defensive work. Whether hunting exploits, investigating threats, or learning tool functionality; knowing *where* and *how* to search is as important as what you search for.
- Learning Objectives:
  - Use Shodan to search internet‑connected network devices
  - Use VirusTotal to analyse suspicious files/URLs against multi‑AV scanner set
  - Look‑up vulnerabilities in CVE databases and understand CVSS scoring
  - Navigate official technical documentation and Linux `man` manual pages
  - Evaluate GitHub repositories containing vulnerability PoC proof‑of‑concept code
- Read intro text; mark task finished.

### Task 2 — Shodan (TryScanMe Simulation)
**Shodan**: Search‑engine for internet‑connected devices (IoT, routers, web‑servers, ICS, cameras). It continuously scans public IP space and indexes service banners, port information, device metadata. Useful for penetration‑testing and vulnerability assessments.

Important Shodan filter reference:
| Filter | Description | Example |
|---|---|---|
| `country` | Restrict results by two‑letter country code | `country:IE` |
| `port` | Filter by port / port‑range | `port:22` |
| `org` | Filter by organisation / ASN | `AS7224` |
| `hostname` | Match hostname / domain | `hostname:fakebank.thm` |

Lab workflow (TryScanMe embedded simulation):
1. Click **View Site** to open Shodan simulation.
2. Execute search for keyword `apache`.
3. Inspect the first returned result entry.
4. Extract domain associated with target IP address `185.243.115.47`.
- Answer simulation‑derived question; mark task done.

### Task 3 — VirusTotal (TryDetectMe Simulation)
**VirusTotal**: Aggregates output from **70+ antivirus and web‑scanner engines**. Submit files, URLs, domains or file hashes to get a collective verdict if the item is malicious. Widely used in blue‑team threat‑intelligence work. Not 100% foolproof, provides multi‑vendor consensus.

Lab workflow (TryDetectMe simulation):
1. Open simulation page with View‑Site button.
2. Search for sample file `invoice_payment.exe`.
3. Read result summary at top of page, count total number of security vendors flagging sample as dangerous.
> Note: High vendor count strongly suggests malware; low counts may be false‑positive results.
- Answer vendor‑count question; mark task complete.

### Task 4 — Vulnerability Databases (CVE)
**CVE (Common Vulnerabilities and Exposures)**: Universal industry standard dictionary for known software vulnerabilities. Each flaw gets unique identifier format `CVE‑YEAR‑NUMBER`. High‑impact vulnerabilities may receive public monikers (Log4Shell, Heartbleed).

**CVSS (Common Vulnerability Scoring System)**: Scores vulnerabilities based on:
- Impact: Potential damage caused by exploit
- Complexity: How easy / hard it is to exploit
- Availability: Likelihood exploit code exists

Organisations prioritise patching work using CVSS severity ratings.
Additional resource: Exploit‑DB hosts PoC (Proof‑of‑Concept) exploit scripts linked to CVE entries.

Lab workflow (CVE database simulation):
1. Open vulnerability‑database web simulation.
2. Search for entry `CVE‑2026‑1337`.
3. Retrieve the CVSS classification rating for this vulnerability.
- Answer CVSS‑rating question; mark task finished.

### Task 5 — Technical Documentation (Linux Man Pages)
Official product documentation is the most reliable reference source, should be consulted first when troubleshooting tool behaviour.

**Linux `man` pages**: Built‑in terminal manual for command‑line utilities. Run `man <commandname>` to read documentation. Example: `man nc` for netcat reference, includes usage synopsis, flags and practical usage examples.

Lab workflow (Man‑page simulation):
1. Open manual‑page simulation page.
2. Search for tool `nc` (netcat).
3. Scroll to bottom of output, locate example command for connecting to `host.example.com port 42`.
4. Copy this example command string as task answer.
> Tip: Always check man‑pages before copying random internet forum commands.
- Answer man‑page example‑command question; mark task done.

### Task 6 — GitHub
GitHub hosts massive volume of security‑related content: vulnerability PoC exploit scripts, scanner tools, threat‑research write‑ups. Directly searching for a CVE‑ID often returns relevant repositories.

Important caveats:
- Not all PoC code is functional. Some samples are incomplete, buggy.
- Some repositories are intentionally malicious; always audit source code before executing any downloaded script.

Lab workflow (GitHub repo simulation):
1. Open simulated GitHub repository for fictional `CVE‑2026‑1337`.
2. Read repository README documentation.
3. Identify the script filename that demonstrates the vulnerability.
- Answer script‑name question; mark task complete.

### Task 7 — Conclusion
- Recap:
  - Shodan indexes internet‑connected devices; use filters to narrow search results for recon work.
  - VirusTotal aggregates dozens of AV‑engine results to evaluate suspicious files/URLs.
  - CVE provides standard naming for vulnerabilities; CVSS scores help prioritise remediation work.
  - Official documentation and Linux `man` pages are authoritative reference for tool usage.
  - GitHub contains lots of PoC exploit code, but requires caution — repositories may be broken or malicious.
- Reading‑only conclusion task; mark finished.

## What I Learned
- Research skill is fundamental cybersecurity competency for both offensive and defensive work.
- **Shodan**: Search engine for internet‑exposed devices; use filters for country, port, org, hostname to refine recon results.
- **VirusTotal**: Multi‑AV aggregation service for analysing suspicious files, hashes and URLs; consensus output aids blue‑team threat investigation.
- **CVE / CVSS**: Standard identifiers for known vulnerabilities, CVSS scoring guides organisations on patch prioritisation. Exploit‑DB hosts many public PoC scripts.
- **Linux `man` pages**: Built‑in authoritative command‑line documentation, primary reference before using security tools.
- **GitHub**: Great source for PoC exploit and research material, but you must validate code quality and watch for intentionally malicious repositories.

## Challenges & Observations
> - Shodan can reveal accidentally exposed internal devices publicly reachable on internet.
> - VirusTotal is not infallible; small number of AV detections can represent false positives.
> - Never blindly run GitHub PoC code without reading through source; some repos contain malware.
> - Man‑pages are often overlooked, but contain far more accurate information than random blog‑post examples.

## Useful Notes
> Quick reference table for specialised security research tools
| Tool | Primary Purpose |
|---|---|
| Shodan | Search public internet‑connected devices/services |
| VirusTotal | Multi‑AV scan files, hashes, URLs for malicious indicators |
| CVE Database | Look‑up known vulnerabilities + CVSS severity score |
| `man <cmd>` | Linux built‑in official command documentation |
| GitHub | Locate PoC exploit scripts and security‑research repositories |

> Shodan filter examples
```
country:IE
port:22
org:AS7224
hostname:fakebank.thm
```

## Personal Takeaways
> Cybersecurity requires constant research. Knowing which specialised platform to reach for is half the battle. Always prefer official documentation over third‑party tutorials, and exercise caution when downloading and executing code found on public sites like GitHub.
