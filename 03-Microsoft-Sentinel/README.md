# Microsoft Sentinel

This section documents the deployment, configuration, and investigation workflow performed using Microsoft Sentinel as the SIEM platform for the SOC home lab.

Microsoft Sentinel was deployed in Microsoft Azure to collect security telemetry, create detections, generate alerts, and investigate security incidents.

---

## Deployment and Configuration

Completed tasks:

- Azure Resource Group creation
- Log Analytics Workspace deployment
- Microsoft Sentinel deployment
- Security data connector configuration
- Microsoft Entra ID log integration

---

## Data Sources

The following Microsoft Entra ID data sources were connected:

- Sign-in Logs
- Audit Logs
- Identity-related security events

These logs were used for monitoring authentication activity and investigating suspicious behavior.

---

## Detection Engineering

Created Microsoft Sentinel Analytics Rules to detect suspicious activity.

Examples:

### Multiple Failed Sign-ins Detection

Purpose:

Detect repeated authentication failures that may indicate:

- Password spraying
- Brute-force attempts
- Credential abuse

---

### Suspicious Sign-in Detection

Purpose:

Identify unusual authentication activity requiring investigation.

---

## Incident Investigation Workflow

The investigation process followed this workflow:

Security Event
|
↓
Analytics Rule
|
↓
Alert Generation
|
↓
Incident Creation
|
↓
Microsoft Defender XDR Investigation
|
↓
Analyst Conclusion


---

## KQL Threat Hunting

Kusto Query Language (KQL) was used to:

- Search authentication logs
- Investigate failed sign-ins
- Identify suspicious activity
- Validate security alerts

---

## Skills Demonstrated

- SIEM deployment
- Log ingestion
- Detection engineering
- Alert investigation
- Incident response
- Threat hunting
- KQL querying
- SOC workflow implementation
