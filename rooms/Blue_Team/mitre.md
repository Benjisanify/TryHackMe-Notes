# TryHackMe: MITRE
> Room URL: https://tryhackme.com/room/mitre
> Date completed: 2026‑12‑24
> Difficulty: Medium
> Category: Blue Team / Threat‑Frameworks / MITRE‑ATT&CK / SAL1 Prep

## Room Goal
Explore MITRE’s suite of open‑source cybersecurity resources. Deep‑dive into **MITRE ATT&CK®**, then cover supporting resources: CAR (Cyber Analytics Repository), MITRE Engage™, D3FEND, Emulation Plans. Learn how SOC/IR/threat‑intel analysts use these real‑world tools for detection engineering, adversary profiling, threat hunting, red‑team emulation, and mapping attacks to defensive counter‑measures. This is a premium room; no VM required, uses web‑based MITRE website exploration exercises.

## Prerequisites
- Completed *Cyber Kill Chain* and *Unified Kill Chain*
- Understand adversary attack‑phases and threat‑modelling basics
- Most tasks require you to browse the public MITRE web‑sites (ATT&CK matrix, CAR, D3FEND, Engage) to answer questions.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: MITRE is a non‑profit research organisation. Its public cybersecurity resources are industry‑standard for Blue‑team, Red‑team, threat‑intelligence work. This room covers ATT&CK, CAR Knowledge Base, MITRE Engage, D3FEND and emulation‑plans.
- Learning Objectives:
  - Understand MITRE ATT&CK structure and core terminology (Tactics, Techniques, Sub‑techniques, IDs TA‑xxxx / T‑xxxx)
  - Understand how defenders and red‑teams apply ATT&CK
  - Use ATT&CK for threat‑actor profiling and CTI work
  - Learn supporting MITRE projects: CAR, MITRE Engage, D3FEND
- Read introductory text, mark task finished.

### Task 2 — Basic Terminology
Define core ATT&CK vocabulary:
1. **Tactic (TA‑XXXX)**: High‑level adversary goal (example: TA0003 Persistence, TA0001 Initial Access). Answers: *“What is the attacker trying to achieve?”*
2. **Technique (T‑XXXX)**: Specific method the adversary uses to accomplish a tactic. Answers: *“How are they doing it?”*
3. **Sub‑technique (T‑XXXX.00X)**: Further breakdown / variant of a parent technique.
4. **Groups**: Documented threat‑actor / APT groups mapped to the techniques they use.
5. **Software**: Malware, backdoors, tools used by threat actors.
6. **Mitigations**: Recommended defensive controls to prevent / reduce impact of a technique.
7. **Data Sources**: Log / telemetry sources defenders can use to detect the technique (EDR logs, network traffic, application logs).
> Note: ATT&CK has separate matrices for Enterprise, Mobile, and ICS environments.
- Complete terminology knowledge‑check questions, mark task done.

### Task 3 — ATT&CK® Framework
- ATT&CK = **Adversarial Tactics, Techniques, and Common Knowledge**. Public knowledge‑base cataloguing real‑world observed adversary behaviour. Used by **both blue‑team (defence) and red‑team (offence)**.
- Core ATT&CK web‑portal features:
  - Matrix view: Tactics arranged as columns; techniques listed underneath each tactic.
  - Technique page: Shows description, sub‑techniques, mitigations, data‑sources, associated threat‑groups, associated malware/software.
  - Navigator tool: Open‑source tool to visualise, annotate and export ATT&CK heat‑maps for threat‑hunting / assessment reports.

**Lab web‑browsing workflow steps:**
1. Navigate to public MITRE ATT&CK website.
2. Inspect technique `T1566 (Phishing)`: review mitigations (e.g. User Training), detection data‑sources (Application Log, File, Network Traffic) and threat‑groups known to use this technique (Axiom, GOLD SOUTHFIELD).
3. Look‑up threat‑group entries: view their attributed techniques, associated malware (example: Hikit malware used by Axiom group), overlapping / related threat‑actors.
4. Practice filtering and browsing matrix entries.
- Answer web‑research‑based questions, mark task complete.

### Task 4 — Cyber Analytics Repository (CAR)
**CAR (Cyber Analytics Repository)**: MITRE repository of pre‑built detection analytics directly mapped to ATT&CK techniques. Each analytic provides detection logic (pseudocode, Splunk SPL, Sigma rules, Zeek/Bro scripts) defenders can adapt for their SIEM/EDR environment.
- Key CAR components:
  - Analytic ID: Unique identifier for each detection.
  - Mapped ATT&CK Tactic / Technique ID (example TA0003 = Persistence).
  - Pseudocode: Human‑readable detection logic.
  - Implementations: Real‑world query examples (Splunk, Zeek, Yara etc).
  - **BZAR library**: Collection of Zeek (Bro) scripts for threat detection.

**Lab workflow steps:**
1. Open the CAR Knowledge‑Base web‑page.
2. Browse the analytic list, examine sample pseudocode and implementation examples.
3. Locate tactic ID mappings and BZAR reference material.
- Complete CAR‑based knowledge‑check questions, mark task finished.

### Task 5 — MITRE Engage™
MITRE Engage is a framework for **adversary engagement / active defence operations**. It defines structured activities for defenders to interact directly with threat‑actors (not for standard threat‑hunting).
- High‑level Engage matrix phases:
  1. **Prepare**: Planning, setup for engagement operations (example: `SAC0002 Persona Creation`).
  2. **Collect**: Gather adversary intelligence.
  3. **Affect**: Influence adversary behaviour.
  4. **Direct**: Guide adversary actions.
  5. **Elicit**: Bait responses from adversaries (example activity: **Lures**).
  6. **Disrupt**: Interfere with attacker operations.
  7. **Reassure, Motivate, Analyse**: Post‑engagement activities.

