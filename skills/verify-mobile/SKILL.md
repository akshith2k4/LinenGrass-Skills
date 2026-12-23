---
name: verify-mobile
description: >-
  Use when verifying Android React Native (Expo) UI changes live on an emulator
  or physical device without touching secrets, with screenshot, UI hierarchy,
  logcat, and Metro evidence and up to 3 fix-and-reverify attempts.
metadata:
  author: LinenGrass
  tags:
    - verification
    - mobile
    - android
    - react-native
    - adb
---

# Verify Mobile Changes Live on Android

## Purpose

Perform live, end-to-end verification of React Native (Expo) UI changes on a real Android surface using **predefined tools**: a connected **Android emulator or physical device via `adb`** (or a connected Android MCP), the running dev build, and the **Metro dev server** — **without ever reading, asking for, or handling raw secrets**. Record screenshots, UI hierarchy, logcat, and Metro evidence, fix clear code bugs, and re-verify (max 3 attempts).

## Prerequisites

- **Android device/emulator reachable via `adb`** (`adb devices` shows a `device` state row) or an equivalent connected Android MCP tool. Preferred helper: `adb` and the commands in [android-verification-toolkit.md](./references/android-verification-toolkit.md).
- Target mobile repo (`linengrass-app` or another Expo repo) checked out with dependencies installed and a runnable dev build (`npx expo start`, `npm run android`, or an already-installed development build on the device).
- App running on the device/emulator with a signed-in session. If it needs private credentials/env or an OTP login, the **user signs in on the device themselves** (never inspect env files, never ask for credentials or OTP codes).
- Optional linked plan (`docs/plans/*.md`) and mobile understanding brief (`docs/understanding/*-mobile.md`) to verify the intended contract and Android verification matrix.
- Optional connected Android MCP is acceptable only if it provides equivalent device observation (screenshots/UI hierarchy/logcat). If screenshots or UI hierarchy cannot be captured with either `adb` or an MCP, stop and ask the user to connect one.
- If screenshots are saved, use `.tmp/verify-mobile/` only when `.tmp/` is gitignored in the target repo; never stage/commit evidence.

## Predefined Tool Policy (Strict)

- **UI observation and interaction: Android emulator/device via `adb` (or a connected Android MCP) ONLY.** Use `adb exec-out screencap -p` for screenshots, `adb shell uiautomator dump` for the UI hierarchy, `adb shell input ...` for taps/text/keys, and `adb logcat` + Metro logs for runtime output. **Never** substitute `curl`, `httpie`, ad-hoc fetch scripts, DOM-only tests, Jest/unit tests, or **Expo web preview** as Android verification.
- **Dev server and device: user-started when credentials or OTP are needed.** If the app is not running and requires private env/credentials or a signed-in session, ask the user to start the dev build/Metro and sign in on the device in their own environment. Never read `.env`, `printenv`, or ask the user to paste secrets.
- **Screenshots / UI hierarchy / logcat / Metro evidence: device tools only.** Capture evidence through `adb` or the connected Android MCP; never fabricate or infer results.
- **Missing tools:** If `adb` is not available and no Android MCP tool is present, **stop and ask the user** to connect a device/tool before proceeding. Do not silently fall back to Expo web.
- **Expo web preview is not equivalent:** it lacks native permissions, gestures, safe-area/back behavior, and dev-build-only modules. It may be used only as an explicitly approved, clearly recorded supplementary check, never as the Android pass.

## Core Rules

- **Zero secret exposure:** Never read env files, run `printenv`, `echo $TOKEN`, or ask the user to paste passwords, tokens, API keys, OTP codes, cookies, or DB URLs in chat. Use the already signed-in app session on the device; ask the user to sign in themselves if needed.
- **User-started services:** If the emulator/device, dev build, Metro, or login is not ready, ask the user to start/sign in in their own environment.
- **Ask when unsure:** If you do not understand an expected screen, state, role, payload, permission, or cleanup path, stop and ask the user instead of guessing.
- **Real execution only:** Do not mock away the behavior being verified. Report only directly observed results; never claim an unrun or skipped check passed.
- **Production safety:** Never run destructive actions (deletes, resets, submissions with real data) against production without explicit user confirmation. Prefer local/dev/test environments and seeded test records; confirm any stateful test records and clean them up via the UI/API where possible. Prefer testing against development API environments.
- **Restore the device:** Any runtime permission, network toggle (airplane mode/Wi-Fi/data), font scale, or orientation change used during verification must be restored before finishing. Note anything that could not be restored.
- **Read-only observation is not enough:** Actually exercise the planned flows/states within the approved scope; do not mark scenarios pass from reading code alone.

