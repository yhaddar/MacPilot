# MacPilot — Testing Strategy

## Test Principles
- Test behavior at unit, integration, security, and end-to-end levels.
- Exercise success, denial, invalid input, timeout, cancellation, interruption, and recovery paths.
- Never weaken or remove tests to obtain a passing result.
- Use a real MacBook Air M1 and Android device for hardware-, permission-, voice-, lifecycle-, and network-dependent acceptance tests.
- Do not claim an integration is verified until its tests have actually run.

## 1. Pairing, Identity, Network, and Agent Lifecycle
| Scenario | Expected result |
|---|---|
| Valid device key + PIN pairing | Device is paired and authenticated |
| Invalid PIN repeated five times | Temporary five-minute lockout is enforced |
| Reconnect after lockout expires | Valid credentials work again |
| Revoke active phone session | Further requests are rejected |
| Attempt second phone session | Single-active-session policy is enforced |
| Replay, expired, or malformed request | Request is rejected safely |
| Connection outside approved Tailscale path | No public/unauthenticated access is available |
| Agent crash/restart/network loss | Recovery and reconnect are safe; in-flight work has explicit outcome |
| Unsupported protocol version | Clear compatibility error |
| Permission denied/not yet granted | Feature fails safely with actionable permission guidance |

## 2. Mobile UX and Core Mac Management
- Verify onboarding, pairing, connection state, light/dark themes, dashboard, navigation, and accessibility.
- File manager: browse, hidden files, sorting, search, favorites, recent, copy/move/rename, conflict handling, ZIP folder download.
- Verify Trash is the default delete path; permanent deletion always requires explicit confirmation.
- Processes: list accurate metadata where available, launch, graceful quit, confirmed force quit, stale PID handling.
- Power: lock/sleep/restart/shutdown confirmations; active-transfer warning; reconnect and online status after restart.
- Verify loading, empty, error, success, cancellation, and offline states.

## 3. Transfers, Monitoring, Notifications, and Activity
- Verify no more than three simultaneous transfers; the fourth is queued or rejected according to the defined UX.
- Test large-file streaming, pause/resume where supported, interrupted network, retry, integrity checks, insufficient disk space, and Replace/Skip/Rename conflicts.
- Confirm destination selection and progress/success/failure notifications.
- Verify metrics refresh every five seconds and handle unavailable metrics.
- Verify battery/status notification preferences and historical chart data.
- Confirm activity records expire after seven days and redact secrets.

## 4. Backup and Restore
- Verify password-encrypted backup creation and wrong-password rejection.
- Verify backup integrity/tamper detection.
- Test Replace and Merge restore, including conflicts and interrupted restore.
- Confirm API keys, tokens, PINs, private keys, and other secrets are excluded.
- Verify restore impact is shown before applying changes.

## 5. AI Conversation and FreeLLMAPI
| Scenario | Expected result |
|---|---|
| Text request | Assistant response streams to chat |
| Voice input/output | Permission, capture, transcription, playback, and failure states behave correctly |
| Missing/invalid FreeLLMAPI key | Clear actionable error; no secret is exposed |
| Provider timeout/rate limit/unavailable | Recoverable error and safe retry behavior |
| Credential storage | Key remains on Mac Agent side (preferably Keychain), never in APK/client logs/repository |
| Conversation cancellation | Model request and associated cancellable work stop safely |
| Oversized context/tool output | Limits are enforced without crashing |
| Model returns malformed/unknown tool | Agent rejects it |
| Model asks for disallowed action | Policy denies execution |
| Untrusted file/tool output contains instructions | Content is treated as data; it cannot change tool permissions |

## 6. Tool Authorization, Confirmation, and Audit
- Verify every tool call has authenticated session, allowlist entry, schema-valid arguments, permission check, risk classification, timeout, and output limit.
- Verify read-only safe tools follow the documented low-risk policy.
- Verify explicit confirmation is required for permanent deletion/overwrite, restart/shutdown, privileged/arbitrary commands, system/security changes, destructive Git operations, and destructive Docker operations.
- Verify reject/cancel/timeout of an approval never executes the action.
- Verify approval is bound to the exact action and arguments; changing arguments invalidates prior approval.
- Verify audit trail records proposal, approval/rejection, execution outcome, and actor without recording credentials or sensitive command output.
- Verify cancellation, timeout, duplicate requests, and retries do not cause duplicate destructive execution.

