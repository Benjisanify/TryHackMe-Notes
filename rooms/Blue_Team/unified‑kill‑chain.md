# TryHackMe: Unified Kill Chain
> Room URL: https://tryhackme.com/room/unifiedkillchain
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / Threat‑Modelling / Attack‑Frameworks / SAL1 Prep

## Room Goal
Learn the **Unified Kill Chain (UKC)**, published in 2017 as an improvement over the original Lockheed‑Martin Cyber Kill Chain. It contains **18 attack phases**, mapped to MITRE ATT&CK tactics. The UKC addresses weaknesses of the older kill‑chain: it supports non‑linear attack flows, insider threats, and modern adversary behaviours. Phases are grouped into three high‑level buckets: **In (Initial Foothold)**, **Through (Network Propagation)**, **Out (Actions on Objectives)**. Complete interactive quiz‑style practical simulation. No VM required.

## Prerequisites
- Completed *Cyber Kill Chain* room, understand original Lockheed‑Martin kill‑chain limitations
- Basic MITRE ATT&CK tactic awareness
- Task 8 contains embedded interactive quiz‑simulation, use **View Site** button.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Original Lockheed‑Martin Cyber Kill‑Chain (2011) was linear and perimeter‑focused; gaps for insiders, non‑linear attack flows. Unified Kill Chain released 2017 to fix those gaps, total 18 phases mapped directly to MITRE ATT&CK tactics.
- Three high‑level groups for all 18 phases:
  1. **In**: Initial Foothold (get access into target environment)
  2. **Through**: Network Propagation (move around inside victim environment)
  3. **Out**: Actions on Objectives (complete attacker end‑goals)
- Learning Objectives:
  - Compare Unified Kill Chain vs original Cyber Kill Chain
  - Understand the three high‑level buckets and individual phases
  - Map UKC phases to corresponding MITRE ATT&CK tactics
  - Complete hands‑on quiz‑style practical exercise
- Read introduction and mark task finished.

### Task 2 — What is a “Kill Chain”
- Recap: A kill‑chain models the sequence of adversary actions to accomplish a cyber‑attack.
- Original Lockheed‑Martin Cyber Kill‑Chain: 7‑phase linear model. Limitations: assumes external attacker coming over network perimeter; poor support for insiders, looping / skipped attack‑phases.
- Unified Kill Chain improvements:
  - 18 distinct phases mapped to MITRE ATT&CK
  - Non‑linear: attackers can skip, loop or re‑order phases
  - Works for external attackers AND insider threats
  - Separated into In / Through / Out logical buckets.
- Complete knowledge‑check questions; mark task done.

### Task 3 — What is Threat Modelling
- Threat modelling: The practice of anticipating adversary behaviour to identify risks and apply defensive controls. Frameworks like UKC and MITRE ATT&CK are critical threat‑modelling tools for SOC analysts.
- You can use UKC to:
  1. Map past breaches back to attack‑phases
  2. Identify where defensive controls are missing
  3. Build detection rules for adversary techniques
- Answer knowledge‑check questions and mark task complete.

### Task 4 — Introducing the Unified Kill Chain
- Published **2017**, **18 total phases**, mapped to MITRE ATT&CK tactic IDs (TA‑xxxx).
- **Group 1: In (Initial Foothold)** — get first access to target environment
    1. Reconnaissance (TA0043): Passive / active OSINT, gather target intelligence
    2. Weaponization (TA0001): Build payloads, set‑up C2 infrastructure
    3. Social‑Engineering (TA0001): Phishing, impersonation, manipulate users
    4. Delivery: Get weaponised content to target
    5. Exploitation: Leverage vulnerability for initial code‑execution
- **Group 2: Through (Network Propagation)** — operate and spread inside compromised network
    6. Command & Control (TA0011): Beaconing, establish remote‑control channel
    7. Persistence: Maintain access across reboots / connection loss
    8. Defense Evasion: Obfuscate, hide activity, bypass security controls
    9. Discovery (TA0007): Recon inside victim network, enumerate systems, users, shares
    10. Privilege Escalation (TA0004): Gain higher permissions (Admin / SYSTEM / root)
    11. Execution (TA0002): Run malicious code on compromised host
    12. Credential Access (TA0006): Steal passwords / hashes (Mimikatz credential‑dumping, keylogging)
    13. Pivoting / Lateral Movement (TA0008): Use compromised host to reach other internal systems
- **Group3: Out (Actions on Objectives)** — accomplish attacker’s end‑mission
    14. Collection: Gather sensitive local data
    15. Exfiltration: Remove stolen data out of victim network
    16. Impact: Destroy, corrupt, encrypt data (ransomware)
    17. Objectives: Fulfil attacker’s core mission
    18. Artefacts: Traces attacker leaves behind for defenders / forensics
- Key note: Attackers **do not need to follow strict sequential order**; phases can repeat or be skipped.
- Answer knowledge‑check questions for phase definitions (Defense Evasion, Exfiltration etc); mark task finished.

