# MacPilot - Specification (SPEC.md)

## V1 Functional Requirements

### 1. Security & Lifecycle
- **Pairing:** Manual, Device Key + PIN required for new connection.
- **Identity:** Unique Device ID + Cryptographic identity (not MAC based).
- **Session:** Single phone connection, PIN on every connection, no automatic timeout.
- **Revocation:** Mac-side session termination and device revocation.
- **Lockout:** 5 failed PIN attempts = 5-minute temporary lock.
- **Lifecycle:** Menu bar status, automatic startup, heartbeat, crash recovery, graceful shutdown (stops new operations, safely handles in-progress), automatic reconnection. Manual approval for Agent updates.
- **Compatibility:** API version negotiation.
- **Error Handling:** Actionable errors on failed operations.

### 2. File Manager & Transfers
- **Manager:** Home Directory default, toggle hidden files, List/Grid view, sort by last modified, detailed info (name/type/size/mod), search (filename/extension/folder), Favorites, Recent Files.
- **Operations:** Copy/Move/Rename (smart confirmation), Trash (default), Permanent Delete (confirmation). Folder downloads as ZIP.
- **Transfers:** Max 3 simultaneous. Streaming for large files. Pause/Resume. Integrity/Disk-space checks (warn if insufficient). Upload destination prompt (Mac-side). Conflict handling: Replace/Skip/Rename.
- **Notifications:** Start, progress, success, failure. History: Indefinite.

### 3. Power and Processes
- **Power:** Lock, Sleep, Restart, Shutdown (confirm all Restart/Shutdown). Warn if transfers active. Restart return-to-online handling.
- **Processes:** List (PID/Name/CPU/RAM/User/Status), Launch, Graceful Quit, Force Quit (confirmation).

### 4. Monitoring & Notifications
- **Dedicated Monitoring:** Live metrics (5s interval).
- **Dashboard:** Historical data charts, manual refresh only.
- **Notifications:** Mac status, process changes, individual preference toggles. Activity logs: 7 days (Mac and Mobile).

### 5. Backup and Restore
- **Backup:** User-password encryption, OS Secure Storage for keys. Scope: Settings, paired-device configuration, favorites, dashboard layout.
- **Restore:** Replace or Merge.

### 6. Mobile UX
- Bottom nav, Light/Dark theme, English. Minimal onboarding, customizable dashboard widgets.
