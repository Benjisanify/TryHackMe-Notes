# TryHackMe: Burp Suite: The Basics
> Room URL: https://tryhackme.com/room/burpsuitebasics
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Web‑Pentest‑Burp‑Suite‑Proxy‑FoxyProxy‑CA‑Cert‑Sitemap‑Scoping

## Room Goal
Theoretical foundational room for **Burp Suite**, the dominant web‑application penetration‑testing toolkit. Learn Burp Community vs Burp Professional, installation, dashboard, core UI navigation, global options, Burp Proxy core concept, configure browser proxy via FoxyProxy, import Burp CA certificate for HTTPS interception, site‑map (site map), target‑scoping rules, built‑in Burp browser, plus a simple example attack workflow. Sets theoretical base for follow‑on hands‑on Burp practical labs.

## Prerequisites
- Completed **Web Application Basics**, JavaScript Essentials
- Understand HTTP/HTTPS request‑response workflow
- Lab: Install Burp Suite Community Edition locally or use AttackBox pre‑installed Burp. Requires web browser for proxy setup. No separate deployable VM.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: This room is theory‑heavy introduction to Burp Suite. Subsequent Burp rooms will be hands‑on practical labs. Burp Suite is all‑in‑one toolkit for web‑app security testing.
- Learning Objectives:
  - Understand what Burp Suite is and difference between Community / Professional editions
  - Install Burp Suite
  - Navigate Burp UI: Dashboard, top‑level tabs, settings
  - Master Burp Proxy — core component for intercepting HTTP traffic
  - Configure browser proxy using FoxyProxy extension
  - Install Burp CA certificate to decrypt HTTPS traffic
  - Work with Site‑Map, define target scope rules
  - Use Burp’s embedded browser
  - Walk‑through a simple example attack workflow
- Read intro text; mark task finished.

### Task 2 — What is Burp Suite
Burp Suite is a Java‑based integrated web‑application security‑testing platform written by PortSwigger.
> Core idea: Burp acts as a **man‑in‑the‑middle HTTP proxy** sitting between your web‑browser and target web‑server. All browser requests flow through Burp; you can view, modify, replay, analyse every HTTP request & response.

Two main product editions:
1. **Burp Suite Community Edition (Free)** — what we use for TryHackMe training. Feature limitations: No automated active scanner, limited reporting, no custom payload library, manual work only.
2. **Burp Suite Professional (Paid)** — full feature‑set: automated active/passive scanner, Bounty payload library, advanced reporting, saved project files, advanced customisation.

> Important: Community edition is perfectly fine for learning manual web‑app penetration testing.
- Answer concept knowledge‑check; mark task done.

### Task 3 — Features of Burp Community
Feature comparison highlights for Community:
✅ Included:
- Burp Proxy (intercept traffic)
- Repeater (modify & resend requests)
- Sequencer, Decoder, Comparer
- Site‑map / Target tab
- Burp embedded browser
- Manual request‑response manipulation

❌ Missing in Community (Pro‑only):
- Automated Active & Passive vulnerability scanner
- Bounty‑payload library
- Project save‑file system
- Custom reporting / export vulnerabilities
- Advanced scan‑rules

> Community edition focuses on **manual web‑testing**.
- Answer feature‑check questions; mark task complete.

### Task 4 — Installation
Installation options:
1. **TryHackMe AttackBox**: Burp Suite Community is pre‑installed; just launch from applications menu.
2. Local install: Download from portswigger.net. Requires Java runtime environment.

> Startup warning on first launch: Temporary project; Community cannot save projects. When you close Burp all work is lost.
- Walk‑through installation steps; mark task finished.

### Task 5 — The Dashboard
Burp Dashboard is home landing screen.
Dashboard panes:
1. **Tasks**: Shows running background jobs (spider, scanner — Community has limited background tasks).
2. **Event Log**: Global log; records proxy traffic events, errors, warnings, application‑level messages.
3. **Issue Activity**: Pro‑only for scanner findings; mostly empty in Community.

> In Community edition Dashboard is mainly for viewing event‑log.
- Explore dashboard elements; mark task done.

### Task 6 — Navigation
Main top tab bar (core Burp modules):
- **Target**: Site‑map, scope configuration
- **Proxy**: Intercept, HTTP history, WebSockets history
- **Repeater**: Modify & manually resend individual requests
- **Sequencer**: Test randomness of session tokens
- **Decoder**: Encode / decode data (base64, URL‑encode, hex etc)
- **Comparer**: Compare two sets of requests / responses side‑by‑side
- **Extender**: Add third‑party Burp plugins (BApp store)

Bottom tabs:
- **Output**: module‑specific output logs
- **Search**: search across requests‑responses
- **Alerts**: vulnerability alerts (Pro‑scanner output)

> Settings access: `Settings` gear icon top‑right corner.
- Answer navigation lab‑questions; mark task complete.

