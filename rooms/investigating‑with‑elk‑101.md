# TryHackMe: Investigating with ELK 101 (Elastic Stack: The Basics)
> Room URL: https://tryhackme.com/room/investigatingwithelk101
> Date completed: 2026‑12‑24
> Difficulty: Medium
> Category: Blue Team / SIEM‑Elastic‑Stack‑Kibana‑KQL / SAL1 Prep

## Room Goal
Learn the Elastic Stack (ELK) for SOC log‑analysis workflows. Understand each core component, navigate Kibana Discover interface, master KQL (Kibana Query Language), investigate simulated VPN connection logs for anomalies, build visualisations and assemble custom dashboards. Uses a live ELK VM lab, Kibana web‑UI accessible on port 5601. Not a purpose‑built commercial SIEM out‑of‑the‑box but widely adopted by SOC teams for log search and visualisation.

## Prerequisites
- Completed **Splunk: The Basics** and **Introduction to SIEM**
- Basic understanding of log ingestion, indexes and structured log‑fields
- Deploy lab VM; access Kibana via `http://MACHINE_IP:5601`; VM pre‑loaded with `vpn_connections` index‑pattern dataset for investigation work.

## Tasks Breakdown (step‑by‑step room workflow)

### Task 1 — Introduction
- Room overview: Elastic Stack (ELK) is an open‑source log aggregation platform. Many SOC teams repurpose it for security log analysis, threat‑hunting and anomaly detection, even though it is not a dedicated SIEM product.
- Learning Objectives:
  - Understand each ELK component and SOC‑relevant use‑cases
  - Explore Kibana core features
  - Perform log searching and filtering with KQL
  - Investigate VPN log dataset to spot anomalous activity
  - Build visualisations and compile custom dashboards
- Read overview, mark task finished.

### Task 2 — Elastic Stack Overview
Four primary ELK components and their roles in log pipeline:
1. **Beats**: Light‑weight endpoint agents (Filebeat, Winlogbeat, Packetbeat, Metricbeat). Installed on hosts to collect logs locally and forward to Logstash / Elasticsearch.
2. **Logstash**: Data‑processing pipeline. Three‑stage workflow:
    - `Input`: ingest logs from Beats / files / syslog sources
    - `Filter`: parse, enrich, normalise raw unstructured log‑data
    - `Output`: send processed documents into Elasticsearch
3. **Elasticsearch**: Search‑and‑storage engine; stores logs as JSON‑formatted documents inside indexes; exposes REST‑API for fast querying and correlation work.
4. **Kibana**: Web‑based analyst UI layer. Provides Discover log‑browser, Visualize tooling and Dashboards for SOC investigation work.

> Pipeline flow summary: `Beats → Logstash → Elasticsearch → Kibana (analyst UI)`
- Complete component knowledge‑check questions; mark task complete.

### Task 3 — Lab Connection
Lab startup steps:
1. Click “Start Machine” to boot ELK VM; allow boot‑up time for Kibana services.
2. In browser open `http://MACHINE_IP:5601` to load Kibana web interface.
3. Pre‑loaded lab dataset: `vpn_connections` index‑pattern contains simulated enterprise VPN connection logs used for all subsequent investigation tasks.
> Troubleshooting: If port 5601 unreachable, restart VM and wait for services to initialise.
- Confirm lab access; mark task done.

### Task 4 — Discover Tab
**Discover tab**: Primary analyst workspace for browsing raw ingested log‑documents in Kibana.

Key UI elements:
1. **Index‑pattern selector**: Choose which log dataset to query (`vpn_connections` for this lab).
2. **Time‑range picker**: Set absolute / relative time‑window for logs; critical to scope investigation to correct event timeframe.
3. **Search bar**: Input KQL search queries.
4. **Fields sidebar**: Shows all parsed log‑fields (`Source_ip`, `UserName`, `Source_Country`, `action` etc.); can add/remove displayed columns.
5. **Event table**: Raw log entries matching search & time filters.

