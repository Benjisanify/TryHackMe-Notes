# TryHackMe: Linux Shells
> Room URL: https://tryhackme.com/room/linuxshells
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Linux‑Shell‑Types‑Bash‑Scripting

## Room Goal
Learn Linux shell fundamentals: different shell interpreters, how to interact with shells, shell scripting core components, variables, conditionals, loops, functions. Complete hands‑on lab with a sample "locker" script and practical scripting exercise on deployable Linux VM. Essential knowledge for both blue‑team log analysis and red‑team post‑exploitation on Linux systems.

## Prerequisites
- Completed **Linux Fundamentals Part 1‑2‑3**
- Comfortable with basic Linux CLI commands
- Deploy lab VM; connect over SSH
  - Username: `thm`
  - Password: `TryHackMe!`

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction to Linux Shells
- Room overview: A shell is an interpreter that sits between user and Linux kernel, translating human‑typed commands into instructions for the operating‑system kernel. Multiple shell variants exist; shells also support scripting to automate repetitive tasks.
- Learning Objectives:
  - Understand what a Linux shell is and how it interacts with the OS kernel
  - Differentiate common Linux shell types (`sh`, `bash`, `zsh`, `dash`, `tcsh`)
  - Learn shell‑script building‑blocks: shebang, variables, conditionals, loops, functions
  - Read & analyse a sample locker shell script
  - Complete practical hands‑on scripting exercise on lab VM
- Read intro text; mark task finished.

### Task 2 — How To Interact With a Shell?
Two primary ways to interact with a shell:
1. **Interactive shell**: User types commands, shell executes and returns output immediately (normal SSH / local terminal session). Prompt character indicates user (`$` regular user, `#` root user).
2. **Non‑interactive shell**: Runs shell script files; executes sequence of commands automatically without human input.

Key files:
- `/etc/passwd` — Lists system users, defines each user’s **default login shell** field at end of each line.
- Change shell with `chsh` command (change‑shell).

Lab workflow:
1. Start lab VM, connect with SSH `ssh thm@MACHINE_IP`.
2. Check current shell: `echo $SHELL`.
3. Inspect `/etc/passwd` to view assigned shells for system accounts.
- Answer knowledge‑check questions; mark task done.

### Task 3 — Types of Linux Shells
Common Linux shell interpreters:

| Shell | Description |
|---|---|
| `sh` (Bourne Shell) | Original historic shell, minimal feature‑set; foundation for many other shells |
| `bash` (Bourne‑Again Shell) | **Most widely‑used default shell** on most Linux distributions; backwards‑compatible with `sh`, adds many extra features |
| `dash` (Debian Almquist Shell) | Light‑weight, POSIX‑compliant; used for fast system boot scripts |
| `zsh` | Extended bash‑like shell; advanced features: improved tab‑completion, themes, plugins (oh‑my‑zsh) |
| `tcsh / csh` | C‑shell family; syntax inspired by C programming language |

> Note: Even if your interactive shell is `bash`, system startup scripts may run under `dash` for speed.
- Complete shell‑type knowledge‑check questions; mark task complete.

### Task 4 — Shell Scripting and Components
Shell scripts are text files containing shell commands; executed by non‑interactive shell.

1. **Shebang (`#!`)**: First line of script, tells OS which interpreter to use.
    ```bash
    #!/bin/bash
    ```
2. **Variables**: Store data. No spaces around `=`.
    ```bash
    MY_VAR="TryHackMe"
    echo $MY_VAR
    ```
3. **Comments**: Lines starting with `#` ignored by interpreter (except shebang).
4. **Conditionals (`if‑then‑fi`)**: Execute code only if condition evaluates true.
    ```bash
    if [ $var == "test" ]; then
      echo "Match"
    fi
    ```
5. **Loops**: Repeat blocks of code (`for`, `while`).
6. **Functions**: Group reusable code blocks inside script, can be called multiple times.

Script execution permissions: Script file needs execute bit (`chmod +x script.sh`). Run script: `./script.sh`.
> Without execute permission you can still run via interpreter: `bash script.sh`.
- Learn scripting components; answer concept‑check questions; mark task finished.