> Important note: MITRE Engage describes *active‑defence* tactics; many of these operations require strict legal approval before performing in production environments.
- Browse MITRE Engage web portal; answer activity‑ID and concept‑based questions, mark task done.

### Task 6 — MITRE D3FEND Framework
**D3FEND**: *Detection, Denial, and Disruption Framework Empowering Network Defense*. MITRE’s defensive knowledge‑graph. Where ATT&CK documents **adversary attack techniques**, D3FEND documents **corresponding defensive counter‑measures** and maps them back to ATT&CK adversary techniques.
- Core D3FEND features:
  - Each defensive technique includes definition, implementation considerations, real‑world examples.
  - Inferred‑relationship mapping: Shows which digital artifacts (files, network traffic, processes) an ATT&CK technique produces, and which D3FEND defenses operate against those artifacts.
  - ATT&CK Lookup function: Search an ATT&CK technique and view matching defensive counter‑measures.

**Lab workflow steps:**
1. Navigate to D3FEND public website.
2. Use ATT&CK Lookup dropdown; inspect inferred‑relationship diagrams (example: `Data Obfuscation` ATT&CK technique produces `Outbound Internet Network Traffic` artifact).
3. Review example defensive techniques such as Decoy File, Decoy Credentials.
- Answer D3FEND web‑research‑based questions; mark task complete.

### Task 7 — ATT&CK Emulation Plans
MITRE Emulation Plans are pre‑defined adversary simulation scenarios. They map a full threat‑actor’s known TTPs into a step‑by‑step playbook that red‑teams can execute to test your defensive stack (SIEM / EDR detections).
- Emulation plan contents:
  - Full sequence of ATT&CK techniques used by a specific threat‑group (example: Sandworm team emulation plan).
  - Software / tools used in scenario (example: PAS Webshell S0598).
  - Validation steps to verify whether your security controls successfully detect / block each action.
> Value for SOC: Run emulation plans to validate whether your detection rules actually catch real threat‑actor behaviour.

**Lab workflow steps:**
1. Open MITRE Emulation Plans web‑resources.
2. Inspect Sandworm emulation‑plan example, identify referenced software IDs and techniques.
- Complete emulation‑plan knowledge‑check questions, mark task done.

### Task 8 — ATT&CK for Threat Intelligence
How SOC / CTI analysts apply ATT&CK for real‑world threat‑intelligence workflows:
1. **Threat actor profiling**: Map APT/group reported activity to ATT&CK techniques to build an adversary TTP profile.
2. **Detection engineering**: Write SIEM/EDR rules aligned to ATT&CK techniques.
3. **Threat hunting**: Use ATT&CK Navigator heat‑maps to identify gaps in your current detection coverage.
4. **Incident response**: Map real breach artifacts back to ATT&CK to reconstruct the full attack chain.
5. **Red‑team planning**: Red‑teams use ATT&CK to emulate real adversaries instead of generic “noise” attacks.

> Important distinction: ATT&CK documents observed *behaviour*, it is **not a checklist of steps attackers must follow**. Attackers may skip, re‑order or combine techniques.
- Complete final reading and knowledge‑check; mark task finished.

### Task 9 — Conclusion
- Recap of MITRE key resources:
  - ATT&CK: Adversary behaviour matrix (tactics, techniques, groups, software).
  - CAR: Ready‑made detection analytics mapped to ATT&CK.
  - MITRE Engage: Framework for active adversary‑engagement operations.
  - D3FEND: Defensive counter‑measure knowledge‑graph linked to ATT&CK.
  - Emulation Plans: Adversary simulation playbooks for testing defences.
- These open‑source resources are industry‑standard for modern Blue‑team work, threat‑hunting, detection engineering and IR. Reading‑only conclusion task, mark finished.

## What I Learned
- MITRE ATT&CK uses **Tactics (TA‑xxxx)**, **Techniques (T‑xxxx)**, **Sub‑techniques (T‑xxxx.00XX)**. Tactics = attacker goal; Techniques = how they achieve it.
- ATT&CK is used equally by blue‑team (build detections, hunt threats) and red‑team (emulate real adversaries).
- CAR gives pre‑written detection logic (Splunk, Zeek, Sigma etc.) mapped directly to ATT&CK techniques to accelerate detection engineering.
- MITRE Engage covers active‑defence adversary‑engagement operations; requires legal review before real‑world usage.
- D3FEND complements ATT&CK: it catalogues defensive counter‑measures and maps them to adversary techniques and digital artifacts (files, network traffic, processes).
- Emulation‑plans give step‑by‑step adversary playbooks; organisations run these exercises to validate that their SIEM/EDR can detect real threat‑actor behaviour.
- ATT&CK Navigator is a key tool for visualising detection coverage gaps and producing threat‑assessment reports.

## Useful Notes
No lab VM or evtx files. All practical exercises are web‑research against public MITRE websites.

**MITRE resource quick cheat‑sheet**
| Resource | Purpose |
|---|---|
| ATT&CK | Adversary tactics / techniques knowledge‑base (attacker view) |
| CAR Knowledge Base | Pre‑built detection analytics mapped to ATT&CK |
| MITRE Engage | Framework for active adversary‑engagement operations |
| D3FEND | Defensive counter‑measure knowledge‑graph (defender view) |
| Emulation Plans | Step‑by‑step adversary simulation playbooks |

**Important ID format examples**
- Tactic: `TA0003` (Persistence)
- Technique: `T1566` (Phishing)
- Sub‑technique: `T1566.001` (Spear‑phishing attachment)

 progress tracker`

Send your next TryHackMe room URL whenever you want to keep building your GitHub notes repository.