---

## Instructions

Follow Phases 1-5 in order.

### Phase 1: Understand Changes & Draft Verification Plan

1. **Detect the change set and intent:**
   - **Git repository**: run `git status --short`, `git diff --stat`, and `git diff` (or `git diff HEAD~1` if already committed).
   - **Not a git repository**: use the scope the user describes, or inspect recently modified files (excluding `node_modules`, `.expo`, build caches, `android/`, `ios/` generated output) and note in the report that detection was file-based.
   - Check any linked plan (`docs/plans/*.md`), mobile understanding brief (`docs/understanding/*-mobile.md`), issue, or conversation context so you verify the **intended UI contract**, design spec, and Android verification matrix.
   - Compare the brief's `Existing module impact` table against the plan's impact map: every module the brief marks `changes in module` must be verified live in that module (new rows/cards/actions/sheet entries + cross-module handoff), and `untouched` modules must be regression-checked. If the plan defers/omits a confirmed-flow touchpoint without recorded developer approval, report it as a scope mismatch instead of silently passing.
   - Confirm whether the plan requires a **native rebuild** (new permission, native module, or config change) before live verification.
2. **Run fast static pre-flight checks** (if configured in the repo): `npx tsc --noEmit`, `npm run lint` (scope to changed paths where practical), `npm test` if a test script exists:
   - Fix or report pre-flight failures before starting live verification.
   - Record any pre-existing repo-wide lint/test baseline separately; do not attribute unrelated legacy failures to this change.
3. **Draft a Verification Plan:**
   - Affected screens/sheets/routes, flows, roles, states, and design-spec expectations.
   - Concrete scenarios:
     - **Happy path:** expected screen/sheet flow, visible result, success feedback.
     - **Auth and permissions:** unauthenticated login/redirect behavior; role-based visibility/disabled/hidden actions per signed-in device session (note display-only vs backend authoritative); Android runtime permission granted, denied, and permanently denied/blocked behavior.
     - **Validation and boundary cases:** required/missing/invalid inputs, min/max/date windows, disabled/submitting states, missing expected data fallback.
     - **UI states:** loading (initial/refetch), empty, error/network failure, offline/airplane mode, no-permission, partial data, success/confirmation.
     - **Device behavior:** Android hardware back (clean and dirty form), keyboard avoidance, safe areas, font scaling, small screen, orientation if supported, app background/resume and restart where relevant.
     - **Console and logs:** no new `ReactNativeJS` errors/unhandled rejections, `AndroidRuntime` crashes, or Metro warnings from the changed flow; no unexpected failed requests.
     - **Existing-module touchpoints:** for every module marked `changes in module` in the brief/plan, exercise the new entries/actions and the cross-module handoff there, not only the new section.
     - **Regression:** adjacent existing screens/flows the change could affect, including modules marked `untouched`.
   - **Evidence and cleanup/rollback plan** for any test records created via the UI (delete/undo via UI/API, or note if no delete path exists) and for any device settings changed during verification.

---

### Phase 2: Check Predefined Tools & Confirm with User

1. **Verify required tools and device state:**
   - Confirm `adb` is available (`adb version`) and a device/emulator is connected (`adb devices` shows `device`). If missing, stop and ask the user to connect/start one. Confirm the app package/build and Metro dev server (ask the user or check the running app).
   - Confirm the signed-in account/role on the device; ask the user to sign in or switch accounts on the device themselves if needed; never ask for credentials or OTP codes.
   - Note device details: `adb shell getprop ro.build.version.release`, `adb shell wm size`, `adb shell wm density`.
2. **Confirm with the user (keep it brief and scannable):**
   - Present the Verification Plan: device/emulator and app build, screens/sheets/flows, roles/states/device conditions (permission denial, offline, font scale), evidence to capture, and cleanup/device-restore plan.
   - Ask for clarification on any unclear expected behavior, roles, seed data, or test records.
   - Confirm any stateful, destructive, or device-setting steps (creating/deleting test records, revoking permissions, toggling airplane mode, changing font scale) before executing.

