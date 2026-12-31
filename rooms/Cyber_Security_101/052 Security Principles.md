# TryHackMe: Security Principles
> Room URL: [https://tryhackme.com/room/securityprinciples](https://tryhackme.com/room/securityprinciples)
> Date completed: 2026‑12‑31
> Difficulty: Easy
> Category: Security‑Principles / Cyber‑Security‑101‑CIA‑DAD‑Parkerian‑Hexad‑Security‑Models‑ISO‑19249‑Zero‑Trust
> Status: ✅ Completed

## Room Goal
Build the vocabulary of security rather than any hands‑on tooling: what "secure" actually means, measured against the **CIA triad** (Confidentiality, Integrity, Availability) and its inversion **DAD** (Disclosure, Alteration, Destruction/Denial); the extensions **authenticity**, **nonrepudiation** and the **Parkerian Hexad**; the classic **security models** (Bell‑LaPadula, Biba, Clark‑Wilson); **Defence‑in‑Depth**; the **ISO/IEC 19249** architectural and design principles; **Trust but Verify vs Zero Trust**; and the difference between **vulnerability, threat and risk**. Two timed in‑room quizzes (CIA scenarios, security models) have to be cleared to finish.

## Prerequisites
- None technically — this is a concepts room.
- Helpful: general awareness of how attackers operate, since every principle is justified by "what the adversary can do to this".
- Lab: no VM; only the two embedded "View Site" quizzes. Both are **timed**, so read the task first, then start.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Framing: "secure" is a marketing word until you name the adversary. Protecting a laptop from a toddler and protecting design documents worth millions need completely different controls — so threat modelling starts with *who* you're defending against.
- Second premise: **perfect security is impossible**. The goal is improving posture so attacks cost more than they're worth.
- Core vocabulary introduced here and expanded in Task 8: **asset** (anything of value), **vulnerability** (weakness), **threat** (potential danger that exploits it), **risk** (likelihood × impact), **security control** (any measure that reduces risk).
- Learning Objectives (room‑level):
  - Explain the CIA security functions and their inverse, DAD
  - Understand foundational security models (Bell‑LaPadula and friends)
  - Apply principles such as Defence‑in‑Depth, Zero Trust, Trust but Verify
  - Know what ISO/IEC 19249 catalogues
  - Distinguish vulnerability, threat and risk
- Think through "what makes something secure", then mark completed.

### Task 2 — CIA
The triad, defined tightly:
- **Confidentiality** — only intended recipients can access the data.
- **Integrity** — data cannot be altered, *and* any alteration is detectable.
- **Availability** — the system/service is there when needed.

Two worked examples anchor it:
- *Online shopping*: card details visible only to the payment processor (C); the shipping address can't be swapped after submit (I); the store actually loads so the order can be placed (A).
- *Patient records*: legally protected confidentiality; an altered record can cause the wrong treatment (integrity is life‑critical); the record must be retrievable during a consultation (availability).

Key nuance: the three are **not weighted equally** everywhere. A university announcement is deliberately public (low confidentiality) but its integrity is essential.

**Beyond CIA** — two companions:
- **Authenticity** — the data genuinely comes from the claimed source (not forged/spoofed).
- **Nonrepudiation** — the source cannot later deny sending it. The room's example: eating the cost of one fake t‑shirt order is survivable; shipping 1,000 cars against a fake order is not, so high‑value transactions need both authenticity and nonrepudiation.

**Parkerian Hexad (Donn Parker, 1998)** — six elements instead of three: Availability, Utility, Integrity, Authenticity, Confidentiality, Possession. The two additions:
- **Utility** — is the data *usable*? An encrypted laptop whose key is lost is available but useless.
- **Possession** — do you still control it? A stolen backup drive, or ransomware‑encrypted files, means loss of possession even though the data still exists.

**Quiz (timed, 5 scenario questions)** — each scenario is asking which function is at stake; the flag is awarded at the end.


### Task 3 — DAD
The mirror image — how each CIA function gets attacked:
- **Disclosure** breaks confidentiality (stolen records dumped online).
- **Alteration** breaks integrity (medical record edited → wrong treatment).
- **Destruction/Denial** breaks availability (database down → paperless clinic grinds to a halt).

The balancing lesson: defending C and I to extremes destroys A (nobody legitimate can get in), and maximising A destroys C and I (everything open to everyone). Security is a **balance**, not a maximisation.


### Task 4 — Fundamental Concepts of Security Models
Models are how you *engineer* a guarantee of one function.

**Bell‑LaPadula — protects confidentiality**, three properties:
- **Simple Security Property** — "no read up": a lower‑level subject cannot read a higher‑level object.
- **Star Security Property** — "no write down": a higher‑level subject cannot write to a lower‑level object (prevents leaking secrets downward).
- **Discretionary‑Security Property** — an access matrix grants read/write per subject/object.
- Short form: **write up, read down**. Limitation: not designed for file‑sharing.

**Biba — protects integrity**, two properties (deliberately the mirror of Bell‑LaPadula):
- **Simple Integrity Property** — "no read down": high‑integrity subjects don't read low‑integrity objects.
- **Star Integrity Property** — "no write up": low‑integrity subjects don't write to high‑integrity objects.
- Short form: **read up, write down**. Limitation: no answer to insider threats.

**Clark‑Wilson — also integrity**, but process‑oriented:
- **CDI** (Constrained Data Item) — data whose integrity must be preserved.
- **UDI** (Unconstrained Data Item) — everything else, e.g. raw user input.
- **TP** (Transformation Procedure) — the only approved way to change CDIs.
- **IVP** (Integrity Verification Procedure) — checks CDIs remain valid.
- Short form: *only approved procedures change protected data*.

Others exist for further reading: Brewer–Nash, Goguen–Meseguer, Sutherland, Graham–Denning, Harrison–Ruzzo–Ullman.

**Quiz (timed, 4 questions)** — each question names a rule and asks which model it belongs to; the flag is awarded at the end.


### Task 5 — Defence‑in‑Depth
Also called **multi‑level security**: stack independent controls so no single failure is fatal. The analogy is a locked drawer inside a locked room inside a locked flat behind a locked building gate, with cameras along the way — each layer blocks some attackers and slows the rest. No layer is assumed to be unbeatable; the point is that the attacker must beat *all* of them.

- Read‑only task; mark completed.

### Task 6 — ISO/IEC 19249
ISO/IEC 19249:2017 — *Catalogue of architectural and design principles for secure products, systems and applications*.

**Five architectural principles:**
1. **Domain Separation** — group related components into one domain with shared security attributes (OS ring 0 vs ring 3; relates to the Goguen–Meseguer model).
2. **Layering** — structure the system in layers so policy can be applied and validated per layer (OSI's seven layers; high‑level file APIs hiding syscalls). Relates to Defence‑in‑Depth.
3. **Encapsulation** — hide internals behind a controlled interface (a clock object exposing `increment()` instead of a raw `seconds` field; an API in front of a database).
4. **Redundancy** — duplicate critical parts to keep availability and integrity (dual PSUs; RAID 5 surviving a disk loss and detecting corruption via parity).
5. **Virtualization** — share one hardware set across multiple OSes; enables sandboxing, safe detonation and observation of malware.

**Five design principles:**
1. **Least Privilege** — grant the minimum rights needed for the task ("need‑to‑know"): read access when read is all that's required.
2. **Attack Surface Minimisation** — shrink what can be attacked; disable every service that isn't needed.
3. **Centralized Parameter Validation** — validate input in one shared library so a single fix protects every entry point.
4. **Centralized General Security Services** — one authentication/logging/key service (e.g. AD domain controllers), with redundancy to avoid a single point of failure.
5. **Preparing for Error and Exception Handling** — design to **fail safe** (a crashed firewall should block, not permit) and never leak confidential data in error messages.

The three questions below expect the **design** principle's number (1–5), one digit per box.

> Knowledge‑check values:
> 1. Turning off an insecure, non‑critical server → `2` (Attack Surface Minimisation)
> 2. New sales rep given access only to products and prices → `1` (Least Privilege)
> 3. ATM code dedicated to network disconnection and power failure → `5` (Preparing for Error and Exception Handling)

### Task 7 — Zero Trust versus Trust but Verify
Two attitudes to trust:
- **Trust but Verify** — trust the entity, but log its behaviour and check the logs. In practice human review doesn't scale, so verification is delegated to automated controls: proxies, IDS/IPS.
- **Zero Trust** — treat trust itself as a vulnerability ("never trust, always verify"). No implicit trust from network location or device ownership; every request is authenticated and authorised. Payoff: a breach is **contained** instead of giving the attacker free run of the flat internal network.

Implementation pattern: **microsegmentation** — segments as small as a single host, with authentication and ACL checks required for any inter‑segment traffic.

Caveat: full zero trust everywhere throttles the business, so apply it wherever it's feasible.

- Read‑only task; mark completed.

### Task 8 — Threat versus Risk
Three words that get used interchangeably but describe different things:
- **Vulnerability** — the weakness itself (the flaw exists).
- **Threat** — the potential danger that could exploit the weakness (someone/something that acts on it).
- **Risk** — likelihood that the threat exploits the vulnerability, multiplied by the impact on the business.

Showroom example: the standard glass is the *vulnerability*; someone smashing it is the *threat*; how likely a break‑in is in that neighbourhood and what the loss would cost is the *risk*. Risk is what drives the decision (and gets its own later room).

- Read‑only task; mark completed.

### Task 9 — Conclusion
Wrap‑up checklist of everything above: CIA, DAD, authenticity/nonrepudiation, Parkerian Hexad, Bell‑LaPadula / Biba / Clark‑Wilson, Defence‑in‑Depth, the ISO/IEC 19249 principles, Trust but Verify vs Zero Trust, and vulnerability vs threat vs risk. The closing material also touches the **Shared Responsibility Model** — in the cloud the security split depends on the service model (IaaS leaves OS patching and hardening with you; SaaS leaves you only account‑level responsibility), and misconfiguring a cloud resource is the customer's failure, not the provider's.

- Read‑only task; mark completed.

## What I Learned
- "Secure" is meaningless without an adversary and a risk decision — every principle in the room exists to counter a specific class of attack.
- **CIA is the measuring stick**; **DAD is the attack surface** mapped onto it; the two must be balanced rather than maximised individually.
- **Authenticity + nonrepudiation** cover what CIA misses: provenance and "you can't deny it later". The **Parkerian Hexad** adds utility (is it usable?) and possession (do you still control it?).
- Security models are rules for *engineering* a property: **Bell‑LaPadula = confidentiality = write up / read down**, **Biba = integrity = read up / write down**, **Clark‑Wilson = integrity via approved procedures (TP) over protected data (CDI) with verification (IVP)**.
- **Defence‑in‑Depth** assumes every layer can fail; the attacker must beat all of them.
- **ISO/IEC 19249** splits into five *architectural* (domain separation, layering, encapsulation, redundancy, virtualization) and five *design* principles (least privilege, attack surface minimisation, centralised parameter validation, centralised security services, error/exception handling that fails safe).
- **Trust but Verify** verifies because logs exist; **Zero Trust** assumes breach and verifies always, typically through microsegmentation.
- **Vulnerability → Threat → Risk** is a chain: flaw, actor, then likelihood × impact — only risk justifies spending money.

## Challenges & Observations
> - Both quizzes are **timed** — read the whole task first, then open "View Site", or the clock burns your reasoning time.
> - Bell‑LaPadula and Biba are mirror images and the easiest thing to invert under pressure: remember BLP is "no read up / no write down" (write up, read down) and Biba flips both.
> - "Integrity" appears twice in Task 2's quiz (cheque signature and fake papers) — both are about *trusting that the data is unaltered/authentic*, so don't overthink them into confidentiality.
> - ISO/IEC 19249 answers are single digits (1–5) and refer to the **design** principles, not the architectural ones — mixing the two lists is the classic mistake.
> - Task 5/7/8/9 have no questions; resist the urge to hunt for a flag that isn't there. Also, maintain integrity to actually read through each task rather than simply clicking through them.
> - Clark‑Wilson isn't a lattice model like the other two — it's about enforcing *process* (TPs) rather than levels/clearances.

## Useful Notes
> Security Principles Cheat‑Sheet

**Triads**
| Function | Meaning | Attacked by |
|---|---|---|
| Confidentiality | Only intended recipients can access | Disclosure |
| Integrity | Cannot be altered; alteration detectable | Alteration |
| Availability | Available when needed | Destruction / Denial |

**Extensions**: Authenticity (true source) + Nonrepudiation (source can't deny it). **Parkerian Hexad**: CIA + Authenticity + **Utility** + **Possession**.

**Security models**
| Model | Protects | Rules | Short form |
|---|---|---|---|
| Bell‑LaPadula | Confidentiality | No read up; no write down; + access matrix | Write up, read down |
| Biba | Integrity | No read down; no write up | Read up, write down |
| Clark‑Wilson | Integrity | Only TPs change CDIs; IVPs verify | Approved procedures only |

**ISO/IEC 19249**
| Architectural (5) | Design (5) |
|---|---|
| Domain Separation | 1 Least Privilege |
| Layering | 2 Attack Surface Minimisation |
| Encapsulation | 3 Centralized Parameter Validation |
| Redundancy | 4 Centralized General Security Services |
| Virtualization | 5 Preparing for Error & Exception Handling |

**Trust**
| Principle | Stance | Mechanism |
|---|---|---|
| Trust but Verify | Trust, then audit | Logging + proxy/IDS/IPS |
| Zero Trust | Trust is a vulnerability | Authn/authz on every request, microsegmentation |

**Vulnerability vs Threat vs Risk**: weakness → actor that exploits it → likelihood × business impact.

## Personal Takeaways
> This is the conceptual spine for everything else in the path — the tools rooms (REMnux, FlareVM, CAPA) all end up asking the same questions in practice: was data disclosed or altered, was it available, can we prove where it came from. What's worth memorising is small: CIA/DAD, the two lattice models and their short forms, the five design principles of ISO/IEC 19249, and the vulnerability→threat→risk chain. Everything else is look‑up material, but those four things are the vocabulary every other report is written in.
