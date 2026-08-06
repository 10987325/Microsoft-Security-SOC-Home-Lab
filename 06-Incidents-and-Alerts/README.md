# Incidents and Alerts

This section documents security alerts and incidents investigated during the Microsoft Sentinel SOC home lab.

The purpose of this phase was to practice the complete incident response workflow followed by SOC analysts.

---

# Incident Investigation Workflow

The investigation process followed:



---

# Case Study 1: Entra ID Suspicious Sign-in Investigation

## Alert Name

Entra ID Suspicious Sign-in Detection

## Severity

Medium

## Source

Microsoft Entra ID authentication logs

---

# Investigation Summary

A suspicious authentication event was detected and investigated using Microsoft Sentinel and Microsoft Defender XDR.

The investigation focused on determining:

- Who performed the sign-in
- Whether the activity was legitimate
- Authentication details
- Related sign-in events
- Potential credential compromise indicators

---

# Investigation Steps

## 1. Alert Review

Reviewed:

- Alert details
- Severity
- Trigger conditions
- Related entities

---

## 2. Identity Investigation

Analyzed:

- User identity
- Sign-in history
- Authentication results
- Related authentication activity

---

## 3. Log Analysis

Used KQL queries to investigate:

- Failed sign-in attempts
- Successful authentication events
- Related user activity

---

# MITRE ATT&CK Mapping

## Tactic

Credential Access

## Possible Techniques

- Valid Accounts
- Password Spraying

---

# Analyst Conclusion

The alert was generated from lab telemetry created for investigation practice.

The activity was analyzed by reviewing identity logs, authentication events, and security context.

The investigation demonstrated the complete SOC workflow:

- Detection
- Investigation
- Analysis
- Documentation

---

# Skills Demonstrated

- Alert triage
- Incident investigation
- Identity investigation
- Log analysis
- Threat hunting
- MITRE ATT&CK mapping
- SOC documentation
