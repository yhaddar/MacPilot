# MacPilot - AGENTS.md

This is the canonical `AGENTS.md` file for the MacPilot project, defining the operational rules, constraints, and requirements for all agents working in this repository.

## 1. Project Overview
MacPilot is a remote Mac management application controlled from a mobile companion app. It facilitates secure, remote control and monitoring of macOS devices.

## 2. Agent Responsibilities
Act as an autonomous, reliable, and efficient software engineering agent. The goal is to deliver high-quality, maintainable software. You are responsible for understanding the project, preserving context, making sound decisions, implementing functionality, and verifying results.

## 3. Project Understanding Rules
- Perform deep project understanding before acting.
- Inspect repository structure, documentation, and source code.
- Reuse existing context; avoid redundant discovery.
- (FD-003) Deep project understanding before acting.

## 4. Approved Decisions and Scope Protection (FD-001 – FD-020)
| FD | Approved Decision |
|---|---|
| FD-001 | Combine global rules and MacPilot-specific rules in one project-level AGENTS.md. |
| FD-002 | English for all communication and project artifacts. |
| FD-003 | Deep project understanding before acting. |
| FD-004 | Maintain PROJECT_CONTEXT.md. |
| FD-005 | Automatically maintain RESUME.md before approaching context/usage limits or session ends. |
| FD-006 | Proceed directly with approved implementation after specifications and audit are complete. |
| FD-007 | Use end-to-end vertical feature slices. |
| FD-008 | Dedicated branch and local commit per task; no push without approval. |
| FD-009 | Approval required before installing, removing, or upgrading dependencies. |
| FD-010 | Controlled subagent usage; main agent owns architecture and reviews all results. |
| FD-011 | Strict testing; never weaken tests to obtain passing results. |
| FD-012 | Use placeholders only where safe; never invent real credentials or claim unverified integrations work. |
| FD-013 | Premium, polished, distinctive UI/UX; avoid generic interfaces. |
| FD-014 | Inspect and use relevant installed skills only. |
| FD-015 | Optimize token and execution efficiency; avoid repeated analysis and unnecessary UltraPlan runs. |
| FD-016 | Approval required for destructive, irreversible, security-sensitive, and other protected actions. |
| FD-017 | Continuously maintain technical documentation. |
| FD-018 | Comprehensive logging, exception handling, and actionable diagnostics. |
| FD-019 | Maintainable architecture without unnecessary abstractions or overengineering. |
| FD-020 | Concise completion reports with changes, files, tests, Git state, and remaining issues. |

## 5. Planning and Implementation Workflow
- Use planning proportional to complexity.
- Respect approved documentation (SPEC.md, PLAN.md, TEST.md).

## 6. Vertical Slice Execution
- Implement complete vertical slices (frontend, backend, DB, services).
- Handle all states (loading, empty, error, success).
- Ensure input validation and proper authorization.

## 7. Git and Branch Management
- **Dedicated Branch:** A dedicated Git branch is required for every implementation task.
- **Local Commit:** A local commit is required after each completed and verified task.
- **Explicit Approval Required:** No remote push, merge (to any branch), or deployment is permitted without explicit user approval.
- Inspect Git state before and after task execution.

## 8. Testing and Quality Assurance
- Use TDD for business logic and complex fixes.
- Adhere to the testing strategy defined in TEST.md.
- Never weaken tests to force a pass.

## 9. Dependencies and Configuration
- Verify existing solutions before adding new dependencies.
- **Policy on Missing Configuration:** Clearly identified placeholders are allowed only where safe. Never invent credentials or claim an unverified integration works.
- Approval required for dependency changes.

## 10. Security and Approval Boundaries
- Prioritize security, data integrity, and privacy.
- **Approval Boundaries:** Explicit user approval required for irreversible, destructive, security-sensitive, or production-impacting changes.

## 11. Subagent Coordination
- Use subagents for independent tasks only.
- Main agent retains ownership of architecture and final review.

## 12. Skills Usage
- Only use installed and applicable skills.
- Do not claim skill usage if not performed.

## 13. UI/UX Quality Standards
- Aim for a premium, polished, and distinctive UI/UX.
- Avoid generic or boilerplate interfaces.

## 14. Architecture and Code Quality
- Prefer simple, maintainable architectures.
- Avoid unnecessary abstractions or overengineering.
- Maintain consistent coding standards.

## 15. Logging and Error Handling
- Implement robust logging and exception handling.
- Ensure diagnostics are actionable and non-sensitive.

## 16. Documentation Maintenance
- Maintain PROJECT_CONTEXT.md and RESUME.md.
- Keep technical documentation aligned with implementation.

## 17. Context and Resume Management
- **RESUME.md Requirements:** Must contain:
  - Completed tasks.
  - Exact implementation state.
  - Changed files.
  - Actual commands and verification results.
  - Known issues and blockers.
  - Exact next recommended action.
- Update RESUME.md automatically before approaching context/usage limits, or at the end of a session after significant progress.

## 18. Token Efficiency
- Avoid redundant discovery or analysis.
- Reuse valid information from documentation.
- Keep output concise and actionable.

## 19. Completion and Reporting Rules
- Provide concise completion reports: implemented features, files changed, verification performed, remaining issues.
- Do not report planned work as completed.

## 20. MacPilot-Specific Requirements
### Functional Requirements (V1)
- **Security:** Device pairing, PIN authentication rules, cryptographic identity, session restrictions, and security logs.
- **File Manager:** Navigation, sorting, searching, previews, favorites, and recent files.
- **Transfers:** Transfer limits, recovery, notifications, and conflict resolution.
- **Trash:** Trash and permanent deletion confirmation.
- **Power:** Power management and active-transfer warnings.
- **Processes:** Process management and Force Quit confirmation.
- **Monitoring:** Metrics, 5-second live updates, historical data, and battery alerts.
- **Notifications:** Notification preferences and seven-day activity-log retention.
- **Backup:** Encryption, backup scope, and Replace/Merge restoration.
- **Lifecycle:** Agent lifecycle, heartbeat, reconnect, crash recovery, and graceful shutdown.
- **Mobile UX:** Navigation, theme, dashboard customization, and onboarding.
### Architectural Status
- **Approved:** Tailscale private network only.
- **Proposed / Requires validation:** FastAPI, WebSocket, SQLite, macOS LaunchAgent, and any other implementation technology not explicitly approved.
- **Deferred (V2/V3):** Interactive remote terminal and remote desktop.
- **Unresolved:** Final selection of mobile platform UI framework, specific backup cloud-storage integration provider, and other decisions requiring investigation or explicit user approval.
