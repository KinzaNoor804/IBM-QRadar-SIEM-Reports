# IBM QRadar SIEM — Internship Report Series

**Author:** Kinza Noor

## About this series

This repository contains eight hands-on reports on IBM QRadar Community Edition (CE), written from my own lab work — every report is built from my own console screenshots and verified results, with nothing claimed that the evidence does not show. The practical work began during my information security internship at COMMTEL (August–September 2026), and the report series was completed in November–December 2026. Modules 06 and 07 each contain two clearly labelled parts: **Part A** covers my internship-period rules and offenses (August–September 2026), and **Part B** covers my later Project SENTINEL lab work (November 2026). The two periods are never mixed inside the documents.

## The 8 modules

| Module | Report | What it covers |
|---|---|---|
| 01 | [QRadar Overview & Architecture](Module-01-QRadar-Overview/Module-01-QRadar-Overview.pdf) | QRadar fundamentals: events vs flows, the core components (Event Collector, Event Processor, Custom Rules Engine, DSM, Ariel, Magistrate), EPS/FPM, and deployment models. |
| 02 | [Windows Event Viewer & Security Logs](Module-02-Windows-Event-Viewer-and-Security-Logs/Module-02-Windows-Event-Viewer-and-Security-Logs.pdf) | Windows security logs, important Event IDs (4624, 4625, 4720 and more), logon types, and a failed-login lab exercise. |
| 03 | [QRadar Installation & Configuration](Module-03-QRadar-Installation-and-Configuration/Module-03-QRadar-Installation-and-Configuration.pdf) | Step-by-step installation of QRadar CE in a VMware lab: VM creation, ISO install, static IP and hostname, console login, and license allocation. |
| 04 | [QRadar Log Source Integration (WinCollect)](Module-04-QRadar-Log-Source-Integration/Module-04-QRadar-Log-Source-Integration.pdf) | Installing WinCollect 10 and integrating a Windows log source (`WindowsAuthServer`) so Security, System and Application events reach QRadar. |
| 05 | [QRadar Log Activity & Event Analysis](Module-05-QRadar-Log-Activity-and-Event-Analysis/Module-05-QRadar-Log-Activity-and-Event-Analysis.pdf) | Working in Log Activity: analysing real 4624/4625 events, checking payloads, and measuring the time lag between an event happening and being stored. |
| 06 | [QRadar Detection Rules](Module-06-QRadar-Detection-Rules/Module-06-QRadar-Detection-Rules.pdf) | Eleven custom detection rules in two labelled parts — Part A: internship rules (including a watchlist rule and a 20-events-in-1-minute DNS threshold rule); Part B: Project SENTINEL rules (LLMNR poisoning, password spraying, Kerberoasting, SMB relay, privilege escalation). |
| 07 | [QRadar Offense Investigation](Module-07-QRadar-Offense-Investigation/Module-07-QRadar-Offense-Investigation.pdf) | How an offense is investigated, with seven worked cases from real offenses in my QRadar — Part A (internship) and Part B (Project SENTINEL), each with a finding and a disposition. |
| 08 | [AQL Queries & Advanced Searching](Module-08-AQL-Queries-and-Advanced-Searching/Module-08-AQL-Queries-and-Advanced-Searching.pdf) | Seven AQL queries (nine runs) in Advanced Search: QID vs payload searching, GROUP BY counting, and honest results — including a wrong QID found and fixed, and one event honestly reported as not found. |

Each module folder contains the report in both DOCX (editable) and PDF format.

## Skills demonstrated

- IBM QRadar CE installation and configuration (VMware lab, All-in-One console)
- WinCollect log source integration (Windows Security, System and Application channels)
- Log Activity analysis — event payloads, Event IDs and QIDs, stored-time lag
- Custom detection rules — tests, thresholds, reference sets, building blocks, rule responses
- Offense investigation — magnitude, severity, relevance and credibility; findings and dispositions
- AQL (Ariel Query Language) — Advanced Search, QID and payload searches, GROUP BY aggregation

## How to read these reports

Every report follows the same structure: **what it means → how I performed it → steps → screenshot proof → result**. Where something did not work — a rule that never fired, a wrong QID, a search with no results — the report says so plainly and explains what the evidence showed instead.
