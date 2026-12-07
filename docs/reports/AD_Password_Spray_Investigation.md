# Active Directory Password-Spray Investigation

## Objective
Validate how repeated use of a known lab password across multiple domain accounts affects SMB authentication risk in an isolated Active Directory environment.

## Environment
- Attacker: Kali Linux
- Target: Windows Server domain controller / SMB service
- Directory: sanitized lab domain
- Tool: NetExec (`nxc`), used in place of CrackMapExec because the latter was not installed

## Method
1. Confirmed the target SMB service was reachable from the Kali VM.
2. Started a Wireshark capture on the Windows Server target VM's Ethernet interface before the authentication test. The capture was filtered to traffic involving the Kali lab host.
3. Ran a controlled SMB password-spray test using a prepared list of lab usernames and a single lab password.
4. Stopped the target-side capture after the test and saved the evidence locally in the lab share.
5. Reviewed NetExec results and packet-level activity.

## Results
- SMB authentication succeeded for all five test domain user accounts.
- The result demonstrated password reuse across multiple accounts in this lab.
- SMB signing was reported as enabled; SMBv1 was not enabled.
- NetExec (`nxc`) was used rather than CrackMapExec.

## Security significance
Password reuse increases the impact of a password becoming known: one password may provide access to several accounts. The lack of an account lockout threshold identified in the separate domain password-policy review also increases exposure to repeated guessing attempts.

## Recommendations
- Require unique passwords and screen for commonly used or compromised passwords.
- Prefer long passphrases and deploy MFA where supported.
- Configure a carefully tested lockout or smart-lockout policy and monitor failed authentication patterns.
- Alert on unusual authentication volume and repeated attempts across many accounts.
- Review and reduce account privileges.

## Scope and limitations
This was an authorized test against lab accounts only. The password itself is intentionally omitted. No real-world accounts or systems were tested. The raw packet capture is not published because captures may contain authentication material and internal network metadata.

## Conclusion
The controlled test confirmed that one reused lab password authenticated to five domain accounts over SMB. This demonstrates why unique credentials, strong authentication policy, and monitoring are important.