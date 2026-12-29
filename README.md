# SOC Level 1 Security Monitoring & Incident Investigation

## About This Project

Hi! Welcome to my SOC Level 1 Security Monitoring project.

I created this project to gain practical experience in cybersecurity and understand how a Security Operations Center (SOC) analyst monitors security events, investigates suspicious activities, and responds to potential security incidents.

My main focus is to develop hands-on skills using SIEM tools, analyzing security logs, identifying suspicious patterns, and documenting investigation findings.

This project is part of my learning journey toward becoming a SOC Analyst.

## Tools and Technologies

- **Splunk Enterprise** – Searching, analyzing, and monitoring security events.
- **Windows Security Logs** – Investigating authentication and login activities.
- **Sysmon Logs** – Analyzing process creation and endpoint activities.
- **Microsoft 365 Audit Logs** – Investigating cloud sign-ins and account activities.
- **Web Proxy Logs** – Reviewing outbound network connections.
- **Suricata Alerts** – Understanding network security alerts.
- **SPL (Search Processing Language)** – Writing queries to investigate security events.

## Project Investigations

### 1. Failed Administrator Login Attempts

**Tool:** Splunk Enterprise

For my first investigation, I analyzed Windows security events, focusing on Event ID 4625, which represents failed login attempts.

**Findings:**

| Investigation Details | Results |
|---|---|
| Affected host | DC-01 |
| Target account | Administrator |
| Total failed attempts | 28 |
| Source IP 1 | 10.10.30.3 |
| Attempts | 15 |
| Source IP 2 | 10.10.20.21 |
| Attempts | 13 |
| Failure reason | bad_password |

I also searched for successful Administrator login events. No matching events were found in that search.

**My observation:** Repeated failed login attempts from two different IP addresses could indicate password-guessing activity. Further investigation would be required to confirm the cause.

### 2. Suspicious Network and Credential Activity

**Tools:** Splunk Enterprise, Sysmon, Microsoft 365 Audit Logs, Web Proxy Logs, and Suricata.

In my second investigation, I analyzed multiple security log sources to understand suspicious account and endpoint activities involving the user `anita.s` and endpoint `FIN-LT-014`.

**Key findings:**

- An unusual Microsoft 365 sign-in from an unknown device was observed.
- A new inbox rule was created to move invoice-related emails.
- An OAuth application was granted Mail.Read and Files.Read permissions.
- PowerShell execution with a hidden window and encoded command was observed after Microsoft Word was opened.
- A large outbound HTTP POST request of 11,822,000 bytes was identified.
- Suricata generated alerts related to suspicious credential activity and possible data exfiltration.

**My observation:** These events may indicate account compromise and possible data exfiltration. However, the available lab evidence alone does not confirm that credentials were stolen or that specific data was successfully exfiltrated.

## Splunk Dashboard

I created a Splunk dashboard to understand and monitor authentication activities.

The dashboard includes:

- Failed Login Attempts by Source IP
- Failed Login Attempts by Username
- Successful Logins by Username
- Login Activity Summary

## Detection Queries

I documented the SPL queries used during my investigations, including searches for:

- Failed login attempts.
- Administrator authentication activity.
- Suspicious Microsoft 365 account activity.
- PowerShell process execution.
- Large outbound network requests.
- Suricata security alerts.

## Project Learning Outcomes

Through this project, I gained practical experience in:

- Searching and analyzing security logs using Splunk.
- Understanding Windows Event ID 4625.
- Investigating failed authentication attempts.
- Identifying suspicious account activities.
- Analyzing endpoint process execution events.
- Reviewing network traffic and security alerts.
- Writing SPL queries for security investigations.
- Creating a monitoring dashboard.
- Preparing incident investigation reports.

## Future Learning Goals

I plan to continue improving my SOC skills by learning:

- Network traffic analysis using Wireshark.
- Endpoint monitoring using Wazuh.
- Threat intelligence using VirusTotal and AlienVault OTX.
- Security alert triage and incident response.

## Disclaimer

This is an educational cybersecurity project based on simulated lab data. The IP addresses, domains, and security events used in the investigations are part of the learning environment and should not be treated as confirmed real-world malicious indicators.

---

**Thank you for visiting my project!**
