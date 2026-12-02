# Changelog

This file records the important changes to `accesskit-rs`.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- The build script no longer adds the `usr/lib/swift/macosx` directory of the Xcode toolchain as an rpath. That directory does not contain the Swift runtime libraries. The build script still searches it for the static Swift compatibility libraries ([doom-fish/screencapturekit-rs#171](https://github.com/doom-fish/screencapturekit-rs/issues/171)).
- The README tells how to build an `x86_64` binary for macOS 11.0. With the default `x86_64` target, macOS 10.12, the binary loads the Swift runtime through `@rpath` and stops at launch ([doom-fish/screencapturekit-rs#171](https://github.com/doom-fish/screencapturekit-rs/issues/171)).

## [0.2.0] - 2026-10-26

### Changed

- Use `accesskit` 0.25.2 and `accesskit_consumer` 0.39.2. Public AccessKit types are not compatible with version 0.1.
- Use `TreeInfo` for tree metadata.
- Use `NodeRef` and `FullNodeId` from `accesskit_consumer`.
- Require Rust 1.87 or later, as AccessKit requires.

## [0.1.1] - 2026-10-26

### Fixed

- Build the Swift bridge with the default SwiftPM build engine and use its reported product directory.

## [0.1.0] - 2026-10-23

### Added

- `SubclassingAdapter`, which gives an AccessKit tree to `AppKit` through an `NSView` or the content view of an `NSWindow`. It changes the class of the view at run time.
- `Adapter`, for an `NSView` subclass that implements the accessibility functions of the view itself.
- `QueuedEvents`, which posts the accessibility notifications and the live region announcements of a tree update.
- `add_focus_forwarder_to_window_class`, which sends the focus request of a window class to its content view.
- A Swift element for each AccessKit node. It implements the `NSAccessibility` protocol: roles, subroles, labels, values, frames, focus, selection, rows, tabs, links, text ranges, attributed text and actions.
- The `01_window` example.
- The functions are the same as in `accesskit_macos` 0.26, with two differences. `Adapter::hit_test` takes the screen point as two `f64` values. `Role::Heading` has the role `AXHeading`.
