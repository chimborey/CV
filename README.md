🏢 Enterprise Windows Server 2025 & Active Directory Lab (zonkhmer.org)


📌 Project Overview

This project demonstrates the end-to-end deployment and administration of an enterprise Windows Server infrastructure using Windows Server 2025 and Windows 11 Pro in VMware Workstation. It covers Active Directory design, DNS, automated DHCP networking, NTFS storage management, Group Policy (GPO) security hardening, Logon Scripts, FSRM governance, and Remote Desktop administration.

🛠️ Lab Environment & Architecture

• Server OS: Windows Server 2025 (zonkhmer.org / NetBIOS: ZONKHMERDC)
• Client OS: Windows 11 Pro (ZON-PC01)
• Network Configuration: Host-Only Virtual Network (192.168.179.0/24), Server IP: 192.168.179.108, DHCP Scope: 192.168.179.10 - 192.168.179.50
• Storage Partitioning: Dedicated 10 GB NTFS Volume (E:) separated from the OS drive (C:)

📸 Implementation & Visual Verification


1. Server Roles Deployment (AD DS, DNS, DHCP, File & Storage Services)

Promoted Windows Server 2025 to a Domain Controller with integrated DNS, DHCP Server, and File Server Resource Manager (FSRM).
📌 ![Server Manager Dashboard](<img width="1917" height="1022" alt="Screenshot 2026-12-27 011351" src="https://github.com/user-attachments/assets/a5cd446d-fa55-4afe-80b9-04b6111e41fd" />)

2. Active Directory Organizational Units (OUs) & Security Groups

Structured departmental OUs (Networking, IT_Support, Cybersecurity, Full Stack, UXUI, Finance Account, HR_Admin, Sale) and implemented Role-Based Access Control (RBAC) via Security Groups (GRP_IT, GRP_Accounting, GRP_Sales, GRP_Finance_Account).
📌 [កន្លែងដាក់រូបទី ១៖ រូបផ្ទាំង Active Directory បង្ហាញ OU និង Security Groups]

3. Dedicated NTFS Storage & Centralized File Management

Provisioned a dedicated 10 GB NTFS data partition (Data E:) to isolate user data from system files, hosting departmental shares (IT_Share) and hidden Roaming User Profiles (Profiles$) with custom NTFS permissions and inheritance disabled.
📌 [កន្លែងដាក់រូបទី ៤៖ រូបផ្ទាំង This PC បង្ហាញ Drive C: និង Data (E:)]
📌 [កន្លែងដាក់រូបទី ៣៖ រូបខាងក្នុង Data (E:) បង្ហាញ Folder IT_Share និង Profiles]

4. Group Policy (GPO), FSRM Governance & Remote Administration (RDP)

• Group Policy & Scripts: Automated network drive mapping (Drive Z:), deployed .bat logon scripts via NETLOGON, and blocked unauthorized removable storage (USB Flash Drives).
• FSRM Governance: Enforced a 100 MB folder Disk Quota and File Screening rules blocking .mp4/.mp3 files.
• Remote Desktop (RDP): Configured Windows Defender Firewall rules to securely manage the Windows 11 Pro workstation (192.168.179.10) remotely from the server.
📌 [កន្លែងដាក់រូបទី ៥៖ រូបអេក្រង់ Remote Desktop ភ្ជាប់ទៅ 192.168.179.10]
