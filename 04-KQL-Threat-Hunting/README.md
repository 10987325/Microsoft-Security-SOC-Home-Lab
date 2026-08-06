# KQL Threat Hunting

This section documents the use of Kusto Query Language (KQL) for security investigations and threat hunting activities performed in Microsoft Sentinel.

KQL was used to analyze Microsoft Entra ID authentication data, identify suspicious activity, and support SOC investigations.

---

# KQL Fundamentals

Kusto Query Language was used to:

- Search security logs
- Filter events
- Analyze authentication activity
- Identify suspicious patterns
- Support incident investigations

---

# Data Tables Used

## SigninLogs

Used for analyzing:

- User authentication attempts
- Successful sign-ins
- Failed sign-ins
- Location information
- Authentication failures

---

## AuditLogs

Used for investigating:

- Identity changes
- Administrative activities
- User and directory modifications

---

# Threat Hunting Examples

## 1. Failed Sign-in Investigation

Purpose:

Identify repeated authentication failures.

Investigation focus:

- User account
- Failure reason
- Number of attempts
- Source location
- Source IP address

---

## 2. Suspicious Sign-in Investigation

Purpose:

Investigate unusual authentication activity.

Analysis included:

- User identity
- Sign-in status
- Authentication method
- Location
- Risk indicators

- 
---

# Skills Demonstrated

- KQL fundamentals
- Log analysis
- Authentication investigation
- Threat hunting methodology
- Security event correlation
- Microsoft Sentinel investigation

---

# SOC Investigation Workflow Using KQL
