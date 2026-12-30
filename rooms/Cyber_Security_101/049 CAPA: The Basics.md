# TryHackMe: CAPA: The Basics
> Room URL: [https://tryhackme.com/room/capabasics](https://tryhackme.com/room/capabasics)
> Date completed: 2026‑12‑30
> Difficulty: Easy
> Category: Malware‑Analysis / Defensive‑Tooling‑CAPA‑Static‑Analysis‑ATT&CK‑MAEC‑MBC‑Rules‑Namespaces
> Status: ✅ Completed

## Room Goal
Learn **CAPA** (Common Analysis Platform for Artifacts), the FireEye/Mandiant static‑analysis tool that identifies what a binary is *capable of doing* without executing it. Feed it a PE, ELF, .NET module, shellcode or even a sandbox report, and it matches hundreds of YAML rules against the file, then maps the hits to **MITRE ATT&CK**, **MAEC** and the **Malware Behavior Catalogue (MBC)**. Core skills covered: running `capa` from PowerShell, reading the four output blocks (general info → ATT&CK → MAEC/MBC → Capability/Namespace), understanding how namespaces and rule YAML files are organised, and turning noisy verbose output into a browsable report with `-j` + **CAPA Web Explorer**.

## Prerequisites
- Basic familiarity with static vs dynamic malware analysis.
- Recommended prior knowledge: MITRE ATT&CK framework basics (tactic / technique / sub‑technique IDs).
- Lab: Windows VM with CAPA pre‑installed at `C:\Users\Administrator\Desktop\capa`; sample binary `cryptbot.bin` plus pre‑processed `cryptbot.txt` / `cryptbot_vv.txt` outputs (a full `capa` run takes minutes, so the room ships the results).

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: malware analysis has two paths — **dynamic analysis** (execute the file in an isolated sandbox and watch what it does) and **static analysis** (inspect the file without running it). This room is entirely static, using **CAPA** (Common Analysis Platform for Artifacts) from the FireEye/Mandiant team.
- What CAPA does: feed it a PE, ELF, .NET module, shellcode or even a sandbox report, and it applies hundreds of YAML behaviour rules to report what the file is **capable of** — network communication, file manipulation, process injection, persistence, and more. It bottles years of reverse‑engineering heuristics into a single command, so you get a first pass without opening Ghidra.
- Learning Objectives:
  - Understand what CAPA is and where it fits in malware analysis
  - Run `capa` and know its main command‑line switches
  - Read every output section: general info, ATT&CK, MAEC, MBC, Capability/Namespace
  - Trace a Capability back to its namespace and YAML rule
  - Turn verbose results into a browsable CAPA Web Explorer report
- Read intro; mark task completed.

### Task 2 — Tool Overview: How CAPA Works
Workflow in the lab VM:
1. Open **PowerShell** (slow to appear on the VM — wait for the prompt).
2. `cd C:\Users\Administrator\Desktop\capa`.
3. Run `capa .\cryptbot.bin` (or `capa.exe .\cryptbot.bin`) and wait — the loader prints a progress bar (`loading : 100%|…| 485/485 [...] rules/s`) before `analyzing program...`.

Key switches:
| Option | Purpose | Sample |
|---|---|---|
| `-h` / `--help` | Show help + all available parameters | `capa -h` |
| `-v` / `--verbose` | Verbose result document | `capa .\cryptbot.bin -v` |
| `-vv` / `--vverbose` | Very verbose result document (every matched feature) | `capa .\cryptbot.bin -vv` |
| `-j` | Emit JSON instead of tables | `capa -j -vv .\cryptbot.bin > cryptbot_vv.json` |

> Knowledge‑check conclusions:
> 1. To discover other parameters → `-h` (shortest form).
> 2. Detailed capability info → `-v`; very verbose → `-vv` (both cost extra runtime).
> 3. To read a file's content in PowerShell → `Get-Content` (used later for the pre‑processed `.txt` outputs).

- Run CAPA once on the sample (or stop it), then mark task completed.

### Task 3 — Dissecting CAPA Results Part 1: General Information, MITRE and MAEC
Block 1 — **general information table**: `md5`, `sha1`, `sha256`, `analysis` (static/dynamic), `os`, `format` (pe/elf/dotnet/shellcode), `arch` (i386/amd64), `path`. The hashes are the pivot points you carry into VirusTotal/other intel; note where the sha256 sits rather than memorising it.

Block 2 — **ATT&CK Tactic / ATT&CK Technique** mapping, rendered as a two‑column table. Format of each row:
```
Tactic :: Technique :: Technique Identifier
Tactic :: Technique :: Sub-Technique :: Technique Identifier.Sub-Technique Identifier
```
For cryptbot the rows cover DEFENSE EVASION (obfuscated files/information plus its "indicator removal from tools" sub‑technique, sandbox evasion via system checks), DISCOVERY (file and directory discovery), EXECUTION (PowerShell interpreter, shared modules), IMPACT (resource hijacking) and PERSISTENCE (scheduled task / At jobs). Read it as "the binary has the *capability* to do X during phase Y", not "it did X in this run".

Block 3 — **MAEC Category / MAEC Value**. MAEC (Malware Attribute Enumeration and Characterization) is a standardised language for describing malware attributes; CAPA mostly emits the `malware-category` pair. Two values dominate:
- `launcher` — behaviours that trigger further actions / activate persistence, similar to malware
- `downloader` — fetches and executes additional payloads or resources from the internet

> Knowledge‑check conclusions: the sha256 is the third hash in the general‑info table; the obfuscation technique maps to `T1027`, and its "indicator removal from tools" sub‑technique adds the `.005` suffix (`T1027.005`); a tag implying persistence activation = `launcher`; a tag implying payload fetching = `downloader`.

### Task 4 — Dissecting CAPA Results Part 2: Malware Behavior Catalogue
Block 4 — **MBC Objective / MBC Behavior**. MBC is a catalogue of malware *objectives and behaviours* used for labelling, similarity analysis and standardised reporting; it links to ATT&CK but doesn't duplicate it. Rendering formats:
```
OBJECTIVE :: Behavior :: Method [Identifier]
OBJECTIVE :: Behavior :: [Identifier]
```
Vocabulary:
- **Objective** — based on ATT&CK tactics but malware‑oriented, with extra objectives such as `ANTI-BEHAVIORAL ANALYSIS` and `ANTI-STATIC ANALYSIS`.
- **Micro‑Objective** — groups micro‑behaviours that aren't malicious in themselves but are routinely abused: `PROCESS`, `MEMORY`, `COMMUNICATION`, `DATA`.
- **Behavior / Micro‑Behavior** — e.g. `Virtual Machine Detection` (B0009), `Create Process` (C0017).
- **Method** — the "how", i.e. a sub‑technique: `Base64` (C0026.001) and `XOR` (C0026.002) under `Encode Data`; `Argument Obfuscation` (B0032.020) and `Stack Strings` (B0032.017) under `Executable Code Obfuscation`.

For cryptbot the MBC block surfaces `ANTI-BEHAVIORAL ANALYSIS :: Virtual Machine Detection [B0009]` and `ANTI-STATIC ANALYSIS :: Executable Code Obfuscation::Argument Obfuscation [B0032.020]`.

> Knowledge‑check conclusions: the catalogue of objectives/behaviours is the **Malware Behavior Catalogue**; the ATT&CK‑derived field is **Objective**; "Create Process" is micro‑behaviour **C0017**; **B0009** is **Virtual Machine Detection**; base64/XOR obfuscation maps to **Encode Data**; "capable of initiating HTTP communications" is **HTTP Communication**.

### Task 5 — Dissecting CAPA Results Part 3: Namespaces
Final block — **Capability / Namespace**, hierarchical format:
```
Capability(rule name) :: Top-Level Namespace(TLN)/Namespace
e.g. reference anti-VM strings :: anti-analysis/anti-vm/vm-detection
```
TLNs you will meet: `anti-analysis`, `collection`, `communication`, `compiler`, `data-manipulation`, `executable`, `host-interaction`, `impact`, `internal`, `lib`, `linking`, `load-code`, `malware-family`, `nursery`, `persistence`, `runtime`, `targeting`.

Rule ↔ file relationship: each rule is one YAML file inside its namespace folder, and the rule name is the filename with dashes turned into spaces (`reference-anti-vm-strings.yml` → `reference anti-VM strings`). So `anti-analysis/anti-vm/vm-detection` holds `reference-anti-vm-strings.yml`, `reference-anti-vm-strings-targeting-virtualbox.yml`, `reference-anti-vm-strings-targeting-virtualpc.yml`, … while `anti-analysis/obfuscation` holds `obfuscated-with-dotfuscator.yml`, `obfuscated-with-smartassembly.yml`.

> Knowledge‑check conclusions: obfuscation/packing/anti‑debugging rules live under TLN **anti-analysis**; the VM‑detection sub‑namespace (not the TLN) is **anti-vm/vm-detection**; staying installed = **persistence**; string encryption/code obfuscation/packing/anti‑debug = **obfuscation**; the staging ground for unpolished rules = **Nursery**.

### Task 6 — Dissecting CAPA Results Part 4: Capability
Drill: pick a Capability from the output, reconstruct its path back to the rule file.
- `reference anti-VM strings` → `reference-anti-vm-strings.yml` → `anti-analysis/anti-vm/vm-detection`. Meaning: the binary contains VM‑related strings ("VMWare", "VMTools", `vmnet.sys`, `vmmouse.sys`, …) — behaviour typical of sandbox‑evasion checks.
- `schedule task via schtasks` → `schedule-task-via-schtasks.yml` → `persistence/scheduled-tasks`. Meaning: it creates a process whose command line references `schtasks` + `/create ` or `Register-ScheduledTask` — classic reboot‑surviving persistence.
- `reference Base64 string` → `reference-base64-string.yml` → `data-manipulation/encoding/base64`. CAPA reports the **what**, never the **why** — you still have to reverse the motive (C2 encoding? stolen‑data encoding? string decryption?).
- **Exception to remember:** a Capability can be listed under the TLN that logically fits its behaviour while its YAML actually lives in `nursery` (e.g. `reference cryptocurrency strings` under impact‑style behaviour). If a rule file isn't where you expect, check `Nursery` first.

> Knowledge‑check conclusions: Capability `check HTTP status code` ← `check-http-status-code.yml`; filename `reference-anti-vm-strings.yml` ← Capability `reference anti-VM strings`; `run PowerShell expression` sits under TLN **load-code**; the sandbox‑via‑registry rule's `…Ex` API is **RegOpenKeyEx**.

### Task 7 — More Information, More Fun!
- Default output = "what matched", not "why it matched".
- `-vv` adds the exact strings, API calls and boolean conditions behind each hit — for cryptbot this is roughly 3000+ lines, unusable in a terminal. The pre‑processed file is `cryptbot_vv.txt` (`Get-Content .\cryptbot_vv.txt`).
- Better route: `capa -j -vv .\cryptbot.bin > cryptbot_vv.json`, then load the JSON into **CAPA Web Explorer** — online at `https://mandiant.github.io/capa/explorer/#/`, or the offline shortcut `capa_web_explorer_offline.html` on the VM desktop (allow up to a minute to load), then **Upload from local** at the bottom left.
- In the explorer, clicking a capability shows the fired rule's YAML and highlights which features actually matched (e.g. the literal `VMWare` string; the `schtasks` + `/create ` pair gated behind a `create process` match). That converts "CAPA flagged anti‑VM behaviour" into evidence you can cite in a report.
- The **Global Search Box** filters capabilities, namespaces and strings across the whole report — essential at 3000+ lines.

> Knowledge‑check conclusions: JSON output → `-j`; browser‑based interactive viewer → **CAPA Web Explorer**; the filtering feature → **Global Search Box**.

### Task 8 — Conclusion
Recap of the whole pipeline: static first pass with `capa` → read general info + ATT&CK + MAEC + MBC → resolve Capability/Namespace → escalate to `-vv`/JSON → explore with CAPA Web Explorer. Reading‑only task; mark completed.

## What I Learned
- CAPA is a **static** capability scanner: rules (YAML) describe behaviours, hits are aggregated and mapped to three vocabularies — ATT&CK (tactics/techniques), MAEC (malware categories such as `launcher` / `downloader`), MBC (objectives, micro‑objectives, behaviours, methods).
- The output has four blocks, each answering a different question: *what file is this* (hashes/format/arch), *which adversary phases does it touch* (ATT&CK), *what kind of malware does it resemble* (MAEC/MBC), *which exact rules fired and where they live* (Capability/Namespace).
- Namespace hierarchy is `TLN/namespace`, and **rule name = YAML filename with dashes → spaces**; `nursery` is the unvetted staging area.
- Verbosity ladder: default → `-v` → `-vv`; `-j` turns the verbose report into JSON that **CAPA Web Explorer** renders interactively with a Global Search Box.
- ATT&CK row format encodes sub‑techniques by appending `.NNN` to the parent technique ID.

## Challenges & Observations
> - A full CAPA run on `cryptbot.bin` takes minutes, and `-vv` multiplies that — always start the run and work on something else; the room's pre‑processed `.txt`/`.json` files exist for this reason.
> - `capa` is slow to load its ~485 rules at start‑up; the progress bar is normal, not a hang.
> - Capability ≠ runtime behaviour: "has the capability to talk HTTP" doesn't mean it did in any given execution — pair with dynamic analysis.
> - `Nursery` matches are low‑confidence by design; verify before quoting them in a report.
> - PowerShell `Get-Content` on a 3000‑line verbose dump is technically possible but the wrong tool — go straight to `-j -vv` + Web Explorer.
> - The offline Web Explorer page can take up to a minute to initialise in Chrome on the lab VM.

## Useful Notes
> CAPA: The Basics Cheat‑Sheet

**Command line**
| Command | Purpose |
|---|---|
| `capa .\sample.bin` | Default table report |
| `capa -h` | Help / all parameters |
| `capa -v .\sample.bin` | Verbose report |
| `capa -vv .\sample.bin` | Very verbose (strings, APIs, rule logic) |
| `capa -j -vv .\sample.bin > out.json` | JSON for CAPA Web Explorer |
| `Get-Content .\file.txt` | Read a pre‑processed output in PowerShell |

**Output blocks**
1. General info — md5 / sha1 / sha256 / analysis / os / format / arch / path
2. ATT&CK Tactic :: Technique :: ID (`.NNN` = sub‑technique)
3. MAEC Category :: MAEC Value (`launcher`, `downloader`)
4. MBC Objective :: Behavior :: Method [ID]
5. Capability(rule) :: TLN/Namespace

**Framework naming**
| Layer | Shape | Example |
|---|---|---|
| ATT&CK | `Tactic::Technique::ID` | `T1027`, `T1027.005` |
| MAEC | `malware-category` | `launcher`, `downloader` |
| MBC behavior | `B####` | `Virtual Machine Detection` = B0009 |
| MBC micro‑behavior | `C####` | `Create Process` = C0017, `Encode Data` = C0026 |
| MBC method | `B####.###` / `C####.###` | `Base64` = C0026.001, `XOR` = C0026.002 |

**Rule ↔ file**: `reference anti-VM strings` → `reference-anti-vm-strings.yml`; unpolished rules hide in `nursery`.

**Explorer**: `https://mandiant.github.io/capa/explorer/#/` → *Upload from local* → click capability → inspect fired features → *Global Search Box* to filter.

> Lab note: VM has CAPA + pre‑processed outputs under `C:\Users\Administrator\Desktop\capa`; the offline explorer shortcut is on the desktop.

## Personal Takeaways
> CAPA is the fastest honest answer to "what is this binary capable of?" — one command replaces hours of staring at disassembly, and the ATT&CK/MAEC/MBC mapping means the same finding can be reported in whatever vocabulary the receiving team uses. The real skill this room builds isn't running the tool, it's *reading* it: separating capability from behaviour, tracing a Capability line back to its YAML rule and namespace, and treating `nursery` hits with suspicion. The `-j` + Web Explorer workflow is the part worth keeping — it turns an unreadable 3000‑line dump into citable evidence for a malware report.
