# TryHackMe: Windows Active Directory Basics
> Room URL: https://tryhackme.com/room/winadbasics
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Cyber Security 101 / Active‑Directory‑Fundamentals‑Domain‑Services

## Room Goal
Learn Microsoft Active Directory (AD) core concepts. Understand what Active Directory is, core components, domain controllers, users, groups, organisational units (OU), Group Policy Objects(GPO), trust relationships, and common AD‑relevant security risks. Deployable Windows Server lab VM, accessible via RDP. This knowledge is essential for both red‑team domain compromise and blue‑team enterprise‑SOC incident‑response.

## Prerequisites
- Completed Windows Fundamentals 1‑2‑3
- Understand local Windows users/groups
- Lab VM RDP credentials:
  - Machine IP: `MACHINE_IP`
  - Username: `administrator`
  - Password: `letmein123!`

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Active Directory is Microsoft’s enterprise directory service, used by most Windows‑based corporate networks. AD centralises identity, authentication, resource access management for thousands of domain‑joined computers and users. Attackers heavily target AD as primary objective in enterprise breaches.
- Learning Objectives:
  - Define Active Directory purpose and business use‑case
  - Understand key AD components: Domain Controllers, Users, Groups, OU, GPO, Trusts
  - Differentiate local accounts vs domain accounts
  - Recognise common AD‑associated security risks
  - Navigate AD Users and Computers administrative console on lab VM
- Start lab VM and connect over RDP; mark task finished.

### Task 2 — What is Active Directory?
**Active Directory (AD)** — Directory service database that centrally stores objects for an organisation: users, computers, groups, printers, file‑shares, permissions policies.

Problems solved by AD:
1. Without AD: Every machine maintains separate local user accounts; admins must create accounts manually on every single PC.
2. With AD: Create account **once on domain controller**, user can log‑on to *any domain‑joined computer*. Single‑sign‑on for corporate resources.

Key terminology:
- **Domain**: Administrative security boundary for the organisation e.g `thm‑corp.local`.
- **Domain Controller (DC)**: Windows Server with Active Directory Domain Services (AD‑DS) role installed; hosts the AD database, handles authentication requests for the whole domain. Multiple DCs for redundancy.
- **Objects**: Every entity stored inside AD database (user object, computer object, group object etc). Each object has unique attributes (username, email, department, phone number).

> Local account: exists only on one single machine.
> Domain account: stored on Domain Controller, can authenticate against any domain‑joined device in the domain.
- Answer knowledge‑check questions; mark task done.

### Task 3 — Active Directory Objects
Major AD object types:

1. **User Objects (Domain Users)**
    - Represents human employee or service‑account. Stores login name, password hash, job‑title, department etc attributes.
    - Service accounts: used for applications/services to authenticate to domain resources (not human users).

2. **Computer Objects**
    - Every Windows machine joined to the domain gets a computer object inside AD database. Computers also have their own domain password (automatically rotated).

3. **Groups**
    - Collection of users / computers / other groups used to assign permissions in bulk. Two main scope‑types:
      - **Security Groups**: Used for assigning file/share permissions, access rights (security‑focused).
      - **Distribution Groups**: Purely for email‑distribution lists; **cannot be used for permissions**.
    - Group scopes: Global, Domain‑Local, Universal.

4. **Organisational Units (OU)**
    - Logical containers inside domain. Used to organise objects (users, computers). OUs mimic company‑structure: `Sales`, `HR`, `IT‑Department`.
    - Critical function: **Link Group Policy Objects (GPOs) to OUs**. Objects inside OU inherit applied policies.

Lab workflow:
1. Open `dsa.msc` — **Active Directory Users and Computers** console.
2. Browse domain tree; inspect pre‑built OUs, user‑objects, computer‑objects and groups on lab VM.
3. Inspect object attribute tabs for domain users.
- Answer lab investigative questions about objects, OUs and groups; mark task complete.

### Task 4 — Group Policy Objects (GPO)
**Group Policy Object (GPO)**: Collections of configuration rules deployed to domain users and computers.
- GPO can enforce security settings: password complexity rules, account lockout policies, software installation, log‑configuration, firewall settings, startup/login scripts.
- GPOs are linked at site / domain / OU level. Objects inherit policies from parent containers.
- Example policy: Enforce minimum password length 12 characters for all domain users.

> Security note: Misconfigured or overly permissive GPOs are a well‑known attack vector for privilege escalation and lateral movement inside AD environments. Attackers will enumerate GPO settings during assessment.

Tools: `gpmc.msc` → Group Policy Management Console to view / edit / link GPOs.
- Answer GPO definition questions; mark task finished.

