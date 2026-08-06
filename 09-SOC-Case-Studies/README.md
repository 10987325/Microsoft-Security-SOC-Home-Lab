# SOC Case Studies

This section documents security investigations performed during the Microsoft SOC home lab.

The purpose of these case studies is to demonstrate practical incident response methodology, including detection, investigation, analysis, MITRE ATT&CK mapping, and analyst conclusions.

---

# Case Study 1: Entra ID Suspicious Sign-in Investigation

## Overview

A suspicious authentication event was detected through Microsoft Sentinel monitoring of Microsoft Entra ID sign-in activity.

The alert was investigated to determine whether the activity represented legitimate user behavior or possible credential misuse.

---

# Detection

## Alert Name

Entra ID Suspicious Sign-in Detection

## Severity

Medium

## Data Source

Microsoft Entra ID Sign-in Logs

## Detection Platform

Microsoft Sentinel

---

# Investigation Process

## Step 1: Alert Review

Reviewed:

- Alert details
- Trigger conditions
- User identity
- Related entities
- Security context

---

## Step 2: Identity Investigation

Analyzed:

- User sign-in activity
- Authentication results
- Sign-in history
- Related authentication events

---

## Step 3: Log Investigation

Used KQL-based analysis to review:

- Successful sign-ins
- Failed authentication attempts
- Related identity activity

---

# MITRE ATT&CK Mapping

## Tactic

Credential Access

## Possible Techniques

- Valid Accounts
- Password Spraying

---

# Analyst Findings

The alert was generated from controlled lab activity created for security investigation practice.

The investigation demonstrated the process of:

- Reviewing security alerts
- Analyzing identity telemetry
- Validating suspicious activity
- Mapping activity to MITRE ATT&CK
- Documenting investigation results

---

# Investigation Outcome

Status:

Closed after investigation

Reason:

The activity was confirmed as controlled laboratory telemetry used for SOC analyst practice.

---

# Skills Demonstrated

- Alert triage
- Incident investigation
- Identity threat analysis
- KQL investigation
- MITRE ATT&CK mapping
- SOC documentation
