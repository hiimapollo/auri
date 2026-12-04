# Auri — Changelog

> Release notes below preserve the supplied Prism 0.8.x release record. The product is now presented as Auri; historical artifact names and checksum values are retained as recorded.

## [0.8.4] — 2026-12-04 — Experience Overhaul

**Artifact:** `Prism-0.8.4-x86_64.AppImage`  
**SHA-256:** `81faa92c190732f6804fbd6cc4679a3321dcacc20b577328331aa27af879e606`  
**Platform:** Linux x86_64 · KDE Plasma (Bazzite) · AppImage

### Fixed

- Restored the renderer source tree from the 0.8.3 source snapshot after fourteen renderer files were lost during the previous build. The restored tree was verified against the authoritative snapshot before packaging.
- Added startup probes and packaged-AppImage smoke checks to confirm the shell mounts without triggering the crash guard.

### Added — Focus Mode

- Immersive full-window playback with large artwork, ambient halo, synchronized karaoke lyrics, transport controls, volume, and energy-ribbon seek bar.
- Enter through the rebindable `F` shortcut, Now Playing's Focus button, or the command palette. `Escape` exits Focus Mode.
- Focus Mode and Now Playing are mutually exclusive.
- Shared karaoke logic now powers the lyrics panel, Now Playing, and Focus Mode. Word-level highlighting is used when enhanced LRC timestamps exist; otherwise line-level synchronization is used. Reduced-motion settings suppress the halo animation.

### Added — Energy ribbon

- Now Playing and Focus Mode seek bars show a time-aligned waveform learned from live playback.
- Audio analyser samples are stored per track in a 40-track LRU cache. Unplayed sections remain an honest baseline until playback reaches them.
- Falls back to the classic seek rail when waveform data or the audio graph is unavailable. The dock scrub bar is unchanged.

### Added — Dock Studio

- New dock popover provides playback speed (0.5–2.0×), pitch preservation, equalizer enable/presets, output-device selection, and sleep timer.
- Output-device selection uses `setSinkId`, refreshes on device changes, persists the choice, and reapplies it at startup.
- Sleep timer options: 15, 30, 45, 60, and 90 minutes. During the final 15 seconds, playback volume fades smoothly before playback pauses; the user's volume is restored afterward.
- Active timer displays a live countdown chip in the dock and can also be controlled from the command palette.

### Added — Robustness

- Root renderer error boundary displays a recovery card with error details, retry, and reload actions instead of silently leaving a blank window. Existing library, playlist, and settings data remain on disk.

### Changed — Theme Studio

- Accent choices now use live miniature player preview cards, including custom themes and custom colors.
- Background presets remain visible even when the default background is selected. Applying a preset selects the appropriate style and highlights the active preset.

### Localization

- New user-facing strings are included in French, Russian, and Simplified Chinese. The diagnostic crash-guard card remains English-only; missing translations fall back to English.

### Verification recorded for 0.8.4

- `npx tsc --noEmit` and `npm run ui:build` passed.
- CDP-driven QA: **27/27 checks passed**, with zero renderer JavaScript errors.
- Engine suite passed except for the documented build-sandbox stream-URL resolution limitation.
- Server smoke suite: **25/25 passed**.
- Packaged AppImage boot smoke confirmed version 0.8.4, shell mount, dock, and Studio button; engine binary matched the build output.

### Known limitations

- Energy ribbon learns from live playback; it does not decode the full track in advance.
- Sleep timer is session-scoped and does not currently offer an end-of-track mode.
- Output-device names may remain unavailable until Chromium grants capture permission; unnamed devices are labelled generically.
- Stream-URL resolution remains blocked in the build sandbox by the provider's datacenter-IP bot check; this is an environmental limitation.
- Crash-guard diagnostics are English-only.

---

## [0.8.3] — 2026-12-03 — Customization, Layout & Feature Completion

- Added Green, Blue, Red, Orange, Pink, Purple, and Multicolor accent presets plus a custom accent picker.
- Added custom solid, gradient, and uploaded-image backgrounds with blur, darkness, strength, and curated presets.
- Added snap sidebar positioning on the left, right, top, or bottom, drag-to-snap, Expanded / Compact / Icon-only modes, and persistent sidebar sizing.
- Completed the Now Playing two-panel layout and added real loudness normalization where stream analysis permits.
- Expanded French, Russian, and Simplified Chinese translations across the main application surfaces.
- Added per-playlist public/private permissions backed by server ACL checks.
- Added dock height/layout and Mirror / Orbit visualizer options.
- Added smart queue move/remove controls and a listening statistics dashboard.
- Improved search suggestions, local playlist results, search history, account/guest flow, and mini-player presentation.
- Fixed layout, dialog stacking, server connection, theme-picker, and sync-server persistence issues.
- Recorded verification: TypeScript and UI builds passed, 12/12 views rendered without JS errors, server smoke 25/25, and packaged AppImage smoke passed.

## [0.8.2] — 2026-12-03 — Listen Together, Import Everything

- Added the self-hosted Prism Sync server, accounts, friends, presence, Jams rooms, and playlist share links.
- Added YouTube Music and Spotify playlist import with review-before-save workflows.
- Added a Web Audio pipeline with 10-band EQ, mono downmix, playback speed, pitch preservation, crossfade, and similar-track autoplay.
- Added word-level karaoke lyrics using enhanced LRC timestamps and optional Genius lookup with the user's own API key.
- Added system tray integration, mini-player reopen action, initial localization support, and a real data-erasure workflow.
- Fixed dialog/toast refresh, session synchronization, Spotify playlist URL handling, duplicate imports, and import timeout behavior.

## Earlier releases

See the original project release records for 0.8.1, 0.8.0, and the 0.7.x redesign series. The detailed historical record supplied for this update documents Linux x86_64 AppImage releases only.
