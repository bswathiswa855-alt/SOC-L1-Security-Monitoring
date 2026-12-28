# IR-002: Suspicious Network and Credential Activity

## 1. Incident Overview

**Incident ID:** IR-002  
**Incident Date:** 15 September 2026  
**Severity:** High  
**Status:** Investigation completed – suspected compromise  
**Affected User:** anita.s  
**Affected Endpoint:** FIN-LT-014  
**Source IP:** 10.10.20.14

## 2. Executive Summary

During the investigation, suspicious Microsoft 365 account activity and endpoint behaviour were identified for user anita.s.

The investigation revealed an unusual sign-in from an unknown device, creation of a suspicious inbox rule, and OAuth consent granting an application permission to read emails and files.

Endpoint logs also showed Microsoft Word launching hidden, encoded PowerShell. Network monitoring subsequently recorded suspicious outbound communication and a large HTTP POST upload of 11,822,000 bytes to sync-storage.example.

These findings indicate a possible account and endpoint compromise, with potential data exfiltration.

## 3. Investigation Findings

### Finding 1: Suspicious Microsoft 365 Sign-in

- Time: 07:14 UTC
- Source IP: 198.51.100.71
- Country: NL
- Device: Unknown
- Risk: Medium
- Result: Success

An unusual successful sign-in was recorded for anita.s from an unknown device.

### Finding 2: Suspicious Inbox Rule

- Time: 07:18 UTC
- Rule Name: Finance Notifications
- Action: Move to folder
- Destination Folder: RSS Feeds
- Condition: Subject contains Invoice

This rule could hide invoice-related messages from the user's normal inbox view.

### Finding 3: Suspicious OAuth Consent

- Time: 07:21 UTC
- Application: Document Viewer Online
- Permissions: Mail.Read, Files.Read
- Result: Granted

The application received permissions to read email and files. This activity requires verification.

### Finding 4: Suspicious PowerShell Execution

- Time: 07:26–07:28 UTC
- Endpoint: FIN-LT-014
- User: anita.s
- Parent Process: WINWORD.EXE
- Process: powershell.exe

A macro-enabled Word document was opened, followed by creation of a PowerShell script and execution of hidden, encoded PowerShell.

This process chain is suspicious and may indicate malicious document execution.

### Finding 5: Possible Data Exfiltration

- Time: 08:47 UTC
- Destination IP: 203.0.113.88
- Domain: sync-storage.example
- Request: POST /upload
- Bytes Sent: 11,822,000 (approximately 11.3 MiB)
- HTTP Status: 200

The proxy log recorded a large outbound upload. Suricata also generated an alert titled "Large outbound POST / possible data exfiltration".

This is strong evidence of suspicious outbound data transfer, but the contents of the transferred data are unknown.

## 4. Detection Evidence

| Log Source | Observation |
|---|---|
| Microsoft 365 Audit | Unusual sign-in, inbox rule and OAuth consent |
| Sysmon | Word process launching encoded PowerShell |
| Web Proxy | Large outbound POST request |
| Suricata | Credential-theft and possible exfiltration alerts |
| DNS | No matching lookup for the upload domain identified in reviewed results |

## 5. Incident Timeline

| Time (UTC) | Activity |
|---|---|
| 07:14 | Unusual Microsoft 365 sign-in |
| 07:16 | Outlook sign-in from FIN-LT-014 |
| 07:18 | New inbox rule created |
| 07:21 | OAuth permissions granted |
| 07:26 | Word document executed |
| 07:27 | PowerShell script created |
| 07:28 | Hidden encoded PowerShell executed |
| 07:30 | Outbound HTTPS request recorded |
| 07:57 | Suricata credential-theft alert |
| 08:47 | Large outbound upload and Suricata alert |

## 6. Recommended Response Actions

1. Temporarily disable or restrict the affected account after confirming the incident.
2. Reset the user's password and revoke active sessions.
3. Review and remove the suspicious inbox rule if confirmed unauthorized.
4. Revoke the suspicious OAuth application's consent and permissions.
5. Isolate FIN-LT-014 for endpoint investigation.
6. Preserve endpoint, identity, proxy and network logs.
7. Investigate the uploaded data and determine whether sensitive information was exposed.
8. Monitor for further suspicious account and network activity.

## 7. Conclusion

The investigation identified multiple indicators of possible account and endpoint compromise involving anita.s.

The combination of suspicious Microsoft 365 activity, encoded PowerShell execution, network alerts and a large outbound upload makes this a high-priority incident requiring further investigation and containment.

The available evidence supports suspected data exfiltration but does not establish the exact contents of the upload or prove credential theft.

**Lab Disclaimer:** This investigation uses simulated cybersecurity lab data. The IP addresses and domains are laboratory indicators and should not be treated as verified real-world malicious infrastructure.
