# Layout and resizing

See Apple's [preparation guide](https://developer.apple.com/iphone-duo/prepare/)
and the [iPhone Duo HIG](https://developer.apple.com/design/human-interface-guidelines/designing-for-iphone-duo).

## The device, in one paragraph

iPhone Duo folds. It has a compact outer display (used when closed) and a large
inner display (used when open). The outer display is wider and shorter than
other iPhones. Each display has its own front camera: the outer one sits in a
corner and is always visible; the inner one is behind the display and hidden
until the camera is active. The device can be closed, fully open, partially
folded (like a book, flat on a table, or standing on an edge), and rotated in
any of those. Content moves between displays as the pose changes. Two apps can
also share the inner display with Split View multitasking, so your app can show
up at many sizes.

## Requirements

1. **Build with the iOS 27.1 SDK or later** for edge-to-edge layouts and
   system vertical bars. The iOS 27.0 SDK lets the window resize into most of
   the inner display while leaving the status-bar area outside the window.
   The iOS 26 SDK and earlier use a more constrained compatibility layout.
   Check the SDK used for the build independently of the deployment target.
2. **The app must resize.** If it already works on iPad, on Mac, or in iPhone
   Mirroring, it is most of the way there.
3. **Prefer system containers**: split views, tab bars/tab views, navigation
   stacks, arrangement views. They already handle the outer display, the fully
   open and folded inner display, and camera occlusions.
4. **Size views relative to their container**, never to fixed iPhone dimensions.
5. **Do layout math from the scene or containing view's bounds**, never from
   screen dimensions.
6. **UIKit: use Auto Layout** so views are resizable.
7. **Branch on the space the window has.** Use `horizontalSizeClass`,
   `verticalSizeClass`, or the current container aspect ratio. A size class is a
   layout trait and can change as the window folds, rotates, or enters Split
   View. Recheck regular-width layouts previously shown only on iPad.
8. **UIKit: use automatic trait tracking or `registerForTraitChanges`**, not the
   deprecated `traitCollectionDidChange(_:)`. Reading a trait inside
   `layoutSubviews()` (and the other supported methods) makes UIKit re-run it
   when that trait changes. See `apple/documentation_uikit_automatic-trait-tracking.md`
   and `apple/documentation_uikit_adapting-your-app-when-traits-change.md`.
9. **Use layout margins and safe area insets.** Safe areas are asymmetric on
   iPhone Duo, because bars sit on one side. In Split View multitasking the
   other app's controls are on the opposite edge, so respect safe areas on both
   sides.
10. **Same functionality in every pose and on both displays.** Controls may
    overflow and content may move or resize, but nothing may become unreachable.
    Keep element state the same when the app moves between displays.
11. **Keep the information hierarchy.** It is fine to show one more level on the
    inner display (Mail shows list or message when closed, both when open).
12. **Avoid extreme layout changes while folding.** Move only what has to move
    to stay visible and tappable. In grids, prefer an even number of columns so
    content divides cleanly at the fold.
13. **Games**: locking to portrait or landscape is allowed, but fill the screen
    in every pose. Keep text and control sizes consistent when resizing. Prefer
    changing aspect ratio over letterboxing or pillarboxing. If bars are
    unavoidable, put artwork in the padding.

## What to look for when auditing

| Smell | Why it is a problem | Replace with |
| --- | --- | --- |
| `UIScreen.main.bounds`, `UIScreen.main.nativeBounds`, or a cached screen size | The window changes size during a session | Current view or scene bounds, `GeometryReader`, `onGeometryChange`, Auto Layout |
| `UIScreen.main.scale` | The display backing the current window can change | `traitCollection.displayScale`, SwiftUI's `displayScale` environment value |
| `UIWindow(frame:)`, `UIApplication.shared.keyWindow`, `UIApplication.shared.windows` | Not tied to the scene whose size changes, and ambiguous once the app has several scenes | `UIWindow(windowScene:)`, `view.window`, `view.window?.windowScene` |
| `UIDevice.current.userInterfaceIdiom == .phone` (or `.pad`) choosing a layout | Apple says not to use idiom for layout | `horizontalSizeClass` / `verticalSizeClass` |
| `UIInterfaceOrientation`, `UIDevice.current.orientation`, `.isLandscape`, `.isPortrait` choosing a layout | Apple says not to use orientation for layout | Size classes and container size |
| Hardcoded widths or heights that match a phone screen (320, 375, 390, 393, 402, 414, 430, 440, ...) | Fixed iPhone dimensions | Container-relative sizing |
| `traitCollectionDidChange(_:)` | Deprecated, called for every trait change | Automatic trait tracking, `registerForTraitChanges` |
| Frame-based manual layout in UIKit without `layoutSubviews` recalculation | Does not resize | Auto Layout |
| Custom sheets, popovers, or modals positioned by hand | Land in the fold, do not move for it | System sheets, alerts, context menus (they move for the fold automatically) |
| `UIRequiresFullScreen = YES` | With the iOS 27 SDK or later on iOS 27, legacy full-screen compatibility can produce discrete resizing | Verify effective plist and build settings, then migrate using [TN3192](https://developer.apple.com/documentation/technotes/tn3192-migrating-your-app-from-the-deprecated-uirequiresfullscreen-key) |
| Portrait-only iPhone app assumes a portrait-shaped window | The system can resize the window on the inner display and in Split View while honoring supported interface orientations | Fix the layout to respond to available space. Preserve the orientation policy unless the task calls for changing it |

For scene-backed UIKit windows use `UIWindow(windowScene:)`. If code needs
actual screen information, read `view.window?.windowScene?.screen` when used.
Recompute sizes during layout or geometry updates. Check whether full-bleed
media crops essential content in a wider window.

Related, from TN3210 (iPhone Mirroring, which Apple lists as related because the
same resizing work applies): `UIApplicationSupportsIndirectInputEvents` must not
be `NO`; custom sheets need `allowedScrollTypesMask` on their pan recognizer;
`deviceOwnerAuthenticationWithBiometrics` fails under Mirroring, use
`deviceOwnerAuthenticationWithBiometricsOrCompanion`. These are not iPhone Duo
requirements. Report them separately and at lower priority.

## Hinge state

For interactive effects that follow the fold. Layout should not depend on this:
use size classes, arrangement views, and reserved regions for layout. All
iOS 27.1. Verbatim pages: `apple/documentation_swiftui_view_onhingechange_isenabled.md`,
`apple/documentation_uikit_uihingeinteraction.md`, `apple/documentation_uikit_uihinge.md`.

| | SwiftUI | UIKit |
| --- | --- | --- |
| Observe | `.onHingeChange(isEnabled:) { oldContext, newContext in }` | `view.addInteraction(UIHingeInteraction { interaction, update in })` |
| Value | `newContext.hinge`, a `DeviceHinge?` | `update.hinge`, a `UIHinge?` |
| Status | `.closed`, `.partiallyOpen`, `.fullyOpen` | `.unknown`, `.closed`, `.partiallyOpen`, `.fullyOpen` |
| Angle | `hinge.angle`, an `Angle` | `hinge.angle`, a `CGFloat` in radians |

- The hinge is **optional**. It is nil on hardware without one, and in UIKit when
  the interaction leaves a hierarchy that provides hinge updates. Always handle
  nil, so the same code runs on every iPhone.
- Prefer `status` over `angle` for coarse state. The system controls the update
  rate and precision. Use hinge updates for effects or other direct input.
  Arrangement and reserved-region changes arrive with the layout pass.
- SwiftUI sends the initial context and later changes. Turning `isEnabled` off
  sends one final nil hinge if the last context contained one. Re-enabling
  delivers the current context if a hinge is available.

## Split View and multiple scenes

An app can participate in Split View with another app using its existing
window. Check the scene lifecycle and both sides of Split View for any Duo
readiness audit. Adding a second window from the same app is a separate feature.

- Apple describes new-window creation on the inner display for apps
  configured for multiple scenes. Provide an in-window route for the outer
  display. Keep navigation and transient state per scene and document identity.
- UIKit can offer `UIWindowScene.ActivationAction` in a menu. The system handles
  its availability and can show an alternate action. For a programmatic
  request use `UIApplication.activateSceneSession(for:errorHandler:)` with
  a `UISceneSessionActivationRequest` and handle failure.
- For SwiftUI, check `supportsMultipleWindows` before using `openWindow`.
  Treat it as a capability hint. A closed iOS 27.1 simulator reported
  `true` and accepted the request. Verify availability and the in-window
  route on a physical Duo. See [field notes](field-notes.md).

See [Apple's multiple displays and scenes talk](https://developer.apple.com/videos/play/tech-talks/111464/)
for the Duo-specific behavior. Declarations and the multiple-scenes plist
key are cached under `apple/`.
