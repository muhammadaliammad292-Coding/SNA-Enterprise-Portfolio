# 🏛️ Enterprise Windows Server Administration Lab Portfolio
**A Hands-On System & Network Infrastructure Administration Portfolio**

---

## 📋 Project Overview
This repository contains the complete documentation, design framework, and verification architectures for a production-grade enterprise Windows Server ecosystem. Built entirely within a secured, hardware-isolated virtualization boundary using Microsoft Hyper-V, this environment maps out a complete operational enterprise lifecycle: from virtualization foundations to strict centralized access policies, diagnostic failovers, and remote server hardening profiles.

---

## 🗺️ Lab Infrastructure Directory
The blueprint is split across 9 dedicated operational labs mapping production environments:
* **Lab 01**: Hyper-V Virtualization Foundation (WS2022 & Win10 Setup)
* **Lab 02**: Air-Gapped Network Topologies & Static Baselines
* **Lab 03**: Localized File System ACLs & Layered SMB Shares
* **Lab 04**: Active Directory Domain Services (AD DS) Identity Provisioning
* **Lab 05**: Split-Brain DNS Mapping & Name Resolution
* **Lab 06**: High-Availability DHCP Scopes & Dynamic Leases
* **Lab 07**: Group Policy Enforcement, Overrides & Precedence
* **Lab 08**: Baseline SIEM Monitoring & Forensic Log Auditing
* **Lab 09**: Hardened Remote Management Architectures (RDP/OpenSSH)

---

## 📐 Active Directory & Security Architecture Design
The organizational mapping utilizes an intelligent container architecture built to enforce standard least-privilege administrative principles.

```text
[itlab.local Domain Root]
   │
   ├── 🖥️ Computers OU
   │     └── SNA-WIN01 (Windows 10 Workstation)
   │
   ├── ⚙️ Domain Controllers OU
   │     └── SNA-WS01 (Windows Server 2022 Core Host)
   │
   └── 👥 Corporate Structure OU
         │
         ├── 🏢 Staff Department OU
         │     ├── 👥 GRP_Staff (Security Group)
         │     │     ├── 👤 user_staff1
         │     │     └── 👤 user_staff2
         │     └── 📜 GPO_Staff_Restrictions (Linked Policy)
         │
         └── 🌐 External Access OU
               ├── 👥 GRP_Guests (Security Group)
               │     └── 👤 user_guest
               └── 📜 GPO_Guest_Firewall_Scoping (Linked Policy)
```

### 🔒 Access Control Matrix (`C:\Shares\DeptFiles`)
Permissions are applied through a multi-tier structure where intersecting boundaries favor the most restrictive access profile:

| Identity/Group | Share Permission | NTFS Permission | Resulting Effective Access |
| :--- | :--- | :--- | :--- |
| `Administrators` | Full Control | Full Control | **Full Control** |
| `GRP_Staff` | Change | Modify | **Modify (Read/Write/Edit)** |
| `GRP_Guests` | Read | Read-Only | **Read-Only (No Write)** |
| `SYSTEM` | - | Full Control | **Kernel-Level Native Control** |

---

## 🛠️ Network Engineering Reference
* **Active Domain Name**: `itlab.local`
* **Isolated Subnet**: `10.10.50.0/24`
* **Hypervisor Layer**: Microsoft Hyper-V (Internal Isolated V-Switch: `SNA-Internal`)
* **Domain Controller Host (`SNA-WS01`)**: `10.10.50.10` (Static)
* **Client Workstation (`SNA-WIN01`)**: `10.10.50.20` (DHCP Reserved)

---

## 🌐 Live Interactive View
👉 **[Click Here to View the Full 121-Page PDF Report Live on the Web](https://muhammadaliammad292-coding.github.io/SNA-Enterprise-Portfolio/)**

---

## 📜 Repository Licensing & Fair Use Notice

### ⚠️ STRICT PROPRIETARY NOTICE & TERMS OF ENGAGEMENT
**Copyright (c) 2026 Muhammad Ali Ammad. All rights reserved.**

This repository and its accompanying system documentation report are the intellectual property of the author. By interacting with this repository, you agree to the following conditions:

* **No Copy Right / No Duplication**: You are strictly prohibited from copying, distributing, republishing, modifying, or mimicking any code blocks, architectures, configurations, or screenshots found within this workspace or the attached PDF report.
* **Academic Integrity**: This portfolio is displayed strictly for professional viewing, technical validation, and review purposes. It may not be submitted to any academic institution, university, or licensing body as original or shared course work.
* **Respectful Engagement**: Users are welcome to review the architecture blueprints to study enterprise methodology. However, explicit copying or mirror hosting of this material will result in immediate digital copyright claims and formal platform reports.