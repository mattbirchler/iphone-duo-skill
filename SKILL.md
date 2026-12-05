---
name: iphone-duo
description: >-
  Audit, adapt, or validate iOS apps for iPhone Duo, Apple's foldable iPhone.
  Use for the inner and outer displays, fold poses, hinge input, vertical
  toolbars or tab bars, ArrangementView or UIArrangementViewController,
  reserved regions, and AVCaptureDeviceDirectionCoordinator or capture
  accessories. Use when adapting iOS layouts based on
  screen bounds, device idiom, or orientation for Duo. Verify API signatures
  and availability against the Apple references and the project's SDK.
---

# iPhone Duo

iPhone Duo moves an app between a compact outer display and a larger inner
display. The same app also resizes in Split View. Build with the **iOS 27.1
SDK or later** for edge-to-edge windows and system vertical bars. Verify each
API's availability separately from the app's deployment target. The local
Apple references were refreshed on 2026-12-05.

## References

| Reference | When to read |
| --- | --- |
| [Layout and resizing](references/layout-and-resizing.md) | Start here for readiness audits, flexible sizing, scene lifecycle, Split View, and hinge input |
| [Vertical bars](references/bars.md) | Navigation, toolbar, tab bar, overflow, or sheet placement work |
| [Arrangement and reserved regions](references/arrangement-and-reserved-regions.md) | Two-pane or overlay layouts, custom full-screen content, folds, or camera occlusions |
| [Camera](references/camera.md) | AVFoundation or AVKit capture, camera switching, or capture accessories |
| [Testing](references/testing.md) | Builds, Device Hub, screenshots, fold transitions, and UI tests |
| [Field notes](references/field-notes.md) | Troubleshooting the simulator or checking observations tied to specific toolchains |

Search `references/apple/` for declarations and availability before using a
Duo API. When a declaration is missing, fetch the specific page or inspect
the SDK's headers and Swift interfaces. Populate an empty cache with
`python3 scripts/fetch-docs.py`. The SDK selected for the build
determines which symbols compile. Apple's [preparation guide](https://developer.apple.com/iphone-duo/prepare/)
also describes the optional App Resizability skill bundled with Xcode.

## Workflow

1. Identify the target, framework, SDK, deployment target, and affected screens.
   Use the scope the user requested. For an audit, deliver findings with source
   locations, the observed impact, and a proposed fix. For a targeted change,
   focus the audit and validation on the affected flows.
2. For a project-wide review, run `scripts/audit.sh /path/to/project` from this
   skill's directory. Inspect candidate matches in context and walk the
   affected layouts, toolbars, and presentations in code. Verify effective
   build settings when source files give an incomplete picture.
3. When practical, reproduce the current behavior on Duo before editing.
   Prioritize clipped or unreachable controls and state lost on transitions.
   Continue the static audit or implementation if runtime access is unavailable.
4. Prefer system containers, bars, and presentations. Size from the current
   container. Use arrangement views for fold-aware two-piece layouts and
   query reserved regions where custom layout needs them. Keep the current
   deployment target and guard newer APIs with their documented availability.
   For captures, use camera direction and keep the preview and session
   responsive to changes in pose.
5. Build and exercise the affected flows using [the testing guide](references/testing.md).
   Check relevant poses, display transitions, and Split View. Tap the affected
   controls in the bar or overflow where they appear. Capture the active
   display explicitly. Camera switching and accessory behavior require a
   physical Duo for verification.
6. Report what changed, which configurations and interactions were exercised,
   and any checks still pending. Distinguish simulator results, physical
   device results, and compile-time checks.

## Refresh the Apple references

The Apple documentation cache is generated locally from DocC JSON. Commands
are relative to the skill directory.

```bash
python3 scripts/fetch-docs.py --check
python3 scripts/fetch-docs.py
python3 scripts/fetch-docs.py /documentation/swiftui/arrangementviewstyle
```

Use the first command to compare the cache with Apple, the second to populate
or refresh it, and the third to print one page. When maintenance changes a
source, review the rendered diff and update the matching curated guidance.
Add new DocC paths to `scripts/sources.txt` when they support the workflow.
