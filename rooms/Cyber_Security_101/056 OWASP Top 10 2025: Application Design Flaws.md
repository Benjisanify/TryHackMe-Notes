# TryHackMe: OWASP Top 10 2025 — Application Design Flaws
> Room URL: [https://tryhackme.com/room/owasptopten2025two](https://tryhackme.com/room/owasptopten2025two)
> Date completed: 2026‑12‑31
> Difficulty: Easy
> Category: OWASP‑Top‑10‑2025 / Web‑App‑Security‑Misconfiguration‑Supply‑Chain‑Cryptographic‑Failures‑Insecure‑Design
> Status: ✅ Completed

## Room Goal
Room 2 of the **OWASP Top 10 (2025)** module, covering the categories that can't be patched because they're baked into the foundation: **Security Misconfigurations**, **Software Supply Chain Failures**, **Cryptographic Failures** and **Insecure Design**. The through‑line is stated in the conclusion — *you cannot add security at the end and expect it to work*. Unlike room 1 (static sites), this room deploys **one lab VM with four flawed applications on ports 5002–5005**, reached from the AttackBox or a VPN‑connected machine. Four challenges, each answered by one flag.

## Prerequisites
- Room 1 (IAAA Failures) is helpful vocabulary but not required; the room assumes beginner level.
- Comfort with `curl`, reading JSON, and skimming page source — every lab is solved by reading what the application hands back.
- Lab: **one deployed VM**, services on **5002 / 5003 / 5004 / 5005**; needs AttackBox or your own box on the THM VPN.
- Extras: `gobuster` (last lab) and Python with `pycryptodome` *or* `openssl` (crypto lab).

## Setup (do this once, before Task 2)
1. At **Task 1**, click the green **Start Lab Machine** button and wait for the machine card to show an IP — call it `MACHINE_IP` throughout.
2. Start **AttackBox** (blue button, top right) *or* connect your own VM to the THM VPN (`sudo openvpn <your>.ovpn`) — the four apps are not reachable from the open internet.
3. Confirm you can reach the VM before starting: `curl -s -o /dev/null -w "%{http_code}\n" http://MACHINE_IP:5002` — any HTTP status (200/404/500) means it's up; `000` means the machine isn't running or you're not on the VPN.
4. Tick *"I am ready to learn about design flaw vulnerabilities!"* and mark Task 1 complete.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 2 — Security Misconfigurations (port 5002)
**Concept:** unsafe defaults, incomplete settings or exposed services at deploy time — not a code bug but a configuration mistake. Real case used: **Uber 2017**, a public backup S3 bucket exposing driver/rider data. Patterns include default credentials, exposed services, open buckets, unrestricted APIs, **verbose errors leaking stack traces**, outdated containers, exposed AI endpoints. Fix: harden defaults, remove unused services, least privilege, patch, **hide stack traces from users**, audit config in the pipeline.

**Step‑by‑step (what to do, where)**
1. Read the API docs at the root: `curl -s http://MACHINE_IP:5002/` — note the endpoint shape `/api/user/<id>` and the documented rule that **"User ID must be numeric"**. That sentence is the hint.
2. Send one valid request to see the normal shape:
   `curl -s http://MACHINE_IP:5002/api/user/1`
   → clean JSON with `email`, `id`, `name`.
3. Now violate the documented assumption — send a **non‑numeric** ID:
   `curl -s http://MACHINE_IP:5002/api/user/bad`
   (Any non‑numeric string works; `bad`, `abc`, `'` are all fine. The alternate writeup variant uses an encoded junk character: `curl -s http://MACHINE_IP:5002/api/user/1%10`.)
4. Read the JSON that comes back. It is not a clean error: it carries an `error` string, a `debug_info` object and a full `traceback` naming `/app/app.py` and the failing line. **The flag is printed inside that error/traceback text** — copy it out of the response.
5. Paste the flag into the task box and mark complete.
- **Why it works:** the handler raises `ValueError(f"...{FLAG}")` and the app returns the exception verbatim, so the secret rides out on the error path. Fix: return a generic message, log the trace server‑side only.

### Task 3 — Software Supply Chain Failures (port 5003)
**Concept:** the app depends on components, libraries, services or models that are compromised or unverified — the weakness isn't in your code. Real case used: **SolarWinds Orion 2021**, malicious code in a trusted update. Patterns: unverified dependencies, unverified auto‑updates, unmonitored third‑party models, insecure CI/CD, no provenance tracking. Fix: verify, sign/audit updates, lock CI/CD, track provenance, monitor at runtime.

**Step‑by‑step (what to do, where)**
1. Read the service docs: `curl -s http://MACHINE_IP:5003/`
   → *API Documentation* listing `POST /api/process` and `GET /api/health`.
2. Check the boring endpoint first, to confirm the service is healthy: `curl -s http://MACHINE_IP:5003/api/health`
3. Read the **source code shown in the task text** (`app.py`). Two lines matter:
   - the import block: `sys.path.insert(0, .../lib)` then `from vulnerable_utils import process_data, format_output, debug_info` — an **unverified local dependency**;
   - inside the `/api/process` route: `if data == 'debug': return jsonify(debug_info())` — a **debug branch that ships to production**.
4. Establish the normal behaviour first:
   `curl -s -X POST http://MACHINE_IP:5003/api/process -H 'Content-Type: application/json' -d '{"data":"test"}'`
   → `{"result":"Output: TEST","status":"success"}` (input is upper‑cased by the library).
5. Trigger the debug branch by sending exactly that sentinel string:
   `curl -s -X POST http://MACHINE_IP:5003/api/process -H 'Content-Type: application/json' -d '{"data":"debug"}'`
   → the response is `debug_info()` from the dependency, which contains the flag.
6. Optional confirmation of the second weakness (weak error handling): send a malformed body such as `-d '{"data":null}'` and note the raw Python exception returned to the client.
7. Paste the flag and mark complete.
- **Why it works:** you never debug the application — you invoke *its own* hidden debug mode, which arrived inside third‑party code nobody vetted. Fix: vendor and review dependencies, strip debug paths, don't return raw exceptions.

#### 🚨Update: The same endpoint, unauthenticated, returns a JSON object built by `debug_info()` containing four fields:

| Field | Notes |
|---|---|
| `flag` | Room objective |
| `admin_token` | Hardcoded, guessable admin credential `<redacted>` |
| `internal_secret` | Internal key-shaped secret `<redacted>` |
| `version` | Dependency version string `<redacted>` |

#### A. How to confirm you hit the backdoor

Three signals together distinguish the debug path from normal processing:

1. HTTP 200 with no `status` field in the body — the normal `process` branch was bypassed.
2. `admin_token` present in the response.
3. Response built from `debug_info()` rather than `format_output()`.

Common failure mode: a 500 with `'NoneType' object has no attribute 'get'` means the body was empty or `Content-Type: application/json` was missing, so `request.json` evaluated to `None`. Fix the header and resend.

Dead end worth recording: `app.run(debug=True)` in the source looks like a Werkzeug debugger console lead, but the console is not the intended path here — the hardcoded `data == 'debug'` branch is.

#### B. Why it matters

The real impact is not information disclosure — it is authentication bypass. A single unauthenticated request yields an admin token and an internal secret, with zero preconditions. The debug function was never gated behind authentication, a debug flag, or a non-production build check, and the vendored library was trusted purely by virtue of being present on disk.

Three linked failures, not one:

1. **Vendored unvetted dependency** — `sys.path.insert(0, .../lib)` prioritised a local copy over any audited package.
2. **Hidden debug path in production** — `data == 'debug'` reachable on the default route with no auth.
3. **Excessive data exposure** — the debug payload returned credentials and secrets alongside routine metadata.

#### C. Remediation

- Remove the debug branch from production builds entirely; gate any such function behind authentication plus an explicit non-production environment check.
- Pin and review dependencies, and avoid `sys.path` manipulation ahead of installed packages.
- Keep `app.run(debug=True)` out of production; deploy behind a WSGI server with debug off.
- Return generic error messages to clients and log details server-side instead.
- Rotate any credential or secret that passed through a debug payload.

#### Key takeaway

Supply chain risk is not confined to package registries and CI pipelines. A single stale file in a local `lib/` folder, imported because it happens to sit on the search path, was enough to hand out admin credentials over HTTP.

### Task 4 — Cryptographic Failures (port 5004)
**Concept:** crypto used wrongly or not at all — weak algorithms (MD5/SHA‑1/ECB), hard‑coded keys, poor key handling, unencrypted data, invalid TLS. Fix: AES‑GCM / ChaCha20‑Poly1305 / TLS 1.3, a real KMS or Vault, rotation, key inventory.

**Step‑by‑step (what to do, where)**
1. Load the page: `curl -s http://MACHINE_IP:5004/`
   → *Secure Document Viewer*, a base64 blob labelled **Encrypted Document**, and the claim that decryption is unavailable and only authorised personnel hold the key.
2. Read what the page actually **loads** (not what it says): `curl -s http://MACHINE_IP:5004/` and look for the script tag `<script src="/static/js/decrypt.js"></script>`.
3. Fetch that file: `curl -s http://MACHINE_IP:5004/static/js/decrypt.js`
   → the configuration block is in plain text: `SECRET_KEY = "my-secret-key-16"`, `ENCRYPTION_MODE = "ECB"`, `KEY_SIZE = 128`. A 16‑byte key means **AES‑128‑ECB**.
4. Copy the base64 ciphertext from step 1 into a local file or variable.
5. Decrypt it offline — the algorithm is fully known, so this is arithmetic, not an attack. Python:
   ```python
   from Crypto.Cipher import AES
   import base64
   key = b"my-secret-key-16"
   ct  = base64.b64decode("<paste ciphertext>")
   pt  = AES.new(key, AES.MODE_ECB).decrypt(ct)
   print(pt.decode("utf-8", errors="ignore").rstrip("\x00"))
   ```
   Or one line with openssl:
   ```bash
   echo "<paste ciphertext>" | base64 -d | \
     openssl enc -d -aes-128-ecb -K $(printf 'my-secret-key-16' | xxd -p)
   ```
6. The plaintext document contains the flag. Paste it and mark complete.
- **Why it works:** three failures in one page — the key is shipped to the client, the mode is **ECB** (deterministic, leaks structure), and the key is a low‑entropy human string. Fix: server‑side keys in a KMS, an AEAD mode, rotation.

### Task 5 — Insecure Design (port 5005)
**Concept:** flawed logic/architecture from the start — skipped threat modelling, no design review. Key line: *you can't patch an insecure design*. Real case used: **Clubhouse**, whose API assumed only the mobile app would call it. AI‑era variants: prompt injection, blind trust in model output, poisoned models. Fix: threat model at every stage, least privilege, authn/authz everywhere, human review of high‑risk AI actions.

**Step‑by‑step (what to do, where)**
1. Load the site: `curl -s http://MACHINE_IP:5005/` — it advertises itself as **mobile‑only**.
2. Test whether that restriction is real or cosmetic, by spoofing the client:
   `curl -s http://MACHINE_IP:5005/ -H 'User-Agent: Mozilla/5.0 (Linux; Android 13)'`
   Identical content with a desktop User‑Agent means the "mobile‑only" check is presentation, not a control.
3. Enumerate the API instead of guessing: `gobuster dir -u http://MACHINE_IP:5005/api -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt`
   → `/api/users`. (Root‑level scanning is slow; target `/api` directly. `curl -s http://MACHINE_IP:5005/api` also helps confirm the prefix exists.)
4. Read the user list, unauthenticated: `curl -s http://MACHINE_IP:5005/api/users`
   → JSON keyed by username with `email`, `name`, `role`; `admin` is visible, and no token was sent.
5. Pivot from user enumeration to that user's private data — the endpoint takes the username as the object key:
   `curl -s http://MACHINE_IP:5005/api/messages/admin`
   → the admin's private messages; the flag sits inside one of them (`from: system`, content referencing an access key). Enumerating `/api/messages/<username>` for the other users shows the same pattern with lower‑value content.
6. Paste the flag, mark complete, then **terminate the lab machine**.
- **Why it works:** the whole security model was the assumption "only our app calls this API". No authentication, no authorisation, no trust boundary — so a normal HTTP client is indistinguishable from the app. Fix: authenticate the API itself; never enforce a boundary in the UI.

### Task 6 — Conclusion
- All four categories share one root cause — **weak foundations**. Three maxims: *treat defaults with suspicion*, *treat every dependency as a potential risk*, *keep the design simple enough to reason about*.
- Points onward to room 3 (**Insecure Data Handling**, A04/A05/A08).

## Quick reference card (the four labs at a glance)
| Task | Where | One move that solves it | Root cause |
|---|---|---|---|
| 2 — Misconfiguration | `http://MACHINE_IP:5002/api/user/<id>` | Send a non‑numeric ID, read the traceback | Verbose error returns internals + secret |
| 3 — Supply chain | `POST http://MACHINE_IP:5003/api/process` | JSON `{"data":"debug"}` | Debug branch in an unvetted dependency |
| 4 — Crypto | `http://MACHINE_IP:5004/static/js/decrypt.js` | Read the key, decrypt AES‑128‑ECB offline | Key on the client, ECB mode |
| 5 — Insecure design | `http://MACHINE_IP:5005/api/messages/<user>` | Enumerate `/api/users`, then request one user's messages | "Mobile‑only" assumption, no auth on the API |

## What I Learned
- **Configuration is attack surface.** None of these four flaws needed clever exploitation — they needed a default left on, an error left verbose, a key left exposed, or an endpoint left unguarded.
- **Error paths are disclosure paths.** A traceback names files, functions and internal state — and here it carried the secret itself on the error string.
- **You inherit a dependency's bugs *and* its backdoors.** A `debug` sentinel buried in `vulnerable_utils.py` reached production because nobody read the library they imported.
- **Crypto fails by key management, not mathematics.** Client‑side key + ECB + predictable string: the maths was never the weak point.
- **"Only our mobile app calls this" is an assumption, not a control.** Any boundary drawn in the client or in a team's head doesn't exist server‑side.
- **Design flaws are the expensive class** — misconfiguration is a config diff, weak crypto is a library swap, insecure design is a re‑architecture. That's why the room insists on threat modelling before code.
- **The AI additions reuse the same failure modes with new nouns**: prompt injection is trust‑boundary confusion, poisoned models are supply chain, unchecked agent authority is insecure design.

## Challenges & Observations
> - **Deploy first.** All four apps live on one host; `curl` returning `000` almost always means the lab machine wasn't started or you're off the VPN.
> - 5002: the task hands you the constraint ("must be numeric") — deliberately break it instead of guessing endpoints; the response shape tells you the flag is in `error` / `debug_info` / `traceback`.
> - 5003: the vulnerability is only visible if you read *both* the route and the import block. The string to send is the literal word `debug`, and it must be POSTed as JSON, not as a query parameter (`Content-Type: application/json` matters).
> - 5004: a page that says "decryption unavailable" while loading `decrypt.js` is telling you where the key is. Check what a page **loads**, not what it claims. ECB decrypt needs no IV; if your output has trailing junk, strip null bytes.
> - 5005: `gobuster` against `/` is slow — enumerate `/api` directly. Note the endpoint's object key is the **username**, not an ID, so the pivot from the user list to messages is a copy‑paste of a name.
> - The room's own numbering is inconsistent: tasks are labelled **AS02 / AS03 / AS04 / AS06**, the module page advertises A02/A03/A06/A10, and cryptographic failures are **A04** in the 2025 list. Go by task titles.
> - The conclusion's "continue with Room 3: Application Design Flaws" is a copy‑paste slip; the real next room is **Insecure Data Handling** (`owasptop102025insecuredatahandling`).
> - Per this repo's convention the four flags are **not** stored here — every graded question in this room is "What's the flag?", so the notes carry the method, not the answer.

## Useful Notes
> OWASP Top 10 2025 — Application Design Flaws Cheat‑Sheet

**The four categories**
| Category | One‑line cause | Lab demonstration |
|---|---|---|
| Security Misconfigurations | Unsafe defaults / exposed services / debug left on | Verbose traceback leaks internals + secret |
| Software Supply Chain Failures | Compromised or unvetted dependency | Hidden debug backdoor inside an imported library |
| Cryptographic Failures | Wrong crypto or unprotected keys | Client‑side hard‑coded key + AES‑ECB |
| Insecure Design | Flawed assumptions and trust boundaries | "Mobile‑only" API with no authentication |

**Failure → fix**
| Failure | Fix |
|---|---|
| Verbose errors, stack traces | Generic messages; log details server‑side only |
| Default credentials, extra services | Harden defaults, remove unused services, audit config |
| Unverified dependency | Verify/pin/sign, lock CI/CD, monitor behaviour at runtime |
| Hard‑coded key, ECB | KMS/Vault, AES‑GCM or ChaCha20‑Poly1305, rotation |
| Debug bypass in production | Strip debug routes; test the production build |
| Client‑side trust boundary | Server‑side authn/authz on every request |

**Reusable reflex per situation**
| You see… | Do this |
|---|---|
| An API documenting an input format | Break the format, read the error body |
| Source code provided | Read every route **and** every import |
| A page claiming a feature is disabled | Read the JS/HTML it actually loads |
| An app claiming a client restriction | Enumerate `/api`, call it directly |
| An encrypted blob on a web page | Look for the key in shipped JS before anything else |

**AI‑era additions**: prompt injection · blind trust in model output · poisoned models · unchecked agent authority · missing LLM guardrails — all restatements of trust‑boundary or supply‑chain mistakes.

**Design checklist**: security requirements per feature → threat model at every stage (including abuse cases) → least privilege → authn/authz/session everywhere → verified dependencies → simple architecture → continuous testing for logic flaws.

> Note: the four challenge flags are intentionally excluded from this note.

## Personal Takeaways
> What makes this room stick isn't the exploits, it's how ordinary each cause is: someone printed the exception, a team trusted a local library, someone put the key in the JavaScript, and an API was built on the belief that only the app would call it. None of that needs malice — just the absence of a threat model at the moment the decision was still cheap. So the practical carry‑away is four questions to put in front of any design review: *what does this error message reveal, what am I importing, where does the key live, and who is actually allowed to call this endpoint.* Those four would have broken every lab here before any exploit was written.
