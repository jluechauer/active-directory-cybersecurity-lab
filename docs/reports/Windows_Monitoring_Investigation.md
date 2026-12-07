# Windows Monitoring and Process-Auditing Investigation

**Date:** December 6, 2026  
**Machine:** Windows client VM

## 1. ReFOG installation check
No ReFOG service was found, and no ReFOG application was identified in the uninstall registry locations checked. ReFOG was not installed or deployed, so its monitoring functionality was not tested.

## 2. Initial audit configuration
Queried the Process Creation audit subcategory:

```powershell
auditpol /get /subcategory:"Process Creation"
```

The initial result showed that auditing was disabled.

## 3. Defensive configuration change
Enabled successful Process Creation auditing:

```powershell
auditpol /set /subcategory:"Process Creation" /success:enable
```

The command completed successfully, and the setting was verified.

## 4. Event verification
Started Notepad and inspected Security Event ID 4688. The event recorded:
- Process: `C:\Windows\System32\notepad.exe`
- Creator process: `powershell.exe`
- Account context: lab administrator
- Integrity level: High

## 5. Findings and scope
Process Creation auditing was initially disabled. After it was enabled, Windows generated Event ID 4688 records that can help defenders investigate process execution.

ReFOG itself was not installed or tested. This exercise focused on native Windows audit capabilities; no covert monitoring or keylogging was performed.
