# TryHackMe: Web Application Basics
> Room URL: https://tryhackme.com/room/webapplicationbasics
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Web‑Basics‑URL‑HTTP‑Methods‑Status‑Codes‑Security‑Headers

## Room Goal
Introductory web‑application fundamentals room. Learn front‑end / back‑end components of web apps, URL anatomy, HTTP request/response structure, HTTP methods (GET/POST/PUT/DELETE etc), status‑code classes, common request & response headers, critical HTTP security headers (CSP, HSTS, X‑Content‑Type‑Options, Referrer‑Policy). Includes built‑in browser‑based practical emulator lab to send GET / POST / DELETE API requests and retrieve flags. Builds foundational knowledge required for subsequent web‑security vulnerability rooms.

## Prerequisites
- Basic networking understanding (TCP/IP, ports)
- No prior web‑app security knowledge required
- Lab: Built‑in split‑view static emulator site; **no external VM needed**.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: This room teaches core web‑application building blocks, how browsers and web‑servers communicate over HTTP.
- Learning Objectives:
  - Distinguish web‑app front‑end vs back‑end components
  - Break‑down each part of a URL
  - Understand HTTP request / response message format
  - Know common HTTP methods and their intended use
  - Interpret HTTP status‑code categories and common codes
  - Recognise important HTTP request & response headers
  - Understand defensive **security headers** purpose
  - Complete hands‑on practical emulator sending API requests
- Read intro; mark task finished.

### Task 2 — Web Application Overview
Web application analogy: Web app = planet; browser = astronaut exploring surface.

**Front‑End (browser‑side)**
- **HTML**: Defines page content / structure
- **CSS**: Controls styling, colours, layout
- **JavaScript**: Enables dynamic browser‑side logic and interactivity

**Back‑End (server‑side, invisible to browser)**
- **Database**: Persistent data storage for web‑app
- Web / application server: hosts & serves web‑application content
- **WAF (Web Application Firewall)**: Protective filter, blocks malicious incoming requests (atmosphere analogy shielding planet).

> Key answers:
> - Web server hosts and delivers web‑app content
> - Web browser is client tool used to interact with web‑apps
> - WAF acts as protective traffic‑filtering layer.
- Answer knowledge‑check; mark task done.

### Task 3 — Uniform Resource Locator (URL)
Breakdown of URL components:
1. **Scheme**: Protocol (`http://` / `https://`). **HTTPS provides encrypted TLS communication**.
2. User: optional embedded credentials (bad security practice, rarely used)
3. **Host / Domain**: target website domain name. Threat: **typosquatting** — near‑identical misspelled domains used for phishing.
4. Port: service port number (80 HTTP,443 HTTPS)
5. Path: resource/file location on web‑server
6. **Query String**: starts with `?`; passes input parameters to server (search terms, form data)
7. Fragment: starts with `#`, jumps to section within page, processed client‑side only.

> Important security note: Query‑string and fragment content can be manipulated by attackers, must be sanitised server‑side to prevent injection‑attacks.
- Answer URL‑related lab‑questions; mark task complete.

### Task 4 — HTTP Messages
HTTP messages are data exchanged between **client(browser)** and **web‑server**. Two types:
1. **HTTP Request**: Client → Server (ask for action / resource)
2. **HTTP Response**: Server → Client (answer back to client request)

Common message structure for both request & response:
1. **Start‑Line**: first line of message (request‑line / status‑line)
2. **Headers**: key‑value metadata pairs
3. **Empty line**: mandatory separator between headers and message‑body
4. **Body**: actual payload‑data (form‑input, HTML, JSON etc)

> Empty line separates headers from body content.
- Answer message‑structure questions; mark task finished.

### Task 5 — HTTP Request: Request Line and Methods
**Request‑Line format**: `METHOD /path HTTP/Version`

#### Common HTTP Methods
| Method | Purpose |
|---|---|
| `GET` | Retrieve resources, no modification; avoid putting secrets in URL query |
| `POST` | Submit data to server for create / update actions |
| `PUT` | Fully replace target resource |
| `DELETE` | Remove target resource |
| `PATCH` | Partial update of resource |
| `HEAD` | Get headers only, no response body (like GET without content) |
| `OPTIONS` | Query which HTTP methods the server supports on endpoint |
| `TRACE` | Debug echo; often disabled for security |
| `CONNECT` | Establish tunnel for HTTPS proxy connections |

#### HTTP Versions
- `HTTP/0.9`: Only GET method
- `HTTP/1.0`: Introduced headers
- **`HTTP/1.1`**: Most widely‑used; persistent connections, chunked‑encoding
- `HTTP/2`: Multiplexing, header compression performance improvements
- `HTTP/3`: Uses QUIC transport protocol.

