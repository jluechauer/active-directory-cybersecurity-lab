# Active Directory & Cybersecurity Home Lab

A hands-on cybersecurity home lab built to practice network reconnaissance, Active Directory enumeration, Windows and Linux security investigation, and defensive validation in an isolated virtual environment.

> **Project status:** Documentation and evidence are being organized. This README describes work performed in the lab so far; it does not imply that every exercise resulted in a successful exploit.

## Project overview

The lab uses virtual machines on an isolated VirtualBox network, including Kali Linux, Windows Server 2019 configured as an Active Directory domain controller, and a domain-joined Windows 10 workstation. A local SQL Server Express instance was also used to investigate Microsoft SQL Server exposure without adding another VM.

The goal is to understand how common attack techniques work, identify security weaknesses, collect observable evidence, and document defensive controls and limitations.

## Skills and areas explored

- **Network reconnaissance:** host discovery, service/version detection, SMB enumeration, and LDAP discovery.
- **Active Directory:** domain and user enumeration, password-spray validation in the lab, Kerberos attack-surface checks, group membership review, delegation checks, and privilege-escalation investigation.
- **Windows security:** UAC configuration review, Sticky Keys integrity checks, Security event log analysis, process-creation auditing, and registry Run-key startup behavior.
- **Linux security:** review of system logs and authentication-related events.
- **Network traffic analysis:** Wireshark captures for selected lab exercises.
- **Application/service security:** SQL Server Express network exposure and configuration review.
- **Secure coding:** a local C buffer-boundary demonstration followed by a bounds-checked remediation and compiler hardening.
- **AI-assisted security tooling:** local model testing with Ollama and validation of inaccurate model-generated security guidance.

## Exercise outcomes

| Area | What was demonstrated or investigated | Outcome |
|---|---|---|
| Network reconnaissance | Host discovery, service detection, SMB and LDAP enumeration | Completed |
| Password spraying | SMB authentication testing against lab accounts | Completed in the isolated lab; password reuse was observed |
| AS-REP roasting | Checked whether domain accounts did not require Kerberos pre-authentication | No roastable accounts found |
| Kerberoasting | Enumerated service principal names | No conventional user service accounts found; no tickets extracted |
| AD post-enumeration | Used native LDAP/PowerShell as a PowerView alternative | Completed; PowerView itself was not executed |
| AD privilege escalation | Reviewed user privileges, group memberships, ACLs, delegation, and password policy | Investigation completed; no escalation performed |
| Responder | Passive observation of LLMNR/mDNS name-resolution traffic | Observation only; no poisoning or credential capture |
| Reverse connection | Sent a fixed test message over a TCP connection | Benign connection demonstration; no remote shell or command execution |
| Buffer handling | Demonstrated an out-of-bounds write condition and implemented bounds checking and compiler hardening | Demonstration and remediation completed; no control-flow exploit |
| Registry persistence | Tested a visible per-user Run-key startup entry | Benign startup demonstration completed and marker later removed |
| UAC / Sticky Keys | Reviewed UAC settings and Sticky Keys binary integrity | Defensive investigation; no bypass performed |
| Windows monitoring | Checked for ReFOG and enabled process-creation auditing | ReFOG not present; audit event validated |
| Windows/Linux logs | Inspected selected Windows Security events and Kali system logs | Read-only investigation; logs were not cleared |
| SQL Server | Enumerated SQL Server Express exposure and reviewed authentication/configuration | Service investigation; no SQL exploitation |
| AI tooling | Tested ShellGPT availability and a local Ollama model | Local model ran; inaccurate answers were identified and independently checked |

## Tools and technologies

- Kali Linux
- Windows Server 2019
- Windows 10
- Oracle VirtualBox
- Nmap
- NetExec
- Impacket
- Wireshark
- PowerShell and ADSI/LDAP
- Microsoft SQL Server Express and sqlcmd
- GCC, GDB, and checksec
- Ollama with a local Qwen model

## Repository contents

This repository will contain sanitized lab notes, investigation reports, selected screenshots, diagrams, and setup documentation as they are reviewed and prepared.

Raw packet captures are intentionally not published. Captures and other evidence can contain usernames, authentication exchanges, internal network details, or other sensitive information. Credentials, API keys, and unreviewed personal or system information must not be committed.

## Scope and safety

All testing described here was conducted in a self-managed virtual lab for educational purposes. The project emphasizes controlled testing, evidence collection, and accurate reporting. Where an exercise was blocked, produced a negative finding, or was limited to a safe demonstration, that limitation is stated rather than presented as a successful compromise.

## Author

GitHub: [@jluechauer](https://github.com/jluechauer)
