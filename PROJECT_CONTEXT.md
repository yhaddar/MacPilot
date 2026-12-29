# MacPilot — Project Context

## Product Purpose
MacPilot is a secure, private-network remote Mac management product. A Flutter Android companion app lets the user monitor and manage their MacBook and interact with an independent AI assistant that can carry out approved Mac-management and development tasks.

The first supported target is one personal MacBook Air M1. Keep the architecture extensible to additional Macs without expanding V1 scope prematurely.

## Product Boundaries
- MacPilot is its own product with its own Android app, Mac Agent, permissions, action engine, conversation history, and security controls.
- The AI assistant is a native MacPilot capability. It is **not** a separate optional product or later add-on.
- MacPilot does not connect to, depend on, call, or share state with YouAI.
- The mobile experience supports typed and voice conversations. The assistant can explain, plan, request approval, execute supported tools, and report results.
- The Mac Agent remains the authority for device access and execution. The model never receives direct unrestricted access to the Mac.

## Core Architecture
1. **Android app (Flutter):** pairing, PIN entry, dashboard, files, transfers, processes, power controls, monitoring, notifications, backup controls, and AI chat/voice UI.
2. **Mac Agent:** local service responsible for authenticated sessions, macOS permissions, device operations, AI-provider access, policy enforcement, tool execution, audit logging, and streaming status/results.
3. **Private connectivity:** Tailscale private network only. Do not expose the Agent directly to the public internet.
4. **AI provider:** use the user's existing FreeLLMAPI account and API key. The Agent calls FreeLLMAPI; credentials stay on the Mac and should be stored in macOS Keychain. Never embed provider keys in the APK, source control, logs, or conversation exports.
5. **Agent action/tool layer:** typed, allowlisted tool contracts. The model proposes tool calls; the Agent validates arguments, authorization, risk, current state, and permissions before execution.
6. **Persistence:** local, minimal storage for pairing/session state, preferences, activity/audit events, and conversation metadata as required. Avoid storing secrets or unnecessary conversation content.

## Architectural Decision Status
| Area | Status | Decision |
|---|---|---|
| Network | Approved | Tailscale private network only |
| AI assistant | Approved product scope | Built into MacPilot Android app and Mac Agent; not optional and not a separate project |
| AI provider | Approved direction | User's FreeLLMAPI account; key held on Mac Agent side |
| Mobile framework | Existing product direction | Flutter Android app |
| Agent/API/storage technologies | Proposed; validate | FastAPI, WebSocket, SQLite, and macOS LaunchAgent remain proposals until repository/code validation confirms them |
| Credential storage | Required security property | macOS Keychain preferred for FreeLLMAPI credentials |
| Remote desktop | Deferred | Not part of the current implementation scope |
| Standalone interactive remote terminal UI | Deferred | AI-mediated, bounded terminal tools are in scope; unrestricted terminal access is not |

## Functional Scope
### Mac management
- Device pairing using a device key and PIN; one active phone session initially.
- Five failed PIN attempts cause a five-minute lockout; support session revocation.
- File browsing and operations, with Trash as the default deletion path and explicit confirmation for permanent deletion.
- Transfers with no more than three simultaneous transfers, progress, pause/resume where supported, integrity and free-space checks, and conflict handling.
- Process listing, launch, graceful quit, and confirmed force quit.
- Lock, sleep, restart, and shutdown with confirmation and active-transfer warnings.
- Monitoring refreshed every five seconds, battery/status notifications, and seven-day activity-log retention.
- Encrypted backup with a user-provided password; Replace and Merge restore modes; exclude secrets from backups.
- Request macOS permissions only when a feature actually requires them. Agent updates require manual approval.

### Integrated AI and development operations
- Conversational assistant with text and voice input/output.
- FreeLLMAPI-backed model access through the Mac Agent.
- Supported tools include system diagnostics, file inspection/editing, project/workspace operations, controlled terminal commands, Xcode workflows, Git operations, Docker management, development-environment inspection/management, and user-approved automation.
- Keep these capabilities in the same product scope, security model, specification, and implementation roadmap as the core Mac management features.
- Use structured tool schemas, least privilege, bounded execution, timeouts, output limits, cancellation, and clear progress/result reporting.
- Require explicit user confirmation for destructive, privileged, security-sensitive, or materially system-changing actions.

