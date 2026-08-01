# Indicators of Compromise (IOCs)
## Windows Security Event Investigation

### Network Indicators

| Indicator Type | Observation |
|---|---|
| Source IP (attacker) | 185.220.101.47 |
| Initial target host | SRV-FILE02 |
| Secondary target host (lateral movement) | SRV-DB01 |

### Account Indicators

| Indicator Type | Observation |
|---|---|
| Compromised account | svc-backup (service account) |
| Attacker-created account | svcupdate01 |
| Privileged group modified | Administrators (local) |

### Behavioral Indicators

| Indicator | Observation |
|---|---|
| Brute-force volume | 187 failed logon attempts from a single source IP |
| Brute-force duration | ~20 minutes |
| Logon type (initial compromise) | 10 (RemoteInteractive / RDP) |
| Privileges assigned post-compromise | SeDebugPrivilege, SeBackupPrivilege |
| Suspicious process | powershell.exe with hidden window and Base64-encoded command |
| Decoded PowerShell payload | `IEX (New-Object Net.WebClient).DownloadString` (download cradle pattern) |
| Persistence mechanism | New local account creation (Event ID 4720) |
| Privilege escalation mechanism | Addition to local Administrators group (Event ID 4732) |
| Lateral movement logon type | 3 (Network) |
| Anti-forensics action | Security audit log cleared (Event ID 1102) |

### Event ID Reference
| Event ID | Description | Relevance |
|---|---|---|
| 4625 | Failed logon | Brute-force detection |
| 4624 | Successful logon | Compromise confirmation / lateral movement |
| 4672 | Special privileges assigned | Privilege abuse indicator |
| 4688 | Process created | Malicious execution detection |
| 4720 | User account created | Persistence indicator |
| 4732 | Member added to security group | Privilege escalation indicator |
| 1102 | Audit log cleared | Anti-forensics / defense evasion indicator |

### Summary
The combination of high-volume brute-force activity, immediate post-compromise privilege abuse, obfuscated code execution, persistence account creation, lateral movement, and audit log clearing identifies this as a confirmed, multi-stage intrusion originating from 185.220.101.47.
