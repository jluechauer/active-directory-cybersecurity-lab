# Windows User Account Control (UAC) Security Investigation

**Date:** December 6, 2026  
**Machine:** Windows client VM  
**Assessment identity:** Standard domain user

## 1. UAC configuration
The inspected registry values were:
- `EnableLUA: 1`
- `ConsentPromptBehaviorAdmin: 5`
- `ConsentPromptBehaviorUser: 3`
- `PromptOnSecureDesktop: 1`

## 2. User privileges
The assessment account belonged to the built-in Users group and operated at Medium integrity. No local Administrators group membership or elevated administrative privileges were identified in the inspected output.

## 3. Elevation-prompt test
Ran:

```powershell
Start-Process powershell.exe -Verb RunAs
```

Windows displayed an administrator-credential prompt. The prompt was canceled; no elevation occurred.

## 4. Findings and scope
UAC was enabled, and a standard-user elevation request triggered an administrator-credential prompt. Secure-desktop prompting was enabled.

No UAC bypass was attempted or performed. The exercise was limited to configuration inspection and a controlled prompt test.
