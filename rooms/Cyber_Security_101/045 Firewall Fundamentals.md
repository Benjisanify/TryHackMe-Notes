# TryHackMe: Firewall Fundamentals

> 
> Room URL: [https://tryhackme.com/room/firewallfundamentals](https://tryhackme.com/room/firewallfundamentals)
> Date completed: N/A (In‑Progress / Not Completed)
> Difficulty: Easy
> Category: Cyber Security 101 / Network‑Security‑Firewall‑Stateful‑Stateless‑Windows‑Defender‑iptables‑ufw‑Netfilter
> Note: This is a **Premium‑only TryHackMe room**.

## Room Goal

Learn firewall core concepts, firewall categories, rule‑set components. Hands‑on practice with two mainstream host‑based firewalls: **Windows Defender Firewall** (deployable Windows VM lab) and **Linux Netfilter subsystem (iptables / ufw / nftables)**. Understand inbound/outbound rules, default policies, profile‑based network security. Essential prerequisite for network‑security and blue‑team learning path.

## Prerequisites

- Basic TCP/IP networking knowledge
- Lab: Deployable Windows VM for Windows Defender Firewall hands‑on exercises; Linux concepts apply to AttackBox.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — What Is the Purpose of a Firewall

- Room overview: Firewall acts as network security gate‑keeper, inspects **inbound and outbound network traffic**, permits or blocks traffic following administrator‑defined rules. Host‑based firewalls run locally on single machine; network firewalls run at network perimeter.
- Learning Objectives:
  - Understand firewall purpose & different firewall types
  - Break‑down firewall rule components and rule actions
  - Practise Windows Defender Firewall rule configuration on lab VM
  - Understand Linux Netfilter framework, `iptables` / `ufw` / `nftables`

> 
> Question answer: **Firewall** (solution for “Which security solution inspects incoming and outgoing traffic?”)

- Read intro content; mark task ready.

### Task 2 — Types of Firewalls

Main firewall classifications:

1. **Stateless Firewall**
   - Operates at OSI L3/L4 (Network / Transport layer).
   - Evaluates each packet individually; **does not track connection session state**.
   - Fast, low resource overhead; cannot understand full conversation context.
2. **Stateful Firewall**
   - Also L3/L4, maintains connection‑state table; tracks full TCP/UDP session conversations.
   - Smarter logic, distinguishes new connection requests vs reply‑traffic for existing sessions; consumes more system resources.
3. **Next‑Generation Firewall (NGFW)**
   - Adds deep packet inspection, heuristic analysis, application‑awareness beyond simple port‑IP filtering.
4. **Proxy Firewall (Application‑level firewall)**
   - Inspects traffic at application layer; acts as intermediary proxy for connections.

Two deployment models:

- **Host‑based firewall**: Installed on individual endpoint (Windows Defender Firewall, Linux iptables/ufw).
- **Network‑based firewall**: Hardware/appliance at network perimeter, protects entire LAN.

> Knowledge‑check answers:
> - Maintains connection state: **Stateful Firewall**
> - Heuristic/traffic deep‑inspection: **Next‑Generation Firewall**
> - Inspect application‑level traffic: **Proxy Firewall**

- Review firewall types; answer knowledge‑check questions.

### Task 3 — Rules in Firewalls

Each firewall rule consists of these components:

1. **Source Address**: Origin IP/network of traffic
2. **Destination Address**: Target receiving IP/network
3. **Port**: Target source/destination port number
4. **Protocol**: TCP / UDP / ICMP etc
5. **Action**: What to do on match
   - `Allow`: permit traffic
   - `Deny`: block / drop traffic
   - `Forward`: redirect traffic to different destination
6. **Direction**: `Inbound` (traffic coming into host) / `Outbound` (traffic leaving host)

**Default Policy**: Fallback behaviour applied when no explicit rule matches the packet (common hardening baseline: `default deny incoming`).

> 
> Knowledge‑check answers:
> - Action to permit traffic: **allow**
> - Direction for traffic leaving network: **outbound**

- Study rule components & default‑policy concept; complete questions.

### Task 4 — Windows Defender Firewall

Lab: Deploy Windows VM to explore Windows Defender Firewall.
Three network **profiles** (each has independent firewall settings):

1. **Domain**: For corporate domain‑joined machines
2. **Private**: Trusted local networks (home LAN)
3. **Public**: Untrusted networks (airport / café Wi‑Fi; most restrictive settings by default)

Access advanced rule editor: Run `wf.msc`. Two rule categories:

- **Inbound Rules**: Traffic coming into Windows host
- **Outbound Rules**: Traffic originating from local machine going out.

Lab scenario pre‑existing rules on VM:

1. Rule named `Core Op`: blocks all incoming SSH port 22 traffic.
2. Rule named `Infra team`: allows SSH inbound traffic only from source IP `192.168.13.7`.

Lab workflow:

1. Connect to lab Windows VM, open `wf.msc` advanced firewall console.
2. Inspect existing inbound / outbound rules, examine rule properties (profile, source‑IP, port, action).
3. Answer lab questions about pre‑configured rules.

> 
> Lab question answers:
> 1. Block SSH incoming rule name: `Core Op`
> 2. Allow SSH rule name: `Infra team`
> 3. Allowed source‑IP for Infra‑team rule: `192.168.13.7`

- Complete Windows firewall lab; mark task ready.

### Task 5 — Linux iptables Firewall

**Netfilter**: Linux kernel‑level framework that provides packet filtering, NAT, connection‑tracking functionality. User‑space utilities built on top of Netfilter:

1. `iptables`: Legacy classic command‑line firewall utility.
2. `nftables`: Successor / replacement for iptables.
3. `ufw (Uncomplicated Firewall)`: Simplified friendly frontend wrapper for Netfilter (Ubuntu default).

Common `ufw` reference commands:

```
sudo ufw status                 # Show firewall status & active rules
sudo ufw enable                 # Turn firewall on
sudo ufw default deny incoming  # Set default‑policy block all inbound
sudo ufw deny 22/tcp            # Deny incoming TCP port22
sudo ufw status numbered        # Show numbered rule list
sudo ufw delete 2              # Delete rule number 2
```
> 
> Knowledge‑check answers:
> 1. iptables successor: **nftables**
> 2. Set default deny all outgoing (without sudo): `ufw default deny outgoing`

- Review Linux Netfilter / iptables / ufw concepts; complete questions.

## What I Learned

- Firewall is network gate‑keeper inspecting inbound and outbound traffic, allows/blocks packets following administrator‑defined rules. Two deployment forms: host‑based (per‑machine) and network‑based (perimeter appliance).
- Firewall types:
  - Stateless: per‑packet evaluation, no session tracking, fast (L3/L4).
  - Stateful: track full TCP/UDP connection state table, context‑aware filtering.
  - NGFW next‑gen: deep‑packet‑inspection, heuristic, application‑awareness.
  - Proxy firewall: application‑layer proxy intermediary.
- Firewall rule building‑blocks: source‑IP, destination‑IP, port, protocol, action(allow/deny/forward), direction(inbound/outbound). **Default policy = fallback action for unmatched traffic**.
- Windows Defender Firewall: three independent network profiles(Domain/Private/Public). `wf.msc` opens advanced rule console, separate inbound/outbound rule sets.
- Linux: **Netfilter kernel subsystem** underpins host‑firewall; `iptables` legacy, `nftables` modern successor; `ufw` simple user‑friendly frontend. Hands‑on ufw command‑line syntax for enabling firewall, setting default‑policies, adding/deleting port rules.

## Challenges & Observations
> - `default‑deny incoming` is security best‑practice baseline; explicitly allow only required services instead of blocking individual threats.
> - Windows Public profile is most restrictive; used for untrusted open Wi‑Fi networks like airport hotspot.
> - `ufw` is only a frontend wrapper; real filtering work happens inside Linux kernel Netfilter.
> - Stateful firewalls consume more memory because they maintain connection state tables for every active session.
> - Room is premium‑only; Windows lab VM is required for Task 4 exercises.

## Useful Notes

> 
> Firewall Fundamentals Cheat‑Sheet

**Firewall rule components**

- Source Address | Destination Address | Port | Protocol | Action(allow/deny/forward) | Direction(inbound/outbound)

**Windows Defender Firewall**

- Advanced console launch: `wf.msc`
- Profiles: `Domain` / `Private` / `Public`

**Linux ufw quick commands**

```
sudo ufw status
sudo ufw enable
sudo ufw default deny incoming
sudo ufw deny 22/tcp
sudo ufw status numbered
sudo ufw delete <rule‑num>
```

> 
> Key terms
> 
> 
> - Netfilter: Linux kernel firewall framework
> - iptables: legacy userspace tool
> - nftables: iptables successor
> - ufw: simplified frontend for Netfilter

> 
> Lab notes: Task 4 uses deployable Windows VM. Room is TryHackMe Premium‑only.

## Personal Takeaways
> Firewalls are fundamental network security control. Understanding difference between stateless vs stateful filtering, inbound/outbound direction and default‑policy logic is essential for both offensive and defensive work. Windows profiles and Linux Netfilter/ufw show real‑world host‑firewall implementations; default‑deny is classic secure baseline principle: block everything by‑default and only explicitly permit necessary traffic.
