# TryHackMe: Digital Forensics Fundamentals
> Room URL: https://tryhackme.com/room/digitalforensicsfundamentals
> Date completed: N/A (In‑Progress / Not Completed)
> Difficulty: Easy
> Category: Skill_Boosters / DFIR‑Digital‑Forensics‑Methodology‑Evidence‑Acquisition‑Windows‑Forensics‑Artifact‑Analysis

## Room Goal
Introduction to **digital forensics**, a core component of DFIR (Digital Forensics & Incident Response). Covers formal forensics investigation methodology, evidence acquisition best‑practices, common Windows forensic artifacts, hands‑on practical exercise analysing downloadable forensic evidence file. Builds upon prior Defensive Security Intro and SOC Fundamentals learning.
> Note: This is a **Premium‑only TryHackMe room**.

## Prerequisites
- Completed **Defensive Security Intro**, **SOC Fundamentals**
- Basic understanding of Windows operating‑system concepts
- Lab: No deployable VM; practical task requires downloading provided forensic evidence file for local analysis.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction to Digital Forensics
- Room overview: Digital forensics is the science of collecting, preserving, examining digital evidence after cybersecurity incidents, data breaches or other digital‑related events.
- Learning Objectives:
  - Understand digital forensics purpose and real‑world use‑cases
  - Learn formal digital‑forensics investigation methodology
  - Master evidence‑acquisition rules and best‑practices (evidence integrity / chain‑of‑custody)
  - Explore key Windows‑specific forensic artifacts
  - Complete hands‑on practical exercise analysing forensic evidence file
- Read introduction; mark task ready.

### Task 2 — Digital Forensics Methodology
Standard formal digital‑forensics investigation workflow (industry methodology):
1. **Identification**: Recognise potential digital evidence sources (disk drives, memory, log‑files, mobile devices etc).
2. **Preservation**: Secure evidence; prevent alteration / tampering of original data. **Never work directly on original evidence**.
3. **Collection**: Create forensic copies / images of evidence. Maintain proper **chain‑of‑custody** documentation (track every person handling evidence).
4. **Examination**: Analyse forensic copies to extract relevant artifacts.
5. **Analysis**: Interpret findings, reconstruct timeline of events, draw conclusions about what occurred.
6. **Reporting**: Compile final written report containing evidence, timelines, findings and recommendations.

> Critical rule: Original evidence must be kept untouched; perform all analysis on forensic image/copy. Chain‑of‑custody documentation is required if evidence is to be admissible in legal proceedings.
- Study forensic methodology; answer concept‑check questions.

### Task 3 — Evidence Acquisition
Evidence‑acquisition is the step of capturing digital evidence safely.

Key principles:
1. **Write‑blocking**: Hardware or software write‑blockers ensure that reading the original storage media **does not write/modify any data** on original evidence disk.
2. **Forensic imaging**: Create bit‑for‑bit exact duplicate image of storage device. Tools like `dd` create raw disk images.
3. **Hashing (cryptographic hashes like SHA‑256 / MD5)**: Compute hash of original evidence and of the generated forensic image. Hashes must match to prove image is an exact unaltered copy.
4. **Chain‑of‑custody documentation**: Log every transfer, access, handling of evidence: who, when, what actions were performed.

Evidence types:
- Disk‑storage evidence (hard‑drive, SSD, USB flash drives)
- Memory (RAM) evidence: volatile data; data is lost once machine powers‑off, must capture memory snapshot while system is running.
- Log‑files, application artifacts, network‑log captures.

> Important distinction: Volatile evidence (RAM) disappears after power loss; non‑volatile evidence (disk files) persists after power‑off. Volatile evidence must be collected **first**.
- Learn evidence‑acquisition best‑practices; answer knowledge‑check questions.

### Task 4 — Windows Forensics
Focus on common Windows forensic artifacts used during incident investigations:

