# Android Verification Toolkit

Reference cheat sheet for `verify-mobile` and `plan-mobile-ui`. Use these commands to observe and verify the Linengrass Customer App (`com.linengrass.linengrassapp`) on an Android emulator or physical device. Commands are read-only unless marked **stateful**; stateful commands must be confirmed with the user and restored before finishing.

Never read env files or ask the user for credentials, tokens, or OTP codes. The developer starts the dev server and signs in on the device themselves.

---

## 1. Device and session facts (read-only)

```bash
adb devices -l                                                    # connected emulator/device + transport
adb shell getprop ro.product.model                                # device model
adb shell getprop ro.build.version.release                        # Android version
adb shell getprop ro.build.version.sdk                            # API level
adb shell wm size                                                 # physical/logical screen size
adb shell wm density                                              # screen density
adb shell dumpsys window | grep -E "mCurrentFocus|mFocusedApp"    # foreground app/activity (OEM syntax may vary)
```

Record model, Android version, and screen size/density in the verification report.

---

## 2. Running the app (developer-run unless already running)

From the mobile repo (`linengrass-app`, package `com.linengrass.linengrassapp`):

```bash
npx expo start            # Metro dev server; the developer starts this in their own terminal
npm run android           # expo start --android (the repo script manages local env files itself)
```

Notes:
- The repo scripts manage local env files themselves; let the developer run them. Do not inspect or edit env files.
- Native modules and config changes (for example `expo-image-picker` camera behavior) require a **development build**, not plain Expo Go. Rebuild with the repo's approved flow (`npm run build:dev:android` or the Docker builder in the app README) when native config/permissions change.
- If the app shows the login/OTP screen, ask the developer to sign in on the device. Never ask for the OTP.

---

## 3. Screenshots and UI hierarchy

```bash
mkdir -p .tmp/verify-mobile      # only when .tmp/ is gitignored
adb exec-out screencap -p > .tmp/verify-mobile/<scenario>.png
```

- Use `exec-out` (binary-safe), not `shell screencap -p > file`, which can corrupt PNG line endings.
- View the saved PNG to confirm the observed state; reference the path/summary in the report.

```bash
adb shell uiautomator dump /sdcard/window_dump.xml
adb exec-out cat /sdcard/window_dump.xml > .tmp/verify-mobile/<scenario>.xml
```

- The dump lists `resource-id`, `text`, `content-desc` (accessibility label), `class`, `clickable`, `enabled`, and `bounds="[x1,y1][x2,y2]"` for each visible node. Use it to locate tap coordinates and to check labels/roles for accessibility smoke checks.
- If `uiautomator dump` reports an idle/animating error, wait for animations to settle and retry once.
- `/dev/tty` output (`adb exec-out uiautomator dump /dev/tty`) works on some Android versions; prefer the `/sdcard` file for consistency.

---

## 4. Driving the UI (stateful: interacts with the app)

Use coordinates from the latest UI dump, or ask the developer to tap manually if automation is ambiguous.

```bash
adb shell input tap <x> <y>
adb shell input text 'hello%sworld'                     # spaces as %s; avoid special shell chars
adb shell input swipe <x1> <y1> <x2> <y2> <duration_ms> # scroll a list or sheet
adb shell input keyevent 4                              # BACK (hardware back behavior)
adb shell input keyevent 3                              # HOME
adb shell input keyevent 66                             # ENTER / next on keyboard
adb shell input keyevent 111                            # ESC (dismiss keyboard / dialog)
```

- Open a deep link (scheme `linengrassapp` from `app.config.js`; adjust path/params to the real expo-router route):

```bash
adb shell am start -a android.intent.action.VIEW -d "linengrassapp://order-details?id=<id>"
```

- Only exercise read-only or explicitly approved test flows. Confirm any stateful submit/delete with the developer before executing and clean up test records afterward.

---

## 5. Runtime permission scenarios (stateful: restore after)

Find the permissions the app declares (from the implemented app config/manifest, not from secrets):

```bash
adb shell dumpsys package com.linengrass.linengrassapp | grep -A 30 "requested permissions"
```

