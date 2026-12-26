
# Splunk Detection Queries

This file contains the SPL queries I used during my first SOC investigation.

## 1. Check uploaded security events

```spl
index=soc_lab
| head 10
```

## 2. Search for failed login events

```spl
index=soc_lab "4625"
```

## 3. Count failed login attempts

```spl
index=soc_lab "4625"
| stats count as Failed_Login_Attempts
```

**Result:** 28 failed login events.

## 4. Identify targeted user accounts

```spl
index=soc_lab "4625"
| stats count by user
| sort - count
```

**Finding:** Administrator account.

## 5. Identify source IP addresses

```spl
index=soc_lab "4625"
| search user="Administrator"
| stats count as Failed_Attempts by src_ip
| sort - Failed_Attempts
```

**Results:**
- 10.10.30.3 – 15 attempts
- 10.10.20.21 – 13 attempts

## 6. Investigate successful login events

```spl
index=soc_lab
| search user="administrator" event_type="4624_success"
| table _time user src_ip host event_type
```

**Result:** No matching successful Administrator login events found.

## Learning Outcome

Through this investigation, I learned how to search Windows security events, count failed login attempts, identify source IP addresses and investigate suspicious authentication activity using Splunk.
