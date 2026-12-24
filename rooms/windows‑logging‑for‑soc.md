# TryHackMe: Windows Logging for SOC
> Room URL: https://tryhackme.com/room/windowsloggingforsoc
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SOC / Windows Forensics

## Room Goal
Learn core Windows event logging for SOC analyst workflows. Covers native Windows Security logs, authentication events, user‑account manipulation, Sysmon enhanced logging (process, file, network), and PowerShell logging. Practice hands‑on analysis of provided `.evtx` log samples inside the lab VM for threat‑hunting and incident‑response use‑cases.

## Prerequisites
- Start the attached TryHackMe lab Windows VM
- Lab files are placed on the VM Desktop: `Practice‑Security.evtx`, `Practice‑Sysmon.evtx`
- Primary tool: Windows **Event Viewer** (`eventvwr.msc`) — launch via Win+R → `eventvwr`

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Read room overview explaining why log analysis is critical for SOC: incident response, threat hunting, alert triage.
- Understand where Windows raw log files live: `C:\Windows\System32\winevt\Logs` (binary `.evtx` format).
- Understand Event Viewer UI layout: navigation pane, event list, event properties (General / XML view), filtering capabilities.
- No lab interaction in this task; complete reading and mark task finished.

### Task 2 — What Is Logged
- Learn built‑in Windows log channels:
  - **Security**: authentication, logons, user/group changes
  - **System**: OS‑level services, drivers, boot events
  - **Application**: third‑party application logging
- Learn how to open external saved log files (`evtx`) inside Event Viewer:
  1. Right‑click appropriate log channel → **Open Saved Log…**
  2. Navigate to Desktop and select the provided `.evtx` practice file
  3. Assign a custom display name for the imported log when prompted
- Practice importing `Practice‑Security.evtx` into Event Viewer for upcoming tasks.
- Review filtering workflow: Filter Current Log → specify Event IDs, time ranges, keywords.
- Complete knowledge‑check questions; mark task done.

### Task 3 — Security Log: Authentication
Focus on Windows Security log authentication‑related Event IDs for investigating log‑on / log‑off activity.

Key Event‑IDs covered:
| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon attempt |
| 4634 | Account logoff |
| 4672 | Privileged logon (admin logon) |

**Lab steps performed:**
1. Work with imported `Practice‑Security.evtx` log file in Event Viewer
2. Use **Filter Current Log** to filter for target Event‑IDs (e.g. `4624,4625`)
3. Inspect event properties; review important fields:
   - `Logon Type` (indicates RDP, local console, network share, etc.)
   - `TargetUserName`, `TargetDomainName`
   - `IpAddress` (source IP of the login attempt)
   - `Logon ID` (for cross‑event correlation)
4. Answer task questions by inspecting filtered log entries; mark task complete.

### Task 4 — Security Log: User Management
Focus on account and security‑group modification events — attacker persistence / privilege‑escalation vectors.

Key Event‑IDs:
| Event ID | Description |
|---|---|
| 4720 | User account created |
| 4722 | User account enabled |
| 4738 | User account modified |
| 4725 | User account disabled |
| 4726 | User account deleted |
| 4723 / 4724 | Password changed / reset |
| 4732 / 4733 | Member added / removed from security group |

**Lab steps performed:**
1. Continue analysis of `Practice‑Security.evtx`
2. Filter Event Viewer for user‑management Event‑IDs listed above
3. Analyze event structure:
   - **Subject**: account performing the change (with `Logon ID` to trace back to their login event 4624)
   - **Object**: target user / group being modified
   - **Details**: exact attribute or group change made
4. Answer task questions from log evidence; mark task complete.

### Task 5 — Sysmon: Process Monitoring
Introduction to Sysmon (System Monitor): enhanced endpoint logging service that adds high‑fidelity telemetry not present in default Windows logs.

- Sysmon logs live under: `Applications and Services Logs → Microsoft → Windows → Sysmon → Operational`
- **Sysmon Event ID 1**: Process creation (track every new executable started).

**Lab steps performed:**
1. In Event Viewer → Open Saved Log, load `Practice‑Sysmon.evtx` from VM Desktop
2. Filter the imported Sysmon log for **Event ID 1** only
3. Inspect event fields for process‑creation events:
   - `Image`: full path of the executable
   - `CommandLine`: full command‑line arguments used to launch process
   - `ParentImage`: parent process that spawned this process (critical for detecting spawning anomalies)
   - `User`: user context the process ran under
4. Answer task questions by reviewing process‑creation telemetry; mark task done.

### Task 6 — Sysmon: Files and Network
More Sysmon Event‑IDs for file‑system activity and outbound network connections.

Key Sysmon Event‑IDs:
| Sysmon Event ID | Purpose |
|---|---|
| 3 | Network connection detected (source/dest IP, ports) |
| 11 | File created / overwritten |

**Lab steps performed:**
1. Keep `Practice‑Sysmon.evtx` loaded
2. Filter for Event ID 3 to examine network connection events: observe destination IPs, ports, originating process executable
3. Filter for Event ID 11 to inspect file‑write / file‑creation events; note file paths and triggering process
4. Use combination filtering (Event 3 + 11) to correlate process → file writes → outbound network calls
5. Complete task questions from log evidence; mark task finished.

### Task 7 — PowerShell: Logging Commands
Understand PowerShell logging capabilities (must be enabled via Group‑Policy; not on by default).

Log channels for PowerShell telemetry:
- `Microsoft‑Windows‑PowerShell/Operational`
- `Microsoft‑Windows‑PowerShell‑Analytic` (script‑block logging — captures executed PowerShell code)

Key concepts:
- Script‑block logging records actual PowerShell script content, used to catch obfuscated/malicious PowerShell payloads
- Without enabling these audit policies, much PowerShell activity will go unlogged on endpoints

**Lab steps performed:**
1. Examine provided PowerShell‑related log events within lab environment
2. Review logged script‑block content, identify executed commands
3. Complete knowledge and analysis questions; mark final task complete.

## Important Event‑ID Cheat‑Sheet Notes
> Copy‑paste this section to your own notes for future threat‑hunting reference

### Native Windows Security Log
- `4624`: Successful logon
- `4625`: Failed logon
- `4672`: Admin privileged logon
- `4720`: New user created
- `4732`: User added to security group

### Sysmon Enhanced Logging
- Sysmon 1: Process creation
- Sysmon 3: Network connection
- Sysmon 11: File creation

## What I Learned
- Windows default logs give basic security visibility, but Sysmon is required for detailed process, network and file telemetry for SOC threat hunting.
- Every security event has `Subject` / `Object` fields and a `Logon ID` for cross‑event correlation to trace attacker activity chains.
- Logon Type value in event 4624 tells you *how* someone logged on (RDP, local console, network share etc.)
- PowerShell script‑block logging is not enabled by default; must be deployed via GPO to catch malicious PowerShell activity.
- Workflow for `.evtx` analysis: import saved log → filter on relevant Event‑IDs → inspect XML properties for full event details.

## Challenges & Observations
> - no major challenges in this room.
> - I need to look more carefully at the whole screen before deciding I can't find something.
> - Echo is your best friend!

## Useful Commands / Tools
```powershell
# Open Event Viewer from run dialog or PowerShell
eventvwr.msc

# List PowerShell‑related event‑log channels on a Windows host
Get‑WinEvent ‑ListLog *PowerShell*
```

## Personal Takeaways
> It's important to complete a room in one sitting, uninterrupted. I had to come back to this room twice and felt lost both times I returned back. Keep the momentum going!
