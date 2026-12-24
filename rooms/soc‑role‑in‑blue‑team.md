# TryHackMe: SOC Role in Blue Team
> Room URL: https://tryhackme.com/room/socroleinblueteam
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC‑Career / Defensive Security Roles

## Room Goal
Understand where the SOC fits within the broader Blue‑team defensive security structure. Learn security department hierarchy, SOC & CIRT team roles, specialisation paths, differences between internal SOC vs MSSP, and complete a short interactive web‑based final challenge simulation. No VM required, all content is reading + embedded web simulation.

## Prerequisites
- No lab VM needed
- Use embedded web‑site simulation in **Task 5 (Final Challenge)** via the “View Site” button.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Read room introduction; define what the Blue Team represents: **defensive cybersecurity**, focused on threat detection, monitoring, protection, and incident response, opposite of offensive Red‑team work.
- Review stated learning objectives:
  - Understand security team hierarchy and departments
  - Distinguish SOC vs CIRT responsibilities
  - Learn SOC career progression paths
  - Compare internal SOC and MSSP operating models
- Complete reading and mark task as finished.

### Task 2 — Security Hierarchy
- Learn how cybersecurity fits within an organisation’s larger business structure.
- Review different security departments and their responsibilities: GRC, security engineering, SOC, CIRT, threat intelligence teams.
- Understand reporting lines and how teams coordinate during security events.
- Answer knowledge‑check questions, mark task done.

### Task 3 — Meet the Blue Team
Covers core defensive teams and job roles within Blue Team:

**Security Operations Center (SOC)**
- **L1 Analyst**: Junior/triage role; sort incoming alerts, initial enrichment, create tickets, escalate complex cases to L2.
- **L2 Analyst**: Perform deeper investigation on escalated alerts, threat hunting, execute response playbooks.
- **SOC Engineer**: Maintain SIEM / EDR platforms, build detection rules, integrate log sources, improve alert quality.
- **SOC Manager**: Team oversight, staffing, KPIs, reporting to senior business leadership (CISO).

**Cyber Incident Response Team (CIRT / CSIRT)**
- Acts as incident “firefighters”, activated for major confirmed breaches. Handles forensics, malware analysis, full‑scale incident containment when SOC cannot resolve the threat alone.

**Specialised Defensive Roles**
- Threat Intelligence Analyst: Research threat actors, TTPs, IOCs.
- Digital Forensics Analyst: Evidence collection and deep forensic analysis.
- AppSec / DevSecOps: Embed security within software development pipelines.

- Complete the task questions and mark task finished.

### Task 4 — Advancing SOC Career
- Review typical SOC career progression path starting from L1 analyst through L2, L3, engineering or management tracks.
- Compare **Internal SOC vs MSSP (Managed Security Service Provider)**

| Topic | Internal SOC | MSSP |
|---|---|---|
| Scenario | Protect one single organisation (e.g. bank) | Security firm protecting many external customer organisations |
| Work Pace | Calmer shifts, fewer high‑urgency alerts | Heavy alert queue, constant urgent triage |
| Security Tools | Small set of tools, deep expertise | Must learn many different customer tool stacks |
| Incident Exposure | Fewer major breaches per year | Regular exposure to many different customer breaches and attack scenarios |

- Understand that MSSPs are companies that sell outsourced SOC services to other businesses.
- Answer task questions and mark complete.

### Task 5 — Final Challenge
Interactive web simulation exercise:
1. Click green **View Site** button to launch the challenge website.
2. Work through the scenario simulation, follow the on‑screen workflow steps.
3. Complete simulation objectives to claim the challenge flag (no raw flag value stored in notes).
4. Submit required answer in TryHackMe task, mark task complete.

### Task 6 — Conclusion
- Recap key concepts from the room.
- Review suggested follow‑on rooms in the Blue‑team learning path: *Humans as Attack Vectors*, *Systems as Attack Vectors*.
- Final reading only; no questions.

## What I Learned
- Blue Team covers all defensive security work; SOC is a central component, but not the entire Blue‑team function.
- Clear division of labour: SOC does day‑to‑day alert triage and monitoring; CIRT handles large‑scale confirmed security breaches.
- Two major SOC operating models: in‑house internal SOC or outsourced MSSP. Each has different pace, tooling and learning opportunities.
- SOC career starts at L1 triage; you can advance to L2/L3 analyst, detection engineering, threat intel or management roles.
- Different security departments must collaborate effectively for successful defence.
