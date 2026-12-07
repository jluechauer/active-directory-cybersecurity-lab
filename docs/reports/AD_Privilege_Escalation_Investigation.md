# Active Directory Privilege-Escalation Investigation

**Environment:** Authorized, isolated Active Directory lab  
**Assessment identity:** Standard domain user  
**Scope:** Read-only privilege, group, delegation, and password-policy checks

## 1. User privileges
The assessment account operated as a standard domain user at Medium integrity and was not a member of the workstation's local Administrators group. No elevated administrative privileges were identified in the checks performed.

## 2. Group membership and directory permissions
Relevant privileged domain groups and directory permissions were reviewed. No obvious ability for the assessment account or the general domain-user group to modify privileged groups or domain policy objects was identified.

## 3. Delegation
The domain controller was identified with unconstrained delegation enabled. No user accounts with unconstrained delegation or the protocol-transition flag were found. The checks did not identify constrained delegation targets or resource-based constrained delegation entries.

## 4. Account configuration
No accounts in the tested set had the DONT_REQUIRE_PREAUTH flag. This was consistent with the negative AS-REP roasting result.

## 5. Domain password policy
- Minimum password length: 7 characters
- Maximum password age: 42 days
- Password history: 24 passwords
- Minimum password age: 1 day
- Account lockout threshold: Never
- Lockout duration: 10 minutes
- Lockout observation window: 10 minutes

**Security observations:** The absence of an account lockout threshold increases exposure to repeated password-guessing attempts. The seven-character minimum password length is weak by modern standards and should be reviewed against current organizational guidance.

## 6. Result and limitations
No obvious privilege-escalation path from the standard-user account was identified during the checks performed. The assessment was limited to the tests documented above; this is not proof that no other escalation path exists.

No privilege escalation was performed. No security controls were bypassed or weakened.
