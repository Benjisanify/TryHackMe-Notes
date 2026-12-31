# TryHackMe: Careers in Cyber
> Room URL: [https://tryhackme.com/room/careersincyber](https://tryhackme.com/room/careersincyber)
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Career‑Guidance / Careers‑in‑Cyber‑Roles‑Learning‑Paths‑Blue‑Team‑Red‑Team
> Status: ✅ Completed

## Room Goal
An orientation room rather than a technical one: it maps the roles that actually exist inside cyber security — **Security Analyst, Security Engineer, Incident Responder, Digital Forensics Examiner, Malware Analyst, Penetration Tester, Red Teamer** — and explains what each one does day to day, which metrics or deliverables they're judged on, and which TryHackMe learning path leads there. It closes with a short preference quiz that suggests a role match. No labs, no VM, no attack surface: the value is knowing which door you want to walk through and what the job behind it looks like.

## Prerequisites
- None. The room is marked *info* difficulty and takes about 10 minutes.
- Useful context: a rough sense of the offensive/defensive split (from the Offensive Security Intro and Defensive Security Intro rooms).
- Lab: none. Every task is read‑and‑complete; Task 9 opens a short questionnaire.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — The Open Door
- Framing: the demand is structural, not speculative — millions of security roles sit unfilled because organisations (banks, hospitals, governments) created the positions faster than the workforce could be trained.
- Why people move in: strong starting salaries, genuinely varied work, and a shortage that means hiring managers compete for candidates rather than the reverse.
- How the room is structured: one task per role, then a quiz. Each role page gives responsibilities plus the recommended path, so you can read it as a menu instead of a syllabus.
- Read the intro; mark completed.

### Task 2 — Security Analyst
The day‑to‑day pulse of an organisation's security posture — the role most people enter the field through.

- **What they do:** monitor and protect the network, investigate alerts, and turn what they see into reports and plans.
- **Responsibilities:**
  - Work across teams to understand the security situation company‑wide
  - Produce regular reports on network state, logging issues and how each was handled
  - Build security plans from emerging attack trends and what individual teams need to keep data safe
- **Where it sits:** defensive, but heavily communication‑driven — the output is judgement written down, not exploits.
- **Typical progression:** Pre Security → Cyber Security 101 → SOC Level 1.
- Read and mark completed.

### Task 3 — Security Engineer
The builders: they turn the analysts' findings into controls that exist in production.

- **What they do:** design, implement and maintain the systems that keep a company protected, using input from analysts and other security staff to counter web attacks, network threats and new attacker tactics.
- **Responsibilities:**
  - Test and verify that security measures across software actually work
  - Monitor networks and reports, keep systems updated, fix vulnerabilities
  - Determine which security systems the company needs, then put them in place
- **Where it sits:** engineering‑heavy defensive work — closer to systems design than to incident handling.
- **Typical progression:** SOC Level 1 → Jr Penetration Tester → Offensive Pentesting (understanding attacks is what makes the controls sensible).
- Read and mark completed.

### Task 4 — Incident Responder
The role that exists only while something is on fire — highest pressure, shortest decision windows.

- **What they do:** take over when an attack is in progress: scope it, contain it, recover, and then explain it.
- **Key metrics:** **MTTD** (mean time to detect), **MTTA** (mean time to acknowledge), **MTTR** (mean time to recover) — smaller is better on all three, and they're the numbers the role is measured by.
- **Responsibilities:**
  - Develop and maintain a clear, actionable incident response plan
  - Keep security best practices in place and support the response process during incidents
  - Write post‑incident reports and feed the lessons back into preparation
- **Where it sits:** defensive, real‑time; overlap with DFIR (forensics supplies the evidence, IR supplies the decisions).
- **Typical progression:** SOC Level 1, plus playbooks and drill practice.
- Read and mark completed.

### Task 5 — Digital Forensics Examiner
Evidence work — either for law enforcement solving crimes, or inside a company investigating policy violations and insider incidents.

- **What they do:** acquire, preserve, analyse and report on digital evidence.
- **Responsibilities:**
  - Collect digital evidence while following legal procedure (chain of custody is the whole job)
  - Analyse the evidence to answer the case's questions
  - Document findings and produce the report
- **Where it sits:** defensive/investigative; the discipline is process integrity as much as tooling — artefact types span disk, memory, logs and network captures.
- Read and mark completed.

### Task 6 — Malware Analyst
Reverse engineering with a purpose: work out what a suspicious program does and how.

- **What they do:** dissect malicious code; a large part of the job is decompiling/disassembling compiled programs back into something readable.
- **Background needed:** solid programming, especially low‑level (assembly, C), plus OS internals and familiarity with disassemblers, debuggers and sandboxes.
- **Responsibilities:**
  - **Static analysis** — reverse the program without running it
  - **Dynamic analysis** — run it in a controlled environment and observe behaviour
  - Document findings and report indicators
- **Where it sits:** defensive support role; feeds detection content (YARA, Sigma) and IR scoping. This is the room family that REMnux, FlareVM and CAPA belong to.
- Read and mark completed.

### Task 7 — Penetration Tester
Ethical hacking with a deadline and a report: break in before the bad guys do, then prove how much damage a real attack could cause.

- **What they do:** test computer systems, networks and web applications for vulnerabilities, exploit them to demonstrate impact, and hand the company a fix list.
- **Responsibilities:**
  - Test systems, networks and web apps for vulnerabilities
  - Perform security assessments and audits
  - Report findings and recommend remediation
- **Where it sits:** offensive, but scoped and authorised — the deliverable is the report, not the shell.
- **Typical progression:** Jr Penetration Tester → Offensive Pentesting.
- Read and mark completed.

### Task 8 — Red Teamer
Pentesting's stealthier sibling: instead of enumerating every finding, simulate one realistic adversary end to end and see whether the defenders notice.

- **What they do:** act like a real threat actor — gain a foothold, stay hidden, maintain access, and test how well the company detects and responds. Engagements can run up to a month and are usually delivered by an external team.
- **Responsibilities:**
  - Emulate a threat actor rather than audit a checklist
  - Exploit vulnerabilities, maintain access, avoid detection
  - Test security controls, threat intelligence and incident response
  - Report findings with clear improvement recommendations
- **Where it sits:** offensive, but the actual customer is the blue team — success is measured in detection gaps found, not hosts owned.
- **Typical progression:** Jr Penetration Tester → Offensive Pentesting → Red Teamer; makes most sense for organisations with a mature security programme.
- Read and mark completed.

### Task 9 — Quiz
A short preference questionnaire that returns a suggested role based on your answers. Treat the result as a nudge, not a verdict — the room's own framing is that motivation beats a matching algorithm.

- Complete the quiz and mark the room finished.

## What I Learned
- The field splits cleanly into **build** (Security Engineer), **watch** (Security Analyst), **react** (Incident Responder), **investigate** (DF Examiner), **dissect** (Malware Analyst) and **attack** (Pentester, Red Teamer) — every role sits somewhere on that map.
- **Analyst vs Engineer** is the easiest pair to confuse: the analyst produces judgement and reports, the engineer turns them into controls and verifies they work.
- **Incident Responder** is the only role whose performance is a set of clocks — MTTD, MTTA, MTTR — which is why playbooks and drills matter more than tools.
- **Pentester vs Red Teamer** isn't seniority, it's objective: coverage of vulnerabilities vs realism of an adversary, with the report aimed at different consumers.
- **Malware Analyst** is the most programming‑dependent defensive role — assembly/C and OS internals aren't optional.
- **DF Examiner** is process‑first: legal procedure and documentation decide whether the work is usable at all.
- Each role page ends with a **learning path**, which is effectively the room telling you what to study next rather than what to memorise now.

## Challenges & Observations
> - This room has no labs and no flags — every task is read‑and‑complete, so don't go looking for a machine to deploy.
> - The roles overlap deliberately (IR ↔ DFIR, Pentester ↔ Red Teamer, Analyst ↔ Engineer); the useful distinction is *which deliverable you're judged on*, not job titles, which vary by company.
> - Job titles are inconsistent across employers: "Security Analyst" can mean SOC triage in one company and GRC paperwork in another. Read responsibilities, not titles.
> - The quiz is preference‑based, not graded — retaking it to get a "better" answer defeats its purpose.
> - The suggested paths are ordered, not exclusive: a defender benefits from pentest knowledge and vice versa, which is why the Engineer path includes offensive modules.

## Useful Notes
> Careers in Cyber Cheat‑Sheet

**Roles → mission**
| Role | Mission | Orientation |
|---|---|---|
| Security Analyst | Monitor, investigate alerts, report posture, plan | Defensive |
| Security Engineer | Design, implement and verify controls | Defensive (build) |
| Incident Responder | Contain and recover live incidents; MTTD/MTTA/MTTR | Defensive (react) |
| Digital Forensics Examiner | Acquire, preserve, analyse, report evidence | Defensive (investigate) |
| Malware Analyst | Static + dynamic analysis of malicious code | Defensive (support) |
| Penetration Tester | Find and exploit vulnerabilities, report fixes | Offensive (scoped) |
| Red Teamer | Emulate an adversary, test detection & response | Offensive (stealth) |

**Metrics & artifacts**
| Term | Meaning |
|---|---|
| MTTD | Mean time to detect |
| MTTA | Mean time to acknowledge |
| MTTR | Mean time to recover |
| Chain of custody | Documented legal handling of evidence (DF) |
| Static vs dynamic analysis | Inspect without running vs run in a controlled environment (malware) |
| Engagement report | The deliverable for pentest/red team work |

**Suggested paths**
| Role | Path |
|---|---|
| Security Analyst | Pre Security → Cyber Security 101 → SOC Level 1 |
| Security Engineer | SOC Level 1 → Jr Penetration Tester → Offensive Pentesting |
| Incident Responder | SOC Level 1 + IR playbooks/drills |
| Digital Forensics Examiner | DFIR/forensics labs on top of SOC fundamentals |
| Malware Analyst | SOC Level 1 → malware/RE labs + programming (C, assembly) |
| Penetration Tester | Jr Penetration Tester → Offensive Pentesting |
| Red Teamer | Jr Penetration Tester → Offensive Pentesting → Red Teamer |

> Note: this room is read‑only — no flags or knowledge‑check values exist for it, and none are recorded here.

## Personal Takeaways
> The most useful thing here isn't the role list, it's the reminder that every role answers a different question: *is it running?* (Analyst), *is it built correctly?* (Engineer), *what is happening right now?* (IR), *what actually happened?* (Forensics), *what does this code do?* (Malware), *how would someone get in?* (Pentester), *would we notice?* (Red Team). Picking a lane early is less important than picking one and finishing a path — the adjacent roles all borrow from each other, and the rooms already completed (REMnux, FlareVM, CAPA, Security Principles) sit squarely in the malware/DFIR corner of this map.
