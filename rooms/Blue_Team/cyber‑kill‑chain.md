# TryHackMe: Cyber Kill Chain
> Room URL: https://tryhackme.com/room/cyberkillchainzmt
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / Threat‑Models / Attack‑Frameworks / SAL1 Prep

## Room Goal
Learn Lockheed‑Martin’s **Cyber Kill Chain®** 7‑phase adversary attack model. Understand each sequential attack stage, attacker techniques for each phase, defensive detection points, limitations of the framework, and complete an interactive drag‑and‑drop simulation mapping the real‑world Target breach to kill‑chain stages. No VM required; uses embedded static‑site web simulation.

## Prerequisites
- Basic understanding of malware, phishing, persistence concepts
- Familiarity with SOC / threat‑hunting fundamentals
- Task 9 includes embedded static‑site simulation; use the **View Site** button for practical mapping exercise.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Cyber Kill Chain adapted from military kill‑chain concept, published by Lockheed‑Martin in 2011. It breaks a full cyber‑intrusion into seven sequential phases. SOC and IR teams use it to identify where to disrupt adversary operations and close defensive gaps.
- Seven core phases:
  1. Reconnaissance
  2. Weaponization
  3. Delivery
  4. Exploitation
  5. Installation
  6. Command & Control (C2)
  7. Actions on Objectives
- Learning Objectives:
  - Understand each kill‑chain phase and corresponding adversary behaviours
  - Identify defensive opportunities to “break the kill chain”
  - Recognise framework limitations and compare against other models (MITRE ATT&CK, Unified Kill Chain)
  - Complete hands‑on real‑breach mapping exercise
- Read introductory text, mark task finished.

### Task 2 — Reconnaissance
- **Reconnaissance**: The research & planning phase. Adversaries collect intelligence on targets before launching attacks.
- Two reconnaissance categories:
  1. **Passive Recon**: No direct interaction with target; OSINT sources: search‑engines, social‑media, WHOIS, public forums, breach data.
  2. **Active Recon**: Directly interacts with target; port‑scanning, banner‑grabbing, social‑engineering probing.
- Common recon activities: **Email harvesting** — gathering email addresses for phishing campaigns.
- Example OSINT tools: `theHarvester`, Hunter.io, OSINT‑Framework.
- Complete knowledge‑check questions; mark task done.

### Task 3 — Weaponization
- **Weaponization**: Attacker transforms recon intelligence into malicious weaponised payloads (happens *on attacker’s own infrastructure, before sending to victim*).
- Key definitions:
  - **Malware**: Malicious software designed for unauthorised access / damage.
  - **Exploit**: Code leveraging a software vulnerability / flaw.
  - **Payload**: Malicious code executed on victim host.
- Common weaponization tactics:
  - Malicious Office documents with **VBA Macros**
  - Compromised USB payloads
  - Build / purchase backdoors and set‑up C2 infrastructure.
> Note: Sophisticated APT actors write custom malware; less‑skilled adversaries buy pre‑built payloads on dark‑web marketplaces.
- Answer knowledge‑check questions about macros; mark task complete.

### Task 4 — Delivery
- **Delivery**: Transport the weaponized payload to the target environment. This is the first phase where activity touches victim infrastructure.
- Main delivery vectors:
  1. **Phishing / Spear‑phishing email**: Malicious attachments or links.
  2. **USB drop**: Physical infected USB media left in public spaces.
  3. **Watering‑hole attack**: Compromise frequently‑visited legitimate websites to serve malware to visitors (drive‑by‑download).
- Complete knowledge‑check question on watering‑hole attacks; mark task finished.

### Task 5 — Exploitation
- **Exploitation**: Malicious code executes on victim host, leveraging vulnerabilities to gain initial access.
- Exploit types:
  - **Zero‑day exploit**: Leverages unknown, vendor‑unpatched vulnerability.
  - Known CVE‑based exploits: Leverage publicly disclosed unpatched flaws.
  - Malicious macro execution from Office files.
- Post‑exploitation goals: privilege escalation, lateral movement across the network.
- Observable signs of exploitation in logs: unexpected process spawning, new registry keys, suspicious command‑line arguments.
- Answer zero‑day definition question; mark task done.

### Task 6 — Installation
- **Installation**: Establish **persistence** on compromised host so attacker retains access even after reboots, connection drops or partial remediation.
- Common persistence techniques:
  1. **Web shell**: Malicious PHP / ASP / JSP script planted on web‑servers to maintain remote access.
  2. Backdoor implants (example: Meterpreter payload from Metasploit).
  3. Create / modify Windows services (masquerade as legitimate service names).
  4. Registry Run‑Keys and Startup‑Folder entries for user‑logon persistence.
  5. **Timestomping**: Alter file creation / modification timestamps to hide artefacts from forensic investigators.
