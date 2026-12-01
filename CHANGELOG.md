# Changelog

Notable changes to Privateer are documented here.

## [0.4.3] - 2026-11-30

### Added
- check if ExifTool is present
- Add links in placeholders

## [0.4.0] - 2026-11-30

### Added
- Allow edit and add metadata
- Add key shortcuts for better navigation
- Introduce menu with policy, license and instruction
- Add offline static map
- All extensions (for graphic files) handled by ExifTool are handled by Privateer
- Rearange components to get more screen for results
- Improve files names list (GPS signature and small view)

## [0.3.0] - 2026-11-25

### Added
- Copy for removed file can be done
- Show system metadata
- Block removing readonly metadata
- Information about application version
- Checkboxes for better filtering metadata
- Mark tags which could reveal private data (GPS + time)

## [0.2.3] - 2026-11-21

### Added
- Handle PNG files
- View is independent on Ligh/Dark mode

## [0.2.3] - 2026-11-20

### Added
- Add tabbed view for scan results
- Add file preview
- GPS coordinates can be copied to clipboard
- Speed up scanning multiple files

## [0.2.2] - 2026-11-18

### Added
- Better UX for waiting for scan many files
- Use ExifTool to get file's tags

### Removed
- dependencies to MetadataExtractor

### Fixed
- Now all EXIF tags can be removed

## [0.2.1] - 2026-11-17

### Added
- Better showing dialog
- Remove specified metadata from file

### Fixed
- Handle polish letter in files' pathes
- Handle file when it path was typed

## [0.2.0] - 2026-11-16

### Added
- Use ExifTool as external app for removing tags
- Remove specified metadata from file

### Known issues to fix
- Polish letter in paths blocks removing
- Can not remove EXIF tags containing slash

## [0.1.4] - 2026-11-13

### Added
- Better UI for browse scan results
- Button for reveal file in file explorer
- Add progress bar scan multiple files with STOP button

## [0.1.3] - 2026-11-11

### Added
- Initial release of the Privateer desktop app.
- Provide Windows and Linux release packages.