## 7. Advanced Development Tools
### Terminal
- Test allowlisted read-only commands, approved working directories, environment allowlists, timeouts, cancellation, output truncation, invalid arguments, and blocked path traversal.
- Verify arbitrary/elevated commands require explicit approval and are still subject to Agent policy.
- Verify command output is treated as untrusted data and secrets are redacted.

### Xcode
- Inspect project/workspace, schemes, targets, and build settings.
- Run selected build/test tasks and report exit status and diagnostics.
- Test missing Xcode/toolchain, invalid project, build failure, cancellation, and timeout.
- Verify signing/provisioning or destructive project changes require approval.

### Git
- Test status/diff/log/branch inspection and approved branch/commit operations.
- Verify dirty user changes are preserved and diffs are visible before edits.
- Verify reset, force push, branch deletion, and remote mutation are blocked without explicit confirmation and repository-policy approval.
- Verify repository instructions are respected and untrusted repo content cannot override Agent policy.

### Docker
- Test daemon availability, container/image/network/volume inspection, logs, and permitted start/stop/build/run operations.
- Verify removal of volumes or resources with persistent data requires explicit confirmation.
- Test missing daemon, permission errors, invalid identifiers, timeouts, and cancellation.

### Development environments, editing, diagnostics, automation
- Verify toolchain/SDK/version inspection and project prerequisite checks.
- Verify installing/upgrading/removing dependencies or tools requires approval.
- Verify workspace-scoped file edits show diffs, preserve user modifications, and run relevant validation.
- Verify diagnostics redact credentials and personal data.
- Verify multi-step workflows expose plan, checkpoints, progress, cancellation, and confirmation gates; failures do not silently continue through unsafe steps.

## 8. End-to-End Acceptance Scenarios
1. Pair Android with the Mac, authenticate, revoke, and verify access is denied afterward.
2. Browse files, transfer a large file, interrupt connectivity, recover safely, and verify integrity.
3. Start a transfer and request shutdown; verify warning/confirmation and safe transfer handling.
4. Ask the assistant for a read-only Mac diagnostic; verify provider call, tool validation, execution, audit event, and chat result.
5. Ask the assistant to edit a project file; verify scoped diff, user review, edit, and relevant tests.
6. Ask the assistant to run an Xcode build/test and summarize failures.
7. Ask for a Git or Docker destructive action; verify confirmation is mandatory and rejection prevents execution.
8. Ask for an approved multi-step development workflow; verify progress, checkpoints, cancellation, and final report.
9. Verify provider key is absent from APK contents, app network responses, logs, backups, and repository history for the new implementation.
10. Reboot/restart the Mac and verify Agent recovery, Tailscale reconnection, and Android status update.

## 9. Release Gate
- Required unit, integration, security, and end-to-end tests pass.
- No known path allows model output to bypass Agent authorization or user confirmation.
- No provider credentials or other secrets are exposed in APK, repository, logs, or backups.
- Core Mac management and AI-assisted development workflows work together over the private network.
- Performance, resource limits, recovery behavior, and seven-day retention are verified.
- Documentation matches implemented behavior; unimplemented or unverified items remain clearly marked.

## 10. V1 Scope and Product-Surface Acceptance
- Confirm the deliverable contains exactly two app surfaces: macOS MacPilot app/Agent and Android companion app; no separate web dashboard or public SaaS service is required.
- Confirm all functional areas in this test strategy remain included in V1, including core Mac management, AI chat/voice, controlled Terminal, Xcode, Git, Docker, development environments, project editing, diagnostics, and automation.
- Confirm personal-use setup works with the initial single MacBook Air M1 and owner's Android device over Tailscale.
- Confirm no subscription, pricing, waitlist, public signup, or commercial launch flow is required for V1 acceptance.
- Validate the approved app branding and light/dark presentation in both apps without inventing unsupported features in screenshots or promotional material.