> Path: Specifies resource / endpoint after domain name in URL.
- Answer method / version lab‑questions; mark task done.

### Task 6 — HTTP Request: Headers and Body
**Important Request Headers**:
| Header | Function |
|---|---|
| `Host` | Specify target web‑server domain name (mandatory for HTTP 1.1) |
| `User‑Agent` | Reports client browser / client‑software info |
| `Referer` | Reports previous page user navigated from |
| `Cookie` | Client‑stored session/data sent back to server automatically |
| `Content‑Type` | Declares format of request‑body payload |

**Request‑Body data formats (used with POST/PUT/PATCH)**:
1. `application/x‑www‑form‑urlencoded`: Default HTML form format, `key=value&key2=value2`
2. `multipart/form‑data`: For file uploads (binary data)
3. `application/json`: JSON structured data for modern REST‑APIs
4. `application/xml`: XML formatted payload.

> Request headers carry metadata guiding server processing of request.
- Answer header‑format questions; mark task complete.

### Task 7 — HTTP Response: Status Line and Status Codes
**Status‑Line format**: `HTTP/Version Status‑Code Reason‑Phrase`

Status‑code categories (3‑digit):
- `1xx` Informational: intermediate progress messages
- `2xx` Success: request processed OK (`200 OK`)
- `3xx` Redirection: resource moved (`301 Moved Permanently`)
- `4xx` Client‑side error: bad request, auth missing, resource missing (`404 Not Found`)
- `5xx` **Server‑side error**: fault on web‑server (`500 Internal Server Error`)

> `404 Not Found`: requested resource cannot be located on server.
> `5xx` class codes indicate server‑encountered internal failure fulfilling request.
- Answer status‑code lab‑questions; mark task finished.

### Task 8 — HTTP Response: Headers and Body
Selected important response headers:
1. `Server`: reveals web‑server software version; security‑risk if exposed, should be obfuscated/removed.
2. `Date`: timestamp when response generated
3. `Content‑Type`: tells browser what type of content is being returned
4. `Set‑Cookie`: Server sends cookies to store on client browser. Two critical secure‑flags for cookies:
    - `Secure`: Only transmit cookie over HTTPS encrypted connections.
    - `HttpOnly`: Block JavaScript access to cookie; mitigates XSS cookie‑theft.
5. `Cache‑Control`: control browser caching behaviour
6. `Location`: used in 3xx redirect responses, destination URL.

> Response‑body holds HTML / JSON / image data; user‑supplied content must be sanitised to stop XSS injection‑attacks.
- Answer response‑header questions; mark task done.

### Task 9 — Security Headers
Defensive HTTP response headers that mitigate web‑application attacks such as XSS, click‑jacking, MIME‑sniffing abuse.

1. **Content‑Security‑Policy (CSP)**
    - Mitigate XSS by whitelisting trusted content‑sources.
    - Directives:
      - `default‑src`: Fallback policy for all resource‑types
      - **`script‑src`**: Defines allowed sources for JavaScript scripts
      - `style‑src`: allowed CSS sources

2. **Strict‑Transport‑Security (HSTS)**
    - Force browsers to use HTTPS for site.
    - Directives:
      - `max‑age`: lifetime in seconds
      - **`includeSubDomains`**: apply HSTS policy also for all sub‑domains
      - `preload`: opt‑in for browser HSTS preload list.

3. **X‑Content‑Type‑Options: nosniff**
    - Prevent browser MIME‑type sniffing; browser strictly obeys declared `Content‑Type` header. Mitigates content‑sniffing‑attacks.

4. **Referrer‑Policy**
    - Controls what referrer‑URL information browser sends when navigating away from site. Options: `no‑referrer`, `same‑origin`, `strict‑origin‑when‑cross‑origin`.

> Tool reference: `securityheaders.io` scan websites to audit deployed security‑headers.
- Answer security‑header knowledge‑check; mark task complete.

### Task 10 — Practical Task: Making HTTP Requests
Built‑in split‑view web emulator, no external tools required. Three actions to get flags:
1. Send **`GET`** request to `/api/users` → retrieve flag‑1
2. Send **`POST`** request to `/api/user/2`; change `Bob`’s `country` value from `UK` → `US` → retrieve flag‑2
3. Send **`DELETE`** request to `/api/user/1` → retrieve flag‑3

> Complete all three actions, collect flags from emulator output.
- Submit flags; mark task finished.

