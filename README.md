# Active Directory & Cybersecurity Home Lab

A hands-on cybersecurity home lab focused on network reconnaissance, Active Directory enumeration, authentication testing, Windows and Linux security investigation, packet analysis, service assessment, secure coding, and defensive validation.

<badge-placeholder />

## Project status

**Core lab exercises and portfolio documentation completed.** This repository contains sanitized investigation reports and a project summary. The reports distinguish completed demonstrations from defensive investigations, negative findings, and activities that were not performed.

## Project overview

The lab uses an isolated VirtualBox environment with Kali Linux, Windows Server 2019 configured as an Active Directory domain controller, and a domain-joined Windows 10 workstation. A local SQL Server Express instance was also used to investigate SQL Server exposure without adding another VM.

The goal was to understand common attack techniques, identify security weaknesses, collect observable evidence, and document defensive controls, remediation, and limitations.

## Skills and areas explored

- **Network reconnaissance:** host discovery, service/version detection, SMB enumeration, and LDAP discovery.
- **Active Directory:** domain and user enumeration, controlled password-spray testing, Kerberos attack-surface checks, group membership review, delegation checks, and privilege-escalation investigation.
- **Windows security:** UAC configuration, Sticky Keys integrity, Security event logs, process-creation auditing, and registry Run-key startup behavior.
- **Linux security:** system logs and authentication-related events.
- **Network traffic analysis:** Wireshark observation of selected lab exercises.
- **Application/service security:** SQL Server Express network exposure and configuration review.
- **Secure coding:** a local C buffer-boundary demonstration followed by bounds-checked remediation and compiler hardening.
- **AI-assisted security tooling:** local model testing with Ollama and independent validation of model-generated security guidance.

## Exercise outcomes

| Area | Outcome |
|---|---|
| Network reconnaissance | Host discovery, service detection, SMB and LDAP enumeration completed |
| Password spraying | Controlled SMB test succeeded against five lab accounts; password reuse was observed |
| AS-REP roasting | No roastable accounts found in the tested set |
| Kerberoasting | No conventional user service accounts found; no tickets extracted |
| AD post-enumeration | Native LDAP/PowerShell used; PowerView itself was not executed |
| AD privilege escalation | Investigation completed; no escalation performed |
| Responder | Passive LLMNR/mDNS observation only; no poisoning or credential capture |
| Reverse connection | Fixed-message TCP demonstration; no remote shell or command execution |
| Buffer handling | Out-of-bounds write condition demonstrated and mitigated; no control-flow exploit |
| Registry persistence | Benign visible Run-key startup demonstration; test marker later removed |
| UAC / Sticky Keys | Defensive investigation; no bypass performed |
| Windows monitoring | ReFOG not present; process-creation audit event validated |
| Windows/Linux logs | Read-only investigation; logs were not cleared |
| SQL Server | Service enumeration and configuration review; no SQL exploitation |
| AI tooling | Local model tested; inaccurate answers identified and independently verified |

## Tools and technologies

Kali Linux, Windows Server 2019, Windows 10, Oracle VirtualBox, Nmap, NetExec, Impacket, Wireshark, PowerShell, ADSI/LDAP, Microsoft SQL Server Express, sqlcmd, GCC, GDB, checksec, Ollama, and Qwen.

## Repository guide

- [Portfolio summary](PORTFOLIO_SUMMARY.md) — project overview and resume-ready description
- [Sanitized investigation reports](docs/reports/README.md) — objectives, methods, results, limitations, and recommendations

## Scope and safety

All testing was performed in a self-managed, isolated virtual lab. Reports use generalized system and account identifiers. Credentials, API keys, and raw packet captures are not published. The documentation clearly distinguishes completed demonstrations, defensive investigations, negative findings, and activities that were not performed.

## Author

GitHub: [@jluechauer](https://github.com/jluechauer)
