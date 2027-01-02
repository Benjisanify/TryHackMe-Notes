# TryHackMe: SOC L1 Alert Reporting
> Room URL: https://tryhackme.com/room/socl1alertreporting
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC / Alert‑Reporting‑Escalation / SAL1 Prep

## Room Goal
Build critical L1 SOC soft‑skill workflows: writing professional alert comments/reports, proper alert escalation rules, and cross‑team crisis communication practices. Builds directly on the prior *SOC L1 Alert Triage* room; hands‑on work is completed within the same browser‑based simulated SOC‑SIEM dashboard. Prepares for SOC Simulator and SAL1 certification. No VM required.

## Prerequisites
- Complete **SOC L1 Alert Triage**
- Basic understanding of common cyber‑attack types
- Knowledge of Tier‑1 SOC analyst duties
- Use embedded browser SOC‑Dashboard; reset simulation if lab state becomes broken.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: After initial triage, L1 analysts need skills for documenting findings, escalating true‑positive threats, and communicating with other teams. Covers three core concepts: **alert reporting, escalation, communication**.
- Learning Objectives:
  - Understand why reporting and escalation are mandatory SOC processes
  - Write structured alert comments/case reports using the Five‑Ws framework
  - Learn escalation triggers and real‑world communication best‑practices
  - Apply all concepts in the SIEM simulation lab
  - Build readiness for SOC Simulator and SAL1 certification
- Open the SOC‑Dashboard simulation, confirm lab access and mark task finished.

### Task 2 — Alert Funnel
- Review the alert lifecycle funnel: Alerts arrive for L1 review; majority are closed as False‑Positive noise; complex/high‑risk True‑Positive alerts get escalated to L2 for deeper investigation & remediation.
- Define core terms:
  1. **Alert Reporting**: Formal written documentation of investigation steps, evidence and analyst findings attached to the alert ticket. Critical for escalations and long‑term records.
  2. **Alert Escalation**: Process of passing a high‑risk alert ticket to L2 analysts for further work.
  3. **Communication**: Interacting with IT, HR, management or external parties during alert handling.
- Explore sample alerts inside the dashboard, answer knowledge‑check questions and mark task done.

### Task 3 — Reporting Guide
Why high‑quality alert reports matter:

| Purpose | Explanation |
|---|---|
| Provide escalation context | Well‑written notes drastically reduce time L2 spends re‑investigating from scratch |
| Preserve permanent records | Raw SIEM logs may only be retained for months; alert comments are stored long‑term |
| Build analyst skill | Summarising evidence forces clear understanding of the observed activity |

**Five‑Ws reporting framework (mandatory template for L1 comments):**
- **Who**: User/account performing the activity
- **What**: Exact sequence of suspicious actions
- **When**: Precise timestamps for start‑and‑end of observed events
- **Where**: Affected hostnames, IP‑addresses, websites or file‑paths
- **Why**: Most important; evidence‑based reasoning behind your True‑Positive / False‑Positive verdict

**Lab workflow steps:**
1. Inside SOC dashboard select the phishing‑related alert
2. Assign alert to yourself, change status to `In Progress`
3. Write analyst comment following the full Five‑Ws structure (do **not** change alert status to closed; only save comment)
4. Receive simulation flag for correctly formatted report
5. Answer dashboard observation‑based questions, mark task complete.

> Note: Writing bullet‑point lists will not trigger the lab flag; write coherent paragraph‑form notes.

### Task 4 — Escalation Guide
Conditions that require you as L1 to escalate an alert to L2 analyst:
1. Alert indicates major cyber‑attack requiring DFIR / deep investigation
2. Remediation actions needed: host isolation, malware removal, password resets (actions outside L1 authority)
3. Must communicate with management, customers, legal or law‑enforcement
4. You cannot interpret the alert and require senior guidance (always escalate rather than guess and close)

**Standard Escalation Workflow:**
1. Set alert status to `In Progress`, complete investigation
2. Write full Five‑Ws alert report and set your verdict
3. Re‑assign the alert ticket to the on‑shift L2 analyst
4. Notify L2 via corporate chat / direct communication

> L2 will read your existing report as starting point for their deeper analysis.

**Lab steps:**
1. Take the previously worked phishing alert, complete required report
2. Re‑assign the alert ticket to on‑shift L2 analyst in simulation dashboard
3. Receive escalation‑success flag
4. Load the second new alert in queue; write Five‑Ws analyst comment, apply verdict, decide whether escalation is needed and follow workflow
5. Collect lab completion flag, answer task questions and mark task done.

### Task 5 — SOC Communication
Covers real‑world crisis‑communication scenarios SOC analysts can encounter:

1. Critical alert but assigned L2 is unresponsive for 30+ minutes: follow emergency contact chain: attempt L2 → then L3 → then SOC manager. Do **not** immediately call manager first.
2. Compromised chat‑account alert: never contact victim user over the potentially‑compromised chat platform; use out‑of‑band contact method e.g. phone‑call.
3. Alert flood / surge of critical alerts: follow prioritisation rules and notify L2 of the high‑volume situation.
4. Realise you previously mis‑classified an alert: immediately notify L2 of your concern; threat‑actors can lay dormant for extended periods.
5. SIEM logging/search is broken: document what you can observe, do not skip alert; report issue to L2 or SOC‑Engineer.

- Answer scenario‑based yes/no knowledge‑check questions and mark task complete.

### Task 6 — Conclusion
- Recap: Reporting preserves investigation context for hand‑off; escalation ensures serious threats get proper remediation; good cross‑team communication prevents mis‑steps during security events.
- Confirm readiness for next SOC learning modules, mark task finished.

## What I Learned
- It is not sufficient to just label alerts True‑Positive / False‑Positive. L1 must document the full investigation story in alert comments.
- **Five‑Ws framework** provides a repeatable, consistent template for every alert report. Why (verdict reasoning) is the most critical field.
- Not all True‑Positive alerts need escalation; escalate only when deeper investigation, remediation or senior support is needed. If confused, escalate rather than guess.
- Escalation is two‑part action: re‑assign ticket **plus** notify senior analyst. The written report gives L2 the required starting context.
- Crisis‑communication rules: use out‑of‑band channels for compromised accounts, know emergency contact escalation chain, report tooling failures instead of ignoring alerts.
