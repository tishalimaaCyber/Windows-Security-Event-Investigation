# Windows-Security-Event-Investigation

A cybersecurity case study analyzing Windows Security Event Logs in Splunk to reconstruct a full multi-stage intrusion, from initial brute-force access through to defense evasion.

## Windows Security Log Investigation and Analysis

### Project Overview
This project documents an investigation of Windows Security Event Logs ingested into Splunk. The investigation identifies and reconstructs a complete attacker kill chain — from initial brute-force access through privilege escalation, lateral movement, and anti-forensics — while distinguishing malicious activity from a full day of legitimate employee logon activity.

### Investigation Objectives
The objectives of this investigation were:
- Ingest and structure Windows Security Event Log data in Splunk.
- Identify evidence of brute-force authentication activity.
- Determine whether any brute-force activity resulted in a successful compromise.
- Identify post-compromise attacker behavior, including privilege use and process execution.
- Determine whether the attacker established persistence or escalated privileges.
- Identify any lateral movement to other systems.
- Identify any attempts to evade detection or destroy evidence.
- Reconstruct a complete, chronological attack timeline.

### Investigation Process
The investigation followed these steps:
1. Log ingestion and review of event type distribution (by Event ID).
2. Identification of an anomalous source IP based on failed logon volume.
3. Verification of the targeted account and host.
4. Confirmation of a successful compromise following the brute-force attempt.
5. Investigation of post-compromise privilege use and process execution.
6. Identification of persistence and privilege escalation activity.
7. Identification of lateral movement to a second host.
8. Identification of anti-forensic activity (log clearing).
9. Reconstruction of the full attack timeline and documentation of findings.

### Key Findings
- A single external source IP, **185.220.101.47**, generated 201 of 291 logon-related events, the vast majority of the dataset's failed logons, against a single service account.
- The brute-force attempt against **svc-backup** on **SRV-FILE02** succeeded after approximately 20 minutes and 187 failed attempts.
- Immediately after compromise, the account was granted `SeDebugPrivilege` and `SeBackupPrivilege` — both high-value privileges commonly abused for credential theft.
- An obfuscated PowerShell command was executed using a Base64-encoded "download cradle" pattern (`IEX (New-Object Net.WebClient).DownloadString`), a technique associated with fileless malware execution.
- The attacker created a new local account, **svcupdate01**, and added it to the local Administrators group, establishing persistence and escalated privileges independent of the original compromised account.
- The new account was used to move laterally to a second host, **SRV-DB01**.
- The attacker returned to the original host and cleared the Windows Security audit log, an anti-forensics technique intended to obstruct investigation.

### Technical Analysis

| Time | Stage (MITRE ATT&CK Category) | Event |
|---|---|---|
| 02:14:05 | Initial Access (attempt) | Brute-force begins against svc-backup (187 attempts) |
| 02:34:49 | Initial Access (success) | Successful compromise via RDP on SRV-FILE02 |
| 02:34:52 | Credential Access / Privilege Use | Elevated privileges assigned (SeDebugPrivilege, SeBackupPrivilege) |
| 02:35:33 | Execution | Obfuscated PowerShell download-and-execute command |
| 02:37:08 | Persistence | New account svcupdate01 created |
| 02:37:30 | Privilege Escalation | svcupdate01 added to local Administrators |
| 02:43:44 | Lateral Movement | svcupdate01 logs into SRV-DB01 from SRV-FILE02 |
| 02:47:24 | Defense Evasion | Security audit log cleared on SRV-FILE02 |

**Total attack duration:** 33 minutes, 19 seconds (02:14:05 – 02:47:24)

### Repository Structure


### Skills Demonstrated
- Windows Security Event Log Analysis
- SIEM Log Ingestion (Splunk)
- Attack Chain Reconstruction / Timeline Analysis
- Privilege Escalation & Persistence Detection
- Lateral Movement Detection
- Anti-Forensics / Defense Evasion Detection
- MITRE ATT&CK Mapping
- Cybersecurity Documentation

### Disclaimer
This project was created for educational and defensive cybersecurity purposes, using a synthetic Windows Security Event Log dataset. All IP addresses, account names, and hostnames referenced are fictional and do not identify any real individual, organization, or production system.
