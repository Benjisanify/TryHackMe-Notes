# TryHackMe: SOC Metrics and Objectives
> Room URL: https://tryhackme.com/room/socmetricsobjectives
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC / SOC‑KPIs‑Metrics / SLA / SAL1 Prep

## Room Goal
Learn SOC performance measurement, key time‑based metrics (MTTD, MTTA, MTTR), SLA agreements, quality‑based metrics like False‑Positive‑Rate. Understand how L1 analyst actions influence these KPIs and practice diagnosing poor‑metric scenarios inside embedded browser‑based simulation. No VM required; lab uses web‑based scenario challenges.

## Prerequisites
- Completed **SOC Workbooks and Lookups**
- Understand alert properties: severity, status, verdict
- Know difference between Internal (in‑house) SOC and MSSP

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: SOC teams are measured by performance indicators/metrics. Metrics reveal team strengths and gaps, guide process improvements. Covers time‑metrics, false‑positive rate, and mitigation for poor performance.
- Learning Objectives:
  - Understand SLA, MTTD, MTTA, MTTR definitions
  - Grasp impact of False‑Positive Rate (FPR)
  - Identify what L1 analysts can do to improve SOC metrics
  - Practice diagnosing and fixing metric‑related problems in scenario‑based simulation
- Read introduction text and mark task finished.

### Task 2 — Core Metrics
Introduces foundational SOC quality‑focused KPIs:
1. **Alert Count (AC)** — total alerts received by SOC. Ideal: 5‑30 alerts per L1 analyst per shift.
    - Too many → analyst alert fatigue, real threats missed.
    - Zero alerts is **not good**: indicates broken detection rules or log ingestion gaps.
2. **False Positive Rate (FPR)** — `False‑Positive Alerts / Total Alerts`.
    - High FPR (>80%) creates heavy noise load, burns analyst time, increases risk real threats get ignored.
    - Fix: tune detection rules, add enrichment lookups, automate repetitive noise cases.
3. **Alert Escalation Rate (AER)** — `Escalated Alerts / Total Alerts`.
    - Measures L1 independence. Target generally below 50‑20%.
    - Important caveat: **never close an alert you do not understand just to lower escalation rate; always escalate when uncertain**.
4. **Threat Detection Rate (TDR)** — percentage of real threats successfully detected by SOC tooling. Target as close to 100% as possible; missed threats represent security failures.

- Answer knowledge‑check questions, mark task done.

### Task 3 — Triage Metrics (Time‑based KPIs & SLA)
**SLA (Service‑Level Agreement):** Formal written agreement defining performance targets; applies for internal SOC or between MSSP and paying customers. SLA thresholds differ per alert severity (Critical > High > Medium > Low).

Key time‑based metrics:

| Metric | Common SLA Target | Definition | Responsible Party |
|---|---|---|---|
| **MTTD (Mean Time To Detect)** | 5 min | Average time *from attack start* until security tools generate alert | Detection / SOC Engineers (log ingestion, detection rules) |
| **MTTA (Mean Time To Acknowledge)** | 10 min | Average time *from alert creation* until L1 analyst starts triage (`In‑Progress` status) | L1‑Analyst shift workload, alert notification systems |
| **MTTR (Mean Time To Respond)** | 60 min | Total average time from alert creation until SOC contains / stops breach. Includes MTTA + investigation + escalation + remediation work | Entire SOC team (L1, L2, Engineers) |

> Calculation note: MTTR aggregates acknowledgment, investigation, escalation and remediation time.
> SLA also defines SOC availability schedules: 8‑5 / 8‑5 work‑hours only vs full 24/7 shift coverage. If SOC only operates business‑hours, alerts arriving outside work‑hours will wait until next working day for acknowledgment.

**Lab steps:**
- Work through calculation‑based scenario examples in the room, compute MTTD/MTTA/MTTR values from timelines provided.
- Answer scenario‑based questions, mark task complete.

### Task 4 — Improving Metrics
Review root causes and corrective actions when metrics degrade.

**When FPR (False‑Positive‑Rate) is too high:**
1. Work with SOC Engineers to tune detection rules to reduce noise
2. Use asset‑identity‑network enrichment lookups to filter known legitimate activity
3. Automate repetitive benign alert patterns with SOAR

**When MTTD is too high (slow detection):**
1. Check log‑ingestion pipeline for delays
2. Review detection‑rule logic and coverage gaps
3. Tune SIEM log collection configuration

**When MTTA is too high (slow analyst acknowledgment):**
1. Ensure alerts get real‑time notifications to on‑shift analysts
2. Balance alert load evenly across shift team members
3. Prioritise alerts strictly by severity + age

**When MTTR is too high (slow breach containment):**
1. Validate escalation procedures and workbook/runbook completeness
2. Ensure clear hand‑off when escalating from L1 → L2
3. Verify on‑call contacts are defined for after‑hours critical incidents

> Critical reminder for L1: you cannot fix MTTD (engineer responsibility), but your triage speed and correct use of workbooks directly impacts MTTA and MTTR. Never game metrics by closing alerts prematurely without full investigation.

- Complete knowledge‑check questions and mark task finished.

### Task 5 — Practice Scenarios
Interactive browser‑based challenge simulation:
1. Open scenario dashboard, read real‑world SOC management / customer complaint scenarios.
2. For each case, identify which metric(s) are failing (high MTTA, high MTTR, excessive false‑positives etc.)
3. Pick the most appropriate corrective‑action from multiple‑choice options to resolve the root‑cause issue.
4. Complete all scenarios correctly to obtain simulation flags (no raw flags stored in these notes).
5. Answer room task questions and mark task done.

> If simulation does not award flag, use the scenario reset button to restart.

### Task 6 — Conclusion
- Recap: SOC metrics measure team performance but should never incentivise bad analyst behaviour (e.g. guessing verdict just to lower escalation numbers). Metrics are tool for process improvement only.
- Preview subsequent SOC‑path learning modules; reading‑only, mark task complete.

## What I Learned
- Four core quality metrics: Alert Count (AC), False‑Positive Rate(FPR), Alert Escalation Rate(AER), Threat Detection Rate(TDR).
- Time‑based metrics breakdown:
  - MTTD: time for tools to spot attack (engineer owned)
  - MTTA: time for L1 to pick‑up alert (L1 shift‑work impact)
  - MTTR: full end‑to‑end time until breach containment (whole‑team responsibility)
- SLA defines formal performance targets; can vary for internal SOC vs MSSP customer contracts.
- High false‑positive rate is dangerous: analyst fatigue can cause real threats to be overlooked.
- Important guardrail: metrics are for improvement; do not close or mis‑classify alerts just to hit KPI numbers. Escalate whenever you lack clarity.

## Useful Notes
No VM, evtx or command‑line tools. Lab consists of calculation exercises and multiple‑choice scenario simulation.
ves + update README progress tracker`

Just share your next TryHackMe room URL and I will generate the next complete markdown note for your GitHub repo.