| Artifact | Forensic value |
|---|---|
| Windows Event Logs (`evtx`) | Security, System, Application event logs: logins, process execution, service changes, errors. |
| Registry Hives | System, SAM, NTUSER.DAT: user accounts, system configuration, recently‑used files, autorun persistence locations. |
| Prefetch Files | Track program execution history: what programs were run and when. |
| Jump‑Lists / LNK files | Records of files / folders user opened. |
| Browser Artifacts | Browser history, downloads, cookies. |
| Windows Search Index, Recycle‑Bin | Deleted file traces, user search activity. |

These artifacts let investigators reconstruct attacker / user activity: what programs ran, what files were opened, login timestamps, persistence mechanisms.
> Many of these artifacts can be parsed with specialised forensics tools.
- Review Windows forensic artifacts; complete knowledge‑check questions.

### Task 5 — Practical Example of Digital Forensics
Hands‑on lab exercise:
1. Download the provided forensic evidence file from the room page.
2. Use forensics‑analysis techniques to examine the evidence file.
3. Parse relevant artifacts to locate and retrieve the challenge flag.

> Lab note: No VM is deployed; you analyse the downloaded artifact file locally on AttackBox or your host machine.
- Analyse evidence file, retrieve challenge flag; mark task ready.

## What I Learned
- Digital forensics is scientific investigation of digital artifacts for security‑incident / legal purposes.
- Standard forensic methodology: **Identification → Preservation → Collection → Examination → Analysis → Reporting**.
- Golden rule: Never work on original evidence; always analyse forensic copies / images.
- Evidence‑acquisition concepts: write‑blockers prevent modifying original media; bit‑for‑bit forensic imaging; cryptographic hashing to verify image integrity; chain‑of‑custody documentation for legal admissibility.
- Volatile evidence (RAM) is lost at power‑off and must be captured before powering‑down; disk‑based non‑volatile evidence persists.
- Key Windows forensic artifacts: Event Logs, Registry hives, Prefetch, LNK/Jump‑Lists, browser artifacts, Recycle‑Bin. These allow reconstructing system activity timelines.
- Hands‑on practical: Analyse downloaded forensic artifact file to extract flag.

## Challenges & Observations
> - Volatile evidence (RAM) must be collected first before shutting‑down the compromised host; power‑off destroys all memory‑resident artifacts.
> - Hashes of original disk and forensic image must match; mismatch proves copy was corrupted / tampered.
> - Chain‑of‑custody documentation is critical if evidence may be used in legal proceedings.
> - Windows prefetch files only exist for programs that have been executed, giving investigators execution timelines.
> - This room is premium‑only; you will need TryHackMe Premium/Max subscription to access the lab files.

## Useful Notes
> Digital Forensics Fundamentals Cheat‑Sheet

**Forensic Investigation Workflow**
1. Identification
2. Preservation
3. Collection
4. Examination
5. Analysis
6. Reporting

**Acquisition key terms**
- Write‑blocker: Prevents writes to original evidence drive
- Forensic image: bit‑for‑bit exact copy of storage media
- Cryptographic hash: MD5 / SHA256 verify copy integrity
- Chain‑of‑custody: Evidence handling log for legal admissibility

**Volatile vs Non‑Volatile evidence**
- Volatile (RAM): lost on power‑off → collect first
- Non‑Volatile (disk/SSD/USB): survives power cycles

**Windows common forensic artifacts**
- evtx Windows Event Logs
- Registry hives (SAM, NTUSER.DAT, SYSTEM)
- Prefetch (program execution history)
- LNK / Jump‑Lists (opened file history)
- Browser history, Recycle‑Bin

> Lab note: Task 5 requires downloading evidence file (no deployable VM). Room is TryHackMe Premium‑only.

## Personal Takeaways
> Digital forensics is a core pillar of DFIR. The methodology is not just technical tool usage; strict processes for evidence preservation and chain‑of‑custody are required for evidence to hold‑up in legal scenarios. Understanding Windows artifacts teaches you what traces attackers leave behind after compromise, and what defenders can look for during incident response. Volatile‑evidence collection priority is a key real‑world consideration during live‑incident handling.
