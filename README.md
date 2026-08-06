# Microsoft Security Operations (SOC) Home Lab

## Overview

This repository documents my hands-on Microsoft Security Operations Center (SOC) home lab, where I built and operated a Microsoft security environment to gain practical experience in security monitoring, threat detection, incident investigation, and threat hunting.

The lab focuses on the complete SOC analyst workflow using Microsoft security technologies, including Microsoft Sentinel, Microsoft Entra ID, Microsoft Defender XDR, Kusto Query Language (KQL), and the MITRE ATT&CK framework.

Throughout this project, I configured security services, analyzed authentication events, created detection rules, investigated incidents, performed threat hunting, and documented investigation findings following industry best practices.

> **Note:** This lab was built using a personal Microsoft Azure environment. Some Microsoft Defender for Endpoint features require enterprise licensing and were therefore outside the scope of this lab.

---

# Objectives

The primary objectives of this home lab were to:

* Build a practical Microsoft SOC environment.
* Learn Microsoft Sentinel deployment and configuration.
* Connect Microsoft Entra ID log sources.
* Perform log analysis using Kusto Query Language (KQL).
* Create Analytics Rules for threat detection.
* Investigate alerts and incidents.
* Use Microsoft Defender XDR for incident investigation.
* Perform Advanced Hunting.
* Understand and apply the MITRE ATT&CK framework.
* Document investigations as a SOC analyst.

---

# Project Screenshots

## Microsoft Sentinel Deployment

<img width="1366" height="768" alt="Sentinel-overview" src="https://github.com/user-attachments/assets/69fc74dc-faf4-48e5-86a2-f7797ead79bd" />


## Analytics Rule and Detection Engineering

<img width="1366" height="768" alt="Analytics Rule" src="https://github.com/user-attachments/assets/ee89f027-90a9-4053-b238-9d042daa1453" />


## Incident Investigation

<img width="1366" height="768" alt="Incident Investigation" src="https://github.com/user-attachments/assets/07897245-c7b6-42ec-96ae-f6bc7fd32965" />


## KQL Threat Hunting

<img width="1366" height="768" alt="KQL-Investigation" src="https://github.com/user-attachments/assets/aa89a9df-82bc-4c21-a0e4-a67a2000de2d" />


## Microsoft Defender XDR Investigation

<img width="1366" height="768" alt="Threat Analytics" src="https://github.com/user-attachments/assets/40628aa5-2e2e-452f-a056-4f36ff0aabd6" />



# Lab Architecture

```
Microsoft Entra ID
        │
        ▼
 Sign-in Logs & Audit Logs
        │
        ▼
 Log Analytics Workspace
        │
        ▼
 Microsoft Sentinel
        │
 Analytics Rules
        │
        ▼
 Alerts
        │
        ▼
 Incidents
        │
        ▼
 Microsoft Defender XDR
        │
 Advanced Hunting
        │
        ▼
 Investigation & Analysis
```

---

# Technologies Used

* Microsoft Azure
* Microsoft Sentinel
* Microsoft Entra ID
* Microsoft Defender XDR
* Azure Log Analytics Workspace
* Kusto Query Language (KQL)
* MITRE ATT&CK Framework

---

# Skills Demonstrated

## Microsoft Sentinel

* Microsoft Sentinel deployment
* Log Analytics Workspace configuration
* Data connector configuration
* Analytics Rule creation
* Alert generation
* Incident management
* Threat hunting
* Workbook exploration

---

## Microsoft Entra ID

* Sign-in Log analysis
* Audit Log analysis
* Authentication event investigation
* Identity monitoring

---

## Microsoft Defender XDR

* Incident investigation
* Alert analysis
* Advanced Hunting
* Threat Analytics
* Action Center review

---

## Threat Hunting

* Kusto Query Language (KQL)
* Authentication log analysis
* Failed sign-in investigations
* Suspicious sign-in investigations
* Security event correlation

---

## MITRE ATT&CK

* ATT&CK tactics
* ATT&CK techniques
* Alert mapping
* Investigation workflow
* Threat behavior analysis

---

# Practical Labs Completed

## Microsoft Sentinel

* Azure Resource Group deployment
* Log Analytics Workspace deployment
* Microsoft Sentinel deployment
* Data connector configuration
* Analytics Rule creation
* Incident generation
* Incident investigation
* Threat hunting using KQL

---

## Microsoft Defender XDR

* Incident investigation
* Alert correlation
* Advanced Hunting
* Threat Analytics review
* Security investigation workflow

---

## MITRE ATT&CK

* ATT&CK fundamentals
* Enterprise ATT&CK tactics
* Techniques and investigation mapping
* SOC investigation methodology

---

# Sample Investigation Workflow

```
Authentication Event
        │
        ▼
Analytics Rule Triggered
        │
        ▼
Alert Generated
        │
        ▼
Incident Created
        │
        ▼
Microsoft Defender XDR Investigation
        │
        ▼
Advanced Hunting
        │
        ▼
MITRE ATT&CK Mapping
        │
        ▼
Analyst Conclusion
```

---

# Repository Structure

```
Microsoft-Security-SOC-Home-Lab
│
├── README.md
├── 01-Environment-Setup
├── 02-Microsoft-Entra-ID
├── 03-Microsoft-Sentinel
├── 04-KQL-Threat-Hunting
├── 05-Analytics-Rules
├── 06-Incidents-and-Alerts
├── 07-Microsoft-Defender-XDR
├── 08-MITRE-ATTACK
├── 09-SOC-Case-Studies
└── screenshots
```

---

# Key Learning Outcomes

Through this project, I gained practical experience in:

* Security monitoring
* SIEM deployment
* Log management
* Threat detection
* Threat hunting
* Incident investigation
* Security event correlation
* Identity monitoring
* MITRE ATT&CK mapping
* SOC documentation

---

# Future Enhancements

The following capabilities will be added when an enterprise Microsoft environment becomes available:

* Microsoft Defender for Endpoint
* Endpoint onboarding
* Device inventory
* Live Response
* Automated Investigation and Response (AIR)
* Endpoint Detection and Response (EDR)

Additional planned projects include:

* Wazuh SIEM Home Lab
* Splunk SOC Home Lab
* Advanced Threat Hunting
* Digital Forensics and Incident Response (DFIR)

---

# Disclaimer

This repository is intended for educational and portfolio purposes. All investigations were performed in a controlled lab environment. Any screenshots included in this repository have been reviewed to remove or obscure sensitive information such as email addresses, subscription identifiers, tenant details, and other personally identifiable information.