### Task 11 — Conclusion
Recap of room topics:
- Front‑end (HTML/CSS/JS) runs browser‑side; back‑end includes web‑server, database, WAF.
- URL components: scheme, host, port, path, query‑string, fragment; typosquatting phishing risk.
- HTTP messages structure: start‑line, headers, empty‑line separator, message‑body.
- HTTP methods: GET / POST / PUT / DELETE / PATCH / HEAD / OPTIONS; HTTP 1.1 dominant version.
- Status‑code five categories: 1xx‑2xx‑3xx‑4xx‑5xx; common codes 200,301,404,500.
- Request headers (`Host`, `User‑Agent`, `Cookie`, `Content‑Type`). Response headers (`Server`, `Set‑Cookie` with `Secure` / `HttpOnly` flags).
- Security‑headers: CSP(`script‑src`), HSTS(`includeSubDomains`), X‑Content‑Type‑Options(`nosniff`), Referrer‑Policy.
- Hands‑on emulator lab performing GET, POST, DELETE against demo REST API.
- Reading‑only conclusion task; mark finished.

## What I Learned
- Web‑app split into **front‑end (browser‑side HTML/CSS/JS)** and **back‑end (server‑side web‑server, database, WAF)**. WAF filters malicious incoming requests.
- URL breakdown: `https://domain:port/path?query#fragment`. HTTPS supplies TLS encryption; typosquatting uses look‑alike domains for phishing.
- HTTP messages have consistent format: start‑line, headers, mandatory empty separator line, body payload.
- HTTP methods have distinct intended purposes: GET for reading data; POST/PUT/PATCH for modifying resources; DELETE for removal; OPTIONS for querying supported methods. `HTTP/1.1` is most widely‑deployed version.
- Three‑digit HTTP status codes fall into five categories: informational(1xx), success(2xx), redirect(3xx), client‑error(4xx), server‑error(5xx).
- Important request headers: `Host` (mandatory HTTP1.1), `User‑Agent`, `Cookie`, `Content‑Type`.
- Cookie secure flags: `Secure`(only over HTTPS), `HttpOnly`(block JS access to defend XSS cookie‑stealing). `Server` header should be removed/obscured to avoid disclosing server software details.
- Critical security‑headers:
  - CSP: `script‑src` whitelist script origins to mitigate XSS.
  - HSTS: `includeSubDomains` extends HTTPS‑enforcement to all sub‑domains.
  - `X‑Content‑Type‑Options: nosniff`: disable browser MIME‑sniffing attacks.
  - Referrer‑Policy controls leak of referring‑page URL information.
- Can manually exercise REST‑API logic: GET(read), POST(create/update), DELETE(remove resource).

## Challenges & Observations
> - Never store secrets in GET‑request query‑strings; these get logged in web‑server logs and browser history.
> - `HttpOnly` cookie flag only mitigates XSS‑based cookie theft; does **not** stop other session‑abuse attacks.
> - CSP is a mitigation layer, not a complete silver‑bullet against XSS; secure input‑sanitisation is still primary defence.
> - `5xx` status codes mean problem is on server‑side, not visitor/client request.

## Useful Notes
> Web Application Basics Cheat‑Sheet

**Cookie security flags**
- `Secure`: Only send cookie across HTTPS encrypted connections
- `HttpOnly`: Prevent JavaScript from reading cookie (XSS mitigation)

**Important Security‑Header key directives**
| Header | Key Directive | Purpose |
|---|---|---|
| CSP | `script‑src` | Whitelist allowed JavaScript source domains |
| HSTS | `includeSubDomains` | Apply HTTPS enforcement for all sub‑domains |
| X‑Content‑Type‑Options | `nosniff` | Disable browser MIME‑type sniffing |

**Common HTTP Methods summary**
| Method | Action |
|---|---|
| `GET` | Retrieve resource (read‑only) |
| `POST` | Submit data for create/update |
| `PUT` | Fully replace target resource |
| `PATCH` | Partial update resource |
| `DELETE` | Delete resource |
| `OPTIONS` | Query supported HTTP methods |

> Status‑code classes
- 1xx: Info | 2xx: Success | 3xx: Redirect | 4xx: Client Error | 5xx: Server Error

> Lab: In‑room split‑view emulator: GET `/api/users`; POST `/api/user/2`; DELETE `/api/user/1`.

## Personal Takeaways
> This room establishes essential baseline web knowledge required for all upcoming web‑vulnerability rooms. Understanding HTTP methods, headers, status‑codes and security‑headers is fundamental both for offensive web‑testing and blue‑team log analysis. Many web attacks abuse misconfigured headers, unsafe cookie‑flags or improper handling of user‑controlled URL query / POST‑body input.
