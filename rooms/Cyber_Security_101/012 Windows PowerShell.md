# TryHackMe: Windows PowerShell
> Room URL: https://tryhackme.com/room/windowspowershell
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Windows‑PowerShell‑Basics‑CLI‑Scripting

## Room Goal
Introductory premium PowerShell room, follow‑up to the Windows Command Line (`cmd.exe`) room. Learn what PowerShell is, cmdlet syntax, filesystem navigation, piping/filtering/sorting objects, gathering system‑&‑network information, real‑time system analysis, and basic scripting. PowerShell is heavily used by system administrators, blue‑team IR analysts, and red‑team operators on Windows platforms. Deployable Windows VM, can connect over SSH from AttackBox.

## Prerequisites
- Completed **Windows & AD Fundamentals** module and **Windows Command Line** room
- Basic understanding of Windows filesystem and command‑line concepts
- Lab SSH credentials:
  - Username: `user`
  - Password: `Tryhackme123!`
  - Connect: `ssh user@MACHINE_IP` (starts cmd, launch `powershell.exe` inside session)

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: PowerShell is Microsoft’s modern shell & scripting language for Windows, far more capable than legacy `cmd.exe`. This room covers core fundamentals for security‑relevant work.
- Learning Objectives:
  - Understand PowerShell purpose and key capabilities
  - Learn PowerShell core syntax (Verb‑Noun cmdlet naming convention)
  - Navigate filesystem and perform file‑management operations
  - Use PowerShell piping, filtering, sorting of **objects** (not plain text)
  - Retrieve system and network information via built‑in cmdlets
  - Perform real‑time system analysis for incident‑response
  - Understand basic PowerShell scripting concepts
- Deploy lab VM, connect over SSH, launch `powershell.exe`; mark task finished.

### Task 2 — What Is PowerShell
PowerShell is a task‑automation framework consisting of:
1. **PowerShell Shell**: Interactive command‑line shell (replaces/augments `cmd.exe`)
2. **PowerShell Scripting Language**: `.ps1` script file format

Key differentiator from `cmd.exe`:
> PowerShell works with **.NET objects**, not just raw text output. Piping passes full objects between cmdlets instead of plain‑text strings; you can select object properties directly without complicated text‑parsing.

**Cmdlet naming convention: `Verb‑Noun`**
- Verb: action to perform (`Get`, `Set`, `New`, `Remove`, `Copy`)
- Noun: target entity (`ChildItem`, `Service`, `Process`, `Item`)
- Examples: `Get‑ChildItem`, `Get‑Process`, `Copy‑Item`

> Aliases exist for familiarity: `dir` → `Get‑ChildItem`, `cd` → `Set‑Location`, `type` → `Get‑Content`. These aliases map old cmd‑style names to native PowerShell cmdlets.

PowerShell editions:
- Windows PowerShell 5.1: built‑into Windows (legacy, Windows‑only)
- PowerShell 7+ (Cross‑Platform, open‑source; runs Windows / Linux / macOS)

Security relevance: PowerShell is double‑edged tool; admins use it for defence, adversaries abuse it for post‑exploitation on compromised Windows hosts.
- Answer knowledge‑check questions; mark task done.

### Task 3 — PowerShell Basics
Core fundamentals:
1. **Get‑Help**: Primary built‑in documentation system
    ```powershell
    Get‑Help Get‑Process          # Full help page
    Get‑Help Get‑Process -Examples # Show usage examples only
    Get‑Help Get‑Process -Full     # Complete detailed documentation
    ```
2. Parameters: cmdlet arguments start with dash `-` e.g. `‑Recurse`, `‑Filter`.
3. Tab‑completion: press `Tab` to auto‑complete cmdlet names, parameters, file‑paths.
4. Aliases: Shortcuts for native cmdlets (`dir`, `ls`, `cd`, `copy`, `del`). Use `Get‑Alias` to list aliases.

> Best‑practice for scripts: use full `Verb‑Noun` cmdlet names, avoid aliases for readability. Aliases are fine for interactive shell work.
- Practice help system and aliases on lab VM; mark task complete.

### Task 4 — Navigating the File System and Working with Files
Filesystem cmdlets (equivalents next to them):

