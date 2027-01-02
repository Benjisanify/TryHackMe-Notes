# TryHackMe: Pyramid of Pain
> Room URL: https://tryhackme.com/room/pyramidofpainax
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / Threat‑Intelligence / IoC‑Analysis / SAL1 Prep

## Room Goal
Learn David Bianco’s **Pyramid of Pain** threat‑intelligence model. This framework ranks threat indicators (IOCs) from bottom‑to‑top based on **how painful / costly it is for adversaries to change them**. Lower‑tier indicators are trivial for attackers to modify; higher tiers (especially TTPs) force attackers to fundamentally change their operational behaviour. Analyse real‑world malware sandbox reports (Any.Run, VirusTotal) and complete a drag‑and‑drop interactive pyramid‑sorting simulation. No VM required.

## Prerequisites
- Basic understanding of IOCs (hashes, IPs, domains)
- Familiarity with SOC / threat‑hunting fundamentals
- Task 9 includes embedded static web simulation, use the **View Site** button for drag‑drop exercise.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: The Pyramid of Pain is widely‑adopted in CTI (Cyber Threat Intelligence), threat hunting and incident‑response. It helps SOC analysts understand the real‑world value of different indicators of compromise.
- Learning Objectives:
  - Understand the Pyramid of Pain conceptual model
  - Differentiate each tier and adversary’s cost to modify each indicator type
  - Work with real malware‑sandbox reports to extract IOCs
  - Complete hands‑on interactive pyramid‑tier‑sorting exercise
- Read introductory text; mark task finished.

### Task 2 — Hash Values (Trivial — Bottom Tier)
- **Tier meaning**: File hashes (MD5, SHA‑1, SHA‑256). **Trivial pain for attacker**. Changing one single bit inside a malware file produces an entirely new hash.
- Common hash algorithms:
  - MD5: Not cryptographically secure, vulnerable to collisions
  - SHA‑1: Deprecated by NIST
  - SHA‑256 (SHA‑2 family): Modern standard hash
- Tools for hash lookup: VirusTotal, MetaDefender Cloud.
- Demonstration: PowerShell example showing appending one string to a file completely alters its MD5 hash.
- Limitation: Blocking purely on file‑hashes is weak defence; attackers can easily re‑compile / modify malware to evade hash‑based detections.
- Answer hash‑lookup report‑based questions; mark task complete.

### Task 3 — IP Addresses (Easy)
- **Tier meaning**: Malicious IP addresses. **Easy for adversary to change**. Attackers can switch VPN, proxies, fast‑flux DNS to rotate IP infrastructure.
- Defensive action: Firewall IP blocking. However this is easily bypassed.
- **Fast‑Flux**: Botnet DNS technique constantly rotating many IPs behind one domain to hide C2 servers.
- Lab steps: Examine Any.Run malware sandbox report, identify first IP and domain the malicious PID attempts to contact.
- Answer observation‑based questions from sandbox report; mark task done.

### Task 4 — Domain Names (Simple)
- **Tier meaning**: Malicious domain / sub‑domain names. **Simple pain level**. Attackers must purchase/register new domains; many DNS APIs make this process fairly easy.
- Key concepts:
  - **Punycode attacks**: Obfuscated Unicode domains impersonate legitimate brands (homoglyph phishing).
  - URL shorteners (tinyurl, bit.ly): Attackers hide malicious destinations behind shortened links; append `+` to preview final redirect target.
- Lab steps: Analyse Any.Run sandbox DNS / networking tab; inspect DNS requests, HTTP connections.
- Answer sandbox‑report questions covering suspicious domains, punycode attacks and shortened‑URL resolution; mark task finished.

### Task 5 — Host Artifacts (Annoying)
- **Tier meaning**: Traces left *on compromised endpoints*. **Annoying for adversary to change**. Examples: suspicious registry keys, dropped malware files, unique process‑execution patterns.
- To change these indicators, attackers must re‑engineer their malware and modify host‑behaviour patterns; consumes significant time & resources.
- Lab steps: Review malware vendor analysis reports; look at dropped EXE files, registry changes, outbound POST traffic from malicious processes.
- Answer report‑based questions about executable filenames, destination IPs, VirusTotal detection counts; mark task complete.

### Task 6 — Network Artifacts (Annoying)
- **Tier meaning**: Observable network‑level patterns, not just raw IP/domain. Examples: custom User‑Agent strings, unique URI/POST request patterns, C2 network‑behaviour signatures.
- These artefacts are visible in PCAP captures; tools: Wireshark, TShark, Snort IDS.
- Example: Emotet trojan uses distinctive custom User‑Agent strings. Detecting these patterns forces attackers to rework their malware’s network‑communication code.
- Sample TShark command to extract HTTP host and user‑agent from PCAP:
```bash
tshark --Y http.request -T fields -e http.host -e http.user_agent -r analysis_file.pcap
```
- Answer task questions identifying network indicators and POST‑request counts from sample PCAP; mark task done.

