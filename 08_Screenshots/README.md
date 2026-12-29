# SOC Project Screenshots

This folder contains screenshots from my hands-on SOC monitoring project using Splunk Enterprise.

## 1. SOC L1 Security Monitoring Dashboard

This dashboard displays:

- Failed login attempts by source IP.
- Failed login attempts by username.
- Successful login activity by username.
- Overall login activity summary.

**Purpose:** To monitor authentication events and identify unusual login patterns using Splunk dashboards.

## 2. Investigation 1 – Failed Administrator Logins

This investigation focuses on identifying repeated failed login attempts involving the Administrator account.

The screenshots provide supporting evidence of:

- Failed Administrator login attempts.
- Source IP addresses associated with the failed attempts.
- Login failure reasons.
- Suspicious authentication patterns requiring further investigation.

**Related Report:** `IR-001_Failed_Admin_Logins.md`

## 3. Investigation 2 – Suspicious Network and Credential Activity

The following screenshots provide supporting evidence collected during the investigation using Splunk:

1. **IR002_M365_Activity.png** – Suspicious Microsoft 365 sign-in, inbox rule creation and OAuth consent.
2. **IR002_PowerShell_Activity.png** – Suspicious Word and PowerShell process activity.
3. **IR002_Data_Exfiltration.png** – Web proxy upload activity and Suricata alerts indicating possible data exfiltration.

**Related Report:** `IR-002_Suspicious_Network_and_Credential_Activity.md`

## 4. Project Purpose

The purpose of this project is to gain practical experience in:

- Security monitoring using Splunk Enterprise.
- Analysing Windows security and endpoint logs.
- Investigating failed and suspicious login activity.
- Identifying suspicious process execution.
- Analysing network traffic and proxy logs.
- Understanding security alerts and possible data exfiltration.
- Documenting security incidents in an SOC environment.

**Note:** This project uses simulated cybersecurity lab data for educational and practical learning purposes.
