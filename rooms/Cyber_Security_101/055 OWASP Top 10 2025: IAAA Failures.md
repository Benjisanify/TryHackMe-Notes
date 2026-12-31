# TryHackMe: OWASP Top 10 2025 — IAAA Failures
> Room URL: [https://tryhackme.com/room/owasptopten2025one](https://tryhackme.com/room/owasptopten2025one)
> Date completed: 2026‑12‑31
> Difficulty: Easy
> Category: OWASP‑Top‑10‑2025 / Web‑App‑Security‑IAAA‑Broken‑Access‑Control‑IDOR‑Authentication‑Failures‑Logging‑Alerting
> Status: ✅ Completed

## Room Goal
First of three rooms in the **OWASP Top 10 (2025)** module, and the one that covers the categories rooted in *how an application handles users*. The unifying frame is **IAAA** — Identity, Authentication, Authorisation, Accountability — treated as four sequential layers that cannot be skipped, so a failure in an earlier layer invalidates everything after it. The room maps that model onto **A01 Broken Access Control** (including **IDOR** and horizontal/vertical privilege escalation), **A07 Authentication Failures** (enumeration, weak credentials without lockout, login/registration logic flaws, session handling) and **A09 Logging & Alerting Failures** (the accountability layer). Each of the three has a small static site to exploit or investigate; the rest is concept work aimed at beginners.

## Prerequisites
- None — the room states it assumes no previous security knowledge.
- Helpful: basic HTTP/URL literacy (query strings, cookies), since A01 and A07 are both about what the server does with values the client sends.
- Lab: no VM and no attack platform — three **static sites** launched from inside the task pages. A browser is enough; the A09 task is a log‑reading exercise rather than an exploitation one.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Positions the room inside the wider list: the 2025 OWASP Top 10 is the current revision of the "most common and impactful web application weaknesses" list, and this room picks out the three that are really one theme — broken identity plumbing.
- Categories in scope: **A01 Broken Access Control**, **A07 Authentication Failures**, **A09 Logging & Alerting Failures**.
- Framing worth keeping: these are not exotic bugs. They are ordinary applications trusting the client, getting username comparison wrong, and not writing anything useful down.
- Read the intro; mark completed.

### Task 2 — What is IAAA?
The model the whole room hangs on — four layers, strictly ordered:

| Layer | Question it answers | Typical mechanism |
|---|---|---|
| **Identity** | Who are you claiming to be? | user ID, email, service account |
| **Authentication** | Can you prove it? | password, OTP, passkey |
| **Authorisation** | What are you allowed to do? | roles, ownership checks, ACLs |
| **Accountability** | Who did what, when, from where — and does anyone get told? | logs, alerting |

- The constraint that makes it useful: **you cannot skip a layer**. If authentication is broken, "authorisation" is meaningless because the identity behind the request is fiction; if accountability is missing, you can't even tell that the first two failed.
- Consequence stated by the room: IAAA weaknesses let an attacker either read another user's data or obtain privileges they were never granted — the two failure shapes the rest of the room demonstrates.
- Read the task; mark completed. (The room points to a separate IAAA/IDM room for depth.)

### Task 3 — A01: Broken Access Control
- Definition: the server fails to enforce **who can access what on every request** — the check is done in the browser (or not at all) instead of server‑side, so the application trusts the client.
- The canonical instance is **IDOR / Insecure Direct Object Reference**: an identifier in the request (`?id=7`) is swapped for another (`?id=6`) and the server returns the other object anyway, because it never verified ownership.
- Two shapes of escalation, which is the vocabulary to keep:
  - **Horizontal** — same privilege level, different user's data (your account → someone else's account).
  - **Vertical** — up a role level (normal user → admin‑only actions).
- **Lab:** a static site renders an account page whose `accountID` is user‑controlled. Working the identifier through the range exposes other customers' records — the exercise is to find the account holding more than **$1 million** and read the note attached to it. Nothing is "hacked" in the network sense; the entire bug is that the URL is the only access control.
- Read‑and‑do; mark completed. (Follow‑ups suggested: the dedicated Broken Access Control and IDOR rooms, for encoded/hashed identifier variants.)

