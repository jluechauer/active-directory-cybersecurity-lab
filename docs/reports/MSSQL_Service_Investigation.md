# Microsoft SQL Server Service Investigation

**Date:** December 7, 2026  
**Environment:** Isolated virtual lab; Windows client VM and Kali Linux assessment VM  
**Service:** SQL Server 2025 Express, version 17.00.1000.7  
**Listening port:** TCP 1433

## 1. Objective
Identify the SQL Server service, examine network exposure and authentication settings, and review basic security configuration.

## 2. Network enumeration
Nmap identified TCP port 1433 as open. The `ms-sql-info` script identified Microsoft SQL Server 2025. The `ms-sql-ntlm-info` script disclosed computer-name and domain metadata.

## 3. Network configuration
TCP/IP was enabled for the SQL Server instance and a static TCP port of 1433 was configured. A Windows Firewall inbound rule restricted TCP 1433 to the Kali assessment VM's private lab address. The Kali VM successfully established TCP connectivity to the service.

## 4. Authentication
The instance used Windows Authentication only. A local administrative connection using Windows Authentication succeeded. The connected lab administrator account had the SQL Server `sysadmin` role.

## 5. Database inventory
The instance contained the four standard system databases: `master`, `model`, `msdb`, and `tempdb`. All were online and writable. No user-created application database was present.

## 6. Security configuration
- `xp_cmdshell` was disabled.
- Contained database authentication was disabled.
- The SQL Server `sa` login was disabled.
- The `BUILTIN\Users` Windows group had `CONNECT SQL` permission. This permits connection attempts but does not itself establish database-read or administrative privileges.
- The public role had numerous permissions on system objects. The investigation did not establish that these permissions created an exploitable privilege-escalation path.

## 7. Packet capture
Wireshark was used on the Windows client VM to observe the SQL Server enumeration traffic. The capture was stored in the private lab share and is not included in this public repository.

## 8. Findings and recommendations
- Restrict SQL Server network access to authorized systems.
- Review whether broad Windows groups require `CONNECT SQL` permission.
- Retain Windows Authentication where practical.
- Keep `xp_cmdshell` disabled unless a documented business need exists.
- Apply least-privilege database permissions.
- Monitor SQL Server authentication and connection activity.
- Avoid exposing unnecessary service and domain metadata.

## 9. Conclusion and scope
SQL Server was installed and configured in the lab, discovered from the Kali VM, and reviewed for basic authentication and security settings.

No database exploitation, command execution through SQL Server, or privilege escalation was demonstrated. This was a controlled service-enumeration and configuration-review exercise.