| PowerShell Cmdlet | Alias / cmd equivalent | Purpose |
|---|---|---|
| `Set‑Location C:\Folder` | `cd` | Change working directory |
| `Get‑ChildItem` | `dir / ls` | List directory contents |
| `New‑Item` | `mkdir / type nul >` | Create directory or empty file |
| `Copy‑Item` | `copy` | Copy files / folders |
| `Move‑Item` | `move` | Move / rename |
| `Remove‑Item` | `del / rmdir` | Delete files / directories; `-Recurse` for folders |
| `Get‑Content file.txt` | `type` | Read text‑file content |

Common useful parameters:
- `-Recurse`: operate recursively over subdirectories
- `-Force`: override restrictions, access hidden / read‑only items

Lab workflow:
1. Navigate directories with `Set‑Location`, list contents using `Get‑ChildItem`.
2. Create files and folders with `New‑Item`.
3. Copy, move and delete objects; test `-Recurse` for folder operations.
4. Read text files using `Get‑Content`.
- Answer filesystem‑related lab questions; mark task finished.

### Task 5 — Piping, Filtering, and Sorting Data
PowerShell pipeline `|` passes **objects**, not raw text. Key filtering & sorting cmdlets:

1. `Where‑Object` (`?` alias): filter objects by property conditions
    ```powershell
    Get‑Process | Where‑Object {$_.CPU -gt 100}
    ```
    > `$_` represents current pipeline object.
2. `Select‑Object` (`select` alias): pick specific object properties, limit result count (`‑First N`).
3. `Sort‑Object` (`sort` alias): sort output by object‑property.
4. `ForEach‑Object` (`%` alias): iterate over every pipeline object and run actions.

Example combined pipeline:
```powershell
# Get processes, filter high‑CPU, select only Name,Id, sort by Id
Get‑Process | Where‑Object {$_.CPU -gt 0} | Select‑Object Name,Id | Sort‑Object Id
```

> Critical difference vs `cmd.exe`: No need to parse text output; you directly access object properties like `.Name`, `.Id`, `.CPU`.
- Practice multi‑stage pipelines on lab VM; answer investigative questions; mark task done.

### Task 6 — System and Network Information
Use built‑in cmdlets to gather host data (very useful for IR / threat‑hunting):

**System information**
- `Get‑ComputerInfo`: One‑stop summary of OS, hardware, build version
- `Get‑Process`: List running processes (PID, name, memory, CPU)
- `Get‑Service`: List Windows services: Status, Name, DisplayName
- `Get‑EventLog -LogName System`: Query classic Windows event‑logs

**Network information**
- `Get‑NetIPAddress`: View IP network adapter configuration (replaces `ipconfig`)
- `Get‑NetTCPConnection`: View TCP connections / listening ports (replaces `netstat`)
- `Test‑Connection target`: PowerShell native ping (replaces `ping`)

Lab workflow:
1. Run `Get‑ComputerInfo` to inspect host OS metadata.
2. Enumerate processes and services.
3. Inspect network adapters and active TCP connections.
4. Filter results with pipeline operators (`Where‑Object`, `Select‑Object`).
- Answer system‑info lab‑questions; mark task complete.

### Task 7 — Real‑Time System Analysis
Live host investigation for incident‑response:
1. Inspect running processes with `Get‑Process`; filter for suspicious names / high‑resource consumption.
2. Review service state via `Get‑Service`; look for unknown / stopped critical services.
3. Event‑log analysis: `Get‑WinEvent` (modern cmdlet, preferred over older `Get‑EventLog`) for Windows event‑log entries, can filter by time, event‑ID.
4. Live network connections with `Get‑NetTCPConnection` to spot unexpected outbound connections from suspicious processes.

> Blue‑team IR note: During compromise investigation you combine these cmdlets to triage a host without GUI access.
- Complete real‑time analysis exercises; mark task finished.

### Task 8 — Scripting
PowerShell script file extension: **`.ps1`**.
- Run script: `.\scriptname.ps1` (dot‑slash notation for current working directory).
- **Execution Policy**: Windows default execution‑policy (`Restricted`) blocks running unsigned `.ps1` scripts as security mitigation against malicious PowerShell scripts.
  - View policy: `Get‑ExecutionPolicy`
  - Change policy: `Set‑ExecutionPolicy` (requires admin privileges).
- Script basics: variables `$myvar = "string"`, `If` conditional blocks, `ForEach` loops.

> Security note: Attackers frequently abuse PowerShell; common techniques include encoded commands (`‑EncodedCommand`), bypassing execution‑policy, file‑less in‑memory execution. These are important red‑flags for SOC / IR analysts.
- Read scripting overview, understand execution‑policy concept; mark task done.

