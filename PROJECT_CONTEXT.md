# MacPilot - Project Context

## Purpose
MacPilot is a remote Mac management application controlled from a mobile companion app. It facilitates secure, remote control and monitoring of macOS devices.

## Architectural Decision Status
| Category | Status | Details |
|---|---|---|
| Networking | **Approved** | Tailscale private network only. |
| Tech Stack | **Proposed** | FastAPI, WebSocket, SQLite, macOS LaunchAgent. (Requires validation) |
| UI Framework | **Unresolved** | Mobile platform UI framework. |
| Cloud Storage | **Unresolved** | Backup cloud-storage integration provider. |
| Terminal/Desktop | **Deferred** | Interactive remote terminal, remote desktop functionality (V2/V3). |

## Functional Decision Registry (MacPilot-Specific)
*These decisions are independent of operational FD-001–FD-020.*

1. **V1 Scope:** Single Mac management.
2. **Security:** Cryptographic identity per device, PIN-based pairing (required for new connections), five-minute lock after five failed attempts, session revocation from Mac side.
3. **Data Integrity:** User-provided password encryption for backups. OS Secure Storage for local keys. No export of PINs or private keys.
4. **Lifecycle:** Agent runs with automatic startup via LaunchAgent, includes heartbeat and crash recovery.
5. **Permissions:** Request macOS permissions (e.g., Full Disk Access) only when required.
