# Recommendations
## Windows Security Event Investigation

Based on the findings of this investigation, the following response and mitigation steps are recommended:

### Immediate Response
1. **Isolate affected hosts.** Disconnect SRV-FILE02 and SRV-DB01 from the network pending full forensic review, given confirmed compromise and lateral movement.
2. **Disable compromised and attacker-created accounts.** Immediately disable svc-backup and svcupdate01, and reset credentials for any accounts with shared or similar privileges.
3. **Remove unauthorized group membership.** Remove svcupdate01 from the local Administrators group before disabling, and audit all other members of privileged groups on both hosts.
4. **Block the source IP.** Block 185.220.101.47 at the network perimeter and review other logs (firewall, VPN, proxy) for related activity from this address.

### Investigation & Recovery
5. **Perform full forensic review of both hosts.** Since the audit log was cleared, rely on alternate evidence sources (EDR telemetry, network logs, backups of the event log if centrally forwarded) to fill any gaps in visibility.
6. **Identify what the PowerShell download cradle retrieved.** Attempt to recover the remote payload URL and downloaded content through network logs or endpoint telemetry, to determine what additional tooling may have been introduced.
7. **Check for further lateral movement.** Review authentication logs across the broader environment for any other logons using svc-backup or svcupdate01 credentials beyond SRV-DB01.
8. **Review SRV-DB01 for data access or exfiltration.** Given the pivot to a database server, assess whether any data was accessed, copied, or exfiltrated.

### Preventive Controls
9. **Enforce account lockout policies.** Configure automatic lockout after a defined number of failed logon attempts to prevent sustained brute-force activity.
10. **Restrict RDP exposure.** Limit RDP access to a VPN or bastion host, and disable direct RDP exposure to external networks where possible.
11. **Harden service accounts.** Enforce strong, regularly rotated passwords for service accounts, and apply the principle of least privilege rather than broad backup/debug privileges where not strictly required.
12. **Forward logs to a centralized, tamper-resistant log store.** Configure Windows Event Forwarding (or equivalent) to send Security logs to a central SIEM in near real-time, so that local log clearing does not remove the organization's visibility into the incident.
13. **Alert on high-risk event combinations.** Build detection rules for the specific sequence observed here: high-volume 4625 events followed by a 4624 success, followed shortly by 4672, 4720, or 4732 — this sequence is a strong, specific indicator of active compromise.
14. **Alert on audit log clearing.** Treat Event ID 1102 as a high-priority alert requiring immediate investigation, as legitimate administrative log clearing is rare and should be pre-authorized and documented.
