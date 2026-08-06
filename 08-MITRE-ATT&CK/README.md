# MITRE ATT&CK Framework

This section documents my understanding and application of the MITRE ATT&CK framework during SOC investigations.

MITRE ATT&CK is a globally recognized knowledge base that describes real-world adversary tactics, techniques, and procedures (TTPs).

---

# Purpose of MITRE ATT&CK in SOC Operations

MITRE ATT&CK helps security analysts:

- Understand attacker behavior
- Classify security alerts
- Map detections to adversary techniques
- Improve threat hunting
- Guide incident investigations

---

# ATT&CK Concepts

## Tactics

Tactics describe the attacker's objective or goal.

Examples:

- Initial Access
- Execution
- Persistence
- Privilege Escalation
- Credential Access
- Discovery
- Lateral Movement
- Collection
- Command and Control
- Exfiltration
- Impact

---

## Techniques

Techniques describe how attackers achieve their objectives.

Examples:

- Phishing
- PowerShell
- Password Spraying
- Brute Force
- Valid Accounts
- Data Encrypted for Impact

---

# ATT&CK Mapping Examples

## Multiple Failed Sign-ins

Security Activity:

Repeated authentication failures

ATT&CK Mapping:

**Tactic:**
Credential Access

**Possible Techniques:**

- Password Spraying
- Brute Force

---

## Suspicious Sign-in Investigation

Security Activity:

Unusual authentication behavior

ATT&CK Mapping:

**Tactic:**
Credential Access

**Possible Technique:**

- Valid Accounts

---

## PowerShell Execution

Security Activity:

Suspicious script execution

ATT&CK Mapping:

**Tactic:**
Execution

**Technique:**

- Command and Scripting Interpreter: PowerShell

---

# SOC Investigation Workflow Using ATT&CK



---

# Skills Demonstrated

- MITRE ATT&CK fundamentals
- Tactic identification
- Technique mapping
- Threat behavior analysis
- SOC investigation methodology
