# MacPilot — Unified Implementation Plan

## Roadmap Principles
- Deliver end-to-end vertical slices; each slice includes Agent/API, Android UX, security, and tests as applicable.
- The integrated AI assistant and its development-management tools are part of this same roadmap, not a separate optional phase or product.
- Preserve the approved Tailscale-only network boundary and existing product decisions.
- Treat FastAPI, WebSocket, SQLite, and LaunchAgent as proposed until validated against the repository and macOS constraints.
- Do not add/change dependencies, permissions, or perform remote Git mutations without the approval required by `AGENTS.md`.

## Slice 0 — Repository and Architecture Audit
**Deliverables**
- Inspect repository structure, existing code, `AGENTS.md`, and all product docs.
- Map current implementation against `SPEC.md`; identify actual gaps before designing replacements.
- Validate MacBook Air M1/macOS compatibility, Flutter Android architecture, Agent lifecycle, Tailscale connectivity, persistence, streaming, and Keychain integration.
- Record decisions, risks, API contracts, and migration needs. Keep unverified choices marked proposed.

**Exit criteria**
- Architecture decision record and implementation gap list reviewed.
- No assumed integration is reported as working without evidence.

## Slice 1 — Secure Mac Agent Foundation and Pairing
**Deliverables**
- Agent lifecycle, health/heartbeat, authenticated Tailscale communication, protocol versioning, structured errors.
- Device key + PIN pairing, cryptographic device identity, one active phone session, five-failure/five-minute lockout, revocation.
- Permission capability checks and user-facing permission explanations.
- Secure secret storage foundation, audit event model, and safe logging/redaction.

**Exit criteria**
- Pairing, authentication, lockout, revocation, reconnect, and permission-denial paths pass tests.

## Slice 2 — Android Foundation and Core Mac Management
**Deliverables**
- Flutter navigation, onboarding, connection state, dashboard foundation, themes, reusable loading/empty/error states.
- File browsing/search/favorites/recent, safe file operations, Trash default, confirmed permanent deletion.
- Process list, launch, graceful quit, confirmed force quit.
- Lock/sleep/restart/shutdown with confirmations and active-operation warnings.

**Exit criteria**
- Core operations work end-to-end over the authenticated private connection and enforce Agent-side authorization.

## Slice 3 — Transfers, Monitoring, Notifications, and Activity
**Deliverables**
- Streaming transfers, maximum three concurrent, progress, interruption handling, pause/resume where supported, integrity/free-space checks, conflict resolution.
- Five-second metrics, battery/status monitoring, historical charts, notification preferences.
- Seven-day activity retention and operational diagnostics.

**Exit criteria**
- Transfer limits and recovery are verified; metrics cadence and retention policies are tested; sensitive values are redacted.

## Slice 4 — Backup, Restore, and Operational Hardening
**Deliverables**
- Password-encrypted backup, integrity validation, Replace/Merge restore.
- Exclude API keys, tokens, PINs, private keys, and other secrets.
- Crash recovery, graceful shutdown, storage limits, update approval workflow, accessibility and UX hardening.

**Exit criteria**
- Restore scenarios pass without exporting secrets; lifecycle and recovery tests pass.

## Slice 5 — Integrated AI Conversation and FreeLLMAPI
**Deliverables**
- Add AI chat and voice input/output to the existing Flutter app.
- Implement Mac Agent provider adapter for the user's FreeLLMAPI account.
- Store provider credentials on the Mac Agent side, preferably macOS Keychain; never place keys in the APK or client configuration.
- Conversation lifecycle, context limits, streaming responses, cancellation, provider/model settings, missing/invalid/rate-limit/network error handling.
- Define typed tool registry and structured tool result/progress protocol.

**Exit criteria**
- Text/voice conversations work through the Agent; provider credentials remain on Mac; tool calls cannot bypass the Agent.

## Slice 6 — Agent Policy Engine and Safe Tool Execution
**Deliverables**
- Tool schema validation, allowlist, risk classification, authorization checks, permission checks, working-directory constraints, timeout/output limits, cancellation.
- Approval UI and Agent-enforced approval tokens for sensitive actions.
- Audit events for proposal, approval/rejection, execution, and result.
- Prompt-injection and untrusted-tool-output defenses.

