# HANDOFF — ThoxWarRoom

## Current state (2026-11-22)

- `main` at `a3a8452` — "chore(release): bump build to 10 (TestFlight clock reset)" on top of `f485e124` (Merge PR #10).
- Version 4.2.0, build **10** on both platforms (the repo uses one shared `CURRENT_PROJECT_VERSION` in `project.yml`; both targets inherit it).
- TestFlight: iOS build 10 (`7a7b71fe-ad75-4a33-a0e1-1c49dfebe04b`) and macOS build 10 (`cfc2157b-e138-4894-9ee0-e509b904ab6f`) are VALID, `usesNonExemptEncryption=false`, assigned to the internal group "THOX AI LLC Internal" and IN_BETA_TESTING. Uploaded 2026-11-22; TestFlight expiry ~2027-02-20.
- This ship was a clock reset only: no source changes beyond the build-number bump. It replaced iOS build 9 (would have kept the Nov 27 expiry) and macOS build 6 (expired 2026-11-23).

## Tests

- Baseline at `f485e124` (2026-11-22, Tommy's Mac): macOS scheme 126 tests / 0 failures, iOS scheme 126 tests / 0 failures, both `TEST SUCCEEDED`. The build-10 delta is the version string only.

## How to ship the next build

1. Bump `CURRENT_PROJECT_VERSION` in `project.yml` (single shared counter), commit as `chore(release): bump build to N`, push to `main`.
2. On Tommy's Mac: run `~/.config/thox/keychain_unlock.sh` in the same session as the builds (signing fails with `errSecInternalComponent` otherwise; a detached session loses the unlock).
3. The fleet `xcodebuild` wrapper requires DerivedData on VibeStore: pass `BUILD_DIR=/Volumes/VibeStore/<date>/thoxwarroom-buildN/macos` to `scripts/build_macos_appstore.sh` and `BUILD_DIR=.../ios` to `scripts/build_ios.sh`. Both scripts archive, export, and upload via altool using `ASC_API_KEY_ID` / `ASC_API_ISSUER_ID` / `ASC_API_KEY_P8` (map from `~/.config/thox/appstoreconnect.env` names `APPLE_API_*`).
4. Verify in App Store Connect, in this order: buildUploads state COMPLETE with empty errors, build processingState VALID, then assign to "THOX AI LLC Internal" (312308e3-a3d6-4dbf-bc08-c7c1be6081e5) and confirm internalBuildState IN_BETA_TESTING. Export compliance is pre-set by `INFOPLIST_KEY_ITSAppUsesNonExemptEncryption: NO` in `project.yml`.

## Notes

- Launch proof for build 10: iOS simulator (iPhone 17) first screen captured (Private workspace surface, branded error/retry state on a fresh unconfigured install); macOS archive app launched and registered as a foreground app (process + LaunchServices evidence; Mac GUI pixel capture over SSH is unreliable on this machine).
- Ship record: Sadie's workspace `thoxwarroom-clockreset-20261122/SHIP_RECORD.md`.