### Task 7 — Options (Global Settings)
Burp Settings organised into categories:
1. **Connections**: Proxy listener configuration, upstream proxy, TLS / certificate handling
2. **HTTP**: Customise how Burp handles HTTP messages, redirections, timeouts
3. **Display**: UI appearance, font sizes, theme
4. **Misc**: Various other application‑wide preferences

> Most critical setting: **Proxy Listeners** — define IP address and port Burp listens on for browser traffic (default `127.0.0.1:8080`).
Lab note: Burp listens locally on port 8080 by default. Your browser must be configured to send traffic to this listener.
- Review options panel; mark task finished.

### Task 8 — Introduction to the Burp Proxy
**Burp Proxy is the heart of Burp Suite**. Acts as MITM proxy between browser and web‑server.

Proxy sub‑tabs:
1. **Intercept**: Toggle intercept on/off. When intercept is ON, every HTTP request pauses inside Burp; you can edit request before forwarding to server.
    - `Intercept is on` → traffic pauses in Burp
    - `Intercept is off` → traffic flows transparently, no pause (still logged to HTTP history)
2. **HTTP history**: Complete log of all captured HTTP requests‑responses passing through proxy.
3. **WebSockets history**: Log WebSocket frames.

> Workflow: Browser → Burp Proxy Listener → Remote Web Server; responses flow back same path.
> Intercept ON is for manual modification of live browser requests; turn OFF for normal browsing / site‑mapping.
- Answer proxy‑concept questions; mark task done.

### Task 9 — Connecting through the Proxy (FoxyProxy)
You need to configure web‑browser to send traffic to Burp’s proxy listener (`127.0.0.1:8080`).
**FoxyProxy browser extension**: Convenient toggle‑switch to quickly enable / disable proxy profile instead of editing browser system proxy settings every time.

FoxyProxy setup steps:
1. Install FoxyProxy Standard add‑on for Firefox / Chrome browser.
2. Create new proxy profile:
    - Proxy IP: `127.0.0.1`
    - Port: `8080`
3. Activate FoxyProxy profile to route browser traffic through Burp.
4. De‑activate when finished with Burp testing.

> Common pitfall: If Burp not running or listener not active, browser will throw proxy connection error.
Lab workflow: Create FoxyProxy profile matching Burp listener settings.
- Answer proxy‑browser‑setup questions; mark task complete.

### Task 10 — Site Map and Issue Definitions
**Site‑Map (Target tab → Site‑map)**: Automatically builds tree‑view map of every host, path, page that passes through Burp proxy. Organises hosts, directories, files, request/response data.

**Scope (target scope rules)**:
- Define which hosts are **in‑scope** for testing. Critical rule: **Only test targets that you are explicitly authorised to assess**.
- Scope control: You can configure Burp to *only process traffic for in‑scope hosts*; out‑of‑scope traffic ignored / dropped.
- Can use regex patterns for scope matching.

> Best‑practice: Always set your scope before starting testing to avoid accidentally sending test traffic to third‑party out‑of‑scope websites.
- Explore site‑map & scope configuration; mark task finished.

### Task 11 — The Burp Suite Browser
Burp includes a built‑in embedded Chromium‑based browser.
Advantage: This browser is **pre‑configured to use Burp proxy automatically**. You do **not need FoxyProxy or any browser proxy configuration** for Burp‑browser.

> Two browser options available to you:
1. Your normal external browser (requires FoxyProxy + proxy settings + CA cert import).
2. Burp embedded browser (zero proxy setup, ready‑to‑go).
> Note: Embedded browser still requires Burp CA certificate installed for HTTPS inspection.
- Answer browser‑comparison knowledge‑check; mark task done.

### Task 12 — Scoping and Targeting
Reinforce scope rules:
1. Always define scope before testing. Add target host to in‑scope list.
2. Toggle option: `Drop out‑of‑scope traffic`. If enabled, Burp discards any HTTP traffic going to hosts outside defined scope.
3. Scope supports literal host names or regular‑expression patterns for flexible matching.

> Real‑world legal reminder: Never interact with hosts outside your authorised scope; unauthorised web testing is illegal.
- Practice adding host to scope; mark task complete.

### Task 13 — Proxying HTTPS
Burp needs to decrypt HTTPS (TLS) traffic to view plain‑text request‑response content. It performs TLS MITM by presenting its own Burp‑generated certificate to browser.

Steps for HTTPS interception:
1. With browser proxy pointing to Burp, navigate to `http://burp`
2. Download the **Burp CA Certificate** (`cacert.der`) from the burp landing page.
3. Import this CA certificate into your browser’s trusted certificate store.
> If you skip importing CA cert: Browser throws big SSL security warning / certificate error because it does not trust Burp’s MITM certificate.

