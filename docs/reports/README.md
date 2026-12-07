# Sanitized Lab Investigation Reports

These reports document selected exercises performed in an isolated, self-managed virtual cybersecurity lab.

## Publication and safety notes
- Internal domain names, hostnames, individual account names, and private IP addresses have been generalized.
- Passwords, API keys, and other credentials are not included.
- Raw packet captures are intentionally excluded because they may contain authentication material or internal network metadata.
- The reports distinguish between completed demonstrations, defensive investigations, negative findings, and exercises that were not performed.
- A negative result is limited to the checks described; it is not proof that a broader attack path does not exist.

## Reports

### Active Directory and authentication
- [Password-spray investigation](AD_Password_Spray_Investigation.md)
- [Active Directory privilege-escalation investigation](AD_Privilege_Escalation_Investigation.md)

### Network and service analysis
- [LLMNR and mDNS name-resolution observation](Responder_Name_Resolution_Investigation.md)
- [Reverse TCP connection demonstration](Reverse_TCP_Connection_Demonstration.md)
- [Microsoft SQL Server service investigation](MSSQL_Service_Investigation.md)

### Windows and Linux security
- [Windows Security log investigation](Windows_Security_Log_Investigation.md)
- [Windows monitoring and process-auditing investigation](Windows_Monitoring_Investigation.md)
- [Windows UAC security investigation](UAC_Security_Investigation.md)
- [Windows Sticky Keys security investigation](Sticky_Keys_Security_Investigation.md)
- [Linux log investigation](Linux_Log_Investigation.md)

### Secure coding and AI tooling
- [Buffer-overflow concepts and remediation](Buffer_Overflow_Investigation.md)
- [AI-assisted cybersecurity tooling investigation](AI_System_Hacking_Investigation.md)
