# MacPilot — Product Specification

## 1. Product Overview
MacPilot consists of a Flutter Android companion app and a Mac Agent. It provides secure remote Mac management and an integrated conversational AI assistant. The assistant is a core part of MacPilot's single product roadmap, not an optional separate project.

Initial target: one personal MacBook Air M1, accessed over a Tailscale private network.

## 2. Pairing, Identity, and Session Security
- Pair a phone using a device key and PIN.
- Use a cryptographic device identity; do not rely on MAC addresses as identity.
- Initially allow one active phone session.
- Require the configured PIN when establishing a new connection.
- Five consecutive failed PIN attempts trigger a five-minute lockout.
- Allow the Mac user to revoke a paired device/session.
- Authenticate and authorize every Agent request; protect against replay and unauthorized reconnects.
- Negotiate compatible API/protocol versions and return actionable errors.
- Request macOS permissions only when a feature requires them. Explain why permission is needed and handle denial gracefully.
- Keep the Agent private to Tailscale; do not expose an unauthenticated public endpoint.

## 3. Mac Agent Lifecycle
- Provide a visible Agent status and connection/heartbeat state.
- Start at user login using the selected macOS-supported mechanism; FastAPI, WebSocket, SQLite, and LaunchAgent are proposed implementation choices and require validation.
- Support graceful shutdown, crash recovery, and reconnection.
- Graceful shutdown stops accepting new work and safely resolves or reports in-progress work.
- Agent updates require manual user approval.

## 4. Mobile Application UX
- Flutter Android application with English product UI.
- Provide pairing/onboarding, dashboard, files, transfers, processes, monitoring, activity, backup/restore, settings, and AI assistant.
- Support light and dark themes and configurable dashboard widgets.
- AI chat supports text input and voice input/output, with clear listening, thinking, tool-running, approval-needed, success, cancellation, and error states.
- Stream assistant responses and tool progress; show which action is being proposed and its outcome.
- Make pending confirmations explicit and understandable. The user must be able to approve or reject.

## 5. Integrated AI Assistant and Provider
- Use the user's existing FreeLLMAPI account/API key and available tokens.
- The Android app sends authenticated assistant requests to the Mac Agent. The Mac Agent communicates with FreeLLMAPI.
- Keep the provider API key on the Mac Agent side, preferably in macOS Keychain. Never bundle it in the APK, commit it, expose it to client logs, or return it to the mobile app.
- Provide provider/model configuration and actionable errors for missing, invalid, exhausted, or unavailable credentials/service.
- Support conversation context within explicit limits. Provide cancellation and bounded request/tool execution.
- Model output is untrusted. The model may propose only tools exposed by the Agent's typed tool registry.
- Do not allow the model to bypass Agent authorization, macOS permissions, confirmation requirements, or tool policy.

## 6. Tool Execution and Approval Policy
- Define versioned, typed tool schemas with validated arguments and structured results.
- Agent checks tool allowlist, argument schema, authenticated user/session, permission state, risk class, target path/process/project, and current system state before execution.
- Enforce least privilege, bounded execution time, output-size limits, cancellation, and safe working-directory constraints.
- Stream tool progress and final results to the assistant conversation.
- Record security-relevant actions, approvals/rejections, failures, and execution outcomes in an audit trail without logging secrets.
- Read-only diagnostics and explicitly safe allowlisted operations may run without a confirmation prompt.
- Require explicit confirmation before destructive, privileged, irreversible, or materially system-changing operations. At minimum this includes permanent deletion/overwrite, shutdown/restart, elevated or arbitrary terminal commands, security/system setting changes, destructive Git actions (for example reset/force push/branch deletion), and destructive Docker actions (for example removing volumes or deleting important containers/images).
- Reject unsupported, ambiguous, out-of-scope, or policy-violating tool requests with a clear explanation.

## 7. Core Mac Management
### 7.1 File Manager
- Home directory as initial location; browse folders and files.
- Toggle hidden files; list/grid views; sort by modification time.
- Show name, type, size, and modification date.
- Search by filename, extension, or folder; support favorites and recent files.
- Support copy, move, rename, and download/upload as permitted.
- Send deletions to Trash by default. Permanent deletion always requires confirmation.
- Support folder download as ZIP where feasible.
- Handle name conflicts with Replace, Skip, or Rename choices.

### 7.2 Transfers
- Maximum three simultaneous transfers.
- Stream large files; show progress, status, and errors.
- Support pause/resume when technically possible.
- Check integrity and available destination space; warn before insufficient-space failures.
- Prompt for the Mac-side upload destination where needed.
- Notify on start, progress, success, and failure.
- Handle interrupted connections and safe retry/resume semantics.

### 7.3 Processes and Power
- List processes with PID, name, CPU, memory, user, and status where available.
- Launch applications; request graceful quit; force quit only after confirmation.
- Support lock, sleep, restart, and shutdown.
- Confirm restart/shutdown and warn when transfers or other operations are active.
- Report when the Mac returns online after restart.

### 7.4 Monitoring, Notifications, and Activity
- Refresh live system metrics every five seconds.
- Include relevant CPU, memory, storage, battery, and connectivity information available from macOS.
- Provide historical charts and manual dashboard refresh.
- Offer individual notification preferences, including battery and Mac/Agent status.
- Retain activity logs for seven days on Mac and mobile, subject to storage/privacy design.
- Do not speak or notify for actions the user has disabled.