### Task 4 — A07: Authentication Failures
- Definition: the application cannot reliably verify or **bind** an identity. Four failure families are named:
  - **Username enumeration** — the login form distinguishes "no such user" from "wrong password", handing attackers a valid account list.
  - **Weak or guessable passwords with no lockout / rate limit** — infinite guesses, so credential stuffing and brute force both work.
  - **Logic flaws in the login or registration flow** — the code is functional but the flow lets you step around the check.
  - **Insecure session or cookie handling** — guessable identifiers, sessions that never expire, sessions bound to the wrong account.
- **Lab:** a static site with a registration and login form. The target is the `admin` account, whose password is unknown. The flaw is a **canonicalisation mismatch**: registration treats a case variant of the name as a new, distinct account, while login normalises case back to the original — so a case‑variant registration lands you inside the existing admin account with a password you chose.
- The lesson generalises beyond the lab: the bug class is *two code paths disagreeing about what "the same username" means* (create vs login, or client vs server). The fix is to enforce uniqueness on the **canonical/normalised** form — store lowercased (or otherwise normalised) and compare the same way everywhere.
- Read‑and‑do; mark completed. (Follow‑ups suggested: Authentication Bypass, Multi‑Factor Authentication, the Authentication module.)

### Task 5 — A09: Logging & Alerting Failures
- Definition: the application doesn't record (or doesn't alert on) security‑relevant events, so defenders cannot detect or reconstruct an attack. This is the **accountability** layer failing, and it's what makes the other two categories expensive.
- Failure patterns named: missing authentication events, vague error logs, no alerting on brute force or privilege changes, short retention, and logs stored where an attacker can tamper with them.
- **Lab:** a static site presents the log record of an application that was attacked, and the investigation is to reconstruct the incident — identify the source of a brute‑force burst, work out which account was eventually accessed successfully, and determine what the attacker then tried to do by naming the endpoint they reached.
- The investigative method is the point, and it's the same one used in a SOC: filter to authentication failures → group by source → spot the burst → pivot to the successful login from that source → read the request path that followed → write the timeline.
- The reflection question matters more than the answers: if the failed‑login events, the success event, or the request path had been missing, the whole incident would be invisible.
- Read‑and‑do; mark completed. (Follow‑up suggested: the Logging for Accountability room.)

### Task 6 — Conclusion
- Recap of the three, each reduced to the control that fixes it:
  - **A01** — enforce server‑side authorisation checks on **every** request; never trust client‑supplied identity or object references.
  - **A07** — enforce uniqueness on the canonical form of the username, rate‑limit/lock out brute force, rotate sessions on password or privilege change.
  - **A09** — log the full auth lifecycle (failures and successes, password/2FA/role changes, admin actions), ship logs off‑host with retention, and alert on anomalies such as brute‑force bursts and privilege elevation.
- The module continues with **Room 2 — Application Design Flaws** (A02, A03, A06, A10), then **Room 3 — Insecure Data Handling** (A04, A05, A08).

## What I Learned
- **IAAA is a chain, not a checklist.** Authorisation is only as trustworthy as the authentication under it, and accountability is what lets you prove the other two were enforced at all.
- **Time‑of‑check vs time‑of‑use in miniature**: A01 exists because the identifier is validated (if at all) in the client, then trusted by the server on the next request — the same object reference travels unverified.
- **Horizontal vs vertical escalation** is the vocabulary that makes A01 reports readable: same level, other person's data, versus a jump in role.
- **A07's real bug class is disagreement about identity**, not "weak passwords". The case‑variant registration flaw is an index/normalisation defect that shows up as an authentication bypass — a reminder that most "auth bypasses" are actually data‑modelling mistakes.
- **Enumeration is a design leak**: any difference in response between "unknown user" and "wrong password" is a free account list.
- **A09 turns a contained incident into an unbounded one.** Without failure logs, a brute‑force run looks identical to normal traffic; without the success record you cannot scope what was accessed; without the request path you cannot tell what was attempted.
- **Remediation is cheap relative to exploitation cost** here — a normalised unique index, a per‑account rate limit, and honest logging would each have broken the corresponding lab.