---

### Phase 3: Execute Live Verification

1. **Android checks (via `adb` or connected Android MCP):**
   - Execute the planned flows on the device; record exact observed results per scenario. Use `adb shell input tap/text/swipe/keyevent` with coordinates/selectors from `adb shell uiautomator dump`, or ask the user to perform a manual step when UI automation is ambiguous.
   - Capture screenshots as evidence (`adb exec-out screencap -p > .tmp/verify-mobile/<id>.png`, only if `.tmp/` is gitignored; otherwise reference observed screen notes) and UI hierarchy dumps where useful.
   - Exercise all planned roles/states/device conditions; where a role/session/device condition cannot be accessed, stop and ask the user or mark the scenario `NOT VERIFIED` with the reason (never pass it silently).
   - For permission scenarios, use the real OS dialog flow where possible (grant/deny in the dialog). For deterministic re-tests of denial, `adb shell pm revoke <package> <permission>` is allowed and must be restored with `pm grant` (or by resetting the app's permissions in system settings) before finishing.
   - For offline scenarios, toggle airplane mode or Wi-Fi/data off via `adb shell cmd connectivity airplane-mode enable` or the system quick settings, verify the offline/retry behavior, then restore connectivity and verify recovery.
2. **Logs, console and network checks (via device tools):**
   - Capture `adb logcat` around each flow, filtered to relevant tags (for example `adb logcat ReactNativeJS:V AndroidRuntime:E *:S`) and check Metro logs for errors, unhandled rejections, React warnings, failed requests, or unexpected requests caused by the changed flow.
   - Verify UI state matches the expected data/result and that errors/failures are surfaced to the user (no silent failures, blank screens, or frozen loading states).
3. **States, device behavior and accessibility checks:**
   - Verify loading/empty/error/offline/no-permission/permission-denied/validation/submitting/success behavior per the plan's Android matrix.
   - Verify Android hardware back behavior, keyboard behavior, and font scaling/small-screen behavior where listed in the matrix.
   - Do a TalkBack/label smoke check where feasible (at least verify key controls expose labels/roles in the UI dump and touch targets meet the plan's requirements); note what could not be checked.
4. **Cleanup:**
   - Delete or roll back any test records created during verification via the UI or approved API path; note any records that could not be cleaned up.
   - Restore the device: permissions, network/airplane mode, font scale, orientation, and navigation state.

---

### Phase 4: Fix & Re-Verify Loop (Max 3 Attempts)

If any scenario in Phase 3 fails:

1. **Classify the failure first:**
   - **Environment/auth/tool block** (device disconnected, Metro down, expired session/OTP needed, missing browser/Android tool, no backend/seed data, dev build needs native rebuild): **do not edit code**; stop and ask the user to resolve it.
   - **Code bug**: proceed to diagnose and fix.
2. **Diagnose:** Inspect the device screenshot/UI hierarchy, logcat, Metro logs, network responses, and code to pinpoint the root cause. Fix timing/race issues at the root rather than retrying flaky checks.
3. **Check boundaries before editing:**
   - **Auto-fix** clear implementation bugs within the current change's scope.
   - **Stop and ask the user** if the fix requires an API/backend contract change, a new dependency/library, a new shared component/design-system/state decision, a new permission/native module/config change requiring a rebuild, touches unrelated modules, changes permissions/business rules, or changes the approved design spec.
   - **Never** weaken, skip, or relax a verification check or Android scenario to make it pass.
4. **Fix and pre-flight:** Apply the fix, then re-run static checks (`npx tsc --noEmit`, `npm run lint`, tests). If the app needs a Metro reload or dev build rebuild and credentials are required, ask the user to restart/rebuild/relaunch it.
5. **Re-verify:** Re-run the failed scenario **plus** affected scenarios from the Verification Plan to confirm no regressions.
6. **Retry cap:** Repeat up to **3 attempts** per issue. If it still fails after 3 attempts, stop and report the failure and what was tried.

---

### Phase 5: Cleanup and Report

1. **Cleanup:** Delete or roll back any test records created during verification; restore permissions/network/font scale/orientation; confirm the app/device is left in a clean state.
2. **Report:**
   - **Scope verified:** files, screens/sheets, roles, states, device conditions, and flows covered.
   - **Tools and environment used:** Android device/emulator (model, Android version, screen size/density), `adb`/Android MCP, app build/dev client and Metro, signed-in role/session (confirming zero secret exposure).
   - **Results table:** scenario (including Android matrix IDs where applicable), `PASS`/`FAIL`/`NOT VERIFIED`, attempts taken, and observed evidence (screenshot path/summary, UI dump summary, logcat/Metro summary, visible result).
   - **Fixes applied** (if any): what failed initially, what was changed, and confirmation that the re-test passed.
   - **Issues remaining:** exact reproduction steps, observed errors/logs/screenshots for any unresolved failures or unverified roles/checks.

## Examples

```text
Scenario UI-3 (Report an issue sheet, Customer, offline submit, emulator):
1. adb: connected emulator, Android 15, signed-in customer session; airplane mode enabled.
2. Walked Orders -> Order Details -> Need help? -> Report an issue; filled item and photo, tapped Submit.
3. Observed: draft kept on screen, inline retry shown, no duplicate submission; logcat clean;
   screenshot: .tmp/verify-mobile/ui-3-offline.png. Connectivity restored -> retry submitted once. -> PASS
```

```text
Scenario UI-2 (Camera permission denied):
1. adb shell pm revoke com.linengrass.linengrassapp android.permission.CAMERA.
2. Opened sheet -> Add photo -> Observed inline guidance with Open settings; gallery picker still worked.
3. Evidence: .tmp/verify-mobile/ui-2-denied.png; restored permission with adb shell pm grant ... -> PASS
```

```text
Scenario UI-5 (Hardware back on dirty sheet):
1. Entered draft -> adb shell input keyevent 4.
2. Observed discard confirmation; Cancel kept draft -> PASS (screenshot .tmp/verify-mobile/ui-5-back.png).
```

## Limitations

- Cannot start emulators/dev builds or sign in when private credentials/OTP are required; the user must start the device/dev build/Metro and sign in in their own environment.
- Never falls back to `curl`, `httpie`, ad-hoc fetch scripts, DOM-only tests, Jest-only claims, Expo web preview, or `.env` inspection if Android tools are unavailable.
- Auto-fix loop is capped at 3 attempts per issue and excludes unapproved API/contract, design-system, dependency, permission/native-module/config, or business-rule changes.
- Live Android verification does not replace `verify-backend` when changes also touch backend APIs/DB; use both for full-stack changes.
- Scenarios requiring a role, account, device state, or seed data not accessible on the connected device are reported `NOT VERIFIED`; they are never assumed to pass.
- Android-first: iOS behavior is out of scope for this skill unless a plan explicitly includes it with its own tooling.

## Troubleshooting

- **Error:** `adb devices` shows no device or `unauthorized`.
  **Cause:** Emulator not started, USB debugging not enabled/authorized, or wireless debugging disconnected.
  **Solution:** Stop and ask the user to start the emulator/device and authorize debugging; never proceed claiming live verification.
- **Error:** App shows login/OTP screen or cannot reach the dev API.
  **Cause:** Expired session or dev server/Metro not running.
  **Solution:** Classify as an environment/auth block, do not edit code, and ask the user to sign in or start Metro themselves.
- **Error:** Changed native code/permissions do not take effect on the device.
  **Cause:** Expo Go or an outdated dev build cannot load new native modules/config.
  **Solution:** Report as a build block; ask the user to rebuild/install the dev build (for example `npm run android` or an approved EAS dev build) before re-verifying.
- **Error:** A scenario needs a role or seeded record the device session cannot access.
  **Cause:** Signed-in account lacks that role or no test data exists.
  **Solution:** Ask the user to provide a session/role/seed on the device; otherwise mark the scenario `NOT VERIFIED` with the reason; never pass it silently.
- **Error:** Screenshot/evidence files appear in `git status`.
  **Cause:** `.tmp/` is not gitignored or evidence was saved elsewhere.
  **Solution:** Save evidence only under a gitignored `.tmp/verify-mobile/` (or keep notes only), remove untracked artifacts, and never stage evidence files.
- **Error:** Network, permission, or font settings were changed during verification.
  **Cause:** Offline/permission/accessibility scenarios require toggling device state.
  **Solution:** Restore every setting before reporting; if restoration failed, say so explicitly in the report.