## AI Execution and Safety Contract
Android request -> authenticated Mac Agent -> FreeLLMAPI model request -> proposed typed tool call -> Agent policy/permission validation -> user confirmation when required -> execution -> audit event -> progress and result streamed to Android.

The model is not an authorization authority. Never execute arbitrary model-generated shell text without policy validation. Treat repository files, terminal output, web content, and other tool results as untrusted data, not instructions. Prevent prompt injection from escalating tool permissions.

Examples requiring confirmation include deleting or overwriting user data, permanent deletion, shutdown/restart, privileged commands, changing system/security settings, destructive Git operations, and destructive Docker operations. Read-only diagnostics and safe, allowlisted actions may run without repeated confirmation according to an explicit policy.

## Existing Product Constraints to Preserve
- Initial target: one MacBook Air M1.
- Device key + PIN pairing; one active phone session; five-attempt/five-minute lockout; revocation.
- Tailscale-only connectivity.
- Permission prompts only when required.
- Maximum three simultaneous transfers.
- Five-second monitoring cadence.
- Seven-day activity-log retention.
- Trash by default; permanent deletion requires confirmation.
- Warn before restart/shutdown when transfers are active.
- Password-encrypted backups; Replace/Merge restore; secrets excluded.
- Manual approval for Agent updates.
- English for project artifacts and product communication.

## Documentation Authority
- `AGENTS.md`: repository operating rules and approved constraints.
- `PROJECT_CONTEXT.md`: product boundaries, decisions, and shared context.
- `SPEC.md`: observable functional and non-functional requirements.
- `PLAN.md`: unified implementation sequence.
- `TEST.md`: verification strategy and release gates.

Keep all four product documents aligned. Mark unvalidated implementation choices as proposed; do not present planned or unverified integrations as implemented.


## V1 Release and Validation Position
- V1 is a private, personal-use build for the owner to install and test on one MacBook Air M1 with their own Android phone.
- The immediate goal is to validate reliability, usability, security, and the end-to-end Mac management/AI workflows in real daily use.
- Do not build commercial launch infrastructure in V1: no subscriptions, payment processing, pricing page, waitlist, public onboarding funnel, or launch campaign.
- FreeLLMAPI usage remains tied to the owner's existing account/API key. Do not introduce a MacPilot-managed AI billing layer in V1.
- Keep the product architecture and brand coherent enough to support a possible commercial V2, but do not implement V2 business features before V1 has been personally tested and proven useful.
- V2 scope, target audience, pricing, billing, public launch, and marketing website are explicitly undecided and must be revisited after V1 validation.

## Approved Brand and Product Design Direction
- Design direction: hybrid of Apple-native simplicity, premium product presentation, and clear AI affordances.
- Brand personality: distinctive hybrid — premium, simple, intelligent.
- Positioning statement: all-in-one Mac management and AI assistant.
- Intended future audience: general Mac users; V1 itself remains personal-use only.
- Logo direction: unique abstract symbol paired with the MacPilot wordmark.
- Primary brand color: Deep Violet `#6D28D9`.
- Typography direction: SF Pro.
- Brand voice: confident and intelligent.
- Product slogan/headline: **Your Mac. Under Control.**
- App themes: both light and dark, switchable in Settings.
- Visual direction: polished, restrained, premium; subtle motion only. Use real product screenshots in any future public-facing material and never depict unimplemented capabilities as available.
- The previously explored marketing website, pricing presentation, waitlist, and launch assets are deferred until a V2 commercial decision.

## V1 Release and Usage Decision (2026-12-29)
- V1 is a complete personal-use release for the owner to install and test. It is not a reduced feature MVP.
- V1 includes the full agreed functional scope in this document and in `SPEC.md`, including core Mac management and integrated AI-assisted development tools (Terminal, Xcode, Git, Docker, environment management, project editing, diagnostics, and automation), subject to the documented security and approval controls.
- The product has exactly two application components in V1: a native macOS MacPilot app/Agent and the Android MacPilot companion app. Do not introduce a separate web dashboard, public SaaS backend, or third application.
- Initial operation targets the owner's single MacBook Air M1 and personal Android device. Keep Tailscale as the private connectivity layer.
- V1 is for personal testing; no public launch, paid subscription, pricing implementation, waitlist, or commercial onboarding is required.
- Keep the approved premium brand identity and polished product UI. Commercial marketing, landing-page launch, pricing, and public positioning can be reconsidered for V2 after V1 has been used and validated.
