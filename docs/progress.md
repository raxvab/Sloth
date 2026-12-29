# Sloth V1 progress

## Completed

- Inspected the supplied archive (three source files) and the linked Sloth/Figma design references.
- Preserved the single-question Cupertino-style home screen and added onboarding, daily completion, skipped/undo state, edit sheet, and confirmed local reset.
- Added calendar streak logic, local persistence, loading/retry and save error feedback, lifecycle refresh, responsive layout, and accessible tap/long-press actions.
- Added time-based greeting/date, gentle color/spring transitions, and a native vector sloth-on-branch launcher icon.
- Configured Android app ID `com.whyybhav.sloth`, label `Sloth`, version `1.0.0+1`, minimum API 24, and target API 36. Release manifest has no Internet permission.
- `flutter analyze` is clean. `flutter test` passes all 30 tests (11 unit, 19 widget), including the fresh-install journey, persistence, skips, layout sizes, keyboard handling, lifecycle refresh, navigation back behavior, and accessibility.
- Rebuilt the debug APK, release APK, and release AAB. APK signatures, AAB signature/archive, package metadata, and output hashes are recorded in `docs/v1-test-run.md`.
- Updated build/installation instructions, feature inventory, limitations, test report, and Play checklist.
- Reworked the Figma design as **Sloth — Liquid Glass V1 Experience**: light-mode-only, Apple-inspired, colorful and restrained liquid-glass direction; 10 phone frames across daily check-in, goal management, save recovery, and a clearly marked future auth concept. The board includes distinct Edit and Reset actions and a keyboard-visible edit layout.
- Added a screen-by-screen Figma-to-Flutter map in `docs/figma-v1-rework-map.md`; this records the current code entry points and the integration sequence without changing the app.

## Current design and build boundary

- The user smoke-tested the previous build and reported that the visual design was off, dark mode was unwanted, the top-left action failed around the keyboard, and the top-right reset action did not have a useful distinct role.
- The updated Figma board is in the user's private Drafts. Its design decisions have **not** been applied to Flutter; the user asked to hold build changes while the design was being reworked.
- Current release APK and AAB remain the earlier design. The debug APK is currently missing from both the deliverables folder and Flutter build output, so a fresh debug build will be required after the user allows build work to resume.

## Remaining handoff

- **Design-to-code:** apply the revised Figma direction and interaction model to Flutter after the user lifts the build hold, then regenerate and verify Android artifacts.
- **User smoke test:** repeat the device/emulator checklist in `docs/v1-test-run.md` on the revised debug APK after that build is available.
- **Play release:** the release APK/AAB are debug-signed. Configure a private production upload key and complete the Play checklist before submission.
- **Backend:** V1 is deliberately local-only; there is no account service, cloud sync, or server authentication.
- The release APK/AAB are in the workspace `outputs/` directory, not in Git history. The debug APK was previously larger than GitHub’s standard 100 MB file limit and is currently missing from both the output folder and Flutter build folder.
