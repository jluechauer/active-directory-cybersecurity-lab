# Windows Sticky Keys Security Investigation

**Date:** December 6, 2026  
**Machine:** Windows client VM  
**Method:** Read-only configuration and integrity checks

## 1. Image File Execution Options
No Image File Execution Options (IFEO) override was returned for `sethc.exe`.

## 2. Executable verification
The expected executable was present at `C:\Windows\System32\sethc.exe`. Its Authenticode signature was valid.

## 3. System file integrity
Ran:

```powershell
sfc /verifyfile=C:\Windows\System32\sethc.exe
```

Windows Resource Protection reported no integrity violations.

## 4. Findings and scope
The Sticky Keys executable existed, had a valid digital signature, and passed Windows Resource Protection verification.

No accessibility executable was modified. No login-screen bypass was attempted or performed.
