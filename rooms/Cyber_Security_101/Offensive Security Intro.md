# TryHackMe: Offensive Security Intro
> Room URL: https://tryhackme.com/room/offensivesecurityintro
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Red Team / Offensive‑Security‑Intro / Recon‑Dirb‑Web‑Enumeration

## Room Goal
Beginner‑friendly offensive‑security introduction. Learn the mindset of an ethical hacker. Perform basic web‑reconnaissance against the `FakeBank.thm` demo web‑application using the `dirb` directory‑brute‑forcing tool. Discover hidden admin pages and abuse an unprotected bank‑transfer functionality inside a safe simulated virtual‑desktop lab environment.

## Prerequisites
- No prior offensive‑security knowledge required
- Deploy the lab virtual‑desktop environment; browser and terminal are pre‑installed.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Think like a Hacker!
- Room overview: Offensive security / ethical hacking is simulating adversary behaviour to discover security weaknesses **before real threat‑actors can exploit them**. This hands‑on lab lets you legally attack a deliberately‑vulnerable fake banking web‑app (`FakeBank`).
- Learning Objectives:
  - Understand the core mindset of ethical hacking / offensive security
  - Perform basic web‑directory brute‑force reconnaissance with `dirb`
  - Locate undocumented hidden web‑pages
  - Exploit insecure‑functionality in the target application
- Answer knowledge‑check definition question; mark task finished.

### Task 2 — Starting the Lab
- Start the lab virtual‑desktop. A browser automatically opens pointing to the `fakebank.thm` Fake‑Bank demo application.
- Observe the starting user account information on the main application page.
> Given account number for the lab: `8881`
- Answer task question for displayed bank‑account number; mark task done.

### Task 3 — Find Hidden Pages
**Goal**: Discover unlisted / hidden web pages that are not linked from the main site navigation, using directory‑brute‑force tool `dirb`.

Lab workflow:
1. Open terminal inside virtual‑desktop environment.
2. Run dirb against the target domain:
```bash
dirb http://fakebank.thm
```
3. Output lines prefixed with `+` indicate discovered valid web resources.
4. Two findings:
    - `http://fakebank.thm/images`
    - `http://fakebank.thm/bank‑transfer` (hidden admin transfer page)
> The `/bank‑transfer` endpoint is not linked anywhere on the main FakeBank UI; only brute‑force enumeration reveals it.
- Answer task question for second hidden URL; mark task complete.

### Task 4 — Attack the Admin Page
Lab workflow:
1. In virtual‑desktop browser append `/bank‑transfer` to the base URL to open the hidden admin‑transfer page.
2. Input your account number `8881`, deposit amount of `2000` dollars or higher value. Submit the form.
3. Navigate back to your main account page. Your balance will now be positive.
4. A green‑text pop‑up message appears on success; capture this all‑caps text string as the answer.
> Vulnerability root‑cause: Missing access‑control on `/bank‑transfer` endpoint. Any user can reach and use the transfer feature without authentication checks.
- Submit the green pop‑up text answer; mark task finished.

## What I Learned
- **Offensive security / ethical hacking**: Simulate real‑hacker actions to find vulnerabilities pro‑actively, to improve overall security posture.
- Web directory brute‑force (`dirb`): Discover hidden / unlinked web‑pages that are not referenced in site navigation.
- Common web‑app flaw: Missing authorization / access‑control checks on sensitive endpoints. Even obscure URLs are still reachable if the web‑server hosts them. Hiding an endpoint by not linking to it is **not security through obscurity and is not real protection**.

## Challenges & Observations
> - Security‑by‑obscurity does not work. Just because a page is not linked on the website does not mean attackers cannot find it with brute‑force tools such as dirb.
> - The `/bank‑transfer` page had zero permission checks, so any user could access and modify account balances.

## Useful Notes
> Key lab command
```bash
dirb http://fakebank.thm
```
> Target endpoints
- Main app: `http://fakebank.thm`
- Hidden transfer page: `http://fakebank.thm/bank‑transfer`
- Lab account number: `8881`

## Personal Takeaways
> This is a very simple first offensive exercise, but it demonstrates a critical real‑world vulnerability pattern. Developers sometimes believe “if we don’t link the page no‑one will find it”, but directory‑brute‑force tools easily discover those hidden endpoints. Hiding URLs is not a valid security measure; proper access‑control / authentication must be implemented.