## Challenges & Observations
> - The labs are **static sites** — no VM to deploy, no Burp required; the browser plus URL editing is the whole toolkit. Don't wait for a machine to boot.
> - In the A01 lab the entire access control is the `accountID` in the URL, so the "attack" is enumeration by hand: change one digit, read the page. Slow on purpose, to make the point that no tooling is needed.
> - In the A07 lab the trap is over‑thinking the password. The password is never the weakness; the registration form is. Read the flow, not the credential.
> - The case‑variant account is only half the story — the bypass works because *registration and login normalise differently*. If you only fix one side you still have two accounts pointing at one dashboard.
> - A09 is a reading task, not an exploitation task: the "answers" are all in the log view, and the intended lesson is how few events you actually need before the incident becomes invisible.
> - Beginner room, so the fixes are stated plainly (unique canonical index, rate limiting, session rotation, off‑host logs with alerting). They are nevertheless exactly the fixes real applications get wrong.
> - Per the note in this repo, flags and knowledge‑check values for the three labs are deliberately **not** recorded here.

## Useful Notes
> OWASP Top 10 2025 — IAAA Failures Cheat‑Sheet

**IAAA layers**
| Layer | Question | Fails as |
|---|---|---|
| Identity | Who are you? | duplicate/ambiguous accounts (canonicalisation) |
| Authentication | Prove it | A07 — bypass, enumeration, brute force, session fixation |
| Authorisation | What may you do? | A01 — IDOR, missing ownership check, escalation |
| Accountability | Who did what? | A09 — no logs, no alerting, tamperable retention |

**A01 Broken Access Control**
| Concept | Meaning |
|---|---|
| IDOR | Client‑supplied object reference (ID) accepted without ownership check |
| Horizontal escalation | Same role, another user's data |
| Vertical escalation | Lower role reaching higher‑privilege functions |
| Root cause | Authorisation enforced in the client, or not on every request |
| Fix | Server‑side check on every request; scope queries to the authenticated owner |

**A07 Authentication Failures**
| Pattern | Signal | Fix |
|---|---|---|
| Username enumeration | Different errors for unknown user vs bad password | Uniform response and timing |
| Weak passwords, no lockout | Unlimited attempts | Rate limit, lockout, MFA |
| Logic flaw in login/registration | Two code paths disagree on identity | Unique index on the canonical form |
| Insecure session/cookie | Guessable, long‑lived, mis‑bound sessions | Random IDs, expiry, rotate on privilege change |

**A09 Logging & Alerting Failures**
| What to log | Why |
|---|---|
| Auth success **and** failure | Detect brute force; establish who got in |
| Password / 2FA / role changes | Detect privilege abuse |
| Admin and sensitive actions with endpoint and source | Scope the incident |
| Off‑host, retained | Survive tampering and investigation delay |
| Alerts on bursts and elevation | Turn logs into detection |

**Module map**: Room 1 — IAAA Failures (A01, A07, A09) · Room 2 — Application Design Flaws (A02, A03, A06, A10) · Room 3 — Insecure Data Handling (A04, A05, A08).

> Note: this note intentionally excludes the lab flags, answer values and log‑derived specifics — capture them in‑room, not in this repo.

## Personal Takeaways
> The useful shift here is realizing that three separate entries on the OWASP list are one architecture question: *does the application know who is making this request, and can it prove it later?* A01 is authorisation trusting the client, A07 is identity that two code paths define differently, A09 is nobody writing it down. Once you see them as IAAA layers, the remediation stops being a list of patches and becomes one design rule: establish identity server‑side, check ownership on every object access, and record enough to reconstruct the request afterwards. The case‑variant admin flaw is the one worth remembering for interviews, because it looks trivial and is exactly the class of bug that ships in production.
