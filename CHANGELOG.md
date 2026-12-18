# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.1.0] - 2026-12-17

### Added
- Default, light, and custom background and accent colors, saved locally.
- App version display and optional startup or manual update checks, with a link to the official download page.
- Optional custom destination names for individual songs, albums, and Spotify playlists.

### Fixed
- Aligned the Add to list, Load, and Import controls with the Spotify input.

## [1.0.2] - 2026-12-16

### Fixed
- The Apple silicon (and Intel) Mac app is now ad-hoc signed, so macOS no longer reports it as damaged or corrupted when installing.

## [1.0.1] - 2026-12-16

### Added
- **Skip song** button: skips the song currently downloading (cancelling its transfer) and continues with the rest.
- The activity status now shows the transfer state (for example "Queued, Remotely") while a song downloads.
- Automatic stall timeout: a transfer that makes no progress for 2 minutes is cancelled and the next candidate is tried.

### Fixed
- The app window opened blank (white screen) in 1.0.0. Upgrade to 1.0.1.
- Ticking or unticking a result no longer scrolls the page back to the top.

## [1.0.0] - 2026-12-16

First public release.

### Added
- In-app Soulseek login using an automatically managed slskd client; credentials are stored with the OS secure storage.
- Search by artist, title and/or album. The search method dropdown decides which fields are required, so a single term works.
- Strict original-version matching (avoids remixes, live and cover versions) with Next/Previous result.
- Album search and artist-only album browsing with paged results (10 per page), Select all / Select none.
- Spotify playlist import that finds each track on Soulseek.
- Audio format preference dropdown (FLAC, WAV, AIFF, APE, M4A, OGG, Opus, MP3) labelled Best/Better/etc., with automatic fallback to the next best option.
- Device profiles: iPod/Rockbox, iTunes and Generic player, with automatic Rockbox detection (including `/Volumes` on macOS).
- Auto-created folders: `Artist - Album` for albums, the playlist name for Spotify imports, or a user-named folder; loose songs go to the root of the chosen folder.
- Playlist (.m3u8) files only when a folder is created.
- Duplicate handling (skip, replace, use existing) with a remember option.
- Progress bar and Force stop for running jobs.
- File format shown on each result.
- Windows (NSIS installer and portable) and macOS (Intel and Apple Silicon DMG) builds from one codebase.

### Changed
- Simplified, cleaner interface; removed unused options.
- Downloads automatically retry the next candidate on failure.

### Fixed
- Progress bar updates correctly.
- Search method and search button now agree on required fields.
- Artist-only album search lists the artist's albums.
