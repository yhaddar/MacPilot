# MacPilot - Implementation Plan (PLAN.md)

## Roadmap (Vertical Slices)

*Each slice includes: Agent/Backend, Mobile UI, API integration, backend tests, and mobile tests.*

### Slice 1: Architecture Validation & Infrastructure
- **Deliverables:** Validate proposed tech (FastAPI, WebSocket, SQLite, LaunchAgent). Tailscale setup, Agent heartbeat, Pairing, PIN Auth, Permission handling.
- **Dependencies:** None.
- **Criteria:** Proposed stack validated for constraints; pairing established, secure communication established, Agent manages own lifecycle.

### Slice 2: Core Functional Modules (File Manager & Processes)
- **Deliverables:** File navigation (Home Directory, Hidden, Search, Multi-select, Favorites, Recent), basic file operations, Process Manager (List, Launch, Graceful Quit, Force Quit).
- **Dependencies:** Slice 1 (Architecture Validation).
- **Criteria:** Browse files, secure file operations, process listing and control, confirmation flow enforced.

### Slice 3: Transfers & Power
- **Deliverables:** File Transfers (streaming, limit 3, pause/resume, integrity/disk-check, Mac destination prompt), Power management (Lock/Sleep/Restart/Shutdown + active-transfer warnings + Restart return-to-online handling).
- **Dependencies:** Slice 2 (File Manager).
- **Criteria:** Reliable file transfers, safe power control with active-transfer/restart warnings.

### Slice 4: Monitoring, Notifications & Basic Dashboard
- **Deliverables:** Live metrics (5s updates), Battery alerts, Historical charts, Notification preferences, Activity logs (7d), Basic functional Dashboard.
- **Dependencies:** Slice 1 (Infrastructure).
- **Criteria:** Accurate live monitoring, functional dashboard present.

### Slice 5: Backup, Restore & Final Polish
- **Deliverables:** Encrypted Backup, Restore (Replace/Merge), Customizable Dashboard widgets, Final UI polish.
- **Dependencies:** Slice 1-4.
- **Criteria:** Successful encrypted restoration, premium mobile experience, final V1 validation.
