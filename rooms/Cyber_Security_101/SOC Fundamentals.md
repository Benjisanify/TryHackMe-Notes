# TryHackMe: SOC Fundamentals
> Room URL: https://tryhackme.com/room/socfundamentals
> Date completed: N/A (In‑Progress / Not Completed)
> Difficulty: Easy
> Category: Skill_Boosters / Defensive‑Security‑SOC‑People‑Process‑Technology‑SIEM‑EDR‑Alert‑Triage‑5Ws

## Room Goal
Learn core **SOC (Security Operations Center)** fundamentals. Understand SOC mission, the three critical pillars: **People, Process, Technology**. Explore SOC job‑role hierarchy, alert‑triage 5‑Ws methodology, common security tools (SIEM, EDR, Firewall). In‑browser practical lab simulating a Level‑1 SOC analyst performing alert triage for a port‑scan alert. Builds on the *Defensive Security Intro* room knowledge.

## Prerequisites
- Completed **Defensive Security Intro**
- No prior SOC experience required
- Lab: Built‑in split‑view static simulation site; **no deployable VM required**.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction to SOC
- **SOC = Security Operations Center**: A dedicated 24/7 security team/facility for continuous monitoring organisation networks & assets, identify suspicious activity to prevent damage.
- Learning Objectives:
  - Establish SOC baseline understanding
  - Understand SOC detection & response capabilities
  - Master three SOC pillars: People, Process, Technology
  - Complete practical Level‑1 analyst simulation exercise
> Question answer: **Security Operations Center**
- Read intro content; mark task ready.

### Task 2 — Purpose and Components
SOC core functions split into **Detection** and **Response**.

#### Detection activities
1. Detect vulnerabilities in software/systems
2. Detect unauthorised user activity / suspicious logins
3. Detect security‑policy violations
4. Detect network / system intrusions

#### Response activities
- Assist incident‑response team: minimise incident impact, perform root‑cause analysis.

✅ **Three SOC pillars**: `People, Process, Technology`
A mature SOC requires all three working together.
> Question answers:
> 1. Detection
> 2. People, Process, Technology
- Study SOC purpose & pillars; answer knowledge‑check questions.

### Task 3 — People (SOC team roles & responsibilities)
SOC tiered analyst hierarchy plus supporting specialist roles:

| Role | Responsibilities |
|---|---|
| **SOC Analyst Level 1** | First‑responder; perform initial **alert triage**, classify alert severity, escalate and report events. |
| **SOC Analyst Level 2** | Deep‑dive investigations, correlate data from multiple log‑sources. |
| **SOC Analyst Level 3** | Senior threat‑hunting, hands‑on incident‑response (containment, eradication, recovery). |
| **Security Engineer** | Deploy, configure, maintain security tooling. |
| **Detection Engineer** | Write detection rules / alert logic for security platforms. |
| **SOC Manager** | Oversee SOC workflows; liaise with CISO to report organisational security posture. |

> Question answers:
> 1. SOC Analyst (Level 1)
> 2. Detection Engineer
- Review SOC‑team roles; complete questions.

### Task 4 — Process
Key SOC operational workflows:
1. **Alert Triage**: Analyse incoming security alerts, prioritise severity. Uses the **5 Ws framework** to investigate every alert:
    - **What**: What event/activity took place?
    - **When**: Exact timestamp of event
    - **Where**: Affected host / system / location
    - **Who**: User / source actor responsible for activity
    - **Why**: Root‑cause / motive behind the activity
2. **Reporting**: Escalate valid alerts as tickets; document full 5 Ws plus supporting evidence/screenshots.
3. **Incident Response & Forensics**: For high‑severity confirmed incidents; perform forensic analysis to find root‑cause.

> Question answers:
> 1. Who
> 2. What
- Learn triage 5‑Ws methodology; answer knowledge‑check.

### Task 5 — Technology
Security tooling to automate detection and reduce manual analyst workload.

Major SOC tools:
1. **SIEM (Security Information and Event Management)**
    - Collect logs from heterogeneous log‑sources, correlate events, apply detection rules to generate security alerts.
    - Primary capability: **detection & alerting only**, does not perform automated response actions.