> Important: Install CA cert inside browser certificate store, **not operating‑system store necessarily**. Burp embedded browser already trusts Burp CA out‑of‑box.
- Walk‑through CA certificate download & import workflow; mark task finished.

### Task 14 — Example Attack
High‑level simplified manual attack workflow example with Burp Community:
1. Set target scope.
2. Configure browser proxy(FoxyProxy) or launch Burp embedded browser.
3. Browse target website; traffic is logged into Proxy HTTP History & Site‑Map.
4. Find interesting request in HTTP History, send it to **Repeater** (right‑click → send to Repeater).
5. Inside Repeater modify request parameters (inject test payloads).
6. Press Send, inspect server response for vulnerabilities.
> Repeater is primary manual testing tool in Burp Community edition.
> Community cannot run automated scanner; all testing is manual.
- Read example attack workflow; mark task done.

### Task 15 — Conclusion
Recap room topics:
- Burp Suite: Java MITM web‑testing proxy toolkit; Community(free, manual‑only) vs Professional(paid, automated scanner).
- Dashboard for event‑log; main tabs: Target, Proxy, Repeater, Sequencer, Decoder, Comparer, Extender.
- Burp Proxy core: Intercept toggle, HTTP History log. Default listener `127.0.0.1:8080`.
- FoxyProxy browser extension quickly toggle proxy profile.
- Site‑map builds tree of visited web resources; scope rules restrict testing to authorised targets.
- Burp embedded browser pre‑proxied (no FoxyProxy needed).
- HTTPS interception: download Burp CA cert from `http://burp` and import into browser trust store to avoid SSL warnings.
- Typical manual workflow: browse target → capture traffic → send interesting requests to Repeater for manual payload injection & analysis.
- Reading‑only conclusion task; mark finished.

## What I Learned
- Burp Suite is PortSwigger’s Java‑based web‑pen‑testing toolkit, works as a MITM proxy between browser and web server.
- **Community Edition**: free, manual‑testing only; no automated scanner. Professional adds automated scanning, reporting and more features.
- Key UI tabs: Target(Site‑map/Scope), Proxy(Intercept/HTTP History), Repeater, Decoder, Comparer, Sequencer, Extender(BApp plugins).
- Burp Proxy default listener `127.0.0.1:8080`. Intercept ON pauses each request for editing; Intercept OFF passes traffic transparently but still logs history.
- FoxyProxy browser extension lets you quickly activate / de‑activate proxy profile without digging into browser system proxy settings.
- **Scope concept**: define in‑scope hosts, can drop out‑of‑scope traffic; critical for legal compliance — only test authorised targets.
- Burp embedded browser already uses Burp proxy; no FoxyProxy setup required.
- HTTPS MITM interception requires importing Burp CA certificate downloaded from `http://burp` into browser trusted store, otherwise browser shows SSL certificate errors.
- Typical manual Community workflow: Browse target, traffic logged to HTTP history → send requests to Repeater for manual payload modification and re‑sending requests.

## Challenges & Observations
> - Intercept left turned ON will freeze your browser, beginners frequently forget to toggle intercept OFF for normal browsing.
> - If you get SSL certificate warnings while proxying HTTPS: you forgot to install Burp CA certificate into browser trust store.
> - Burp embedded browser does not require FoxyProxy, but still needs Burp CA cert for HTTPS decryption.
> - Community edition cannot save projects! All data is lost once Burp application closes.
> - Always set scope before starting work to avoid accidentally sending test payloads to third‑party sites.

## Useful Notes
> Burp Suite The Basics Cheat‑Sheet
- Default Burp Proxy listener: `127.0.0.1:8080`
- Download Burp CA cert (browser proxied via Burp): `http://burp`
- Intercept toggle: `Intercept is on` / `Intercept is off`
- Right‑click request → `Send to Repeater` (main manual testing work‑horse in Community)

| Burp Tab | Purpose |
|---|---|
| Target | Site‑map, define testing scope |
| Proxy | Intercept, HTTP history of captured traffic |
| Repeater | Modify & manually resend HTTP requests |
| Decoder | Encode / decode payloads (base64, url‑encode, hex) |
| Comparer | Compare two requests / responses |
| Extender | Install BApp store plugins |

> Setup checklist for proxying browser traffic:
> 1. Burp running, proxy listener active 127.0.0.1:8080
> 2. FoxyProxy profile enabled pointing to 127.0.0.1:8080
> 3. Import Burp CA certificate to browser to fix HTTPS SSL warnings

## Personal Takeaways
> This room lays critical theoretical groundwork for Burp‑based web‑security labs. Burp Proxy is the core component; understanding intercept toggle, proxy listener configuration, FoxyProxy setup, CA certificate installation and scope rules eliminates most common beginner pitfalls. Remember Community edition lacks automated scanning, all vulnerability testing must be done manually in Repeater. Legal note: scope is not just a Burp setting; it represents your written authorisation to perform security testing on target systems.