### Task 5 — The Locker Script
Analyse provided `locker.sh` sample script on lab VM.
Script demonstrates combination of:
- Shebang header
- Variables
- `if` conditional statements
- User input reading (`read`)
- Simple comparison logic simulating a password locker.

Lab workflow:
1. Locate and view source code of `locker.sh`.
2. Make executable `chmod +x locker.sh`.
3. Run script `./locker.sh`, test correct / wrong password inputs.
4. Inspect script source to answer investigative questions about variable values and conditional logic.
- Answer locker‑script lab‑questions; mark task done.

### Task 6 — Practical Exercise
Hands‑on scripting challenge on lab VM.
Goal: Write a short bash script combining variables, conditionals and output logic to produce required output and retrieve challenge flag.

Lab workflow:
1. Create new `.sh` script file using `nano`.
2. Apply `chmod +x` execute permission.
3. Write script following challenge requirements.
4. Execute script `./yourscript.sh` and capture the flag output.
> Common pitfalls: missing shebang, spaces around variable assignment, missing closing `fi` for if statements.
- Submit challenge flag answer; mark task complete.

### Task 7 — Conclusion
- Recap room topics:
  - Shell acts as intermediary between user and Linux kernel. Interactive shells for live typing; non‑interactive shells run scripts.
  - Common shells: `sh`, `bash` (default most systems), `dash`, `zsh`, `tcsh`. User default shell stored in `/etc/passwd`, change shell with `chsh`.
  - Shell‑script building‑blocks: shebang `#!/bin/bash`, variables, comments, `if` conditionals, loops, functions. Script requires execute permission (`chmod +x`).
  - Analyse and run sample `locker.sh` script; complete custom‑script practical exercise.
- Reading‑only conclusion task; mark finished.

## What I Learned
- A Linux shell translates user commands to the operating‑system kernel. Two modes: **interactive** (live terminal, `$` / `#` prompt) and **non‑interactive** (running script files).
- `/etc/passwd` defines each user’s default login shell; `chsh` utility changes user shell.
- Shell variants:
  - `bash`: standard default for most Linux distributions, feature‑rich, backwards‑compatible with sh.
  - `dash`: lightweight POSIX shell used for fast system boot‑up scripts.
  - `zsh`: enhanced shell with advanced tab‑completion and plugin support.
- Bash script fundamentals:
  - Shebang `#!/bin/bash` on first line declares interpreter.
  - Variables: no whitespace around `=`, access value with `$VAR_NAME`.
  - `#` denotes comment (shebang is special exception on line 1).
  - `if‑then‑fi` conditional blocks; `for` / `while` loops; reusable functions.
  - Script must have execute permission `chmod +x file.sh` for `./file.sh` execution; alternatively call interpreter directly `bash file.sh`.
- Scripting is heavily used for automation; threat‑actors also use bash shell‑scripts for persistence and post‑exploitation on compromised Linux hosts.

## Challenges & Observations
> - Variable assignment cannot have spaces around `=`, e.g `VAR = "abc"` will throw error; must use `VAR="abc"`.
> - Do not forget to terminate `if` blocks with `fi` — one of the most common bash‑script syntax mistakes.
> - Even without execute permission you can still run script by feeding it directly to bash interpreter.
> - Blue‑team IR analysts will encounter malicious bash shell‑scripts on compromised Linux machines; reading shell‑script source code is a critical skill.

## Useful Notes
> Linux Shells Cheat‑Sheet
```bash
# Check current shell
echo $SHELL

# View user shells
cat /etc/passwd

# Change user shell
chsh

# Make script executable
chmod +x script.sh

# Run script two ways
./script.sh
bash script.sh
```
> Minimal bash script template
```bash
#!/bin/bash
MY_TEXT="Sample Value"
if [ $MY_TEXT == "Sample Value" ]; then
    echo $MY_TEXT
fi
```
> Lab VM SSH credentials
- User: `thm`
- Password: `TryHackMe!`

## Personal Takeaways
> Shell scripting is core Linux skill for automation. As a blue‑team analyst you need to read and understand shell‑scripts to triage compromised hosts, detect malicious persistence scripts. On red‑team side bash scripts are frequently used for post‑exploitation. Understanding shebang, variables and conditionals helps you quickly parse unknown shell‑script source code.
