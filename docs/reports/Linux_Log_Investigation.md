# Linux Log Investigation

**Date:** December 5, 2026  
**Machine:** Kali Linux lab VM  
**Method:** Read-only inspection using Bash and `journalctl`

## 1. System log inventory
Inspected `/var/log` and identified common system records including `boot.log`, `btmp`, `wtmp`, `dpkg.log`, and `alternatives.log`.

## 2. Login history
Used:

```bash
last -n 10
```

Recent Kali desktop login sessions managed by LightDM were observed.

## 3. Failed-login records
Located `/var/log/btmp` (approximately 2.3 KB). The `lastb` and `utmpdump` utilities were unavailable in the environment, so the binary records were not decoded.

## 4. Authentication journal
Used `journalctl` to inspect the previous seven days. Observations included:
- One LightDM authentication failure for the local lab account on December 4.
- One sudo authentication failure on December 5, followed by successful sudo use.
- Normal login sessions and administrative command activity.

## 5. Findings and limitations
The journal provides an audit trail of login and administrative activity. The observed authentication failures are consistent with incorrect password attempts, but the records alone do not establish the reason for each failed attempt.

The binary failed-login records were located but not decoded. No log files were deleted or modified.
