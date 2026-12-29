# Sloth Figma V1 rework — implementation map

**Design source:** *Sloth — Liquid Glass V1 Experience* (private Figma Draft; link is in the task chat).

This map records how the revised Figma flow relates to the current Flutter V1. It is planning documentation only; the user asked to hold app/build changes while the Figma design was being reworked.

## Visual foundation

- Use a light-only theme. Keep the warm off-white canvas, ink text, secondary gray, sage, soft blue-gray, pending yellow, completion green, and missed coral.
- Apply Liquid Glass to a few surfaces such as Goal options and the edit sheet. Keep the question and its state clear, with legible contrast and restrained blur/highlights.
- Avoid dark-mode variants, bottom navigation, extra habit lists, charts, calendar screens, and ad surfaces.

## Screen and code mapping

| Figma area | Current Flutter location | Design integration work |
| --- | --- | --- |
| First-run onboarding | `OnboardingScreen`, `_continue` | Preserve question entry, 64-character cap, persistence, and save error. Apply the new visual system and phone layout. |
| Pending Home | `HabitScreen` | Preserve question, streak, tap-to-complete, greeting/date, skip action, and local persistence. Remove the home back chevron. |
| Completed Home | `HabitScreen`, completion state | Preserve the persisted completion and streak. Keep the question readable against the completed ring and make the check state match Figma. |
| Skipped Home | `HabitScreen`, `_skipToday`, `_undoSkip` | Preserve coral X, skip, undo, and same-day completion behavior. Align the layout and Undo affordance with Figma. |
| Goal options | Home header in `HabitScreen.build` | Replace the two ambiguous top icons with one discreet options control. Its menu has separate Edit question and Reset Sloth actions. |
| Edit question and keyboard state | `_editQuestion` | Preserve save/cancel/validation and long-press entry. Replace the current action-sheet layout with a keyboard-safe glass sheet whose close and Save/Cancel controls remain reachable. |
| Reset confirmation | `_logout` (currently resets local state) | Rename the code path to reflect reset rather than logout. Keep explicit confirmation and preserve the question/streak only after confirmed reset. |
| Save recovery | `RootScreen._load`, `OnboardingScreen._continue`, `HabitScreen` persistence methods | Preserve honest error messaging and retry. Match the Figma recovery state without indicating a failed save succeeded. |
| Signed-out / Apple and Google auth | No V1 account implementation | Keep the Figma frame labeled future concept. Do not wire auth or claim cloud account behavior in this local-only V1. |

## Implementation order after the build hold is lifted

1. Apply light-only theme tokens and shared glass surfaces.
2. Rework onboarding and all three Home states while preserving existing state/persistence logic.
3. Replace the top controls with Goal options and rebuild the edit/reset sheets; retain keyboard-safe long-press editing.
4. Align retry/error presentation with the Figma recovery flow and keep the auth concept out of V1.
5. Run the existing analyzer and widget/unit suite, rebuild the debug APK, then repeat the Android smoke test before refreshing release artifacts.

## Current evidence

- `lib/main.dart` currently renders a Cupertino app with a warm background, a home back icon wired to edit, and a logout-shaped icon wired to reset.
- The home edit sheet is a `CupertinoActionSheet`; the user reported the left top action failing with the keyboard open.
- `outputs/sloth-v1-release.apk` and `.aab` still match the previous design. The debug APK is missing from both the output folder and Flutter build folder.
