# MacPilot — UI/UX Design System & Product Experience

**Document type:** Product Design Specification  
**Status:** Design direction approved — implementation-ready foundation  
**Product:** MacPilot  
**Platforms:** Android Companion App + macOS Agent

---

## 1. Product Design Vision

MacPilot is a personal all-in-one Mac management and AI assistant platform. Its design combines Apple's simplicity and native interaction patterns, premium software aesthetics, modern AI interaction patterns, clear system information, and safe, predictable control over macOS.

The experience should feel like a polished personal control center rather than a generic monitoring application.

**Core slogan:** Your Mac. Under Control.

MacPilot is intended for one primary personal user. Commercial SaaS experiences, customer onboarding, public registration, pricing screens, waitlists, and marketing conversion flows are out of scope for the product UI.

## 2. Brand Identity

| Element | Approved direction |
|---|---|
| Brand name | MacPilot |
| Logo | Unique abstract symbol + wordmark |
| Personality | Distinctive Hybrid |
| Visual direction | Apple Native + Premium + AI |
| Primary color | Deep Violet |
| Primary color HEX | #6D28D9 |
| Typography | SF Pro |
| Brand voice | Confident & Intelligent |
| Themes | Dark and Light |
| Motion | Subtle premium animations |

The logo must work both independently as an application icon and alongside the MacPilot wordmark.

### 2.1 Color system

Primary brand color: `#6D28D9`.

Define supporting violet shades for highlights, pressed states, and accessible contrast. Build complete neutral palettes for both dark and light themes, plus semantic success, warning, error, and informational colors.

Avoid excessive gradients, glow effects, and decorative elements. Dark and Light themes must each receive deliberate design treatment rather than simple color inversion.

## 3. Design Principles

1. **Clarity first:** Important information must be immediately understandable.
2. **Native feel:** Respect platform conventions on Android and macOS.
3. **Progressive disclosure:** Show essential information first; reveal advanced details on demand.
4. **Consistent behavior:** Similar actions must behave consistently across screens.
5. **Visible system state:** Never hide connection, execution, or permission states.
6. **Safe interaction:** Sensitive operations require clear confirmation flows.
7. **Minimal friction:** Frequent actions should be accessible with minimal navigation.
8. **Honest feedback:** Show real results and errors, never fabricated system information.

## 4. Android Companion App

### 4.1 Navigation

**Approved direction: Hybrid Bottom Navigation.**

Five primary destinations:

| Destination | Purpose |
|---|---|
| Home | Mac overview and quick actions |
| Activity | Transfers, operations, and event history |
| AI | Conversational assistant |
| Files | File browsing and management |
| Settings | Connection, security, and preferences |

The AI destination should receive visual emphasis as a central product capability. Navigation must remain predictable and comfortable for one-handed use.

### 4.2 Home Dashboard

Provide a concise overview of the connected Mac, in this information order:

1. Mac connection status and device identity.
2. CPU utilization.
3. Memory utilization.
4. Storage usage.
5. Battery status, where available.
6. Quick actions.
7. Active transfers and operations.
8. Recent activity.

Quick actions include supported operations such as Lock, Sleep, Restart, and Shutdown. Actions that interrupt work must display appropriate confirmation and warnings.

Show essential information first. Open dedicated detail views rather than overcrowding the Home screen.

### 4.3 Activity

Provide a unified operational history containing current operations, file transfers, completed and failed operations, notifications, timestamps, and operation details.

Use consistent states: Pending, Running, Waiting for approval, Completed, Failed, and Cancelled. Users must be able to inspect an operation and understand what happened.

### 4.4 Files

Prioritize clear directory navigation, file and folder identification, transfer progress, operation feedback, and safe deletion behavior.

Deleted files go to Trash by default. Permanent deletion requires explicit confirmation.

### 4.5 Settings

Organize settings into these groups:

- **Connection:** Mac Agent connection, pairing, device management, connection status.
- **Security:** Device authentication, PIN management, active session, device revocation.
- **AI:** FreeLLMAPI configuration, API connection status, AI preferences.
- **Appearance:** Dark, Light, and system theme preference.
- **Notifications:** Notification preferences and operational alerts.
- **About:** App version, Agent version, and diagnostics.

## 5. AI Assistant Experience

The AI assistant is a core MacPilot feature, not an external application.

### 5.1 Interaction model

**Approved direction: Chat-first + Contextual Action Cards.**

Support text input, voice input, conversational history, tool execution cards, execution progress, approval requests, structured results, and clear error explanations.

### 5.2 Example interaction

User: "Clean up my Downloads folder."

Expected experience:

1. Understand the request.
2. Inspect relevant files using permitted tools.
3. Present the proposed operation.
4. Request confirmation when required.
5. Execute through the Mac Agent.
6. Display progress.
7. Present the actual result.

