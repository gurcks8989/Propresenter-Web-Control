# Changelog

Release history is tracked here rather than in the application's visible branding.
Versions follow semantic versioning and match the VERSION file and Git tags.

## 0.1.12 — 2026-11-29 (Preview)
- Open the detected latest GitHub release from update settings instead of downloading an HTML file.
- Replace the hosted HTML download link with a releases page link.

## 0.1.11 — 2026-11-29 (Preview)

- Remove the fixed Windows path, file-handle storage, file-write permission UI, and self-overwriting local updater from the current runtime.
- Updates in launcher mode disconnect the controller, then reload the current launcher URL without changing its path.
- Standard HTML downloads now contain the launcher as well. Legacy standalone files show migration guidance instead of attempting to overwrite files.
- Isolated mock tests passed for launcher reload/disconnect guards and library navigation. No live device actions performed.

## 0.1.10 — 2026-11-29 (Preview)

- Use presentation UUIDs consistently for slide thumbnails; reject mismatched library presentation responses and retain library browsing on lookup failures.
- Avoid rebuilding slide images for transport/playlist status changes when visible slide content is unchanged.
- Synchronize the left list with validated active playlist items; find the current presentation in its library when playlist information does not match. Library membership is not proof of execution origin.
- Remove library row play buttons; attach usage instructions directly under library search.
- Isolated mock tests passed for library preview, stale playlist fallback, left-list switching, stable image elements, response mismatch rejection, and launcher/update guards. No live equipment actions; actual browser/device symptoms remain to be verified.

## 0.1.9 — 2026-11-15 (Preview)

- Add a macOS/Windows HTML launcher that fetches a versioned runtime at startup without writing local files. Keeps the local page origin and settings; requires internet access and a compatible published manifest. While connected, new code is not injected automatically. Device network permissions remain browser-dependent.
- Launcher mode hides Windows-specific file authorization settings and reloads through the launcher when applying updates. Isolated mock tests passed for startup, validation failures, and disconnect-before-reload. Actual browser/device behavior remains unverified; no live device actions performed.

## 0.1.8 — 2026-11-11 (Preview)

- Explicitly clicking Apply update now disconnects the web controller and cancels pending requests before applying the update, without sending output-clear or stop commands. The disconnected state is retained; reconnect manually afterward.
- Automatic checks continue to defer updates while connected. Duplicate apply clicks are guarded during file writes and navigation.
- No tests or live equipment actions performed, at the user's request.

## 0.1.7 — 2026-11-11 (Preview)

- Add a localized Export button in the top toolbar: one-slide PNG, all-slide print/save-as-PDF, and plain-text export without group names or slide indices.
- Layer slide and background thumbnails in a single preview. Opaque slide thumbnails may obscure the background; this is not a composited output feed.
- Localize the Live button and presentation status badges.
- Release prepared without running tests or controlling live equipment, at the user's request. Export and preview changes remain untested.

- Add opt-in local file updates before connection for `C:\propresenter_web_control\propresenter_web_control.html`: file-picker consent, persisted file handle, permission checks, downloaded version validation, and reload only after a successful write. User confirmation is required for the selected absolute path because browsers do not expose it. No live equipment testing; Windows browser permission persistence remains to be validated.

## 0.1.6 — 2026-10-18 (Preview)

- Show already-active media from server state; when only media is active, display its thumbnail in the large upper preview. This is not a composited output feed.
- Reorganize the header into four groups, keep connection names on one line, remove the duplicate clock, and default the inspector to macros.
- Close settings on outside click and improve standard/WebKit fullscreen toggling with a constant button label. The reported local-file fullscreen issue remains unverified on the affected browser.
- Add fullscreen toggle (including Escape exit) and direct connection using saved settings.
- Ignore the previous slide index briefly after a successful cue trigger while waiting for server confirmation; resume authoritative state after confirmation, another state change, or a three-second limit.
- Keep viewport scrolling inside panels and trigger media directly from card clicks, respecting read-only mode.

## 0.1.5 — 2026-10-03 (Preview)

- Rename the standalone file to `propresenter_web_control.html`. Keep the existing settings storage key for compatibility.
- Widen the inspector according to the slide aspect ratio on desktop.
- Add a draggable, keyboard-accessible source-list divider with saved height and double-click reset.
- Localize output labels as 청중 / 스테이지 and use filled circles for enabled outputs.
- Replace the native Looks dropdown with a compact menu opening below the button; close on outside click or Escape.

## 0.1.4 — 2026-10-03 (Preview)

