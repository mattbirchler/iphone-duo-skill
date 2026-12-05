# Validating on the iPhone Duo simulator and device

Build, run, and exercise the relevant flows on Duo. Compare the visible UI,
available actions, and preserved state against the intended behavior.

## 1. Build and launch

Use Xcode 27.1 or later with an installed runtime that supports the iPhone Duo
simulator. Check the SDK, runtime, device type, and instance separately.

```bash
xcodebuild -version
xcrun --sdk iphoneos --show-sdk-version
xcrun simctl list runtimes
xcrun simctl list devicetypes | grep -i duo
xcrun simctl list devices available | grep -i duo
```

If the device type and a compatible runtime are installed, create an instance
in Device Hub or with `xcrun simctl create "iPhone Duo" "iPhone Duo" "<runtime-id>"`.
Copy the instance's UDID. Use it throughout to target the same simulator when
other simulators are booted. Prefer the project's existing build and run workflow.

```bash
DUO_UDID="<instance UDID>"
# Use the project's scheme and select -workspace where applicable.
xcodebuild -project App.xcodeproj -scheme App \
  -destination "platform=iOS Simulator,id=$DUO_UDID" \
  -derivedDataPath build/duo build

xcrun simctl bootstatus "$DUO_UDID" -b
xcrun simctl install "$DUO_UDID" build/duo/Build/Products/Debug-iphonesimulator/App.app
xcrun simctl launch "$DUO_UDID" com.example.App
```

## 2. Screenshots for both displays

Enumerate the current simulator's displays before choosing a capture target.

```bash
xcrun simctl io "$DUO_UDID" enumerate | grep -E "Screen ID|Name:|Pixel Size"
#   Screen ID: 1  LCD    {1398, 2034}   outer display
#   Screen ID: 3  LCD-1  {2007, 2853}   inner display

xcrun simctl io "$DUO_UDID" screenshot --display=1 outer.png
xcrun simctl io "$DUO_UDID" screenshot --display=3 inner.png
```

Use the IDs from your own enumeration. Capture the display active in the pose
being tested. If the image is black, check that you chose the active display
and that the app is visible in Device Hub. Xcode 27.2 also documents that
captures can stay black for a few minutes after boot. Retry once the display
appears. [Xcode 27.2 release notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-27_2-release-notes)

## 3. Changing poses

Use the rotate and Closed, Partially Open, or Open buttons below the bezel in
Device Hub. Hold Option while dragging the angle slider for a specific angle.
The public `simctl` commands in Xcode 27.2 have no fold control. Use available
GUI automation or coordinate the relevant poses with the user when a pose
check is essential. Record the pose and result for each runtime check.
[Apple's Device Hub guide](https://developer.apple.com/documentation/xcode/interacting-with-your-app-in-device-hub)

### Automating fold transitions in UI tests

Apple introduced hinge-angle control in Xcode 27.3 beta. Verify that the
selected Xcode exposes `XCUIHinge` and that the test destination is a
compatible iPhone Duo simulator. With Xcode 27.2, use the Device Hub pose
controls above.
[Xcode 27.3 beta release notes](apple/documentation_xcode-release-notes_xcode-27_3-release-notes.md#ui-automation)

The `XCUIHinge` API pages list "Xcode 16.3" as their availability. Go by the
release notes and the selected Xcode instead: Xcode 27.2 ships without the
class. See [field notes](field-notes.md#docs).

In the UI test, get the optional hinge from `XCUIDevice.shared.hinge`.
Skip the fold-specific case if the destination returns `nil`. Set
`hinge.angle` in radians and assert the resulting layout or app state after
the transition. On physical hardware, opening a closed hinge
programmatically fails the test. Exercise that transition by hand.
[`XCUIDevice.hinge`](apple/documentation_xcuiautomation_xcuidevice_hinge.md) ·
[`XCUIHinge`](apple/documentation_xcuiautomation_xcuihinge.md) ·
[`XCUIHinge.angle`](apple/documentation_xcuiautomation_xcuihinge_angle.md)

## 4. Clicking through the UI

Pick whatever this session can actually do:

- **GUI automation tool available:** click in the Device Hub canvas. A click is
  a tap, click-and-hold is touch-and-hold, drag is drag.
  Xcode 27.2 documents that VoiceOver, Accessibility Inspector, and similar
  tools can fail to report Duo screen content through Device Hub. Use visual
  interaction or a physical device when that limitation affects the check.
- **XCUITest:** run relevant existing UI tests with
  `xcodebuild test -destination "platform=iOS Simulator,id=$DUO_UDID"`.
  Confirm the pose used by the test session or
  [set it in the test](#automating-fold-transitions-in-ui-tests).
- **Deep links and launch arguments:** `xcrun simctl openurl "$DUO_UDID" myapp://...`
  or launch arguments can jump straight to a screen for a screenshot. This
  checks layout but not interaction.
- **Nothing available:** hand the user a short, numbered click-through script
  and ask for screenshots or observations. Then report the results as theirs.

## 5. The pass to run

For each pose, walk **every screen, sheet, popover, and menu** you touched, plus
the app's main flows.

| Pose | What to look at |
| --- | --- |
| Closed, outer display, portrait | Bars vertical on the side? Every toolbar action reachable, either visible or in overflow? Anything under the camera corner? Text-only items missing? |
| Closed, outer display, rotated | Same again. Layout uses the width. |
| Open flat, portrait | Standard horizontal bars. Regular-width layout kicks in. Extra hierarchy level shown where intended. |
| Open flat, landscape | Bars vertical again. Split view columns sensible. Hero images run under the bar. |
| Partially folded, both orientations | Keep important content and tap targets clear of the fold. Check placement of presentations and arrangement panes. |
| Transition open to closed and back, mid-task | State survives: scroll position, selection, text being typed, a presented sheet, playback. No relaunch-style reset. |
| Split View multitasking on the inner display | Test both sides. The app works in its narrower window and respects safe areas independently on each edge. |
| Dynamic Type at a large size, and right-to-left | Bars still usable. Reserved region logic still correct in RTL (vertical bars do not flip sides; mirrored region frames do). |

In each affected flow, tap actions from the vertical bar or overflow as they
appear. Open and dismiss affected presentations and check the result of each
action.

### Expect, then observe

Before each check, write down one line of what the code should produce ("Done
is pinned trailing, so it should sit near the top of the vertical bar, under
Back"). Then look. Record the result either way. When they differ:

1. Re-read the Apple page in `apple/` for that API.
2. Add a temporary log or on-screen debug label to see the real values
   (size class, `toolbarVerticalEdge`, the reserved regions and their
   `isActive`, the arrangement `ViewState`).
3. Fix the code, or correct your understanding and say so in the report.
4. Remove the debug output.

If the platform genuinely behaves differently from the docs, tell the user and
offer to record it in this skill's `references/field-notes.md` so the next
session starts from it.

## 6. When you cannot fully validate

- **No iPhone Duo simulator:** use the resizable simulator, iPhone Mirroring on
  macOS 27, or iPad multitasking to exercise geometry and size classes. Report
  which Duo-specific poses, bars, or regions still need verification.
- **Physical device:** preferred when the user has one connected, and required
  for camera work since the simulator has no camera. `xcrun devicectl list
  devices` shows what is paired. Device Hub cannot use the device's camera or
  microphone while it mirrors the screen, so camera flows are driven on the
  device by the user.
- **Cannot build at all:** fix that first if it is in scope. Otherwise stop
  calling the work validated.

Whatever was not exercised gets listed in the final report under a plain
heading such as "Not verified at runtime", with the reason. Never write "works
on iPhone Duo" for something you only read.
