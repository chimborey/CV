# 🏢 Windows Server 2025 Enterprise Infrastructure Lab (zonkhmer.org)


### 📌 Project Overview

This project demonstrates the end-to-end deployment and administration of an enterprise Windows Server infrastructure using Windows Server 2025 and Windows 11 Pro in VMware Workstation. It covers Active Directory design, DNS, automated DHCP networking, NTFS storage management, Group Policy (GPO) security hardening, Logon Scripts, FSRM governance, and Remote Desktop administration.

🛠️ Lab Environment & Architecture

• Server OS: Windows Server 2025 (zonkhmer.org / NetBIOS: ZONKHMERDC)
• Client OS: Windows 11 Pro (ZON-PC01)
• Network Configuration: Host-Only Virtual Network (192.168.179.0/24), Server IP: 192.168.179.108, DHCP Scope: 192.168.179.10 - 192.168.179.50
• Storage Partitioning: Dedicated 10 GB NTFS Volume (E:) separated from the OS drive (C:)

📸 Implementation & Visual Verification


## 1. Server Roles Deployment (AD DS, DNS, DHCP, File & Storage Services)

Promoted Windows Server 2025 to a Domain Controller with integrated DNS, DHCP Server, and File Server Resource Manager (FSRM).

### 📌 AD, DNS, Domain Controller, DHCP, File & Storage Services

<img width="49%" alt="Screenshot 2026-12-27 011351" src="https://github.com/user-attachments/assets/ebe43cee-ec5f-48bd-bb57-8e3cdc57871c" />  <img width="49%" alt="Screenshot 2026-12-27 181912" src="https://github.com/user-attachments/assets/7221642c-dff6-4b38-8dd3-09e89884faf8" />

## 2. Active Directory Organizational Units (OUs) & Security Groups

Structured departmental OUs (Networking, IT_Support, Cybersecurity, Full Stack, UXUI, Finance Account, HR_Admin, Sale) and implemented Role-Based Access Control (RBAC) via Security Groups (GRP_IT, GRP_Accounting, GRP_Sales, GRP_Finance_Account).

### 📌 OU, Users, Group

<img width="49%" alt="Screenshot 2026-12-26 172507" src="https://github.com/user-attachments/assets/238f1518-faa1-441b-a1ee-ba4a3a60bf69" />
<img width="49%" alt="Screenshot 2026-12-27 183906" src="https://github.com/user-attachments/assets/195b5c10-7a70-410a-8108-22d9112a998a" />

## 3. Dedicated NTFS Storage & Centralized File Management

Provisioned a dedicated 10 GB NTFS data partition (Data E:) to isolate user data from system files, hosting departmental shares (IT_Share) and hidden Roaming User Profiles (Profiles$) with custom NTFS permissions and inheritance disabled.
### 📌 Logon Script, NTFS, FSRM, Drive

<img width="49%" alt="Screenshot 2026-12-27 011250" src="https://github.com/user-attachments/assets/aeb5af1d-e73a-4cf7-886b-8d1b53e447d6" />
<img width="49%" alt="Screenshot 2026-12-27 011317" src="https://github.com/user-attachments/assets/7b99bcaa-d06f-483f-9176-44db7a5ee424" />


## 4. Group Policy (GPO), Network Printer Deployment & Advanced NTFS Security

• Group Policy Management (GPO): Automated network drive mapping (Drive Z:), enforced desktop restrictions, and blocked unauthorized removable storage (USB Flash Drives) via Removable Storage Access policies.
• Network Printer Services: Installed Print and Document Services on Windows Server 2025, shared departmental network printers, and deployed printers automatically to client workstations via Group Policy Preferences.
• Advanced NTFS Security: Configured granular Access Control Lists (ACLs) by disabling permission inheritance and enforcing least-privilege access (Modify for department owners vs. Read-Only for general staff).

#### 📌 GPO, Network Printer & Advanced NTFS Permissions
<img width="49%" alt="image" src="https://github.com/user-attachments/assets/5b3ee0c4-53ad-4e15-a7cc-6613ff27a489" />
<img width="49%" alt="image" src="https://github.com/user-attachments/assets/033ce0cf-2783-44a3-8cf8-98099d30880f" />

## 5. Group Policy (GPO), FSRM Governance & Remote Administration (RDP)

• Group Policy & Scripts: Automated network drive mapping (Drive Z:), deployed .bat logon scripts via NETLOGON, and blocked unauthorized removable storage (USB Flash Drives).
• FSRM Governance: Enforced a 100 MB folder Disk Quota and File Screening rules blocking .mp4/.mp3 files.
• Remote Desktop (RDP): Configured Windows Defender Firewall rules to securely manage the Windows 11 Pro workstation (192.168.179.10) remotely from the server.
### 📌 Romte Disktop

<img width="49%" alt="Screenshot 2026-12-27 010825" src="https://github.com/user-attachments/assets/f5394ed9-999c-4d5a-8507-468b3ccae830" />
<img width="49%" alt="image" src="https://github.com/user-attachments/assets/75d26643-4bd9-4b80-a39c-89ae7c6435e0" />