**Exit criteria**
- Model proposals alone never authorize execution; sensitive actions cannot run without explicit approval; policy tests pass.

## Slice 7 — Development Tools: Terminal, Xcode, Git, and Docker
**Deliverables**
- Controlled terminal tool runner with named operations, safe working directories, environment allowlists, resource/time/output limits.
- Xcode project/workspace inspection, scheme/target discovery, build/test execution, diagnostic summaries.
- Git status/diff/log/branch inspection and policy-controlled repository operations.
- Docker daemon/resource inspection, logs, start/stop, and approved build/run workflows.
- Explicit confirmation for privileged commands, destructive Git actions, Docker volume/data deletion, signing changes, or other high-risk operations.

**Exit criteria**
- Tools execute only through Agent policy; destructive operations require confirmation; tests cover success, denial, timeout, cancellation, and failure.

## Slice 8 — Development Environments, Project Editing, Diagnostics, and Automation
**Deliverables**
- Inspect toolchains, SDKs, versions, environment health, and project prerequisites.
- Approved environment configuration and dependency/tool installation workflows with explicit approval.
- Workspace-scoped file editing with diff preview, preservation of user changes, and validation tests.
- Redacted diagnostics and multi-step automation with explicit plans, checkpoints, progress, cancellation, and approval gates.

**Exit criteria**
- Project edits are reviewable and reversible where possible; user changes are preserved; automation cannot bypass permissions or confirmations.

## Slice 9 — End-to-End Validation and Release Readiness
**Deliverables**
- Run full `TEST.md` matrix on the target MacBook Air M1 and supported Android device.
- Validate reconnect/restart, interrupted transfers, provider failures, voice permissions, tool policy, and recovery paths.
- Security review of secrets, logs, backups, prompt injection, command execution, and network exposure.
- Performance/resource checks, documentation consistency, release packaging, and known-issues report.

**Definition of Done**
- All required tests pass without weakening assertions.
- No secrets in APK, repository, logs, or backups.
- Every tool action is authenticated, validated, bounded, permission-checked, and audited.
- Sensitive/destructive operations require explicit user confirmation.
- Core management and integrated AI workflows operate together over Tailscale.
- Unresolved limitations and unvalidated architecture choices are documented accurately.


## V1 Delivery Boundary — Personal Validation
The slices above describe the unified technical capability roadmap. Their first delivery target is a private personal V1, not a commercial launch.

### V1 priorities
1. Audit the current repository and validate the actual architecture before implementation.
2. Bring up a secure, reliable Mac Agent and Android pairing/connection flow for one MacBook Air M1.
3. Deliver the core Mac management workflows needed for daily personal use.
4. Integrate the AI assistant using the owner's existing FreeLLMAPI credentials, stored on the Mac side.
5. Add safe, policy-controlled development tools in manageable vertical slices, prioritizing the workflows the owner can validate directly.
6. Run the acceptance tests on the actual Mac and Android device, fix issues, and document limitations before calling V1 usable.

### Explicit V1 exclusions
- No subscriptions, payment processing, pricing UI, or commercial account management.
- No waitlist, public landing page, public launch campaign, or customer acquisition work.
- No multi-customer onboarding or fleet-management commitments beyond the initial personal Mac.
- Do not start V2 commercial work until the owner has tested V1 and explicitly decides to proceed.

### V2 decision gate
After personal validation, review reliability, security, usability, feature gaps, and real usage. Only then define commercial packaging, pricing, billing, public marketing, compatibility targets, onboarding, and launch scope. These remain undecided; do not assume the previously brainstormed options are final V2 decisions.

## V1 Scope Clarification (Decision: 2026-12-29)
V1 is a complete personal-use build, not a feature-reduced prototype. All slices in this plan, including the integrated AI assistant and advanced development tools, remain in V1 scope. The only V1 applications are the macOS MacPilot app/Agent and the Android companion app. Initial deployment is for one personal MacBook Air M1 and one Android device over Tailscale. No web dashboard, public SaaS backend, subscription billing, waitlist, or commercial launch flow is required. Keep the premium visual identity in the apps. Revisit public marketing, pricing, and commercial packaging only after the owner has tested V1 and decides whether to proceed with V2.