2. **EDR (Endpoint Detection and Response)**
    - Operates on endpoints (PC/laptop/server). Provides real‑time endpoint visibility, can execute automated response actions (isolate host, kill malicious processes).
3. **Firewall**: Network barrier; filters inbound/outbound network traffic according to rule‑sets.

Other tooling mentioned: Antivirus/EPP, IDS/IPS, XDR, SOAR. Tool selection depends on organisation threat‑surface and budget.

> Question answers:
> 1. Firewall
> 2. yea
- Understand SOC tool capabilities; answer questions.

### Task 6 — Practical Exercise of SOC
In‑browser split‑view simulation (`View Site` button).
Scenario: You act as **Level 1 SOC Analyst**. Alert triggered for port‑scan activity. Context: internal vulnerability‑assessment team is running authorised port‑scan originating from host `10.0.0.8`.

Triage exercise questions (applying 5 Ws):
1. What: Activity triggering alert
2. When: Exact timestamp
3. Where: Destination host‑IP
4. Who: Source hostname
5. Why: Activity is **Intended (authorised)** — not malicious
6. Additional note: Has response been sent back to scanner‑IP? (yea/nay)
7. Retrieve final flag after closing alert.

> Lab note: This teaches real‑world triage: not every alert equals malicious incident; some events are authorised business activity.
- Complete simulation and collect flag.

### Task 7 — Conclusion
Recap: SOC = 24/7 monitoring for threats; three pillars People‑Process‑Technology; tiered analyst roles; alert‑triage 5‑Ws framework; core tools SIEM / EDR / Firewall; hands‑on Level‑1 analyst triage lab.
- Mark task ready.

## What I Learned
- **SOC (Security Operations Center)**: 24‑7 team for monitoring, detecting and responding to cybersecurity threats. Core mission split into **Detection** and **Response**.
- Three essential SOC pillars: **People, Process, Technology**. All three are required for mature SOC operations.
- SOC analyst tier model: L1 triage → L2 deep investigation → L3 threat‑hunting & incident‑response. Supporting roles: Security Engineer, Detection Engineer, SOC Manager.
- **Alert triage 5 Ws framework**: What, When, Where, Who, Why — standard methodology for analysing security alerts.
- Major defensive tools:
  - SIEM: aggregate & correlate logs; generate detection alerts (detection‑only).
  - EDR: endpoint‑level visibility plus automated response actions.
  - Firewall: filter inbound / outbound network traffic.
- Critical real‑world concept: Not every security alert indicates a real‑malicious incident; events can stem from authorised internal business‑activity (example: vulnerability‑assessment port‑scan). Completed browser‑based Level‑1 SOC analyst simulation lab.

## Challenges & Observations
> - SIEM only detects and alerts; it does **not** contain built‑in automated response capability; EDR provides response actions on endpoints.
> - L1 analysts handle high‑volume alert triage; majority of alerts are false‑positives or authorised activity.
> - 5‑Ws provides consistent repeatable checklist for every alert investigation to avoid missing context.
> - SOC is ineffective if any of the three pillars are missing: great tools without trained staff or documented processes produce poor results.

## Useful Notes
> SOC Fundamentals Cheat‑Sheet

**Three SOC pillars**
1. People
2. Process
3. Technology

**Alert Triage — 5 Ws Checklist**
- `What`: What activity occurred
- `When`: Time‑stamp of event
- `Where`: Affected asset / location
- `Who`: Actor / source entity
- `Why`: Root‑cause / motive (malicious or authorised)

| Tool | Core function |
|---|---|
| SIEM | Centralised log collection, correlation, alert generation (detection‑only) |
| EDR | Endpoint visibility + automated response actions |
| Firewall | Filter network inbound / outbound traffic |

> Lab note: Task 6 simulation uses `View Site` button; **no VM required**. Scenario: authorised internal port‑scan, not malicious threat.

## Personal Takeaways
> This room gives foundational SOC‑analyst baseline knowledge. It stresses that tooling alone is not enough for security operations; people and formal processes are equally important. The 5‑Ws triage framework provides a repeatable checklist for analysing every alert, and the practical lab illustrates a common real‑world case: alerts triggered by legitimate internal activity, not adversary attacks. This knowledge forms prerequisite groundwork for future SIEM‑focused TryHackMe labs.
