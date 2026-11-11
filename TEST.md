# MacPilot - Testing Strategy (TEST.md)

## Testing Matrix & Acceptance Criteria

| Module | Test Scenarios | Expected Outcomes / Acceptance Criteria |
|---|---|---|
| **Security** | Pairing, Revocation, PIN Auth, Lockout, Permission Boundaries, Challenge-Response, Device ID | Pairing via Device Key+PIN; Revoke from Mac terminates session; 5 failed PINs trigger 5m lock; macOS Full Disk Access request handled; Challenge-Response succeeds; Identity unique (not MAC-based). |
| **File Manager** | Browsing, Search, Multi-select, Confirmation, Trash/Permanent, ZIP Download, Favorites, Recent, Previews | List/Grid display; Multi-select works; Search results match; Confirmation for dangerous ops; ZIP folder downloads; Preview works for supported formats. |
| **Transfers** | Interruption, Disk-space check, Simultaneous limit, Conflicts, Notifications, Destination prompts | Transfer aborts if space < size; limit of 3 enforced; Pause/Resume works; Replace/Skip/Rename works; Notifications start/progress/success/fail; Mac-upload prompt appears. |
| **Power/Processes** | Power safety, Force Quit, Installed Apps, PID details | Shutdown/Restart trigger prompts; Warn if transfers active; Graceful Quit closes app; Force Quit confirms; Processes list PID/Name/CPU/RAM/User/Status. |
| **Monitoring** | Live updates, Battery alerts, Historical data | Live updates at 5s; Alert triggers if Battery < 30%; Historical charts show data. |
| **Lifecycle** | Reconnection, Crash recovery, Shutdown, API version, Menu Bar, Update Approval | Auto-reconnect works; Agent restarts after crash; Graceful shutdown stops new ops; API versions match; Manual update approval required. |
| **Notifications** | Retention policies, Preferences | Activity logs pruned after 7 days; Transfer history retained indefinitely; Per-type toggle preferences work. |
| **Backup** | Encryption, Restore (Replace/Merge), Sensitive Data | Backup requires user password; Restore allows Replace/Merge options; Keys not in plain text/logs; No PINs/private keys exported. |