- Respect the current slide's API dimensions (thumbnail dimensions as fallback) without stretching the preview to the clear controls' height.
- Remove the preview caption, separate capture controls into a dialog opened from Live, and align Audience, Stage and Looks toolbar controls.

## 0.1.3 — 2026-10-03 (Preview)

- Add persisted update settings (automatic before connection, notify only, or off), bounded pre-connection checks, manual check/apply, changelog and HTML download. Connected sessions never auto-reload; local HTML requires replacement. Failed checks allow connection, and a one-attempt guard prevents reload loops.

- Preview playlist presentations without triggering their first slide; trigger only the explicitly clicked slide, with playlist item validation before execution.

- Localize synthetic demo library, playlist, media and control names plus preview text to the selected language; real user content remains untouched.

- Localize hosted-page banner labels using the selected UI language instead of showing bilingual text.

- Default to English on first launch across the hosted controller, sample demo and standalone HTML; preserve saved language choices.

- Show persistent media execution progress and verify server activation after triggering; distinguish accepted requests from confirmed activation without claiming visible output verification.

- Use white icons for inactive clear buttons, including Clear All and video input; retain red backgrounds for active layers.

- Make the main hosted URL the real controller, with direct connection settings; move the isolated sample demo to an optional link.

- Read actual layer status every second and highlight active clear buttons in red; clear stale slide previews when the slide layer is inactive.

- Restyle toolbar output toggles as status rings, show the current Look beneath its icon, and replace the Live bullseye with a broadcast-wave icon.

- Unlock demo address and port fields, validate and persist their values, and explain that actual equipment connections require Live mode.

- Extend the Clear All button to the full height of the adjacent layer-clear buttons, with its icon centered.

- Add an opt-in live connection page alongside the isolated demo, with editable connection settings, read-only startup, local-network guidance and a standalone HTML download.

- Match the native clear-layer order, use a camera icon for video input, and add a separate Clear All button connected to an all-layer clear group returned by the server (disabled if none exists).

- Poll slides, playback and output status approximately every second and catalogs every 30 seconds; remove toolbar and media refresh buttons.

- Reversed the slide size slider so moving right enlarges thumbnails; renamed its accessible label to Slide size.

- Reorganized the left header into two rows: branding above search, panel toggle and connection status.

## 0.1.2 — 2026-10-03 (Preview)

- Refreshed the public demo to include the wrapped-help-text translation fix.
- Use an English-only Language field label when English is selected. Language names remain self-identifying.
- Default empty connection fields to `localhost` and example port `1025`, without automatically connecting on first launch. Use the port configured in ProPresenter Network settings; 1025 is not a universal default.
- Show the same defaults in demo settings while retaining its isolated mock transport.

## 0.1.1 — 2026-10-03 (Preview)

- Fixed English translation of wrapped static help text in Settings.
- First downloadable GitHub Release; v0.1.0 is retained as the initial source tag.

## 0.1.0 — 2026-10-03 (Preview)

Initial public prerelease. Not all controls have been verified against live equipment.

### Added

- Isolated GitHub Pages demo with synthetic data and blocked external connections.
- Browser-rendered application screenshot and setup documentation.

- Configurable connection retry limits (0–10), connection preflight checks, and explicit disconnect/reconnect controls.
- Embedded favicon and official control icons, with third-party attribution in the README.

- English and Korean UI selection in one HTML file, with saved language preference.
- Library title search with non-triggering previews.
- Bottom media browser and ProPresenter-style Show Controls layout.
- Slide freshness checks and a heuristic guard for possible Bible/temporary views.
- English setup, safety, and API limitation documentation.

### Changed

- Unified library/playlist navigation and added icon-and-text toolbar controls.
- Preserved media card elements and selection across status refreshes; thumbnail and title clicks select without triggering output.
- Made settings action labels reflect connection state and arranged port/retry inputs in one row.

- Replaced common navigation, view, and Show Controls buttons with inline SVG icons, preserving localized tooltips and accessible names. Critical output action labels remain visible.

- Updated the display name to `ProPresenter Web Control` and embedded the user-specified white ProPresenter SVG in the header.

- Split the connection settings into server-address and port fields, retaining compatibility with previously saved combined addresses.

- Removed the visible `Control V9` header label and version number from the browser title.
- Removed the bundled private server address; fresh configurations start disconnected and read-only.

### Compatibility

- The existing `propresenter_control_v9.html` filename and `ppControlV9` storage key remain unchanged to preserve existing links and saved settings. Their legacy suffix is not a release number.