### Task 5 — Active Directory Trusts
AD trust relationships allow different domains / forests to grant authentication access across boundaries.
- Trust enables users from domain A to access resources located in domain B.
- Trust directions: One‑way trust / Two‑way trust.
- Forest: Collection of multiple AD domains that trust each‑other.

Common real‑world use‑case: Merger of two companies with separate AD forests; create cross‑forest trust for resource sharing.

> Blue / Red team note: Trust misconfigurations can be abused for cross‑domain lateral‑movement.
- Answer trust‑concept knowledge‑check; mark task done.

### Task 6 — Common AD Security Concerns
Major AD security risks frequently encountered in enterprise environments:
1. **Weak domain‑user passwords**: Brute‑force / password‑spray attacks against domain accounts.
2. **Over‑privileged accounts**: Too many regular users added to Domain‑Admins high‑privilege group.
3. **Misconfigured GPO**: Permissions on GPO objects allow standard users to modify policy (privilege‑escalation path).
4. **Service‑account abuse**: Service‑accounts with excessive privileges; credentials stored insecurely.
5. **Lack of account lifecycle hygiene**: Leftover disabled employee accounts not removed, stale service‑accounts.
6. **Domain Controller exposure**: Compromise of Domain Controller equals full AD compromise (all domain‑user password‑hashes are stored on DC).

> Critical takeaway: If an attacker gains administrative access to a Domain Controller, the entire Active Directory domain is fully compromised. Attackers target DCs as high‑value prize.
- Answer AD‑security‑knowledge‑check questions; mark task complete.

### Task 7 — Conclusion
- Recap core AD concepts:
  - AD is central Microsoft enterprise directory‑service; Domain Controller (DC) hosts AD‑DS database and handles authentication for domain‑joined devices.
  - Key objects: Domain Users, Computers, Security/Distribution Groups, Organisational Units(OUs).
  - GPO (Group Policy Objects): push security & system‑config to OUs/domain; misconfigurations create attack‑surface.
  - AD Trusts allow cross‑domain / cross‑forest authentication and resource access.
  - Major security risks: weak passwords, over‑privileged groups, bad GPO permissions, stale accounts, Domain‑Controller compromise leads to full domain takeover.
- Reading‑only conclusion task; mark finished.

## What I Learned
- Active Directory centralises identity and resource‑management for Windows enterprise networks, removes need for local‑account management on every workstation.
- **Domain Controller (DC)** runs AD‑DS role and holds the AD database; compromise of DC means full domain breach.
- Local accounts live only on single machine; domain accounts are stored in AD and work across all domain‑joined endpoints.
- Main AD objects: User (human/service), Computer, Groups(Security vs Distribution), OU logical containers for organising objects.
- **GPO (Group Policy Objects)** enforce system‑wide security configurations, password‑rules, scripts; linked to domain/OUs. Misconfigured GPO is common attack‑vector.
- AD Trust relationships permit cross‑domain / cross‑forest authentication; trust misconfigurations enable lateral‑movement.
- Common AD security issues: weak passwords, over‑privileged membership in Domain‑Admins, stale leftover accounts, insecure service‑accounts, improper GPO permissions.
- Primary admin tool: `dsa.msc` (AD Users and Computers), `gpmc.msc` (Group Policy Management Console).

## Challenges & Observations
> - Security groups assign permissions; distribution groups are email‑only and cannot grant access rights.
> - OUs are for logical organisation; GPO inheritance means objects inside OU receive linked policy settings.
> - Domain Controller stores every domain‑user’s password hash; this is why DCs are attackers’ top target in corporate environments.
> - Service accounts are frequently over‑privileged and often have poorly‑managed passwords, making them high‑value targets.

## Useful Notes
> Active Directory Basics Quick‑Reference
| Tool | Purpose |
|---|---|
| `dsa.msc` | Active Directory Users and Computers (manage AD objects) |
| `gpmc.msc` | Group Policy Management Console (view/edit GPOs) |

| Term | Short Summary |
|---|---|
| Domain Controller | Server running AD‑DS; hosts AD database, authenticates domain objects |
| OU | Organisational Unit: logical container for grouping users/computers |
| GPO | Group Policy Object: deploy security/config settings to domain/OUs |
| Security Group | Used for assigning resource permissions |
| Distribution Group | Email‑only distribution list (no permission capability) |
| AD Trust | Enables cross‑domain / cross‑forest authentication |

> Lab VM RDP credentials
- User: `administrator`
- Password: `letmein123!`

## Personal Takeaways
> Active Directory is the backbone for nearly every Windows corporate environment. Both red‑team attackers and blue‑team SOC analysts must understand AD fundamentals. Knowing objects, OUs, GPOs and trust relationships is mandatory for investigating enterprise intrusions, as most large‑scale breaches target AD to move laterally and take over the whole domain.
