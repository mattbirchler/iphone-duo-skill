# Field notes

Observations from the SDK or runtime that help explain gaps and discrepancies
in Apple's documentation.

Rules for adding a note: only what you actually observed, with the date, the
Xcode and iOS versions, and how you observed it. Mark guesses as guesses. When a
later version changes the behavior, update the note instead of stacking a new
one on top. Ask the user before editing this file from inside another project's
session.

## Tooling

- **2026-11-18, Xcode 27.2 (27B52), iOS 27.1 Simulator (24A94401).** An
  isolated Duo simulator reported the same display IDs and resolutions as
  below. With the hinge reporting `.closed`, the outer capture showed a
  SwiftUI test app with a trailing vertical toolbar, and the inactive inner
  capture was black.
- **2026-12-05, same setup.** After a fresh boot, `enumerate` also listed
  Screen ID 2 `TVOut`, 4 `Wireless`, and 5 `Resizable`. IDs 1 (`LCD`, outer)
  and 3 (`LCD-1`, inner) were unchanged. Pick displays by name, not by count.
- **2026-09-19, Xcode 27.1 (27A9269), iOS 27.1 simulator.** The iPhone Duo
  simulator exposes both displays to `simctl io`. `enumerate` showed Screen ID 1
  `LCD` at 1398 x 2034 (outer) and Screen ID 3 `LCD-1` at 2007 x 2853 (inner).
  Confirmed by screenshot: with the device closed, display 1 showed the running
  app with vertical bars on the trailing side, and display 3 was solid black.
- **Same setup.** `simctl io booted screenshot` without `--display`, and with
  `--display=internal`, both capture the inner display. With the device closed
  that is a black image. Always pass `--display=<id>`.
- **Same setup.** `simctl` has no subcommand for pose, fold angle, or open and
  close (`simctl help` lists none; `simctl ui` only has appearance, contrast,
  and content size). Poses are changed in the Device Hub window. The macOS
  process name is `DeviceHub`.

## Docs

- **2026-12-05, Xcode 27.2 (27B52).** The pages for `XCUIHinge`,
  `XCUIHinge.angle`, and `XCUIDevice.hinge` give "Xcode 16.3" as their only
  availability, while the Xcode 27.3 beta release notes introduce the class as
  new. `grep -r XCUIHinge` over `XCUIAutomation.framework` in the iPhoneOS and
  iPhoneSimulator platforms of Xcode 27.2 finds nothing. Guess: 16.3 is where
  the XCUIAutomation module itself first shipped.
- **2026-12-05.** Apple's reserved-region pages now agree that a query returns
  only active regions unless it passes `includeInactive`. The September wording
  ("regardless of whether they are currently active") is gone, and the runtime
  check below confirms the current wording. The division discussion says a fold
  is active when the device is "partially open or closed". The closed check
  below found no division region on the outer display.

## Runtime behavior

- **2026-12-05, Xcode 27.2 (27B52), iOS 27.1 Simulator (24A94401).** A
  SwiftUI test app built with the iOS 27.2 SDK logged its toolbar and reserved
  regions. Poses were set in Device Hub. Results come from screenshots via
  `simctl io --display` and the app's log. No items were tapped.
  - **Text-only toolbar items.** The toolbar held a text-only `Cancel`
    (`.cancellationAction`), a text-only `Done` (`.confirmationAction`), a
    text-only `Plain` (`.topBarTrailing`), and `Share` with a symbol. Closed
    (outer display, portrait), partially open, and fully open (inner display,
    951 x 669 pt): the title and all three text items stayed visible in a
    horizontal bar at the top. Only `Share` moved into the vertical bar on the
    trailing edge. A sheet on the outer display showed the same split. On the
    inner display the sheet went to the leading half when partially open and
    to the center when fully open. In both cases all items, including `Share`,
    sat in a horizontal bar and `toolbarVerticalEdge` was `nil`. Not covered:
    overflow with many items, closed landscape, the inner display in portrait.
  - **Reserved regions.** SwiftUI's `GeometryProxy` and UIKit's `UIView`
    returned identical regions in every pose. The default query never returned
    an inactive region.
    - Closed, outer display (466 x 678 pt): no division region, even with
      `includeInactive`. Two active occlusions, 37 x 37 and 84 x 170 pt, at the
      trailing top corner.
    - Partially open (book fold): an active division 40 pt wide down the
      center of the inner display (x = 456). One active occlusion,
      84 x 120 pt, at the trailing top. `includeInactive` added the inner
      camera (58 x 37 pt) with `isActive == false`.
    - Fully open: the default query returned no division. `includeInactive`
      returned the same fold frame with `isActive == false`.

- **2026-11-18, Xcode 27.2 (27B52), iOS 27.1 Simulator (24A94401).** A
  SwiftUI app with `UIApplicationSupportsMultipleScenes` enabled displayed
  `supportsMultipleWindows == true` with the hinge reporting `.closed`.
  In a fresh launch, `openWindow(id:)` displayed a second `WindowGroup` on the
  same outer display. A separate UIKit activation request also created a
  second scene in the logs. This differs from the outer-display restriction
  Apple describes in its [multiple displays and scenes talk](https://developer.apple.com/videos/play/tech-talks/111464/).
  Physical Duo behavior remains unverified.
