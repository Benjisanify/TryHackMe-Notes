# TryHackMe: JavaScript Essentials
> Room URL: https://tryhackme.com/room/javascriptessentials
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Web‑Security‑JavaScript‑XSS‑Client‑Side‑Bypass‑Minified‑JS

## Room Goal
Learn core JavaScript fundamentals from a security perspective. Study client‑side JS execution, embedding JS inside HTML, abuse of dialogue functions (`alert` / `prompt` / `confirm`), bypassing client‑side control‑flow checks (if‑statements), analysing minified/obfuscated JavaScript source code, and secure‑coding best practices. Deployable lab VM with hands‑on browser‑based challenges. Great preparation for XSS and client‑side web‑attack exercises.

## Prerequisites
- Completed **Web Application Basics** room
- Basic HTML understanding
- Lab: AttackBox / your browser + deployable target VM (`MACHINE_IP`). Interact with lab application in web browser.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: JavaScript is the dominant client‑side browser language adding interactivity to web‑pages. Attackers abuse JavaScript for client‑side attacks such as Cross‑Site Scripting(XSS). This room mixes JS programming fundamentals with security‑focused challenges.
- Learning Objectives:
  - Understand core JavaScript essential concepts
  - How JavaScript is integrated / executed inside HTML documents
  - Abuse dialogue functions (`alert()`, `prompt()`, `confirm()`)
  - Bypass client‑side control‑flow (`if` condition checks)
  - Read and work with minified JavaScript source‑code
  - Learn JavaScript secure‑coding best‑practices
- Deploy lab VM; open `http://MACHINE_IP` in browser. Mark task finished.

### Task 2 — Essential Concepts
Fundamental JavaScript building‑blocks:
1. **Variables**: Store data values. Keywords: `let`, `const`, `var`.
    - `let`: Reassignable variable
    - `const`: Constant, value cannot be changed
    - `var`: Older function‑scoped declaration (avoid in modern JS)
2. **Data Types**:
    - Primitive: `string`, `number`, `boolean(true/false)`, `null`, `undefined`
    - Complex: `object`, `array`
3. **Operators**:
    - Arithmetic: `+ - * / %`
    - Comparison: `==` loose equality, `===` strict equality (**prefer triple equals**, compares value AND type)
    - Logical: `&&` AND, `||` OR, `!` NOT
4. **Control‑Flow**:
    - `if / else if / else` conditional branches
    - Loops: `for`, `while`
5. **Functions**: Reusable blocks of code, accept parameters and can return values with `return`.
```javascript
function greet(name) {
    return "Hello " + name;
}
```

> Security note: Client‑side JavaScript **runs fully on victim’s browser**. All client‑side validation can be modified / bypassed by attacker. Never trust client‑side checks; always re‑validate input on backend server‑side.
- Answer JS concept knowledge‑check; mark task done.

### Task 3 — JavaScript Overview
Two primary execution environments for JavaScript:
1. **Client‑Side (Browser)**: Code runs inside end‑user web browser; can manipulate DOM, pop‑up dialogues, interact with page content. This is focus of this room.
2. **Server‑Side (Node.js)**: JavaScript executed on backend server.

Browser built‑in objects:
- `window`: Top‑level browser global object
- `document`: Represents the HTML DOM tree of the current page; used to read / modify page HTML content.

Common built‑in dialogue functions (pop‑ups):
- `alert("message")`: Simple message pop‑up
- `prompt("Question")`: Pop‑up requesting text input from user, returns user input string
- `confirm("Yes or No?")`: Pop‑up with OK/Cancel, returns boolean `true` / `false`

> Lab tip: Browser DevTools (F12) → **Console tab** lets you run arbitrary JavaScript code against the current page! Critical for solving lab challenges.
- Answer overview questions; mark task complete.

### Task 4 — Integrating JavaScript in HTML
Three ways to embed JavaScript into HTML:

1. **Inline JavaScript** directly inside HTML element attribute
```html
<button onclick="alert('Hello')">Click Me</button>
```
> Risk: Inline event handlers are one vector for XSS injection attacks.

