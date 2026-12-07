# Active Directory & Cybersecurity Home Lab
## Project portfolio summary

**Project type:** Independent, hands-on cybersecurity home lab  
**Platform:** VirtualBox virtual machines; public documentation hosted on GitHub  
**Repository:** [active-directory-cybersecurity-lab](https://github.com/jluechauer/active-directory-cybersecurity-lab)

## Overview
Designed and operated an isolated virtual cybersecurity lab using Kali Linux, Windows Server 2019 Active Directory, and a domain-joined Windows 10 workstation. Used the environment to practice network reconnaissance, directory-service enumeration, authentication testing, Windows and Linux security review, packet analysis, service exposure assessment, secure coding, and defensive validation.

The project emphasized repeatable testing, evidence collection, remediation, and accurate documentation of both positive and negative findings.

## Technical work

- **Network reconnaissance:** Performed host discovery and service/version enumeration with Nmap; reviewed SMB dialects, shares, and LDAP directory information.
- **Active Directory assessment:** Enumerated domain users and groups; reviewed delegation, Kerberos pre-authentication, service principal names, ACLs, and password policy.
- **Authentication testing:** Used NetExec to conduct a controlled SMB password-spray test against lab accounts and identified password reuse.
- **Windows security review:** Examined UAC settings, user privileges, Sticky Keys binary integrity, Security event logs, registry Run-key startup behavior, and process-creation auditing.
- **Network traffic analysis:** Used Wireshark on target VMs to observe SMB authentication activity, LLMNR/mDNS traffic, a benign TCP connection demonstration, and SQL Server service traffic.
- **SQL Server assessment:** Configured a lab SQL Server Express instance for controlled network discovery; reviewed authentication mode, exposed port, database inventory, and selected security settings.
- **Linux log review:** Inspected Kali system and authentication journal records using Bash utilities and journalctl.
- **Secure coding:** Demonstrated an unsafe C string-copy boundary condition, then implemented length validation and compiler hardening; compared binaries with checksec.
- **AI tooling validation:** Tested a local Ollama/Qwen model and independently verified incorrect command explanations and generated guidance.

## Selected findings and outcomes
- A single reused lab password authenticated to five test accounts, demonstrating the risk of password reuse.
- No tested account was configured to bypass Kerberos pre-authentication; no conventional user service accounts with SPNs were found in the reviewed scope.
- No obvious privilege-escalation path from the tested standard-user account was identified in the checks performed; no escalation was attempted.
- LLMNR/mDNS traffic was observed in passive mode; no poisoning or credential capture was performed.
- A fixed-message TCP connection was demonstrated and observed; no shell or remote command execution was created.
- A local C out-of-bounds write condition was demonstrated and mitigated with input validation and compiler protections; no control-flow exploit was developed.
- Process-creation auditing was enabled and validated with a Windows Security event.
- SQL Server network exposure and configuration were reviewed; no SQL exploitation was performed.
- The local AI model produced inaccurate technical guidance, which was independently checked before use.

## Tools
Kali Linux, Windows Server 2019, Windows 10, VirtualBox, Nmap, NetExec, Impacket, Wireshark, PowerShell, ADSI/LDAP, SQL Server Express, sqlcmd, GCC, GDB, checksec, Ollama, and Qwen.

## Scope and responsible practice
All testing was performed in a self-managed, isolated virtual lab. Reports use generalized system and account identifiers. Credentials, API keys, and raw packet captures are not published. The documentation clearly distinguishes between completed demonstrations, defensive investigations, negative findings, and activities that were not performed.

## Repository guide
- [README](README.md) — project overview and exercise outcomes
- [Investigation reports](docs/reports/README.md) — sanitized technical write-ups
- Individual reports provide objectives, methods, results, limitations, and recommendations.

## Resume-ready project entry
**Active Directory & Cybersecurity Home Lab | Independent Project**  
Built an isolated VirtualBox lab with Kali Linux, Windows Server Active Directory, and Windows client systems. Performed Nmap/SMB/LDAP enumeration, controlled NetExec authentication testing, Kerberos and privilege review, Wireshark traffic analysis, Windows/Linux log investigation, SQL Server configuration assessment, and C memory-safety remediation. Documented findings, defensive recommendations, and exercise limitations in a public GitHub portfolio.