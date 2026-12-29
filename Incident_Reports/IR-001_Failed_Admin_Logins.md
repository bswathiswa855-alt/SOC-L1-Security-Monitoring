# Incident Report – IR-001

## Repeated Failed Administrator Login Attempts

**Investigation Tool:** Splunk Enterprise  
**Affected Host:** DC-01  
**Target Account:** Administrator  
**Event ID:** 4625  
**Investigation Status:** Completed initial analysis

### 1. Incident Summary

During my investigation of Windows Security Logs in Splunk, I identified 28 failed login attempts targeting the Administrator account.

The events showed repeated incorrect-password attempts originating from two different IP addresses.

### 2. Investigation Findings

| Source IP | Failed Attempts |
|---|---:|
| 10.10.30.3 | 15 |
| 10.10.20.21 | 13 |
| **Total** | **28** |

**Failure reason:** bad_password

### 3. Investigation Process

- Searched Windows Security Logs in Splunk.
- Identified Event ID 4625.
- Filtered events for the Administrator account.
- Identified the source IP addresses.
- Counted failed login attempts from each IP.
- Checked for successful Administrator login events (4624_success).

### 4. Observation

Both IP addresses generated repeated failed login attempts against the Administrator account.

No matching successful Administrator login events were found in my search.

### 5. Analyst Assessment

This activity is suspicious and may indicate password-guessing attempts.

However, the available evidence is insufficient to confirm a brute-force attack or account compromise.

### 6. Recommended Actions

- Investigate the source IP addresses.
- Verify whether the login attempts were authorized.
- Review authentication activity involving other accounts.
- Escalate the findings to a senior SOC analyst if required.

### 7. Learning Outcome

This investigation helped me understand Windows authentication events, Splunk SPL queries, source IP analysis and basic SOC incident documentation.

**Status:** Initial investigation completed; further validation required.

**Environment:** Educational cybersecurity lab.
