# 🔍 SOC Workbooks and Lookups

## 📖 Overview

Completed the **SOC Workbooks and Lookups** room on TryHackMe, where I learned how SOC analysts use identity inventories, asset inventories, network diagrams, and SOC workbooks to investigate security alerts efficiently.

This room highlighted the importance of gathering contextual information before making decisions during alert triage.

---

## 🎯 Learning Objectives

- Familiarise myself with SOC investigation workbooks
- Learn where to find and use asset inventory information
- Understand the importance of network diagrams
- Practice building investigation workflows
- Improve alert triage methodologies

---

## 🛠️ What I Learned

### 👤 Identity Inventory

Identity inventory is a database containing information about users, service accounts, and their access privileges within an organization.

I learned how SOC analysts use identity inventories to:

- Identify users involved in alerts
- Verify job roles and responsibilities
- Review access permissions
- Validate whether actions are expected or suspicious

#### Common Sources

- Active Directory
- Microsoft Entra ID
- Okta
- Google Workspace
- HR Systems
- Internal Databases and Spreadsheets

---

### 💻 Asset Inventory

Asset inventory provides details about devices and systems within an organization.

Information commonly collected includes:

- Hostname
- IP Address
- Operating System
- Owner
- Location
- Business Purpose

I learned how asset inventories help analysts quickly understand affected systems and provide valuable context during investigations.

#### Common Sources

- Active Directory
- SIEM Solutions
- EDR Platforms
- Microsoft Intune
- Jamf MDM
- Internal Asset Databases

---

### 🌐 Network Diagrams

Network diagrams visually represent an organization's infrastructure.

I learned how network diagrams help SOC analysts:

- Understand subnet structures
- Identify network segmentation
- Investigate suspicious traffic patterns
- Trace attacker movement
- Analyze firewall and VPN activity

#### Example Investigation Flow

1. External attacker targets VPN service.
2. Attacker gains VPN access.
3. VPN assigns an internal IP address.
4. Attacker scans internal network ranges.
5. Analyst uses network diagrams to track the attack path.

---

### 📚 SOC Workbooks

SOC Workbooks (Playbooks/Runbooks) are structured guides used during security investigations.

Their purpose is to ensure:

- Consistent investigations
- Standardized triage procedures
- Reduced analyst errors
- Proper escalation processes

#### Workbook Stages

### 1️⃣ Enrichment

Gather additional information from:

- Threat Intelligence
- Identity Inventory
- Asset Inventory

### 2️⃣ Investigation

Analyze:

- SIEM Logs
- User Activity
- Host Activity
- Security Alerts

### 3️⃣ Escalation

- Escalate complex incidents to L2 Analysts
- Communicate with affected users
- Support incident response activities

---

## 🔎 Practical Investigation Scenarios

During this room I analyzed scenarios involving:

- User login investigations
- Financial file access validation
- Asset lookups
- Network scanning activity
- VPN-related attacks
- Threat actor movement between subnets

These exercises demonstrated the importance of combining user, asset, and network context when investigating security alerts.

---

## 🚀 Skills Gained

- Alert Triage
- SOC Operations
- Incident Investigation
- Asset Management
- Identity Management
- Network Analysis
- Threat Intelligence Enrichment
- Security Documentation
- Security Workflows
- Incident Escalation

---

<img width="1894" height="853" alt="image" src="https://github.com/user-attachments/assets/d14e1661-44d8-443a-b963-60125789d173" />

---

## 💭 My Reflection

This room showed me that effective SOC investigations require more than simply reviewing alerts. Analysts must gather context from identities, assets, and network infrastructure before determining whether activity is malicious or legitimate.

Understanding how to follow structured workbooks helps improve investigation quality, consistency, and overall security operations effectiveness.