**Lab workflow steps:**
1. Select `vpn_connections` index‑pattern.
2. Configure absolute date‑time range for the VPN dataset.
3. Explore log‑fields, filter visible columns.
4. Inspect event counts, examine top‑values for source‑IP, username and source‑country to spot preliminary anomalies.
5. Answer observation‑based questions from the VPN log dataset; mark task finished.

### Task 5 — KQL Overview
**KQL (Kibana Query Language)**: Native query‑syntax for searching Elasticsearch data inside Kibana Discover. Two primary search styles:
1. **Free‑text search**: Enter plain text term; searches *across all fields* for matching value. Supports wildcard `*`.
    > Example: `United*`
2. **Field‑based search**: Explicitly target one specific log‑field with syntax `field_name : value`.
    > Example: `Source_ip : 238.163.231.224`

**Logical operators**: `AND`, `OR`, `NOT` to combine multiple conditions for precise filtering.

**Lab workflow steps:**
1. Inside Discover tab run sample free‑text and field‑targeted KQL queries against `vpn_connections`.
2. Combine operators to filter for specific usernames, IP‑addresses, countries and connection actions (success / failed).
3. Use wildcards to match partial values.
4. Answer dataset‑derived questions using filtered search‑results; mark task complete.

### Task 6 — Creating Visualizations
Kibana Visualize‑Lens tool transforms indexed log‑data into graphical representations for SOC analysis: table, pie‑chart, bar‑chart etc.

**Lab workflow steps:**
1. Navigate to Visualize library or click any field inside Discover and select “Visualize”.
2. Build multiple visualisations using VPN logs:
    - Table: list top source‑IP addresses and associated user‑accounts
    - Pie‑chart: breakdown of VPN connections by source‑country
    - Table identifying users with highest count of failed VPN login attempts
3. Configure metrics, split‑by fields; save each visualisation to the library with descriptive titles.
> Best‑practice: Always save your visualisations so they can be added to dashboards later.
- Complete lab questions based on visualisation outputs; mark task done.

### Task 7 — Creating Dashboards
Dashboards combine multiple saved searches and visualisations onto one single view for at‑a‑glance SOC monitoring.

**Lab workflow steps:**
1. Navigate to Dashboard → `Create new dashboard`.
2. Click `Add from library`. Select all previously saved visualisations from task 6.
3. Resize, arrange panels on dashboard canvas.
4. Save the finished dashboard.
5. Apply global time‑filters that apply across every panel on dashboard.
- Complete task questions, mark task finished.

### Task 8 — Conclusion
- Recap: Elastic Stack components pipeline, Kibana Discover investigation workflow, KQL query syntax, visualisation and dashboard creation.
- Note that ELK requires extra configuration to match feature‑set of full commercial SIEM solutions. Previews follow‑on Elastic‑focused learning paths; reading‑only task.

## What I Learned
- Four‑part ELK pipeline: Beats (collect) → Logstash (parse/normalize) → Elasticsearch (store/index) → Kibana (analyst UI).
- Kibana Discover is where analysts browse raw logs; index‑patterns define which dataset you query; time‑range filtering is mandatory for targeted investigations.
- KQL supports free‑text search and explicit `field : value` field‑level filtering plus logical operators `AND / OR / NOT` and wildcards.
- Visualisations turn large log volumes into interpretable charts/tables; dashboards aggregate multiple visuals for monitoring threat‑hunting.
- Even without dedicated SIEM software, ELK can be used as a log‑analysis platform in SOC teams.

## Useful Notes
> Lab access: `http://MACHINE_IP:5601`
> Lab dataset index‑pattern: `vpn_connections`

**Quick KQL Cheat‑sheet**
- Free‑text: `searchterm`
- Field search: `fieldname : value`
- Wildcard: `fieldname : value*`
- Logic: `field:A AND field:B`, `field:A OR field:B`, `NOT field:C`
