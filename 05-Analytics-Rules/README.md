# Analytics Rules

This section documents the detection rules created in Microsoft Sentinel to identify suspicious security activity.

Analytics Rules are used to automatically analyze security data, detect threats, generate alerts, and create incidents for investigation.

---

# Detection Engineering Process

The detection workflow followed:


---

# Analytics Rule 1: Multiple Failed Sign-ins Detection

## Objective

Detect repeated authentication failures that may indicate credential-based attacks.

## Threat Scenarios

This detection can help identify:

- Password spraying
- Brute-force attempts
- Credential abuse

## Investigation Data

Analyzed:

- User account
- Failed authentication attempts
- Source IP address
- Location
- Authentication failure reason

## MITRE ATT&CK Mapping

Tactic:

Credential Access

Possible Techniques:

- Password Spraying
- Brute Force

---

# Analytics Rule 2: Entra ID Suspicious Sign-in Detection

## Objective

Identify unusual authentication activity requiring security investigation.

## Investigation Areas

Reviewed:

- User identity
- Sign-in status
- Authentication method
- Location information
- Related sign-in events

## MITRE ATT&CK Mapping

Tactic:

Credential Access

Possible Technique:

- Valid Accounts

---

# Detection Engineering Skills Demonstrated

- Creating Sentinel Analytics Rules
- KQL-based detection logic
- Alert generation
- Incident creation
- MITRE ATT&CK mapping
- Security monitoring workflow