The assistant must never claim an action succeeded before the Agent confirms the result.

### 5.3 Action cards

Each card should display the operation name, short description, target resource, current status, progress when available, approval requirement, and final result.

### 5.4 Confirmation experience

Sensitive operations require clear confirmation dialogs. Examples include permanent deletion, overwriting files, restart or shutdown, privileged or arbitrary terminal commands, security and system configuration changes, and destructive Git or Docker operations.

Explain the consequence of the operation before asking for confirmation.

### 5.5 AI execution states

Design consistent states for Thinking, Preparing action, Waiting for approval, Executing, Completed, Failed, and Cancelled.

The user must always understand whether the assistant is responding, waiting, or performing an operation.

## 6. macOS Agent Experience

### 6.1 Menu Bar

Use a native macOS Menu Bar presence with quick access to connection status, Agent status, Control Panel, Settings, relevant notifications, and Quit.

### 6.2 Control Panel

Provide a compact control panel showing device status, Android connection status, current operations, AI activity, and quick access to settings. Avoid creating a second unnecessarily complicated dashboard.

### 6.3 Settings

Use a native macOS settings experience with logical sections: General, Connection, Security and permissions, AI configuration, Notifications, Diagnostics, and About.

Request macOS permissions only when the corresponding functionality requires them.

### 6.4 Notifications

Notifications should be concise and actionable. Examples include operation completed, approval required, connection lost, transfer failed, and background task completed. Avoid unnecessary or repeated alerts.

## 7. Shared Design System

Create reusable design tokens and components.

### Typography

Use SF Pro with a consistent hierarchy: display headings, screen titles, section headings, body text, secondary labels, captions, and monospaced text for terminal output and technical values where appropriate.

### Components

Build reusable buttons, icon buttons, navigation items, status indicators, information cards, progress indicators, confirmation dialogs, bottom sheets, toast messages, empty states, loading states, error states, form fields, search fields, activity items, and AI action cards.

### Shape and spacing

Use moderately rounded corners, consistent spacing, and restrained elevation. Avoid excessive nested cards and unnecessary borders.

## 8. Motion and Interaction

Motion should communicate state and provide feedback. Recommended patterns include smooth navigation transitions, subtle button feedback, progress transitions, expandable detail panels, AI execution state transitions, and connection state changes.

Animations must remain lightweight and must not delay critical operations. Respect accessibility settings, including reduced-motion preferences.

## 9. Privacy and Security UX

Privacy must be a visible design principle. Communicate whether the Mac is connected, which permissions are active or required, when an operation is running, when approval is required, which device is paired, and whether AI configuration is valid.

Security-sensitive settings must be understandable without exposing secrets. API keys must never be displayed in full after configuration or embedded in the Android application.

## 10. Accessibility and Usability

Requirements:

- Readable typography and sufficient color contrast.
- Clear focus states and accessible labels for icon-only controls.
- Adequately sized touch targets.
- Clear and actionable error messages.
- Keyboard navigation on macOS.
- Screen reader support where applicable.
- Readable Dark and Light themes.
- Status must never be communicated through color alone.

## 11. Responsive Behavior

### Android

Support different screen sizes with compact layouts, scrollable content, consistent bottom navigation, appropriate touch targets, and adaptation to system insets.

### macOS

Prioritize native window behavior, appropriate resizing, consistent spacing, keyboard interaction, and Menu Bar integration.

## 12. Design Quality Acceptance Criteria

The design is acceptable when:

- Android and macOS share a recognizable visual identity.
- Dark and Light themes are both complete.
- Primary actions are easy to discover.
- The AI assistant feels integrated into the product.
- Execution states are always understandable.
- Sensitive operations have clear confirmation experiences.
- Empty, loading, offline, and error states are designed.
- No screen relies on fabricated system information.
- The interface remains usable without excessive decoration.
- Primary flows are consistent and predictable.

## 13. Implementation Deliverables

1. Shared design tokens.
2. Android navigation and screen layouts.
3. Android Home dashboard.
4. AI chat and action-card components.
5. Activity and Files interfaces.
6. Settings interface.
7. macOS Menu Bar experience.
8. macOS Control Panel.
9. macOS Settings.
10. Dark and Light themes.
11. Reusable interaction and status components.
12. Empty, loading, offline, error, and confirmation states.

## 14. Scope and Decision Boundaries

This document defines the approved visual direction and UX foundation. It does not authorize changes to product architecture, dependencies, macOS permissions, security policies, backend behavior, or unapproved features. Proposed UI details must not be represented as existing functionality.

Implementation must respect the existing MacPilot product specification, security requirements, and repository instructions.

---

**Final design direction:** A premium, Apple-inspired personal Mac control platform, powered by an integrated AI assistant, using Deep Violet branding, SF Pro typography, Dark and Light themes, and a clear, safety-conscious user experience.