## 8. Advanced Development and Automation Tools
These are included in the same MacPilot implementation roadmap and use the same Agent authorization, approval, logging, and result-reporting model.

- **Terminal:** bounded command execution through named/typed tools, approved working directories, environment allowlists, timeouts, cancellation, output caps, and explicit approval for arbitrary or privileged commands. This is not an unrestricted remote shell or standalone interactive terminal UI.
- **Xcode:** inspect workspaces/projects, list schemes and targets, inspect build settings, build/test selected projects, and report diagnostics. Destructive project changes or signing/provisioning changes require approval.
- **Git:** inspect status/diff/log/branches, create branches and commits when authorized, and perform safe repository operations. Destructive reset, force push, branch deletion, and remote mutation require explicit confirmation and must respect repository instructions.
- **Docker:** inspect daemon, containers, images, networks, volumes, and logs; start/stop selected resources; build/run within policy. Removing volumes, destructive cleanup, or operations risking persistent data require confirmation.
- **Development environments:** inspect installed toolchains and versions, validate project prerequisites, and manage approved environment configuration. Installing/upgrading/removing tools or dependencies requires approval.
- **Project/file editing:** inspect and edit files within approved workspaces, preserve existing user changes, show diffs, and validate changes with relevant tests. Never silently overwrite user work.
- **Diagnostics:** collect relevant system, build, service, and application diagnostics while redacting credentials and personal data.
- **Automation:** run user-requested multi-step workflows through explicit plans, checkpoints, bounded tools, progress updates, cancellation, and approvals at sensitive steps.

## 9. Backup and Restore
- Create password-encrypted backups.
- Include settings, paired-device configuration where safe, favorites, and dashboard layout.
- Exclude API keys, tokens, private keys, PINs, and other secrets.
- Support Replace and Merge restore modes.
- Validate backup integrity and password before applying restore; clearly summarize the impact.

## 10. Non-Functional Requirements
- Private-by-default connectivity and authenticated operations.
- Secrets protected at rest and excluded from logs, backups, APK, and source control.
- Clear authorization boundaries and auditable sensitive actions.
- Responsive progress/status updates and recoverable network failures.
- Predictable resource limits for commands, model calls, transfers, and logs.
- Accessible, polished mobile UI with clear loading, empty, success, error, and approval states.
- Testable separation between mobile UI, Agent services, policy engine, provider adapter, and tool implementations.

## 11. Explicitly Deferred / Out of Scope
- Remote desktop/screen-control feature.
- Standalone unrestricted interactive remote terminal UI.
- Publicly exposed Agent endpoint.
- Unattended destructive automation.
- Multiple-device fleet management in the initial single-Mac release.


## 12. V1 Personal Validation and Product Design Constraints
### V1 audience and release
- V1 is for the owner's personal use and hands-on testing only, initially with one MacBook Air M1 and one Android phone.
- V1 must prioritize a dependable end-to-end experience over public launch or monetization.
- Do not implement subscription management, payments, pricing screens, waitlist registration, public marketing pages, or launch-campaign functionality in V1.
- AI requests use the owner's existing FreeLLMAPI account and API key; MacPilot does not collect AI subscription fees or manage user billing in V1.
- Treat commercial distribution and multi-customer onboarding as V2 topics. Their requirements remain undecided until V1 has been validated.

### Brand and visual design
- Design language: Apple-native simplicity combined with premium product styling and clear AI interaction patterns.
- Brand identity: distinctive hybrid; confident and intelligent voice.
- Wordmark: abstract symbol + MacPilot name.
- Primary color: Deep Violet `#6D28D9`; typography direction: SF Pro.
- Slogan: **Your Mac. Under Control.**
- Provide both light and dark themes, with a user-controlled setting.
- Use subtle, purposeful motion; avoid visual clutter and generic dashboard patterns.
- The app should communicate trust, privacy, and control without making unsupported security claims.
- Any screenshots or product visuals must represent actual implemented UI and capabilities, not speculative V2 features.

### Deferred until V2 review
- Commercial pricing and subscription model.
- Billing and customer-owned versus MacPilot-managed AI usage policy for customers other than the owner.
- Landing page, waitlist, public launch messaging, and marketing campaign.
- Broader compatibility and multi-user onboarding beyond the personally validated target.

## 12. V1 Product Delivery Boundary (Decision: 2026-12-29)
- V1 is intended for the owner's personal use and testing, but it must contain the complete agreed functional scope of this specification. Personal-use status does not mean removing or postponing the advanced features listed in Section 8.
- V1 consists of two apps only: (1) the macOS MacPilot app, which hosts the Mac Agent and local execution/security services; and (2) the Android MacPilot companion app. There is no separate web app or public SaaS service in V1.
- Initial supported setup: one MacBook Air M1 and the owner's Android device, connected through Tailscale.
- Do not implement subscription billing, pricing tiers, public waitlist, commercial account onboarding, or public launch flows in V1.
- Preserve the approved brand and premium UI direction in both apps: hybrid Apple-native/premium/AI, light and dark themes, Deep Violet (#6D28D9), SF Pro typography, confident and intelligent voice, and the tagline “Your Mac. Under Control.”
- V2 commercialisation decisions must be based on actual V1 testing and feedback; do not assume a price, billing cadence, public audience, or launch date now.
