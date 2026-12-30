# TryHackMe: CyberChef: The Basics
> Room URL: [https://tryhackme.com/room/cyberchefbasics](https://tryhackme.com/room/cyberchefbasics)
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: General‑Tools / CyberChef‑Encoding‑Decoding‑Extractors‑Recipes‑Base64‑URL‑Encode‑Unix‑Timestamp
> Status: ✅ Completed

## Room Goal
Learn **CyberChef**, often described as the “Swiss Army knife” for cybersecurity data manipulation. Master the four main UI panes (Operations, Recipe, Input, Output). Work with common operations: base encodings (Base64/Base85), URL encode/decode, ROT13, timestamp conversion, extractors for IPs/emails/URLs. Understand the four‑step analysis workflow, create and execute recipes (`BAKE!` / Auto‑Bake). Practical exercises with downloadable task file to extract artifacts and solve encoding challenges.

## Prerequisites
- Recommended prior knowledge: Hashing Basics, Cryptography Basics
- Lab: No VM required; either use online CyberChef web instance or download offline local copy; downloadable task data file provided in‑room.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: CyberChef is browser‑based data‑processing utility. Performs wide‑range operations from simple encoding/decoding (XOR, Base64) up to complex cryptographic functions (AES, RSA). Operations are assembled into ordered **recipes** that are executed against input data.
- Learning Objectives:
  - Understand what CyberChef is
  - Navigate the four‑panel user interface
  - Become familiar with frequently‑used operations
  - Build and run recipes to process input data
- Read intro; mark task completed.

### Task 2 — Accessing the Tool
Two ways to run CyberChef:
1. **Online**: Access via web browser (internet required).
2. **Offline / Local**: Download stable release archive, run locally on Windows / Linux without internet.

> Knowledge‑check answer: Confirm access to CyberChef.
- Review access options; mark task completed.

### Task 3 — Navigating the Interface
Four core UI areas:
1. **Operations**: Catalogue of all available transformations; searchable, grouped into categories. Examples: From Base64, URL‑Encode, To Hex, ROT13, From Morse Code.
2. **Recipe**: **Heart of CyberChef**. Drag‑and‑drop operations here, adjust parameters. Controls: Save / Load / Clear recipe, `BAKE!` button, `Auto Bake` checkbox for automatic processing.
3. **Input**: Accept typed text, paste content, upload single files or whole folders. Supports multiple input tabs.
4. **Output**: Shows result after recipe runs. Can copy output, save to file, replace input with output.

> Knowledge‑check answers:
> 1. "From Base64" is located in the **Operations** area
> 2. **Recipe** area is considered the heart of the tool
- Learn UI layout and controls; mark task completed.

### Task 4 — Before Anything Else (Analysis Workflow)
Four‑step general workflow for solving unknown data:
1. **Define objective**: *What do I want to accomplish?* (example: decode a gibberish string)
2. Load your data into the **Input** pane
3. Select relevant **Operations** to build your recipe
4. Inspect **Output**; verify if objective is achieved. If not, iterate and change operations.

> Knowledge‑check answer: Setting your objective (“What do I want to accomplish?”) is step 1.
- Understand structured problem‑solving workflow; mark task completed.

### Task 5 — Practice, Practice, Practice
Major operation categories:

#### Extractors
- `Extract IP addresses`: Pull IPv4 / IPv6 addresses from input text
- `Extract email addresses`: Pull emails matching `something@domain.tld` format
- `Extract URLs`: Extract full URLs (requires protocol prefix e.g. `http://`)

#### Date / Time
- `To UNIX Timestamp`: Convert human‑readable datetime to epoch seconds (since 1970‑01‑01 UTC)
- `From UNIX Timestamp`: Convert numeric epoch timestamp back to human‑readable datetime

#### Data Format (Base encodings)
- Base64 / Base85 / Base58 / Base62: Transform binary data to printable ASCII text. Manual Base64 encoding example shown for string `THM` → `VEhN`.
- `URL Encode / URL Decode`: Percent‑encoding for special URL characters (`:` → `%3A`, `/` → `%2F`, `.` → `%2E`).

**Practical Exercise**: Download the task file from room page. Load file content into CyberChef input pane, use extractors and format‑conversion operations to answer questions:
1. Hidden email address
2. Hidden IP ending with `.232`
3. Domain starting with letter `T`
4. Binary representation of decimal `78`
5. URL‑encoded value for `https://tryhackme.com/r/careers`
- Complete Task 5 exercises; mark task completed.

### Task 6 — Your First Official Cook
Apply knowledge using the same downloaded task file, construct recipes and click `BAKE!` (or enable Auto Bake):

Exercise questions:
1. Extract IP address that starts **and ends** with `10` from task file
2. Base64 encode string: `"Nice Room!"`
3. URL‑decode `https%3A%2F%2Ftryhackme%2Ecom%2Fr%2Froom%2Fcyberchefbasics`
4. Convert Unix timestamp `1725151258` to human‑readable datetime
5. Base85‑decode the string `<+oue+DGm>Ap%u7`

> Lab note: Use `Open file as input` to load downloaded artifact directly instead of copy‑paste.
- Complete all recipe‑cooking exercises; mark task completed.

### Task 7 — Conclusion
Recap:
- CyberChef is browser‑based multi‑purpose data‑manipulation Swiss‑Army‑knife for cybersecurity work.
- Four UI sections: Operations, Recipe (heart), Input, Output.
- Workflow: define objective → load input → build recipe → evaluate output, iterate as needed.
- Common operations: extractors (IP / email / URL), timestamp conversion, multiple base encodings, URL encode/decode.
- Create recipes, use `BAKE!` / Auto Bake to process data; supports file input/output.
- Reading‑only conclusion task; mark task completed.

## What I Learned
- CyberChef can run online in‑browser or downloaded for offline local usage.
- Four‑panel UI: **Operations** (library of transforms), **Recipe** (ordered steps to execute), **Input** (source data), **Output** (processed result). Recipe pane is core of the tool.
- Key features: save/load recipes, `BAKE!` execute, Auto‑Bake, file upload / export output.
- Common operation categories:
  - Extractors: pull IP addresses, emails, URLs out of raw text blobs.
  - Date‑Time: convert to/from UNIX epoch timestamps.
  - Base encodings (Base64, Base85, Base58): binary‑to‑printable‑ASCII transformation.
  - URL Encode / Decode: handle percent‑encoded web‑text.
- Four‑step investigative workflow: define objective, load input, pick operations, check output and iterate.
- Hands‑on lab: load provided task file, run extractors and encoding/decoding recipes to answer all exercise questions.

## Challenges & Observations
> - Auto‑Bake checkbox will automatically re‑run recipe every time input or recipe changes; saves repeatedly clicking BAKE!.
> - Base‑encodings are **encoding not encryption** — no secret key required to reverse them.
> - URL extractor requires protocol prefix (`http://`) otherwise yields many false‑positive matches.
> - You can upload entire files directly into CyberChef input instead of copy‑paste for binary or large artifacts.

## Useful Notes
> CyberChef: The Basics Cheat‑Sheet

**Four UI Panes**
1. Operations — search & browse transforms
2. Recipe — drag‑drop operations here; `BAKE!` / Auto Bake
3. Input — paste / upload files
4. Output — view / copy / save results

**Frequently‑used operations**
| Operation | Purpose |
|---|---|
| Extract IP addresses | Pull IPv4 / IPv6 from text |
| Extract email addresses | Find email patterns |
| Extract URLs | Extract full http‑prefixed URLs |
| To‑/From Base64 | Base64 encode / decode |
| URL Encode / Decode | Percent‑encoding for web content |
| To‑/From UNIX Timestamp | Epoch‑time ↔ human‑readable date |

> Workflow reminder: Objective → Input → Recipe → Output → iterate.

> Lab note: Task 5 & 6 use downloadable task file, **no VM required**.

## Personal Takeaways
> CyberChef is an indispensable utility for cybersecurity investigations. This room teaches not just clicking buttons but a repeatable analytical workflow for dealing with unknown encoded data. Being comfortable building recipes for extraction and encoding‑decoding saves a huge amount of manual work during CTFs and incident‑response work.