- Prefer exercising the real OS dialog via the UI (tap Allow / Don't allow) so the app's rationale and denial copy are observed.
- For deterministic re-tests, revoke/grant the runtime permission and re-open the app flow:

```bash
# stateful: record current state first
adb shell dumpsys package com.linengrass.linengrassapp | grep -A 2 "runtime permissions"
adb shell pm revoke com.linengrass.linengrassapp android.permission.CAMERA
# ... walk the denied flow, capture evidence ...
adb shell pm grant com.linengrass.linengrassapp android.permission.CAMERA   # restore
```

- Permanent denial ("Don't ask again" / denied twice) is best reproduced by tapping Deny in the OS dialog when offered; verify the app shows an Open settings path or equivalent fallback. If the OS dialog no longer appears after denial, `pm revoke` alone may not reproduce permanent denial; note what was actually observed.
- Camera and media/storage picker permissions behave differently across Android versions; record the Android version with the result.
- **Never** run `adb shell pm clear com.linengrass.linengrassapp` (it wipes app data and signs the user out) unless the developer explicitly approves it.

---

## 6. Network / offline scenarios (stateful: restore after)

Record the original state and restore it before finishing:

```bash
adb shell cmd connectivity airplane-mode enable     # offline; newer Android
# or: adb shell svc wifi disable && adb shell svc data disable
# ... walk the offline submit/retry flow, capture evidence ...
adb shell cmd connectivity airplane-mode disable    # restore
# or: adb shell svc wifi enable && adb shell svc data enable
```

- Some OEM builds use different connectivity commands; if a command fails, toggle airplane mode/Wi-Fi/data through the system quick settings with the developer's help and note it.
- After restoring connectivity, verify the retry path submits exactly once (no duplicates).
- Also check Metro/API connectivity separately: offline may surface a red screen or network error in dev builds; confirm the app's own offline/error state is what the user sees.

---

## 7. Logs and crash checks

```bash
adb logcat -c                                         # optional: clear buffer before a scenario
adb logcat -d ReactNativeJS:V AndroidRuntime:E ReactNative:V *:S > .tmp/verify-mobile/<scenario>.logcat
adb logcat ReactNativeJS:V AndroidRuntime:E *:S       # live tail while walking the flow
```

- Check for `ReactNativeJS` errors/warnings, unhandled promise rejections, and `AndroidRuntime` crashes (`FATAL EXCEPTION`).
- Metro logs (developer terminal or Metro output) show bundling/runtime warnings; ask the developer for the relevant lines if you cannot see them, and do not claim clean logs without observing them.
- Crash buffer (optional): `adb logcat -d -b crash`.

---

## 8. Device state for accessibility and layout checks (stateful: restore after)

```bash
# Font scaling
adb shell settings get system font_scale           # record current value (usually 1.0)
adb shell settings put system font_scale 1.3       # test larger text
adb shell settings put system font_scale 1.0       # restore recorded value
```

- Orientation: rotate via the emulator controls or `adb shell settings put system accelerometer_rotation 0` + `adb shell settings put system user_rotation 1` (restore previous values). Many screens are portrait-only per `app.config.js`; record what actually changed.
- Small screen: use an emulator with a smaller resolution/profile if available, or note the target device.
- TalkBack smoke check: verify key controls expose `content-desc`/text labels and usable `bounds` in the UI dump; if TalkBack is installed, `adb shell settings get secure enabled_accessibility_services` shows enabled services. Full TalkBack traversal can be done manually with the developer if needed.
- Touch targets: from the UI dump `bounds`, check actionable controls are at least 48dp in both dimensions (convert px to dp with `density` from `wm density`).

---

## 9. Cleanup / restore checklist

- [ ] Restore permissions changed with `pm revoke` using `pm grant` (or re-grant via the OS dialog).
- [ ] Restore airplane mode / Wi-Fi / mobile data.
- [ ] Restore `font_scale` and rotation settings to recorded values.
- [ ] Delete any test issues/records created via the UI or approved API path; note any that could not be removed.
- [ ] Leave the app on a neutral screen (not mid-flow) and do not kill the developer's Metro server.
- [ ] Confirm no evidence files outside a gitignored `.tmp/verify-mobile/` appear in `git status`.

---

## 10. Useful evidence patterns

- One screenshot per scenario: `.tmp/verify-mobile/ui-<id>-<state>.png`.
- One UI dump for accessibility/target checks: `.tmp/verify-mobile/ui-<id>.xml`.
- One logcat slice around failing or stateful scenarios: `.tmp/verify-mobile/ui-<id>.logcat`.
- In the report, cite the evidence path plus a one-line observation (for example: "UI-2 camera denied: inline guidance + Open settings shown; gallery picker still opened; restored with pm grant -> PASS").