### Task 5 — Phase: In (Initial Foothold)
Deep‑dive for “In” bucket phases: Reconnaissance → Weaponization → Social‑Engineering → Delivery → Exploitation.
- Reconnaissance: Passive / active OSINT, email‑harvesting, scanning targets.
- Weaponization: Build malware / payloads, stand‑up C2 infrastructure *before* reaching victim.
- Social‑Engineering: Phishing is primary example; impersonate staff for password‑reset requests.
- Delivery: Get payload to victim (email‑attachments, watering‑hole, USB drops).
- Exploitation: Trigger vulnerability for initial access (zero‑day, known CVE).
- Answer scenario‑based questions (phishing as social‑engineering; setting‑up C2 server = weaponization); mark task complete.

### Task 6 — Phase: Through (Network Propagation)
Deep‑dive “Through” internal propagation bucket: C2, Persistence, Defense Evasion, Discovery, Privilege Escalation, Execution, Credential Access, Pivoting.
- **Persistence**: Install backdoors, run‑keys, services to keep access after reboot.
- **Defense Evasion**: Obfuscate malware, timestomping, disable security tools.
- **Discovery**: Enumerate users, shares, network topology on compromised host.
- **Privilege Escalation**: Go from standard‑user to local‑admin / SYSTEM.
- **Credential Access**: Credential‑dumping tools like Mimikatz to harvest credentials for lateral movement.
- **Pivoting**: Use already‑compromised host as a jump‑host to reach other non‑internet‑facing internal systems.
> SOC analysts hunt these behaviours in EDR / SIEM logs: suspicious process execution, credential‑dumping tools, unusual remote connections between internal hosts.
- Answer scenario‑questions (Mimikatz purpose; pivoting definition); mark task done.

### Task 7 — Phase: Out (Action on Objectives)
Deep‑dive “Out” bucket: Collection, Exfiltration, Impact, Objectives, Artefacts.
- **Collection**: Gather sensitive files, PII, credentials locally on compromised machines.
- **Exfiltration**: Sending stolen data outbound to attacker‑controlled infrastructure (spike in unknown outbound network traffic).
- **Impact**: Data destruction, ransomware encryption.
- **Objectives**: Complete attacker’s ultimate mission (financial gain, sabotage, espionage).
- **Artefacts**: All traces attackers leave behind for forensic investigation.
- CIA‑Triad example: PII leaked to public → violates **Confidentiality**.
- Answer scenario‑based knowledge‑checks (exfiltration network‑spike example); mark task finished.

### Task 8 — Practical
Interactive quiz‑style web simulation lab:
1. Click **View Site** button to open static quiz environment.
2. Multiple scenario questions are presented; match described adversary behaviour to the correct Unified Kill‑Chain phase.
    - Example scenarios: gather system info → Reconnaissance; install remote‑access script → Persistence; hacked machine phones‑home to attacker‑server → C2; use compromised host to reach other internal servers → Pivoting; steal database for sale → Exfiltration.
3. Complete all quiz items correctly to retrieve challenge flag (flag value not stored in notes).
> Refresh simulation panel if UI glitches.
- Mark task complete.

### Task 9 — Conclusion
- Recap: Unified Kill‑Chain (2017, 18 phases) improves the original 2011 Cyber Kill‑Chain. Three high‑level buckets: **In (initial foothold), Through (internal propagation), Out (objectives)**. Phases map to MITRE ATT&CK tactics. Non‑linear model supports insider threats and real‑world flexible attacker behaviour.
- Complementary frameworks: MITRE ATT&CK for granular technique‑level analysis. Reading‑only conclusion; mark task finished.

## What I Learned
- Original Lockheed‑Martin Cyber Kill‑Chain: 7‑phase, linear, perimeter‑centric; weaknesses for insiders and non‑linear attacks.
- Unified Kill‑Chain: Released 2017, **18 phases**, grouped as In / Through / Out, mapped to MITRE ATT&CK tactics.
  1. **In**: Get initial foothold (Recon, Weaponization, Social‑Engineering, Delivery, Exploitation)
  2. **Through**: Operate and spread inside network (C2, Persistence, Defense Evasion, Discovery, Priv‑Esc, Execution, Credential‑Access, Pivoting)
  3. **Out**: Complete attacker objectives (Collection, Exfiltration, Impact, Objectives, Artefacts)
- UKC allows skipping / looping phases; works for external attackers AND insider threats.
- Threat‑modelling with UKC helps SOC teams identify defensive gaps and map real‑breach activity to attack‑phases.
- Exfiltration manifests as large unexpected outbound network traffic; credential‑dumping (Mimikatz) falls under Credential‑Access phase; lateral‑movement is Pivoting.

## Useful Notes
No VM / evtx files; lab is browser‑based scenario‑matching quiz simulation.

**Unified Kill Chain Quick Cheat‑Sheet**
| Bucket | Core Purpose | High‑level phases summary |
|---|---|---|
| In | Gain initial foothold | Recon, Weaponization, Social‑Engineering, Delivery, Exploitation |
| Through | Inside‑network spread & operation | C2, Persistence, Defense Evasion, Discovery, Priv‑Esc, Execution, Credential‑Access, Pivoting |
| Out | Achieve attacker mission | Collection, Exfiltration, Impact, Objectives, Artefacts |

> Key metadata: UKC created 2017, total 18 phases, mapped to MITRE ATT&CK tactics.

3. Suggested commit message: `Add notes for Unified Kill Chain + update README progress tracker`

Send over your next TryHackMe room URL whenever you want to keep building your GitHub notes repository.