### Task 7 — Tools (Challenging)
- **Tier meaning**: Adversary’s actual malware / toolset. **Challenging pain level**. If defenders detect the tool itself, attackers need to build or acquire entirely new malware, requiring money, skill and development‑time.
- Defensive detection techniques for this tier:
  - YARA rules, AV signatures
  - **Fuzzy hashing (Context Triggered Piecewise Hashes / SSDeep)**: Similarity matching for files with minor modifications.
- Useful resources: MalwareBazaar, Malshare, SOC‑Prime detection marketplace.
- Answer knowledge‑check questions on fuzzy‑hashing terminology; mark task complete.

### Task 8 — TTPs (Tough — Apex / Top Tier)
- **Tier meaning**: Tactics, Techniques and Procedures (TTPs). **Tough pain level for adversaries**. Represents the *adversary’s whole operational behaviour*, mapped to the MITRE ATT&CK matrix (phishing, persistence, lateral‑movement, exfiltration etc).
> If defenders can detect and block an adversary’s TTPs, attackers are forced to completely change their playbook, retrain operators, rebuild operational procedures. Many threat actors will abandon the target instead.
- Example: Detecting Pass‑the‑Hash lateral‑movement behaviour.
- Lab steps: Navigate MITRE ATT&CK web interface; inspect Exfiltration‑category techniques; research Chimera threat‑group tools.
- Answer ATT&CK / threat‑group‑based questions; mark task finished.

### Task 9 — Practical: The Pyramid of Pain
Interactive browser‑based drag‑and‑drop simulation lab:
1. Click **View Site** button to open static simulation webpage.
2. Drag‑and‑drop each description prompt onto its correct corresponding tier of the Pyramid of Pain.
3. When all items are correctly placed submit your answers to retrieve the challenge flag (flag value not stored in these notes).
> If simulation mis‑behaves, refresh the View‑Site panel and retry sorting exercise.
- Mark task complete.

### Task 10 — Conclusion
- Recap David Bianco’s core principle: ***The amount of pain you cause an adversary depends on the types of indicators you are able to make use of***.
- Best‑practice for SOC threat‑intel: prioritise higher‑level indicators (tools / TTPs) instead of over‑reliance on trivial hashes and IP addresses.
- Suggested further exercise: Pick an APT group, map their observables onto each pyramid tier. Reading‑only task; mark finished.

## What I Learned
- Pyramid of Pain tiers from bottom (least effective) → top (most effective):
  1. Hash Values (Trivial)
  2. IP Addresses (Easy)
  3. Domain Names (Simple)
  4. Host Artifacts (Annoying)
  5. Network Artifacts (Annoying)
  6. Tools (Challenging)
  7. TTPs (Tough / Apex)
- Hashes and IPs are easy for attackers to rotate; relying solely on these gives weak defensive value.
- Host‑ / Network‑artifacts force adversaries to re‑engineer malware behaviour.
- Fuzzy hashing (SSDeep / Context Triggered Piecewise Hashes) can match similar malware variants when regular cryptographic hashes fail.
- TTP‑focused detection (MITRE ATT&CK) inflicts maximum pain on threat actors, because they must fundamentally change how they operate.
- Sandbox platforms like Any.Run and VirusTotal are primary sources to extract real‑world IOCs for threat‑intelligence work.

## Useful Notes
No VM or evtx files; lab uses browser‑based sandbox report review + drag‑drop simulation.

**Quick Pyramid of Pain Cheat‑Sheet**
| Tier | Pain Level | Indicator Type | Adversary Effort To Change |
|---|---|---|---|
| Bottom | Trivial | File Hashes | Very low |
| | Easy | IP Addresses | Low |
| | Simple | Domain Names | Moderate‑low |
| | Annoying | Host Artifacts | Moderate‑high |
| | Annoying | Network Artifacts | Moderate‑high |
| | Challenging | Adversary Tools / Malware | High |
| Apex | Tough | TTPs (MITRE ATT&CK) | Very High |

**Key tools referenced**:
- VirusTotal / MetaDefender (hash look‑up)
- Any.Run (malware dynamic sandbox)
- TShark / Wireshark (PCAP network analysis)
- SSDeep (Fuzzy‑hashing / CTPH)
- MITRE ATT&CK (TTP mapping)
