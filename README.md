# LINUX-FORENSICS-INVESTIGATION-REPORT

Completed as part of Day 65 of the 90-day security challenge with MyFirstHack.

## Overview
This repository contains the professional forensic investigation report for a simulated system compromise conducted in a WSL Linux environment. The project demonstrates practical incident response workflows, moving from live system triage to historical log analysis and intrusion reconstruction.

## Investigation Scope & Methodology
The investigation followed a systematic, six-pillar incident response framework to uncover how the system was compromised and how the attacker maintained persistence:

* **Live System Sweep:** Evaluated running processes and active network connections to identify anomalous activity.
* **Log Analysis:** Examined system and authentication logs to trace historical command execution and access attempts.
* **Persistence Checks:** Audited local user accounts and scheduled tasks (cron jobs) for unauthorized modifications.
* **File Examination:** Inspected suspicious files statically without executing them to analyze potential payloads.
* **Timeline Reconstruction:** Corrupted artifacts and logs were mapped chronologically to form a clear narrative of the intrusion.

## Repository Contents
* **[LINUX FORENSICS INVESTIGATION.pdf](./LINUX%20FORENSICS%20INVESTIGATION.pdf):** The full, detailed forensic report documenting the findings, evidence, and remediation steps.

## Investigator
* **Pratyaksha Mishra**
