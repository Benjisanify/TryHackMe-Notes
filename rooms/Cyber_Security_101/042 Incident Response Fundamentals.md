# TryHackMe: Incident Response Fundamentals
> Room URL: [https://tryhackme.com/room/incidentresponsefundamentals](https://tryhackme.com/room/incidentresponsefundamentals)
> Date completed: N/A (In‑Progress / Not Completed)
> Difficulty: Easy
> Category: Skill_Boosters / DFIR‑Incident‑Response‑SANS‑PICERL‑NIST‑SP800‑61‑Playbooks‑Runbooks‑IR‑Lab

## Room Goal
Core introductory **Incident Response (IR)** premium‑only room. Define cybersecurity incidents, incident severity tiers, common incident types. Compare the two major industry IR frameworks: **SANS PICERL (6‑phase)** and **NIST SP 800‑61 (4‑phase)**. Learn IR tooling, difference between playbooks and runbooks, incident‑response‑plan components. Includes hands‑on practical lab simulating a real incident‑response workflow. Builds on Defensive‑Security‑Intro, SOC‑Fundamentals, Digital‑Forensics‑Fundamentals.
> Note: This is a **Premium‑only TryHackMe room**.

## Prerequisites
- Completed **Defensive Security Intro**, **SOC Fundamentals**, **Digital Forensics Fundamentals**
- Lab: Deployable VM for practical incident‑response lab exercise.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction to Incident Response
- Room overview: Cyber‑security incidents are adverse events affecting organisation assets. Incident‑response provides structured end‑to‑end guidance for preparing for, handling, and recovering from breaches to minimise business harm.
- Learning Objectives:
  - Define security incidents & severity classification
  - Understand common real‑world incident types
  - Master SANS(PICERL) and NIST IR framework lifecycles
  - Know IR tooling; differentiate playbooks vs runbooks
  - Understand what makes an incident‑response‑plan
  - Complete hands‑on incident‑response lab exercise
- Read introduction content; mark task ready.

### Task 2 — What are Incidents?
**Security Incident**: Event that violates security policy / threatens organisation assets, data or operations.

Key terminology:
- **Event**: Any observable log activity (most events are harmless).
- **Alert**: System notification triggered by suspicious event pattern.
  - `True‑Positive`: Alert correctly identifies real malicious activity.
  - `False‑Positive`: Alert triggers, but activity is benign / authorised.
- **Incident**: Confirmed true‑positive alert where actual security compromise / policy violation has occurred.

Incident severity classification: organisations rank incidents by impact, business damage, scope. Severity levels determine response priority and which team members get engaged.
- Complete concept‑check questions.

### Task 3 — Types of Incidents
Common real‑world security‑incident categories:
1. **Malware infections**: Viruses, trojans, ransomware.
2. **Phishing**: Social‑engineering email‑based compromise vector.
3. **Data breach**: Sensitive confidential data exfiltrated out of organisation.
4. **Insider Threat / Insider Attack**: Malicious or careless activity originating from internal employees.
5. **Denial‑of‑Service (DoS/DDoS)**: Service disruption, availability loss.
6. **Web‑application exploitation**: SQLi, XSS etc used to compromise systems.
7. **Credential‑compromise**: Stolen user / admin accounts used for unauthorised access.
- Review incident types; answer knowledge‑check.

### Task 4 — Incident Response Process
Two primary industry‑standard incident‑response frameworks:

#### SANS IR Framework — **PICERL (6 phases)**
1. **P**reparation — Build IR capability: policies, training, tools, backups, playbooks before incident happens.
2. **I**dentification — Detect, triage, validate alerts; confirm whether an actual incident has taken‑place, determine scope.
3. **C**ontainment — Stop the bleeding; limit spread of threat (isolate hosts, disable compromised accounts; **preserve forensic evidence, do not eradicate yet**). Two flavours: short‑term emergency containment, long‑term containment.
4. **E**radication — Fully remove threat actors, malware, persistence mechanisms; close the original attack entry vector.
5. **R**ecovery — Restore affected systems from clean backups; bring services back online, validate no threat remains.
6. **L**essons Learned — Post‑mortem review: document root‑cause, gaps found, implement improvements to prevent recurrence.

#### NIST SP 800‑61 Rev.2 IR Framework (4‑phase)
1. **Preparation** — Same as SANS.
2. **Detection and Analysis** — Merges SANS Identification phase.
3. **Containment, Eradication, and Recovery** — Combines SANS three phases into one large operational phase.
4. **Post‑Incident Activity** — Equivalent to SANS Lessons Learned.

> Important: Both frameworks describe a **cyclical lifecycle**, not strictly linear sequence. Activities can loop back to earlier phases during investigation.
- Answer framework comparison questions.

### Task 5 — Incident Response Techniques
#### IR supporting tooling
- **SIEM**: Centralised log aggregation, alerting, correlation for detection & analysis phase.
- **EDR / Antivirus‑EPP**: Endpoint visibility, malware detection, host‑isolation for containment actions.
- Forensics tools: Evidence acquisition, forensic imaging, artifact parsing (used during identification / eradication).

#### Playbooks vs Runbooks
1. **Playbooks**: High‑level strategic guidelines for a specific incident‑type (e.g ransomware playbook). Defines roles, decision‑points, scope, escalation criteria. *What needs to be done.*
2. **Runbooks**: Detailed low‑level step‑by‑step technical procedure. *Exactly how to execute each action.*

#### Incident Response Plan (IRP)
Formal organisational document: defines IR‑team members & responsibilities, severity‑based escalation paths, communication procedures (internal, stakeholders, customers, regulators), legal / compliance requirements, contact lists.
- Answer technique‑related knowledge‑check questions.

### Task 6 — Lab Work Incident Response
Deploy the lab VM; hands‑on practical incident‑response simulation exercise.

Lab scenario: A confirmed security‑incident has occurred. You follow IR‑framework workflow:
1. Detection & analysis: Review logs / alerts to scope incident.
2. Perform containment actions (isolate affected host).
3. Eradicate the threat artefacts and persistence mechanisms.
4. Complete recovery steps.
5. Document findings, retrieve challenge flag.

> Lab reinforces the real‑world priority: **contain first before attempting to clean systems, preserve forensic evidence**.
- Complete lab steps and capture challenge flag; mark task ready.

### Task 7 — Conclusion
Recap:
- Distinguish events, alerts(true‑/false‑positive), confirmed incidents; incident severity tiers.
- Common incident families: malware, phishing, data‑breach, insider‑threat, DoS, web‑app exploits, credential compromise.
- Two major frameworks: SANS PICERL six‑phase lifecycle and NIST SP 800‑61 four‑phase cyclical lifecycle.
- IR tooling (SIEM / EDR / forensics tools); difference between high‑level playbooks and technical runbooks; components of an IR‑plan.
- Hands‑on lab practising full incident‑response workflow on lab VM.
- Reading‑only conclusion task.

## What I Learned
- **Event**: raw log observation; **alert**: system notification; **incident**: confirmed real security violation. Alerts can be true‑positive or false‑positive.
- Multiple incident types: malware, phishing, data‑breach, insider threat, DoS, web‑app exploitation, stolen credentials. Incident severity defines response priority.
- **SANS PICERL six‑phase IR lifecycle**: Preparation → Identification → Containment → Eradication → Recovery → Lessons Learned.
- **NIST SP 800‑61 four‑phase IR lifecycle**: Preparation → Detection & Analysis → Containment‑Eradication‑Recovery → Post‑Incident‑Activity.
- Containment goal: "stop the bleeding" before eradication; preserve forensic evidence during containment.
- **Playbooks = high‑level what‑to‑do guidelines; Runbooks = detailed step‑by‑step technical how‑to procedures**.
- IR‑plan defines team roles, escalation paths, communication and regulatory obligations for organisation.
- Tools: SIEM for detection‑analysis; EDR/AV for endpoint response; forensics utilities for evidence handling.
- Practical lab walked through real‑simulated IR workflow: analyse → contain → eradicate → recover.

## Challenges & Observations
> - Containment must happen **before eradication**. If you clean‑up first you risk destroying forensic evidence and letting threat spread further.
> - IR frameworks are cycles, not purely linear; investigations often loop back to earlier phases.
> - Lessons‑Learned / Post‑Incident‑Activity phase is frequently skipped by tired teams, yet it is critical to prevent repeat incidents.
> - Playbooks answer *what should we do*; runbooks answer *exactly how do we perform each technical step*.
> - This room is premium‑only; requires TryHackMe Premium / Max subscription to access VM lab.

## Useful Notes
> Incident Response Fundamentals Cheat‑Sheet

**SANS PICERL (6‑phase)**
1. **P**reparation
2. **I**dentification
3. **C**ontainment
4. **E**radication
5. **R**ecovery
6. **L**essons Learned

**NIST SP 800‑61 (4‑phase)**
1. Preparation
2. Detection and Analysis
3. Containment, Eradication, and Recovery
4. Post‑Incident Activity

| Term | Summary |
|---|---|
| True‑Positive | Alert correctly indicates real malicious activity |
| False‑Positive | Alert fires, activity is benign |
| Playbook | High‑level incident‑type response guidelines (“what”) |
| Runbook | Detailed step‑by‑step technical procedure (“how”) |

> Key IR principle: Contain first, preserve forensic evidence, then eradicate threat.

> Lab note: Task 6 uses deployable VM. Room is TryHackMe Premium‑only.

## Personal Takeaways
> This room formalizes the complete incident‑response lifecycle. Understanding SANS and NIST frameworks is very common for cybersecurity interviews. A critical mindset shift: during an incident your first priority is containment and evidence preservation, not immediately deleting malware. Playbooks and runbooks turn ad‑hoc firefighting into repeatable, consistent processes for security teams.