- Answer knowledge‑check questions for timestomping and web‑shells; mark task complete.

### Task 7 — Command & Control (C2 / C&C)
- **Command & Control**: Compromised host establishes outbound communication channel to attacker‑controlled infrastructure; host “beacons” back to attacker server.
- Beaconing: Repeated periodic callbacks from infected machine to C2 server.
- Common C2 communication channels:
  - HTTP / HTTPS (blends in with normal web traffic, hard for firewalls to filter).
  - **DNS Tunneling**: Malware makes repeated DNS requests to attacker‑owned domains for covert command transmission.
  - Legacy: IRC (now easily detected by security tools).
- Once C2 channel is active, attacker has remote control of the compromised machine.
- Answer knowledge‑check question on DNS tunneling; mark task finished.

### Task 8 — Actions on Objectives
- **Actions on Objectives**: Attacker executes their end‑mission goals after establishing access and persistence.
- Common adversary objectives:
  - Harvest user credentials
  - Privilege escalation
  - Internal reconnaissance of victim environment
  - Lateral movement across network
  - **Data exfiltration** (steal sensitive information)
  - Destroy / encrypt data; delete shadow‑copy backups to frustrate recovery.
> Shadow Copy: Windows built‑in technology for point‑in‑time file/volume snapshots and backups.
- Complete reading and knowledge‑check; mark task done.

### Task 9 — Practice Analysis
Interactive static‑site drag‑and‑drop simulation lab (Target 2013 real‑world breach scenario):
1. Click **View Site** button to open the web simulation.
2. Given six artefacts:
    - spearphishing attachment
    - exploit public‑facing application
    - powershell
    - dynamic linker hijacking
    - fallback channels
    - data from local system
3. Drag‑and‑drop each artefact onto its correct Cyber‑Kill‑Chain phase for the Target breach scenario.
4. Click “Check answers”; fix mis‑placed items (red underline indicates error).
5. Once fully correct retrieve challenge flag (flag not stored within notes).
> Refresh static‑site panel if simulation UI glitches.
- Mark task complete.

### Task 10 — Conclusion
- Recap of the 7‑phase Lockheed‑Martin Cyber Kill Chain.
- **Key limitations of the traditional kill‑chain**:
  - Created 2011, perimeter‑focused, optimised for malware‑driven intrusions.
  - Poor modelling for insider threats.
  - Attackers do not always follow phases in strict linear order.
- Recommended complementary frameworks: **MITRE ATT&CK**, Unified Kill Chain. These provide richer modern adversary‑TTP coverage.
- Reading‑only conclusion task; mark task finished.

## What I Learned
- Cyber Kill Chain 7‑phase order:
    1. Reconnaissance (Passive / Active OSINT)
    2. Weaponization (build payloads on attacker side)
    3. Delivery (get payload to victim network)
    4. Exploitation (code executes, initial access)
    5. Installation (establish persistence on host)
    6. Command & Control (beaconing communication channel)
    7. Actions on Objectives (final attacker goals)
- Defenders can “break the kill‑chain” by implementing controls at *any phase* of the sequence; stopping attacks early in the chain is most effective.
- Important terms: zero‑day, macro, watering‑hole attack, timestomping, web‑shell, DNS tunneling, beaconing, shadow‑copies.
- Limitations: traditional kill‑chain is perimeter‑oriented; does not handle insiders well, attackers can loop / skip phases. Combine with MITRE ATT&CK for modern threat analysis.
- Real‑world intrusions (like the Target breach) can be mapped back to kill‑chain phases for incident review and defensive improvement.

## Useful Notes
No VM / evtx files; lab is browser‑based static drag‑drop simulation.

**Cyber Kill Chain Quick Cheat‑Sheet**
| Phase | Core Concept | Key Techniques |
|---|---|---|
| Reconnaissance | Gather target intel | OSINT, email‑harvesting, scanning |
| Weaponization | Build malicious payload | Macros, custom malware, backdoors |
| Delivery | Send payload to victim | Phishing, USB drops, watering‑hole |
| Exploitation | Gain initial access | Zero‑day, known CVEs, macro execution |
| Installation | Persistence | Web‑shell, run‑keys, services, timestomping |
| C2 | Remote control beaconing | HTTP/HTTPS, DNS tunneling |
| Actions on Objectives | Mission goals | Exfiltration, lateral movement, ransomware |
