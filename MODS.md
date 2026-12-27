# Fork notes (`djcristi/stats`)

This file lives only on the fork (`master` branch) so it does not conflict with upstream `README.md` during automated rebases.

## Automated release pipeline (`.github/workflows/mods-release.yaml`)

- **Schedule:** `cron: '17 * * * *'` (hourly; GitHub Actions may delay or skip ticks under load). Also triggered by pushes to `mods` (via `mods-trigger.yaml`) and `workflow_dispatch`.
- **Primary job (`release`):** runs on `macos-latest` (arm64). When GitHub reports capacity constraints, this job is cancelled after ~15m with 0 steps.
- **Fallback job (`release-intel`):** runs on `macos-15-intel` whenever `check` succeeds, `skip != 'true'`, and `release` did not succeed (`!cancelled() && needs.check.result == 'success' && needs.check.outputs.skip != 'true' && needs.release.result != 'success' && needs.release.result != 'skipped'`).
  - It explicitly selects the newest installed Xcode via `ls -d /Applications/Xcode*.app | sort -V | tail -1` and `sudo xcode-select -s "$LATEST_XCODE/Contents/Developer"` (`Xcode_26.3.app`, SDK `macosx26.2`).
  - The default `Xcode_16.4.app` (SDK `macosx15.5`) fails on `Modules/RAM/readers.swift` (`vm_statistics64_data_t` has no member `swapped_count`).
  - SDK `macosx26.2` passes `swapped_count` and requires the `CWPHYMode.mode11be` compatibility commit on `mods` (`@unknown default: return self.rawValue == 7 ? "802.11be" : "unknown"` in `Modules/Net/readers.swift`).
- **Sync job (`sync-master`):** runs on `ubuntu-latest` after `release` or `release-intel` succeeds (or `release` is skipped) and rebases `master` onto `upstream/master`.
- **Note on workflow status:** when `release` is cancelled by runner capacity and `release-intel` succeeds, the overall GitHub Actions run status still shows `failure` even though the release is published and `mods` / `master` are updated.

## Verified releases built via `release-intel`

- `v3.1.5-mod-r1` — run `51528448908` (`2026-12-24T07:06:31Z`)
- `v3.1.6-mod-r1` — run `52123946231` (`2026-12-27T15:02:35Z`)

## Fork-only behavior to preserve on rebases

- **`Modules/Net/readers.swift`:** keep `CWPHYMode` matching `802.11be` via `self.rawValue == 7` inside `@unknown default:` so older macOS SDKs (`macosx26.2` on `macos-15-intel`) keep compiling.
- **`Stats/Supporting Files/Info.plist`:** upstream bumps `CFBundleVersion` on releases; the workflow automatically takes upstream's file and injects `ModRevision` at build time.
- **Versioning / tags:** `<upstream-tag>-mod-r<N>` (e.g. `v3.1.6-mod-r1`).
