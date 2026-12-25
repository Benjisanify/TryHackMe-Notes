# TryHackMe: Splunk: The Basics
> Room URL: https://tryhackme.com/room/splunk101
> Date completed: 2026‑12‑24
> Difficulty: Easy
> Category: Blue Team / SIEM‑Splunk‑Fundamentals / SAL1 Prep

## Room Goal
Learn core Splunk SIEM fundamentals for SOC analysts. Understand Splunk’s three primary components, navigate the Splunk web UI, work with Splunk Apps/Add‑ons, practice log‑data upload/ingestion into Splunk index. Uses a live Splunk virtual‑machine lab; you access Splunk’s web‑UI on port 8000 of the deployed VM.

## Prerequisites
- Completed **Introduction to SIEM** room
- Basic understanding of log sources (host‑centric / network‑centric logs)
- Deploy the attached Splunk VM lab; credentials: `splunkUser` / `SplunkUser#321`
- Access Splunk via `http://<VM‑IP>:8000` in browser; VM may take 5‑10 minutes to fully boot.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Splunk is a widely‑used commercial SIEM platform. It ingests, indexes, searches, correlates machine‑generated logs from endpoints, servers and network devices for SOC threat‑hunting and alert analysis.
- Learning Objectives:
  - Learn the three core Splunk architectural components
  - Navigate the Splunk web‑interface and built‑in applications
  - Understand how log ingestion works inside Splunk
  - Hands‑on lab: upload sample log datasets and perform basic event analysis
- Read overview text, mark task finished.

### Task 2 — Connect with the Lab
Lab setup workflow:
1. Click “Start Machine” to launch the Splunk VM. Allow 5‑10 minutes for full boot. If web UI fails to load, terminate and restart VM.
2. Open browser and navigate to `http://MACHINE_IP:8000`
3. Login using provided credentials:
    - Username: `splunkUser`
    - Password: `SplunkUser#321`
4. Confirm you land on Splunk home dashboard page.
> Note: Do not close the VM while working through remaining tasks.
- Mark task complete.

### Task 3 — Splunk Components
Three major building‑blocks of Splunk architecture:
1. **Forwarder (Universal Forwarder)**
    - Light‑weight agent software installed on monitored endpoints (Windows, Linux, servers).
    - Collects local log data (Windows Event Log, Sysmon, syslog, web‑server logs).
    - Forwards logs over network to the Splunk indexer; minimal resource overhead on host.
2. **Indexer**
    - Receives raw log streams from forwarders / other ingestion sources.
    - Parses, normalizes raw log data into searchable field‑value pairs.
    - Stores processed events inside indexes (data repositories on disk).
    - Responds to search‑queries coming from the Search Head.
3. **Search Head**
    - Web‑UI layer the human analyst interacts with.
    - Hosts the **Search & Reporting** app; accepts SPL (Splunk Processing Language) search queries.
    - Sends search requests to indexer and renders returned events, statistics and visualisations for the analyst.

> Key concept: In this single‑VM lab environment all three components run on the same machine. In large enterprise deployments these run as separate dedicated servers.
- Complete knowledge‑check questions about component roles, mark task done.

### Task 4 — Navigating Splunk
Explore the Splunk web‑UI core sections:
1. **Home Dashboard**: Landing page after login; quick‑launch for installed Apps.
2. **Apps**: Splunk add‑ons / applications extend functionality.
    - Example: **TA‑microsoft‑sysmon**: Sysmon add‑on; parses Sysmon endpoint logs into correctly extracted fields.
    - Apps can be installed via `.tgz` archive upload inside the UI.
3. **Search & Reporting App**: Primary analyst workspace; run SPL searches, inspect raw events, view extracted fields, examine patterns, create reports.
    - `source`: original file/path the log came from
    - `sourcetype`: format‑type classification for incoming logs
    - `index`: which data store the event is stored within (default = `main`)
4. **Settings Menu**: Manage data inputs, indexes, app installation, user permissions.

**Lab steps:**
1. Navigate to Apps page; inspect the pre‑installed TA‑microsoft‑sysmon add‑on.
2. Open Search & Reporting application; examine sample events.
3. Familiarise yourself with source / sourcetype / index metadata fields on log events.
- Answer observation‑based questions, mark task complete.

### Task 5 — Adding Data
Multiple methods for getting log‑data into Splunk:
1. Forwarder ingestion (enterprise production, covered earlier).
2. **Upload file from disk**: for lab / retrospective analysis of saved log archives (`.zip`, `.evtx`, text‑logs). This is the method used in this lab task.

**Lab workflow for data upload:**
1. In Splunk UI go to **Add Data → Upload**.
2. Upload the provided `tutorialdata.zip` dataset present on the VM desktop.
3. Follow upload wizard: review source / sourcetype auto‑detection, submit to ingest data into `main` index.
4. Open Search & Reporting; run search to view newly ingested events.
5. Observe total number of ingested events, inspect sample log entries, review extracted fields and patterns tab.
6. Perform simple keyword search example: search term `failed password` and examine returned results, note associated `sourcetype` value.

> Important terms recap:
> - `source`: physical origin file/path
> - `sourcetype`: tells Splunk what format the log is in for parsing
> - `index`: storage bucket holding all the ingested events
- Answer lab observation‑questions and mark task finished.

### Task 6 — Conclusion
- Recap: Splunk three‑component model: Forwarder (collect), Indexer (parse/store), Search Head (analyst UI/search).
- Apps / Technical Add‑Ons (TA) provide parsing rules for different log‑types (example: Sysmon TA).
- Multiple ingestion pathways; file‑upload is used for lab investigation, Universal Forwarder for live production endpoints.
- Previews follow‑on rooms covering SPL search‑language, dashboards, alert creation and incident investigation in Splunk. Reading‑only task, mark finished.

## What I Learned
- Splunk architecture breakdown: Forwarder collects logs, Indexer parses & stores events, Search‑Head provides analyst web‑UI.
- Apps / Technical Add‑ons (TA) contain parsing rules for specialised log sources such as Sysmon.
- Three critical metadata fields for every Splunk event: `source`, `sourcetype`, `index`.
- File upload is convenient for lab / retrospective analysis; Universal Forwarder agent is production‑standard for live endpoint log collection.
- The Search & Reporting app is the SOC analyst’s primary workspace for querying logs.

## Useful Notes
> Lab VM credentials
> - User: `splunkUser`
> - Password: `SplunkUser#321`

**Quick Splunk terms cheat‑sheet**
- **Forwarder**: agent that gathers logs from endpoints
- **Indexer**: parses and stores log‑events
- **Search Head**: web‑UI for analysts, runs SPL queries
- **TA (Technical Add‑on)**: app containing log parsing rules
- **source**: original log file/path
- **sourcetype**: log‑format classification
- **index**: data‑repository for events