2. **Script block inside HTML `<script>` tag**
```html
<script>
let message = "Hello from script tag";
alert(message);
</script>
```

3. **External `.js` file import via src attribute**
```html
<script src="app.js"></script>
```

> Important security note: If user‑controlled data gets placed into these JS contexts without sanitisation → XSS vulnerability.
Lab workflow: Inspect page source / devtools elements tab to locate embedded JS code on lab web app.
- Answer embedding‑related lab‑questions; mark task finished.

### Task 5 — Abusing Dialogue Functions
Lab challenge uses `prompt()` dialogue function to take user input and perform a check.
- Normally you interact with webpage UI pop‑up prompt box.
- Attack approach: Using browser DevTools Console(F12), you can manually invoke the `prompt()` / `confirm()` / `alert()` functions, or directly overwrite their return values to manipulate application logic.

> Challenge pattern example:
```javascript
let userInput = prompt("Enter secret code");
if(userInput === "SuperSecretCode"){
    // show flag
}
```
> You can either call `prompt("")` and enter correct value in devtools console, or directly assign variable to expected secret string to skip pop‑up entirely.

Lab workflow:
1. Open browser F12 DevTools → Console tab.
2. Manipulate dialogue‑function return values / variables to retrieve challenge flag.
- Solve dialogue‑function lab‑challenge, get flag; mark task done.

### Task 6 — Bypassing Control Flow Statements
Many web apps perform **client‑side only validation** using `if` conditional checks.
> Example vulnerable client‑side‑only check:
```javascript
let isAdmin = false;
if(isAdmin === true){
    // display admin secret flag
}
```
This check happens **100% inside your browser**. The server never enforces this condition.

Bypass techniques in browser DevTools Console:
1. Overwrite variable value directly in console: `isAdmin = true;`
2. Re‑run the conditional code block manually in console
3. Modify DOM / JS breakpoints inside debugger tab to alter execution flow.

> Critical security lesson: **Client‑side checks are for user convenience only. Attackers can fully modify JavaScript runtime state in their own browser. All access‑control and input‑validation must be enforced on the backend server.** Client‑side logic can never be trusted for security decisions.

Lab workflow:
1. Open DevTools console.
2. Overwrite boolean control‑flow variable to truthy value.
3. Execute relevant JS code block to reveal second challenge flag.
- Bypass if‑statement check and capture flag; mark task complete.

### Task 7 — Exploring Minified Files
**Minified JavaScript**: Production‑optimised JS, removes whitespace, renames long readable variable/function names into short single‑character names (`a`, `b`, `c`). Purpose: reduce file download size for web‑page performance.

Example human‑readable original:
```javascript
function checkUserAccess(isAdmin){
    if(isAdmin === true){ return "secret_flag_here"; }
}
```
Minified version:
```javascript
function a(b){if(b===!0)return"secret_flag_here"}
```

Working with minified JS in browser DevTools:
1. Open Sources tab in F12 DevTools
2. Locate minified `.js` file
3. Use **Pretty‑print / Format {} button** (curly‑braces icon at bottom of sources panel). This reformats minified one‑liner into human‑readable indented code for analysis.

> Note: Pretty‑print does not restore original meaningful variable names; you still see short `a,b,c` names, but code structure (functions, if‑blocks, strings) becomes readable. Look for hard‑coded strings, flag values inside minified source.

Lab workflow:
1. In browser DevTools Sources tab find minified lab javascript file.
2. Press pretty‑print `{}` to beautify code layout.
3. Read through formatted JS source to locate third challenge flag hard‑coded inside minified script.
- Extract flag from minified JS file; mark task finished.

