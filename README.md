# Windows-Internals-Lab-Processes-Services-Security

## Objective
To explore and understand the internal architecture of the Windows operating system, including process management, file systems, user privileges, networking, and built-in security controls. This project focuses on hands-on analysis and practical cybersecurity skills used in real-world environments.

### Skills Learned
Windows system architecture (User Mode vs Kernel Mode) <br>
Process and resource monitoring <br>
NTFS file system and permissions analysis <br>
User and group management <br>
Windows services and registry analysis <br>
Network configuration and troubleshooting <br>
PowerShell scripting and automation <br>
Event log analysis for security investigations <br>
Understanding built-in Windows security mechanisms <br>

### Tools Used
Process Explorer <br>
Resource Monitor <br>
Windows Services Manager <br>
Registry Editor <br>
Command Prompt <br>
PowerShell <br>
Event Viewer <br>
Windows Defender & Firewall <br>

## Steps
<b>Task 1: Explore Windows Architecture Using Running Processes <br></b>

Windows depends on several critical background processes: <br>
Explorer.exe manages the desktop, Start Menu and File Explorer. <br>
LSASS.exe handles authentication and password validation.<br>
CSRSS.exe manages console windows and critical user-mode operations. <br>
Win32 Subsystem acts as the interface between applications and the OS. <br>

<b>Hands - On Exercise <br> </b>

Opened Process Explorer and examined the process tree <br>
Located explorer.exe and identified its parent process <br>
Checked user context and reviewed loaded DLLs <br>
Observed lsass.exe as a protected system process <br>
<img width="1478" height="797" alt="image" src="https://github.com/user-attachments/assets/b5d8c33e-1759-4578-99cb-b1f36eb26273" /> <br>


<b>Task 2: Investigate Windows File System Structure <br> </b>

<b>Explanation <br> </b>

Windows uses NTFS (New Technology File System) which provides: <br>

File permissions using Access Control Lists (ACLs) <br>
Encryption (EFS)  <br> 
Compression  <br>
Journaling for crash recovery  <br>

<b>Hands - On Exercise <br> </b>

Navigated to C:\Windows\System32 and user AppData folders <br>
Enabled hidden files to view system directories <br>
Analyzed security permissions of System32 <br>
Identified file ownership and access control settings <br>
Searched for executable files (*.exe)   <br>

<img width="920" height="716" alt="image" src="https://github.com/user-attachments/assets/4362b36f-b2f7-41f2-8a8f-5dbd83651e13" /> <br>

<b>Task 3: Manage Users, Groups & Privileges <br> </b>


