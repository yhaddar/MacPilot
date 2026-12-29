# MacPilot — V1 Design Direction

**Status:** Approved direction for the personal-use V1  
**Product line:** Your Mac. Under Control.

## 1. V1 Design Goal

Create a premium, distinctive, trustworthy Mac management experience across two app surfaces:
1. **Mac app:** the macOS MacPilot app, including the local Agent and its native controls/settings.
2. **Android app:** the companion app used to pair with, monitor, and manage the Mac.

V1 is for the owner's personal use and testing. Design quality should be product-grade, but V1 does not require a public marketing website, waitlist, pricing page, subscription UI, or commercial onboarding. Revisit those for V2 only after V1 has been tested.

## 2. Brand Foundation

| Attribute | Approved direction |
|---|---|
| Product name | MacPilot |
| Positioning | All-in-one Mac Management & AI Assistant |
| Initial audience | Owner / personal use in V1; broader Mac users may be considered for V2 |
| Personality | Distinctive hybrid: premium, Apple simplicity, and AI intelligence |
| Brand voice | Confident & Intelligent |
| Tagline | Your Mac. Under Control. |
| Logo | Unique abstract symbol paired with the MacPilot wordmark |
| Primary color | Deep Violet — `#6D28D9` |
| Typography | SF Pro |
| Theme | Both Light and Dark; user can switch in Settings |

## 3. Visual Direction

Use a hybrid of Apple-native clarity, premium product craftsmanship, and purposeful AI character.

- Clean hierarchy, generous spacing, precise alignment, and restrained visual density.
- Deep Violet is the main brand accent, not a color applied indiscriminately to every surface.
- Neutral surfaces and clear contrast in both themes.
- Subtle premium motion for transitions, state changes, and progress; avoid distracting or decorative animation.
- Use consistent iconography and custom-designed product components rather than generic default-looking screens.
- Prioritise legibility, accessibility, clear feedback, and confidence for system-level actions.
- Avoid visual claims or UI that imply a feature is implemented when it is not.

## 4. Android App

**Direction:** Hybrid Dashboard (approved concept D).

The Android app is the primary remote-control experience. Its visual system should feel native and efficient while retaining MacPilot's premium identity.

- Light and dark themes with a user-controlled setting.
- Dashboard composition should balance Mac status, connection state, key actions, and relevant monitoring without overwhelming the screen.
- Use clear, compact cards and considered grid layouts where appropriate rather than making every card full-width.
- Give AI assistant chat and voice interaction a first-class place in the product.
- Distinguish normal actions from sensitive actions; confirmations must be prominent and understandable.
- Provide polished loading, empty, offline, error, approval, progress, and success states.
- Keep navigation and terminology consistent across management and AI workflows.

## 5. macOS App

The Mac app is the trusted local companion and Agent host, not a web dashboard.

- Present clear Agent running/stopped state, Android pairing/session status, and Tailscale connectivity.
- Provide understandable controls for pairing, device revocation, permissions, provider configuration, security, and activity/audit history.
- Keep FreeLLMAPI credentials on the Mac side, preferably in macOS Keychain; never expose them in the Android app.
- Make permission requests contextual and explain why each permission is needed.
- Use native macOS interaction conventions and the same MacPilot brand tokens as Android.
- Make approval prompts for sensitive AI-proposed actions explicit, showing the exact action and relevant target.

## 6. AI Assistant Experience

The assistant is a core V1 capability, not a separate product or optional later add-on.

- Support typed and voice-based interaction.
- Show distinct states: listening, thinking, proposing an action, waiting for approval, executing, completed, cancelled, and failed.
- Clearly distinguish the assistant's explanation from actual tool execution.
- Show tool name, target, progress, and result in a readable way.
- Never imply an operation succeeded until the Mac Agent confirms the result.
- For sensitive actions, present a clear confirmation with approve and reject choices.
- Preserve user trust: the model proposes actions, while the Mac Agent validates and authorizes execution.

## 7. Security and Trust in the UI

- Make the Tailscale/private connection state visible.
- Make paired device and active session state understandable.
- Explain permissions at the point they are needed.
- Confirm destructive or system-changing actions, including permanent deletion, overwrite, restart/shutdown, privileged commands, security changes, destructive Git operations, and destructive Docker operations.
- Warn before restart or shutdown when transfers or other operations are active.
- Communicate errors with actionable guidance and without exposing credentials or sensitive command output.

## 8. Brand and Product Assets

Approved for V1:
- Abstract symbol + MacPilot wordmark.
- App icon derived from the abstract symbol.
- Shared color, typography, spacing, icon, and component tokens for macOS and Android.
- Real screenshots from the actual implemented product for any product documentation.

Not required for V1:
- Public marketing landing page.
- Waitlist or beta application funnel.
- Pricing/subscription presentation.
- Paid acquisition or launch campaign.
- Promotional mockups presented as real product functionality.

A cinematic overlapping-device hero concept with subtle purple lighting was discussed for a possible future marketing site, but it is not a V1 deliverable. If used for V2, all product UI shown must be based on real product screenshots.

## 9. V2 Revisit

After personal V1 testing, review:
- Reliability, usability, and feature completeness.
- Whether the product should be opened to a broader Mac-user audience.
- Commercial positioning, pricing and billing, waitlist/launch strategy, and marketing website.
- Which real screenshots, demonstrations, and proof points should be used publicly.

Do not pre-commit to a V2 price, billing cadence, launch date, or commercial model in V1.
