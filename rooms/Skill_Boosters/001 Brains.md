# TryHackMe: Brains
> Room URL: https://tryhackme.com/room/brains
> Date completed: N/A (In‑Progress / Not Completed)
> Difficulty: Easy
> Category: Skill_Boosters / Purple‑Team‑CVE‑2024‑27198‑TeamCity‑RCE‑Splunk‑Log‑Analysis‑RedBlue

## Room Goal
Purple‑team skill‑booster room: practice **both offensive (Red Team) and defensive (Blue Team)** workflows.
1. Red‑team: Exploit **CVE‑2024‑27198 TeamCity authentication bypass** vulnerability to achieve RCE and capture flag from compromised host.
2. Blue‑team: Use Splunk SIEM to investigate historical attack logs from the same compromise event; answer forensic investigation questions about attacker actions (backdoor user creation, malicious packages, malicious plugin).
> Two separate deployable lab machines for Red and Blue tasks.

## Prerequisites
- Basic web‑vulnerability understanding
- Basic log‑analysis / SIEM (Splunk) introductory knowledge
- Lab: AttackBox + two separate deployable VM instances (Red exploit target, Blue Splunk investigation VM)

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Red: Exploit the Server!
- Room scenario: Red‑team objective; exploit vulnerable TeamCity instance running on target VM.
- Vulnerability: **CVE‑2024‑27198 — TeamCity authentication‑bypass**, allows unauthenticated attacker to create admin user, upload malicious plugin and achieve remote‑code‑execution (RCE).

Workflow steps:
1. Deploy Red‑team lab VM, get `MACHINE_IP`.
2. Perform port‑scan (nmap): open ports `22(SSH)`, `80(HTTP)`, TeamCity web‑interface accessible on target.
3. Use public exploit for CVE‑2024‑27198 against TeamCity instance.
4. Exploit creates administrative account, uploads malicious plugin to gain RCE shell as `ubuntu` user.
5. Read flag file located at `/home/ubuntu/flag.txt` to answer task question.

> Deliverable question: What is the content of flag.txt in the user’s home folder?
- Complete exploitation and capture flag; mark task ready.

### Task 2 — Blue: Let's Investigate
Switch to Blue‑team defender perspective. Deploy separate investigation VM running **Splunk Enterprise**, pre‑ingested logs from the exact CVE‑2024‑27198 compromise event. Use Splunk `Search & Reporting` app to hunt attacker activity from log sources (`auth.log`, `dpkg.log`, TeamCity application logs).

Key Splunk search queries:
1. **Find backdoor created user** — search `source="/var/log/auth.log" *useradd*`; identify username of attacker‑created backdoor account (event timestamp July 4 2024).
2. **Find malicious installed package** — search dpkg install events: `source="/var/log/dpkg.log" *install*` filter to attack‑time window to find suspicious package name.
3. **Find malicious plugin** — search logs for `plugin` keyword within attack time‑window, identify plugin artifact uploaded via exploited TeamCity instance.

Questions for this task:
1. What is the name of the backdoor user which was created on the server after exploitation?
2. What is the name of the malicious‑looking package installed on the server?
3. What is the name of the plugin installed on the server after successful exploitation?

> Tips for Splunk lab: Use time‑picker set to `All‑time`; filter results using known attack timestamp (July 4 2024) to reduce noise. Extract fields for package / user names for easier analysis.
- Perform log‑hunting in Splunk, answer all blue‑team investigation questions; mark task ready.

## What I Learned
- **CVE‑2024‑27198 TeamCity authentication bypass**: Unauthenticated flaw allowing admin‑account creation, malicious plugin upload for remote‑code‑execution.
- Red‑team workflow: Exploit web vulnerability → obtain interactive shell → loot flag from user home directory.
- Purple‑team value: Same vulnerability seen from both attacker and defender viewpoints.
- Splunk basic investigation skills: search log sources (`auth.log`, `dpkg.log`), filter events by time‑window, extract fields, hunt for IOCs: `useradd` (backdoor user creation), package installation events, plugin upload logs.
- Key attacker post‑compromise actions observed in logs: create backdoor local user, install malicious packages, deploy malicious application plugin.

## Challenges & Observations
> - CVE‑2024‑27198 exploit chain relies on creating admin user then uploading malicious plugin for RCE; raw vulnerability itself is auth‑bypass, not direct code‑execution.
> - Splunk lab has lots of log noise; filtering to exact attack timestamp is critical to isolate attacker events.
> - Two separate VMs are used in this room: one for exploitation (red), one for Splunk log‑analysis investigation (blue). Do not confuse IP addresses.
> - `/var/log/auth.log` records account‑creation events; `/var/log/dpkg.log` logs Debian package install/remove activity.

## Useful Notes
> Brains Purple‑Team Cheat‑Sheet
```bash
# Red‑team recon scan
nmap -sC -sV MACHINE_IP
```
Splunk example search strings for Blue‑team lab:
```
source="/var/log/auth.log" *useradd*
source="/var/log/dpkg.log" *install*
source="/var/log/auth.log" OR source="/var/log/dpkg.log" date_month="july" date_mday="4"
```
> Lab reminder:
> Red VM: Exploit TeamCity CVE‑2024‑27198 → read `/home/ubuntu/flag.txt`
> Blue VM: Access Splunk web‑UI → Search & Reporting app for log‑hunting.

## Personal Takeaways
> Brains is an excellent purple‑team exercise, showing how one vulnerability looks both from attacker exploitation and defender log‑investigation perspective. It reinforces the importance of log retention and SIEM tooling to detect post‑compromise attacker behaviour like backdoor‑user creation and malicious software installation. Even if you know the exploit chain, analysing log artifacts builds critical SOC‑analyst skill‑set.
