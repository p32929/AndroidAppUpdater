# Changelog

What changed in each version of AndroidAppUpdater, newest first. Versions come from the git tags; 1.0.1 and 1.0.2 also have GitHub releases.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Docs: README rewritten in plain English, with a new share and support footer and a "You might also like" row of other apps. The hire and sponsor text was removed.

## [2.0.0] - 2026-11-16

### Added

- A built-in Material update dialog that shows the new version and what's new, and follows the app's theme in light and dark mode.
- Forced updates: with `"cancellable": false` the dialog has no "Later" button.
- Docs: light and dark screenshots, a Sponsor button (Buy Me a Coffee) and a support section in the README.

### Changed

- Rewritten in Kotlin with a modern build and JitPack setup; it still works from Java.

### Fixed

- Status bar icons and padding in the sample app.
- Docs: dead payment and contact links in the README.

## [1.0.2] - 2019-07-15

### Changed

- The callback is now `onJsonDataReceived`, and it also hands you the whole JSON, so you decide what to show.
- The JSON field `forceUpdate` is now `cancellable`.

### Fixed

- Minor bugs.

## [1.0.1] - 2019-05-29

### Added

- Initial release: read an update JSON file you host anywhere and get told only when a newer version is available.
