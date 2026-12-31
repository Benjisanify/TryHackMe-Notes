# TryHackMe: Training Impact on Teams
> Room URL: [https://tryhackme.com/room/training](https://tryhackme.com/room/training)
> Date completed: 2026‑12‑31
> Difficulty: Easy
> Category: Training‑Awareness / Cyber‑Security‑101‑Training‑ROI‑Content‑Studio‑SSO‑APIs‑Vendor‑Selection
> Status: ✅ Completed

## Room Goal
A management‑side room rather than a technical one: it argues why an organisation should pay for security training and how to justify the spend. Covers the effects of training on a team (capacity without headcount, faster junior ramp‑up, a measurable skill baseline instead of "junior/senior" labels, CTF‑driven teamwork), how training needs change with organisation size (off‑the‑shelf vs customised content, **Content Studio**, SSO and APIs for enterprise integration), the arithmetic behind a training **investment proposal** (productivity savings vs cost → **ROI**), and the questions to ask when selecting a **vendor**. Four graded questions, all conceptual or arithmetic — no VM, no attack lab.

## Prerequisites
- None. The room is marked *info* difficulty and runs about 30 minutes.
- Helpful: a rough idea of what security teams cost to employ, since the whole argument is framed as return on investment.
- Lab: none. Task 3 includes an optional downloadable proposal template; nothing needs to be deployed.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Understanding the Impact of Cyber Security Training
- Premise: nobody is born a security expert — skill comes from practice, and practice needs a **lab**, because you cannot rehearse attacks against production systems.
- The proverb the room leans on: *"an ounce of prevention is worth a pound of cure"* — better to fail in a training environment than during a live incident.
- Why employers should care, as stated:
  - **Capacity without hiring** — training raises what the existing team can handle, so the team arrives at an incident already prepared instead of learning tools mid‑attack.
  - **Junior hiring becomes viable** — juniors can be ramped up quickly, and senior staff stop re‑teaching the same material.
  - **A common baseline** — centralised training replaces vague labels like "junior"/"senior" with specific, comparable skills, which makes task assignment and career progression decisions evidence‑based.
  - **Work quality** — better‑trained teams make fewer mistakes, which lowers incident likelihood.
  - **Morale and teamwork** — CTFs build the kind of relationships that matter when an incident is live.
- Read the task and answer the single question (see values below); mark completed.

> Knowledge‑check values:
> 1. Most efficient way to ramp up a junior hire's skills → `Training`

### Task 2 — Cyber Security Training for Large Organisations
- Small teams: **off‑the‑shelf** training is the logical default — cheap, immediate, no design work.
- Larger teams (typically beyond ~**20 employees**) or teams with very specific requirements: **customise** existing content. TryHackMe provides this via **Content Studio**, which lets an organisation modify or build modules around its own priorities — customisation is what makes the training actually relevant.
- Enterprise expectations go beyond content: large corporations want the platform **integrated into the existing software landscape**, which in practice means **SSO** (single sign‑on, so no second login) and **well‑documented APIs** (so training data flows into HR/LMS/reporting systems).
- Read and answer the single question; mark completed.

> Knowledge‑check values:
> 1. Dashboard TryHackMe offers for companies to create customised training paths → `Content Studio`

### Task 3 — Write a Cyber Security Training Investment Proposal
This is the only task with real arithmetic, and it's the room's actual transferable skill: converting "training is good" into "training returns X%".

**The worked example**
- 10 employees, each costing **$80,000**/year, training lifts productivity by **4%**, training costs **$500** per employee.
- Savings = employees × productivity gain × cost per employee = 10 × 4% × $80,000 = **$32,000**
- Cost = 10 × $500 = **$5,000**
- ROI = savings ÷ cost = $32,000 ÷ $5,000 = **640%**

**The question scenario** (same 4% and $500, but 20 employees at $50,000)
- Savings = 20 × 4% × $50,000 = **$40,000**
- Cost = 20 × $500 = **$10,000**
- ROI = $40,000 ÷ $10,000 = **400%**

- Also attached: a downloadable proposal document, *Cost savings by investing in Cyber Security training* — a template for the same argument aimed at whoever holds the budget.
- Answer both boxes; note the ROI box expects the **%** character.

> Knowledge‑check values:
> 1. Savings from the 4% productivity gain (20 employees × $50,000) → `40000`
> 2. Return on investment at $500 per employee → `400%`

### Task 4 — Vendor Selection
No questions — a checklist of what a buyer should establish before committing:
- **Who are you buying the training for?** Different roles need different content.
- What are your employees' **experience, background, role and relevant topics**?
- Has the vendor **worked with similar organisations**?
- Is the content's **breadth, depth and quality** adequate for the topics you actually care about?
- Can users **learn, train and practise on a single platform**, or will they be pushed between products?
- Cost matters to the **CFO**, but relative to the cost of security staff, training spend is usually dwarfed by the productivity gain — which is why the ROI framing from Task 3 is the argument that works.

- Read‑only task; mark completed.

### Task 5 — Conclusion
Wrap‑up: training is an indispensable ingredient of team performance, lifelong learning is the norm among knowledge workers, and the policy rewards both trainee and employer. Closes with pointers to the commercial side (TryHackMe for Business) and to **Classrooms** for schools, colleges and universities.

- Read‑only task; mark completed.

## What I Learned
- Training is argued as **capacity**, not as a perk: the same headcount handles more work, and juniors become productive without senior staff repeating themselves.
- The most underrated point is **measurable skill baselines** — "junior/senior" are not comparable across organisations, but completed paths and demonstrated tasks are.
- Organisation size changes the buying decision: **off‑the‑shelf** under ~20 people, **customised (Content Studio)** above that or when needs are specific.
- Enterprise buyers evaluate **integration**, not just content: **SSO** and documented **APIs** are table stakes, because a training platform that can't talk to the rest of the stack doesn't get bought.
- The ROI model is simple and reusable: `savings = headcount × productivity gain × salary`, `cost = headcount × price`, `ROI = savings ÷ cost`. Productivity percentage and salary are assumptions, so the proposal is only as honest as those inputs.
- Vendor selection is really requirements gathering: audience, content depth, vendor fit, single‑platform practice, and cost in context.

## Challenges & Observations
> - The room is partly a TryHackMe product pitch (Content Studio, SSO/APIs, Business and Classrooms links) — read it as "how enterprise security training gets bought", which is genuinely useful context, not as neutral guidance.
> - The ROI box is format‑sensitive: enter `400%` with the percent sign, not `400`.
> - Savings must include the headcount multiplier — 20 × 4% × $50,000, not 4% of $50,000. Dropping the employee count is the standard arithmetic slip.
> - ROI here is *savings ÷ cost*, not *net gain ÷ cost*; using ($40,000 − $10,000) ÷ $10,000 would give 300% and be marked wrong.
> - Task 4 and Task 5 have no questions — nothing to submit beyond marking complete.
> - The productivity gain (4%) is an assumption supplied by the room; in a real proposal it's the number that gets challenged first, so it needs a defensible source.

## Useful Notes
> Training Impact on Teams Cheat‑Sheet

**Why train (organisation view)**
| Driver | Effect |
|---|---|
| Capacity without hiring | Existing team absorbs more work |
| Faster junior ramp‑up | Seniors stop repeating the same training |
| Common baseline | Skills measurable; better task allocation |
| Preparedness | Learning happens in a lab, not mid‑incident |
| Quality | Fewer mistakes → fewer incidents |
| Teamwork | CTFs build working relationships |

**Buying decision by size**
| Context | Approach |
|---|---|
| Small team (≲20) | Off‑the‑shelf training |
| Large team or specific needs | Customised modules via Content Studio |
| Enterprise integration | SSO + well‑documented APIs |

**ROI model**
| Step | Formula |
|---|---|
| Savings | headcount × productivity gain × annual cost per employee |
| Training cost | headcount × price per employee |
| ROI | savings ÷ cost (× 100 for %) |

**Worked numbers**
| Scenario | Savings | Cost | ROI |
|---|---|---|---|
| 10 × $80,000, 4%, $500 | $32,000 | $5,000 | 640% |
| 20 × $50,000, 4%, $500 | $40,000 | $10,000 | 400% |

**Vendor checklist**: audience → employee background/roles → vendor's comparable experience → content breadth/depth/quality → single platform for learn+practice → cost in context of staff cost.

**Room answers (quick revision)**
| Question | Value |
|---|---|
| Ramp up a junior hire most efficiently | `Training` |
| Dashboard for customised training paths | `Content Studio` |
| Savings at 20 employees × $50,000, 4% | `40000` |
| ROI at $500 per employee | `400%` |

> Note: no flags exist for this room — all four answers are conceptual or arithmetic, and none are completion artefacts.

## Personal Takeaways
> The useful takeaway isn't the sales pitch, it's the **framing**: security training competes for budget against everything else, so it has to be argued in the CFO's language — savings versus cost, with the assumptions stated out loud. The second takeaway is the skill‑baseline argument. Job titles are not portable between companies, but a documented set of completed paths and demonstrated tasks is, which is exactly what a repo of room notes like this one is: evidence, not a claim. The one thing to be sceptical of is the 4% productivity figure — it's the load‑bearing assumption in every such proposal, and it's the first number a finance team will question.