### Task 9 — Conclusion
Recap room topics:
- PowerShell is object‑oriented shell & scripting language (contrast to text‑based `cmd.exe`).
- Verb‑Noun cmdlet naming convention; use `Get‑Help` for built‑in documentation; aliases for legacy comfort.
- Filesystem operations with `Get‑ChildItem`, `New‑Item`, `Copy‑Item`, `Move‑Item`, `Remove‑Item`, `Get‑Content`.
- Pipeline `|` passes objects; `Where‑Object` filter, `Select‑Object` select properties, `Sort‑Object` sort results.
- System/network cmdlets: `Get‑ComputerInfo`, `Get‑Process`, `Get‑Service`, `Get‑NetIPAddress`, `Get‑NetTCPConnection`, `Test‑Connection`.
- Real‑time IR‑style host triage using processes, services, event‑logs, network connections.
- Scripting: `.ps1` files, **Execution Policy** security control; adversaries abuse PowerShell for post‑exploitation.
- Reading‑only conclusion task; mark finished.

## What I Learned
- PowerShell works with **.NET objects**, not just plain‑text output. Piping passes structured objects, you can directly access object properties without messy text parsing.
- Cmdlet naming standard `Verb‑Noun`; `Get‑Help` is primary reference documentation; aliases provide backwards‑compatibility with old `cmd` commands, but full names preferred in scripts.
- Filesystem cmdlets: `Set‑Location`, `Get‑ChildItem`, `New‑Item`, `Copy‑Item`, `Move‑Item`, `Remove‑Item`, `Get‑Content`. `-Recurse` and `-Force` are frequent useful parameters.
- Pipeline operators:
  - `Where‑Object { $_.<Property> }` filter objects
  - `Select‑Object` pick specific properties / limit number of results
  - `Sort‑Object` sort output
- System & network enumeration cmdlets: `Get‑ComputerInfo`, `Get‑Process`, `Get‑Service`, `Get‑WinEvent` for event‑logs; `Get‑NetIPAddress`, `Get‑NetTCPConnection`, `Test‑Connection`.
- PowerShell scripts use `.ps1` extension. **Execution Policy** is built‑in security control restricting script execution. Attackers actively look for ways to bypass execution‑policy for file‑less malware.
- PowerShell is double‑edged: indispensable for sysadmin and blue‑team IR investigation, but also heavily abused by threat‑actors on compromised Windows endpoints.

## Challenges & Observations
> - The biggest difference from cmd is object‑based pipeline; no more parsing messy text output with `findstr`.
> - Aliases are convenient interactively, but production scripts should always use full Verb‑Noun cmdlet names for portability and readability.
> - Execution‑policy is not a hard security boundary; attackers have multiple known bypass techniques. Do not rely solely on it for protection.
> - `Get‑NetTCPConnection` is modern PowerShell replacement for legacy `netstat`, returns structured connection‑objects for easy filtering.

## Useful Notes
> PowerShell Quick‑Reference Cheat‑Sheet
```powershell
# Help system
Get‑Help Get‑Process
Get‑Help Get‑Process -Examples
Get‑Alias

# Filesystem
Set‑Location C:\Users
Get‑ChildItem
New‑Item -ItemType Directory testdir
Copy‑Item src.txt dest.txt
Move‑Item src.txt dest.txt
Remove‑Item testdir -Recurse -Force
Get‑Content file.txt

# Pipeline examples
Get‑Process | Where‑Object {$_.CPU -gt 0} | Select‑Object Name,Id | Sort‑Object Id

# System / Network
Get‑ComputerInfo
Get‑Process
Get‑Service
Get‑WinEvent -LogName System
Get‑NetIPAddress
Get‑NetTCPConnection
Test‑Connection 8.8.8.8

# Scripting & Execution Policy
Get‑ExecutionPolicy
Set‑ExecutionPolicy RemoteSigned
.\myscript.ps1
```
> Lab SSH credentials
- User: `user`
- Password: `Tryhackme123!`
> Inside SSH cmd session: run `powershell.exe` to enter PowerShell.

## Personal Takeaways
> PowerShell knowledge is mandatory for Windows‑focused SOC and incident‑response work. It gives you powerful structured host‑enumeration capabilities. At the same time you must understand that threat‑actors abuse PowerShell heavily; spotting suspicious PowerShell activity (bypasses, encoded commands, file‑less execution) is a key blue‑team hunting skill.
