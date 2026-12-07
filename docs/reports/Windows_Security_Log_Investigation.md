# Windows Security Log Investigation

**Date:** December 5, 2026  
**Host:** Windows client VM  
**Method:** Read-only inspection using PowerShell `Get-WinEvent`

## 1. Process creation — Event ID 4688
Ten recent events were examined. Standard Windows startup processes were observed.

## 2. Successful logons — Event ID 4624
Fifteen recent events were examined. The displayed events were SYSTEM service logons (Logon Type 5).

## 3. Failed logons — Event ID 4625
No matching failed-logon events were found in the query performed.

## 4. Findings and limitations
The investigation demonstrated basic filtering and review of Windows Security events. The absence of matching Event ID 4625 records in this query does not prove that no failed logons occurred outside the queried results or retention window.

No event logs were cleared or modified.
