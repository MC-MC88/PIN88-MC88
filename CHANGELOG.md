# Changelog

All notable changes to Pin88. The format follows [Keep a Changelog](https://keepachangelog.com), and versions follow [Semantic Versioning](https://semver.org).

## [Unreleased]

## [1.0.0] - 2026-12-01

### Added
- Installable PWA with a real service worker and offline support
- IndexedDB storage, automatic migration from localStorage, and a reminder after 30 days without a backup
- Import of browser bookmark files from Chrome, Edge, Firefox and Safari
- English, French and Arabic, with right-to-left layout
- Multi-select to move or delete several bookmarks, and drag and drop onto folder tabs
- Pinned bookmarks and sorting by newest, A to Z or most used
- Rename and delete folders
- Undo after deleting
- Dark theme that follows the system on first launch
- Native share sheet for sending a folder
- Colored letter tiles when a favicon is unavailable
- Open Graph tags and a social preview image

### Changed
- Splash screen shortened from 10 seconds to 1.4 seconds, shown once per session
- Edit and delete buttons are now visible on touch screens
- Uploaded icons are cropped to a square

### Fixed
- Pressing Enter on a button no longer triggers a save
- Links that are not http or https are rejected

### Removed
- The service worker built from a blob URL, which browsers never accepted

## [0.1.0] - 2026-04

### Added
- First release: bookmark grid, folders, search, two themes, JSON import and export, and folder sharing
