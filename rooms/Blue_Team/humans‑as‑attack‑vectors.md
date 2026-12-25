# TryHackMe: Humans as Attack Vectors
> Room URL: https://tryhackme.com/room/humansattackvectors
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC / Social‑Engineering

## Room Goal
Learn why human users are a common attack vector for adversaries. Covers social‑engineering attack types, manipulation techniques, how attackers exploit human psychology, and SOC/defensive controls to mitigate these threats. Includes an interactive web‑based practice simulation; no lab VM required.

## Prerequisites
- No Windows/Linux VM to deploy
- Task 5 contains embedded web simulation, use the **View Site** button to launch the practice environment.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Read room overview: technical security controls (firewalls, AV, EDR) can be bypassed by targeting human behaviour. Humans are often the weakest link in security defences.
- Review learning objectives:
  - Understand why humans are valuable targets for threat actors
  - Learn common human‑focused attack varieties
  - Explore defensive safeguards people and SOC teams implement
  - Complete hands‑on practice identifying social‑engineering threats
- Finish reading and mark task complete.

### Task 2 — The Human Element
- Study the psychological factors attackers exploit: fear, urgency, authority, greed, curiosity, and trust.
- Understand core concepts:
  - Attack vector: the pathway an attacker uses to gain access to systems/data
  - Humans as a non‑technical attack vector, does not require exploiting software vulnerabilities
- Learn how attackers research victims via open‑source intelligence (OSINT) to craft convincing lures.
- Answer knowledge‑check questions, mark task done.

### Task 3 — Attacks on Humans
Breakdown of primary human‑targeted attack varieties:
- **Phishing**: Mass‑scale deceptive emails/messages sent to many users, broad target pool.
- **Spear‑phishing**: Targeted phishing against a specific individual or department, uses researched personal details for higher credibility.
- **Whaling**: High‑value spear‑phishing aimed at C‑suite / executive level staff.
- **Vishing**: Voice / phone‑based social‑engineering (voice phishing).
- **Smishing**: SMS / text‑message phishing.
- **Pretexting**: Building a fake scenario or identity to trick victims into releasing information.
- **Baiting**: Offering tempting downloads/media to lure users into running malicious content.

- Review real‑world example scenarios for each attack style.
- Complete task questions and mark finished.

### Task 4 — Defending Humans
Covers safeguards from end‑user, SOC, and organisational perspectives:

**End‑user defences**
- Security awareness training; learn to spot red flags: urgency, suspicious links, unexpected attachments, bad grammar, unusual sender addresses.
- Verify requests out‑of‑band (separate phone call, different chat channel) before acting on suspicious messages.

**Organisational & SOC defences**
- Email security gateways to filter malicious attachments and phishing links.
- SIEM / EDR alerts for indicators of user compromise.
- Phishing simulation exercises for staff training.
- Incident response playbooks for reported phishing events.
- Security policies restricting what information employees may share externally.

- Understand SOC responsibilities: triage phishing reports, investigate potential user‑compromise alerts, contain threats when users fall victim.
- Answer task questions; mark task complete.

### Task 5 — Practice
Interactive web‑based lab exercise:
1. Click green **View Site** button to open the simulation webpage.
2. Review multiple sample messages (email, SMS, phone transcript examples).
3. Identify which samples represent social‑engineering attacks and spot the red‑flag indicators within each.
4. Use your simulation observations to respond to TryHackMe task questions.
5. Mark task finished.

### Task 6 — Conclusion
- Recap of key social‑engineering attack types and defensive measures.
- View suggested next rooms in the learning path.
- Reading‑only task, no questions.

## What I Learned
- Attackers frequently target human psychology instead of exploiting software bugs; people count as a critical attack vector.
- Phishing, spear‑phishing, whaling, vishing, smishing all follow similar manipulation patterns but use different mediums and target scope.
- Defending humans is a shared responsibility: end‑user vigilance, technical email filtering, organisational training, plus SOC incident handling all work together.
- Red‑flags to look for: urgent pressure to act, requests for credentials, unusual attachments, suspicious URLs, impersonation of authority figures.
- SOC analysts will regularly triage user‑reported phishing alerts as part of day‑to‑day Blue‑team work.
