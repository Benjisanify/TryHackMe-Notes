# TryHackMe: FlareVM: Arsenal of Tools
> Room URL: [https://tryhackme.com/room/flarevmarsenaloftools](https://tryhackme.com/room/flarevmarsenaloftools)
> Date completed: 2026‑12‑30
> Difficulty: Easy
> Category: Malware‑Analysis / Defensive‑Tooling‑FlareVM‑PEStudio‑CFF‑Explorer‑Process‑Explorer‑Procmon‑Wireshark‑FLOSS
> Status: ✅ Completed

## Room Goal
Tour **FlareVM** — "**F**orensics, **L**ogic **A**nalysis, and **R**everse **E**ngineering" — the FLARE Team (FireEye) Windows distribution that pre‑packs the toolset reverse engineers, malware analysts, incident responders and forensic investigators actually use. The room splits the arsenal into categories so you know what to reach for, then walks three investigative habits end to end: **static triage** of a suspicious PE in PEStudio/CFF Explorer/FLOSS, **process and system observation** with Process Explorer and Procmon, and **network confirmation** in Wireshark.

## Prerequisites
- Comfort with Windows internals vocabulary: processes, parent/child relationships, DLLs, handles, the registry, PE files.
- Recommended prior knowledge: the Pre Security path (processes, file systems, basic networking).
- Lab: deployable **FlareVM** machine (build‑from‑scratch takes hours, so it ships pre‑built); RDP as `Administrator`; sample files under `C:\Users\Administrator\Desktop\Sample`.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: FlareVM is a **curated Windows analysis distro**, not a single tool — it exists so a reverse engineer, malware analyst, IR handler or forensic investigator starts with everything already installed and configured.
- Scope of the room: inventory the toolbox by category, then use a handful of workhorses on real samples — malicious documents and executables, live processes, and captured traffic.
- Learning Objectives:
  - Explore the tools inside the FlareVM
  - Use tools to analyse potentially malicious processes effectively
  - Become familiar with the tools used for static analysis of malicious documents and binaries
- Start the machine (split‑screen, or RDP with the given credentials), then mark task completed.

### Task 2 — Arsenal of Tools
Inventory by category — the point is knowing *which category answers which question*, not memorising every binary.

| Category | Question it answers | Key tools |
|---|---|---|
| Reverse Engineering & Debugging | How does this compiled binary actually work? | Ghidra, x64dbg, OllyDbg, Radare2, Binary Ninja, PEiD |
| Disassemblers & Decompilers | Can I get readable code/structure back out? | CFF Explorer, Hopper, RetDec |
| Static & Dynamic Analysis | What is it, and what does it do when run? | Process Hacker, PEview, Dependency Walker, DIE |
| Forensics & Incident Response | What happened on this host/disk/RAM? | Volatility, Rekall, FTK Imager |
| Network Analysis | Who is it talking to? | Wireshark, Nmap, Netcat |
| File Analysis | What's inside these bytes? | FileInsight, Hex Fiend, HxD |
| Scripting & Automation | How do I automate the boring parts? | Python, PowerShell Empire |
| Sysinternals Suite | What is Windows doing right now? | Autoruns, Process Explorer, Process Monitor |

Reading the list as a workflow: PEiD/DIE/CFF Explorer tell you *what* the file is, Ghidra/x64dbg/RetDec tell you *how* it works, Procmon/Procexp/watch tell you *what it did*, and Wireshark/Volatility tell you *what it touched*.

> Knowledge‑check values:
> 1. Open‑source x86/x64 debugger → `x64dbg`
> 2. Tool to analyse/edit PE files → `CFF Explorer`
> 3. Sophisticated memory editor + process watcher → `Process Hacker`
> 4. Disc‑image acquisition/analysis for forensics → `FTK Imager`
> 5. Tool to view/edit a binary file → `HxD`

### Task 3 — Commonly Used Tools for Investigation: Overview
The subset you'll actually open first in a triage.

- **Process Monitor (`procmon`)** — real‑time logging of file system, registry, process and thread activity. The unfiltered view is overwhelming, so filter by process name and operation before drawing conclusions. Normal baseline example: `lsass.exe` reading `lsasrv.dll` (authentication DLLs load constantly); a **non‑LSASS** process reading LSASS memory is the credential‑dumping signal.
- **Process Explorer (`procexp`)** — Task Manager on steroids: parent/child tree, owning user, loaded DLLs, open handles, and per‑process network endpoints. Tree shape is the diagnostic: `cmd.exe` under `explorer.exe` is normal, `cmd.exe` under `winword.exe` is Office‑macro behaviour.
- **HxD** — raw byte view/editor. First two bytes are the fastest lie detector: `4D 5A` ("MZ") means a Windows executable no matter what the extension claims, so a file named `*.txt` starting with `4D 5A` is an `.exe` in disguise. The Data Inspector panel decodes the selected byte as integer/float/string.
- **Wireshark** — packet capture and display filtering; even TLS still reveals destination IP, port and SNI, which is enough to identify a C2 endpoint.
- **CFF Explorer** — opens a PE and exposes headers, sections, imports/exports, resources, DOS/NT headers, plus MD5/SHA‑1/SHA‑256 hashes; used for integrity checks and for spotting odd compilers or altered structures.
- **PEStudio** — the static "first look": hashes, entropy, imports, manifest, strings, resources, indicators colour‑coded by suspicion. Legitimate dual‑use tools (e.g. `PsExec.exe`) get flagged because their indicators match attacker tradecraft — a false positive that still proves the tool works.
- **FLOSS** — FLARE Obfuscated String Solver: extracts ordinary strings *and* de‑obfuscates strings that only resolve at runtime (XOR‑encoded, stack strings), which plain `strings` misses entirely.

> Knowledge‑check values:
> 1. Formerly FireEye Labs Obfuscated String Solver → `FLOSS`
> 2. In‑depth insight into running processes → `Process Explorer`
> 3. In Process Explorer, `smss.exe` sits under → `System`
> 4. Records issues/activity of system apps → `Procmon`
> 5. Static analysis of executable properties without running → `PEStudio`
> 6. `cryptominer.bin` sha256 → `E9627EBAAC562067759681DCEBA8DDE8D83B1D813AF8181948C549E342F67C0E`
> 7. `cryptominer.bin` function count → `102`
> 8. Tool for hashes/integrity/source validation → `CFF Explorer`
> 9. `possible_medusa.txt` MD5 → `646698572AFBBF24F50EC5681FEB2DB7`
> 10. `possible_medusa.txt` DOS Header `e_magic` → `5A4D` (= `4D 5A` little‑endian, "MZ")

### Task 4 — Analyzing Malicious Files!
**Part A — static triage of `windows.exe` (PEStudio).** Work the panels in order:
1. **Indicators / metadata** — claims to be the Windows Registry Editor while sitting in a download folder, carries non‑English UI strings, and has **no Rich header** → compiled in a non‑standard way, likely packed or obfuscated.
2. **Entropy** — **7.999**, i.e. just under the 8.0 ceiling: essentially incompressible → encrypted or packed content rather than normal code.
3. **Manifest** — `requestedExecutionLevel` is elevated, so the sample demands admin rights before it will behave normally.
4. **Functions / imports** — blacklisted APIs tell the story: `set_UseShellExecute` (launch commands through the OS shell) plus `CryptoStream`, `RijndaelManaged`, `CipherMode`, `CreateDecryptor` (AES/Rijndael crypto pipeline) → a dropper that decrypts and executes.

**Part B — confirm with FLOSS.**
```powershell
FLOSS.exe .\windows.exe > windows.txt
```
The report splits into **static strings** and **decoded/obfuscated strings**. Cross‑checking `windows.txt` against the API names found in PEStudio is the verification step: independent tools agreeing on the same capability is evidence; one tool alone is a lead.

**Part C — dynamic analysis of `cobaltstrike.exe`.**
1. Grab the **imphash** in PEStudio (`Imphash` field). It hashes the import table order, so it clusters samples built from the same builder/crypter even when file hashes differ — a pivoting key for threat intel.
2. Launch the sample, then open **Process Explorer** → select `cobaltstrike.exe` → **TCP/IP** tab. The remote endpoint column shows the live connection attempt; the tree view also answers "who started this?" (here the parent is `explorer.exe`, i.e. a user double‑click rather than a script chain).
3. Open **Procmon**, clear the capture, then filter on `Process Name is cobaltstrike.exe` and watch `TCP Connect`/`TCP Send` operations to confirm the same destination.
4. Open the provided `cobaltstrike_capture.pcapng` in **Wireshark** and apply a display filter:
```
ip.addr == <destination IP>
tcp.flags.syn == 1 && tcp.flags.ack == 0
```
The SYN packet gives the destination **port**; here it is `81` — a deliberately non‑standard port rather than 80/443, a common trick to slip past egress rules that only watch web ports. For the write‑up, defang the IOC so it can't be clicked — `47.120.46.210` → `47[.]120[.]46[.]210` (and `hxxp://` for URLs).

> Knowledge‑check values:
> 1. `windows.exe` entropy → `7.999`
> 2. `windows.exe` manifest `requestedExecutionLevel` → `requireAdministrator`
> 3. Function that executes via the OS shell → `set_UseShellExecute`
> 4. Crypto API starting with R → `RijndaelManaged`
> 5. `cobaltstrike.exe` Imphash → `92EEF189FB188C541CBD83AC8BA4ACF5`
> 6. Defanged C2 IP → `47[.]120[.]46[.]210`
> 7. Destination port to the C2 IP → `81`
> 8. Parent process of `cobaltstrike.exe` → `explorer.exe`

### Task 5 — Conclusion
Recap: FlareVM gives you the whole toolkit in one VM; PEStudio/CFF Explorer/FLOSS cover static triage, Procexp/Procmon cover live behaviour, Wireshark confirms the network side. Reading‑only task; mark completed.

## What I Learned
- FlareVM's value is **breadth in one box**: RE, disassembly, static/dynamic analysis, forensics, network, file and Sysinternals tooling all preinstalled on Windows.
- Match the tool to the question — PEStudio for "what is this?", CFF Explorer for "what's inside the PE/hashes?", FLOSS for "what strings is it hiding?", Procexp/Procmon for "what is it doing?", Wireshark for "where is it connecting?".
- **Static first, dynamic second**: PEStudio's indicators (no Rich header, entropy near 8.0, elevated manifest, shell‑exec + crypto imports) told the story before anything was executed.
- FLOSS closes the gap plain `strings` leaves: runtime‑decoded/obfuscated strings are exactly where C2 URLs hide.
- `Imphash` is a better pivot than a file hash when samples are repacked — it fingerprints the import layout instead of the bytes.
- Process Explorer's **TCP/IP tab** maps a live PID to its remote endpoint; Wireshark then proves it at packet level. Two independent views, one conclusion.
- Defanging IOCs (`47[.]120[.]46[.]210`, `hxxp://`) is a reporting habit, not an analysis step.

## Challenges & Observations
> - Procmon without filters is unusable — always set `Process Name`/`Operation` filters first, and clear the capture before launching the sample so the timeline starts clean.
> - PEStudio flagging a legitimate Sysinternals binary (PsExec) is expected: indicators describe *capability*, and capability overlaps with attacker tooling. Context decides.
> - Extension means nothing. Check the magic bytes (`4D 5A`) or the DOS header's `e_magic` (`5A4D` little‑endian) instead of trusting the filename.
> - FLOSS reporting "0 decoded strings" is not proof of clean code — obfuscation may use a scheme FLOSS doesn't model; escalate to a debugger.
> - In Wireshark, `ip.addr ==` matches both directions; to isolate the beacon's outbound attempt, filter on SYN or on `tcp.dstport`.
> - Elevation matters: a sample with `requireAdministrator` may simply fail to run (or behave differently) if you launch it unelevated — that's a false negative, not safety.
> - FlareVM is a **live malware host**: keep it isolated/snapshotted and never copy samples out to your daily machine.

## Useful Notes
> FlareVM: Arsenal of Tools Cheat‑Sheet

**Tool → job**
| Tool | Use it for |
|---|---|
| `PEStudio` | Static first look: hashes, entropy, imphash, imports, manifest, indicators |
| `CFF Explorer` | PE structure editor, DOS/NT headers, MD5/SHA hashes |
| `FLOSS` | Static + de‑obfuscated runtime strings |
| `HxD` | Hex view/edit; magic‑byte identification (`4D 5A`) |
| `Process Explorer` | Process tree, DLLs, handles, TCP/IP tab per PID |
| `Process Monitor` | Real‑time file/registry/process/thread logging (filter first) |
| `Wireshark` | Packet capture, display filters, endpoint/port identification |
| `FTK Imager` | Disk image acquisition and analysis |
| `Volatility` / `Rekall` | Memory forensics |
| `Autoruns` | Persistence inventory (boot/logon entries) |

**Commands**
| Command | Purpose |
|---|---|
| `FLOSS.exe .\sample.exe > sample.txt` | Dump static + decoded strings |
| `ip.addr == <IP>` | Wireshark: all traffic to/from an endpoint |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Wireshark: connection attempts (SYN) only |
| `Process Name is <sample>.exe` (Procmon filter) | Isolate one process's activity |

**PE quick checks**
| Check | Suspicious reading |
|---|---|
| First bytes / `e_magic` | `4D 5A` / `5A4D` = executable despite the extension |
| Entropy | ≈8.0 = packed/encrypted |
| Rich header | absent = non‑standard toolchain, often packed |
| `requestedExecutionLevel` | `requireAdministrator` = wants elevation |
| Imports | `set_UseShellExecute`, `CryptoStream`, `RijndaelManaged` = drop‑and‑decrypt behaviour |
| Imphash | cluster/compare samples built by the same builder |

**IOC handling**: defang before publishing — `1.2.3.4` → `1[.]2[.]3[.]4`, `http://` → `hxxp://`.

**Room answers (quick revision)**
| Question | Value |
|---|---|
| Open‑source x86/x64 debugger | `x64dbg` |
| PE analyser/editor | `CFF Explorer` |
| Memory editor + process watcher | `Process Hacker` |
| Disc image acquisition/analysis | `FTK Imager` |
| Binary viewer/editor | `HxD` |
| Formerly FireEye Labs Obfuscated String Solver | `FLOSS` |
| In‑depth process insight | `Process Explorer` |
| Parent of `smss.exe` in procexp | `System` |
| System activity recorder | `Procmon` |
| Static analysis without execution | `PEStudio` |
| `cryptominer.bin` sha256 | `E9627EBAAC562067759681DCEBA8DDE8D83B1D813AF8181948C549E342F67C0E` |
| `cryptominer.bin` functions | `102` |
| Hash/integrity validation tool | `CFF Explorer` |
| `possible_medusa.txt` MD5 | `646698572AFBBF24F50EC5681FEB2DB7` |
| `possible_medusa.txt` `e_magic` | `5A4D` |
| `windows.exe` entropy | `7.999` |
| `windows.exe` `requestedExecutionLevel` | `requireAdministrator` |
| Shell‑executing function | `set_UseShellExecute` |
| Crypto API (starts with R) | `RijndaelManaged` |
| `cobaltstrike.exe` Imphash | `92EEF189FB188C541CBD83AC8BA4ACF5` |
| Defanged C2 IP | `47[.]120[.]46[.]210` |
| C2 destination port | `81` |
| Parent of `cobaltstrike.exe` | `explorer.exe` |

> Lab note: samples in `C:\Users\Administrator\Desktop\Sample`; RDP as `Administrator`; treat the VM as disposable and never move samples to your host.

## Personal Takeaways
> FlareVM is the Windows counterpart to a REMnux‑style lab: the tools are all well‑known, and the value is that they're already there and already isolated. What this room really teaches is a **triage order** — identify the file (magic bytes, PEStudio indicators, imphash), decide whether to run it, then watch it with Procmon/Procexp and prove its network behaviour in Wireshark. The most transferable habits: never trust an extension, never trust a single tool, and always defang what you publish.
