# Splunk Detection Queries

This file contains the SPL queries used during my SOC investigations, including authentication monitoring, suspicious account activity, endpoint investigation and network analysis using Splunk Enterprise.

# Investigation 1 – Failed Administrator Login Attempts

## 1. Check Uploaded Security Events

```spl
index=soc_lab
| head 10
```

**Purpose:** To verify that security events were successfully uploaded into the Splunk index.

## 2. Search for Failed Login Events

```spl
index=soc_lab "4625"
```

**Purpose:** To identify Windows failed login events using Event ID 4625.

## 3. Count Failed Login Attempts

```spl
index=soc_lab "4625"
| stats count as Failed_Login_Attempts
```

**Result:** 28 failed login events.

## 4. Identify Targeted User Accounts

```spl
index=soc_lab "4625"
| stats count by user
| sort - count
```

**Finding:** The Administrator account was identified as the targeted account.

## 5. Identify Source IP Addresses

```spl
index=soc_lab "4625"
| search user="Administrator"
| stats count as Failed_Attempts by src_ip
| sort - Failed_Attempts
```

**Results:**

- 10.10.30.3 – 15 attempts
- 10.10.20.21 – 13 attempts

## 6. Investigate Successful Login Events

```spl
index=soc_lab
| search user="administrator" event_type="4624_success"
| table _time user src_ip host event_type
```

**Result:** No matching successful Administrator login events were found using this query.

## Investigation 1 – Learning Outcome

Through this investigation, I learned how to search Windows security events, count failed login attempts, identify source IP addresses and investigate suspicious authentication activity using Splunk.

---

# Investigation 2 – Suspicious Network and Credential Activity

## 1. Microsoft 365 Suspicious Account Activity

```spl
index=soc_lab "anita.s" "m365_audit"
| spath input=_raw
| search user="anita.s"
| dedup correlation_id
| table timestamp event_type user src_ip app country risk device rule_name action folder condition app_name permissions result
| sort 0 timestamp
```

**Purpose:** To identify suspicious Microsoft 365 sign-ins, inbox rule creation and OAuth application consent for the affected user.

**Key Findings:**

- Unusual sign-in from an unknown device.
- Suspicious inbox rule moving invoice-related messages.
- OAuth consent granting Mail.Read and Files.Read permissions.

## 2. Suspicious PowerShell Execution

```spl
index=soc_lab "anita.s" "sysmon"
| spath input=_raw
| search user="anita.s"
| dedup _raw
| table timestamp event_type host user image parent_image command_line file_path
| sort 0 timestamp
```

**Purpose:** To investigate suspicious process execution, including Microsoft Word launching PowerShell and script creation.

**Key Finding:** Hidden, encoded PowerShell execution was observed after a macro-enabled Word document was opened.

## 3. Suspicious Network and Proxy Activity

```spl
index=soc_lab "anita.s" "web_proxy"
| spath input=_raw
| search user="anita.s"
| dedup _raw
| table timestamp event_type host user src_ip dst_ip url_host uri method status bytes_out bytes_in
| sort 0 timestamp
```

**Purpose:** To identify outbound web requests and unusually large data transfers from the affected endpoint.

**Key Finding:** An outbound POST request to sync-storage.example recorded 11,822,000 bytes sent.

## 4. Suricata Security Alerts

```spl
index=soc_lab "anita.s" "suricata"
| spath input=_raw
| search user="anita.s"
| dedup _raw
| table timestamp event_type host user src_ip dst_ip signature severity
| sort 0 timestamp
```

**Purpose:** To review network security alerts related to possible credential theft and data exfiltration.

**Key Findings:**

- Potential credential theft / suspicious dump artifact.
- Large outbound POST / possible data exfiltration.

## 5. Investigate the Possible Data Upload

```spl
index=soc_lab "sync-storage.example"
| spath input=_raw
| dedup _raw
| table timestamp source event_type host user dst_ip url_host uri bytes_out bytes_in
```

**Purpose:** To examine the recorded outbound upload and identify its destination, request path and volume of data sent.

**Key Finding:** One unique upload event recorded 11,822,000 bytes sent to 203.0.113.88.

## Investigation 2 – Learning Outcome

Through this investigation, I learned how to analyse Microsoft 365 audit logs, identify suspicious account activity, investigate PowerShell execution, review network security alerts and identify possible data exfiltration using Splunk.

---

## Overall Project Learning Outcome

Through these hands-on investigations, I gained practical experience in:

- Searching and analysing security events using Splunk.
- Investigating failed login attempts.
- Identifying suspicious authentication patterns.
- Analysing Microsoft 365 audit logs.
- Investigating suspicious endpoint process activity.
- Reviewing network and proxy logs.
- Understanding Suricata security alerts.
- Documenting security findings and recommended response actions.

**Note:** This project uses simulated cybersecurity lab data for educational and practical learning purposes. Findings represent suspicious activity and do not independently prove a real-world compromise.
