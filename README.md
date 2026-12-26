# SOC Level 1 Security Monitoring & Incident Investigation

## About This Project

Hi! 👋 Welcome to my SOC Level 1 Security Monitoring project.

I created this project to gain practical experience in cybersecurity and understand how a Security Operations Center (SOC) analyst monitors security events, investigates suspicious activities and handles potential security incidents.

Instead of focusing only on theory, I wanted to get hands-on experience with security logs, SIEM tools and incident investigation.

Throughout this project, I will be exploring different security scenarios and documenting my findings step by step.

## Tools I'm Working With

- **Splunk Enterprise** – To search, analyze and monitor security logs.
- **Windows Security Logs** – To investigate login activities and authentication events.
- **Wireshark** – To analyze network traffic.
- **Wazuh** – To monitor security events and identify suspicious activities.
- **Kali Linux** – To practice cybersecurity techniques in a lab environment.
- **VirusTotal & AlienVault OTX** – To research suspicious IP addresses and indicators of compromise.

## What I've Worked On So Far

### 1. Failed Login Investigation Using Splunk

For my first investigation, I worked with Windows security event logs in Splunk.

I focused on Event ID 4625, which represents failed login attempts.

During the investigation, I identified:

| Investigation Details | Findings |
|---|---|
| Affected host | DC-01 |
| Target account | Administrator |
| Total failed attempts | 28 |
| Source IP 1 | 10.10.30.3 |
| Attempts | 15 |
| Source IP 2 | 10.10.20.21 |
| Attempts | 13 |
| Failure reason | bad_password |

I also checked for successful Administrator login events (4624_success). No matching events were found in my search.

**My observation:** Repeated failed login attempts from two different IP addresses could indicate password-guessing activity. Further investigation would be needed to confirm the cause.

## What I Plan to Learn Next

- Creating security monitoring dashboards in Splunk.
- Investigating suspicious login activities.
- Understanding different Windows security event IDs.
- Analyzing network traffic using Wireshark.
- Monitoring security alerts with Wazuh.
- Learning how to investigate IP addresses using threat intelligence platforms.
- Preparing incident reports based on investigation findings.

## My Learning Goal

My goal is to develop practical skills required for an entry-level SOC Analyst role.

I'm using this repository to document my learning journey, practical exercises, investigation queries, screenshots and the lessons I learn along the way.

I'll continue updating this project as I complete more hands-on investigations.

---

**Note:** This is an educational project based on lab data. All investigations are performed in a controlled learning environment.