### Task 8 — Best Practices
JavaScript secure‑coding key takeaways:
1. **Never trust client‑side logic**: All validation / authorisation checks must be enforced on backend server. Browser‑side JS can always be tampered / bypassed by attacker.
2. Sanitise user‑supplied input before inserting into HTML / JS contexts to prevent XSS vulnerabilities.
3. Avoid dangerous unsafe functions like `eval()`, `setTimeout(string)`. These execute input data as JavaScript code, can lead to code injection.
4. Use `const` / `let` instead of legacy `var` for variable declarations. Prefer strict equality `===` over loose `==`.
5. Avoid placing secrets, passwords, API keys inside client‑side JavaScript source! Anyone visiting page can view / download the JS file and read hard‑coded secrets.
> Secrets must live on backend server only, never expose in browser‑downloadable JS.

> Common real‑world mistake: Developers put API‑keys or flags inside client‑side JS thinking users cannot find them. Attackers view page source / devtools sources tab and read them instantly.
- Read best‑practice summary; mark task done.

### Task 9 — Conclusion
Recap of room topics:
- JS core building‑blocks: variables(`let`/`const`), data‑types, operators, functions, if‑else control‑flow.
- Three methods to integrate JS inside HTML: inline on‑event, `<script>` tag blocks, external `.js` source files.
- Browser built‑in dialogue functions `alert()`, `prompt()`, `confirm()`; can be manipulated via DevTools console.
- **Client‑side only checks can always be bypassed in browser DevTools**: overwrite variables, re‑execute code. Security decisions must live on backend server.
- Minified JS files: use DevTools Sources tab pretty‑print `{}` button to format and analyse compressed code. Never store secrets in client‑side JS.
- Secure‑coding best‑practices for JavaScript development.
- Reading‑only conclusion task; mark finished.

## What I Learned
- JavaScript runs in two environments: **client‑side browser JS** (this room focus) and server‑side Node.js. Browser DevTools(F12) Console is powerful playground to execute arbitrary JS against current webpage.
- Variable keywords: prefer `let` (reassignable), `const`(constant); avoid old `var`. Use strict equality comparison `===`.
- Three ways embed JS to HTML: inline event handlers, in‑page `<script>`, external `.js` file. Unsanitised user‑input in these contexts creates XSS risk.
- Pop‑up dialogue functions `alert()`, `prompt()`, `confirm()` can be manually invoked or manipulated from browser console to alter application flow.
- **Critical security lesson**: Any validation or access‑control done purely in client‑side JavaScript can be fully bypassed by attacker modifying runtime state in their browser. Security checks must always be re‑enforced on backend server.
- Minified JS shrinks file‑size by removing whitespace and renaming variables to short single‑character names. DevTools **pretty‑print `{}`** reformats minified code for analysis. Secrets must never be hard‑coded in client‑side JS as source is fully downloadable by visitors.
- Avoid dangerous functions like `eval()` which execute input as JS code and can lead to code injection vulnerabilities.

## Challenges & Observations
> - Even if webpage UI hides buttons or inputs, underlying JavaScript code is fully visible and modifiable via F12 DevTools.
> - Pretty‑print only fixes indentation of minified JS; it cannot restore original meaningful variable names.
> - Many beginners make mistake storing secrets in client‑side JS — anyone can view the source and extract them.
> - `==` loose equality does implicit type conversion; always use `===` strict equality for comparisons to avoid unexpected bugs and security edge‑cases.

## Useful Notes
> JavaScript Essentials Cheat‑Sheet
```javascript
// Variables
let myVar = 123;
const constantVal = "cannot‑change‑me";

// Comparison — prefer strict ===
if(myVar === 123) {}

// Browser dialogue functions
alert("Message");
let input = prompt("Enter value");
let ok = confirm("Proceed?");
```
- Browser DevTools shortcut: **F12**
  - Console tab: run arbitrary JS code
  - Sources tab → select minified JS file → click `{}` pretty‑print button for formatting minified code

> Important security rule: Client‑side JavaScript is **never trusted for security decisions**. All validation / access‑control must happen server‑side.

## Personal Takeaways
> This room highlights a very common developer pitfall: trusting client‑side checks for security purposes. Everything running inside the end‑user browser can be inspected, modified, bypassed with DevTools. These concepts directly feed into understanding XSS vulnerabilities, where attackers inject malicious JavaScript into victim’s browser context. Always remember that client‑side logic is for usability, backend server enforces real security.
