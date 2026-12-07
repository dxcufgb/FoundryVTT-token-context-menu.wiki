# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional and records only counts, true/false values and fixed ids. It never records token, actor or user names, button labels, status effect ids, token images or filter text.

**Snapshot**

- `isGM`
- `hud`: `rendered`, `menuActive`, `menuShown`
- `guestMenuOpen`
- `openSub`: `palette`, `dxtcm-follow` or `dxtcm-ride`
- `filterUsed`, `selectedTokens`, `observing`
- `lastBuild`: HUD and integration entry counts, guest
- `integrations`: for lively, trails, follower and rideable, `active` and `apiOk`
- `integrationErrors`: `failed`, `callFailed`, `last`
- `distance`: `hovering`, `labelShown`
- `counters`: `builds`, `emptyCloses`, `entryRuns`, `guestOpens`, `statusToggleFailed`

**Breadcrumbs**

- `hud.render` (enabled, newToken, selected), `hud.close`
- `menu.build` (HUD and integration counts, guest, openSub), `menu.empty` (guest)
- `menu.entry`: the source `hud` / `integration`, the HUD `data-action` id, right-click
- `menu.sub.open`: sub, children, statuses, filter
- `palette.status` and `palette.statusFailed` (overlay), `palette.press` (status, right-click, action)
- `guest.open`; `guest.close`, with the reason `hudOpened` / `tokenChanged` / `tokenDeleted` / `canvasTearDown` / `clickOutside` / `escape` / `reopen`; `guest.skip`, with the reason `noEntries` / `noHudLayer`
- `integration.call` and `integration.callFailed`: the integration `lively` / `trails` / `follow` / `ride`, and the op (`callFailed` also the error type, never its message); `integration.fail`: the integration and the error type
