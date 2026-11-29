# NERO — Latest Changelog

This changelog covers the newer NERO updates only. It intentionally excludes NERO 1.1.0 changes.

## Appearance and themes
- Added the Mint, North, and AMOLED themes.
- Added a customizable NERO theme palette.
- Made North more visually distinct from Aero Silver.
- Updated theme styling across Games and Movies so those views follow the selected NERO theme.
- Removed retired appearance settings and moved the Aero theme to the bottom of the theme list.

## NERO AI
- Added Gemini model switching.
- Improved model descriptions and thinking-level controls.
- Moved model controls into the AI chat settings.
- Updated the available model list to current Gemini models.

## Browser and navigation
- Added browser tab saving and restoration across refreshes.
- Improved restored-tab URL validation.
- Added keyboard tab activation and switching improvements.
- Updated NERO app-address handling so internal NERO pages open without being sent through the proxy.
- Refreshed the home shortcuts.

## Proxy and connectivity
- Improved Scramjet startup by waiting for service-worker page control before proxying.
- Improved proxy transport reconnection after idle periods and refreshes.
- Avoided starting the proxy until a proxied website is opened.
- Fixed the loading overlay when a proxy connection is already ready.
- Added Wisp provider health checks and automatic failover.
- Set the provider order to Railway → Fly.io → Render.
- Retained the custom Wisp server option and added page-level failover for blank or suspended pages after 25 seconds.

## Games and workspace
- Expanded Games and Movies into the full NERO workspace.
- Fixed game initialization and stale app assets.
- Synchronized Movies theme styling with NERO.

## Verification notes
- Gamepad support is not claimed here; permission configuration alone does not confirm that gamepads work.
- Automatic Wisp failover was tested on NERO DEV before the production release.
