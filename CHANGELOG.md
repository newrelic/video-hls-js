## 2.2.0 (2026-12-02)
- **chore: Add codeowners**
- **chore: add npm-release deployment environment to publish job**
- **chore: add release integrity verification steps to README (#37)**
- **chore: Add s3 upload file**
- **chore: add scheduled CDN integrity monitor (#31)**
- **chore: pin GitHub Actions to commit SHAs, add Dependabot and npm provenance**
- **chore: read workflow inputs from environment variables**
- **chore: remove environment from caller jobs — moved to video-core-js (#41)**
- **chore: remove name from uses job in s3-upload.yml (#40)**
- **chore: restructure release flow — tag only, delegate release creation to video-core-js (#30)**
- **chore: Update version**
- **chore: update video-core-js SHA pin to include environment fix (PR #141) (#42)**
- **chore: update video-core-js SHA pin to latest master (#39)**
- **chore: bump actions/create-github-app-token**
- **chore: bump the github-actions group with 2 updates (#35)**
- **feat: Google IMA DAI ad tracking for hls.js (#34)**

## [2.1.1](https://github.com/newrelic/video-hls-js/compare/v2.1.0...v2.1.1) (2026-10-30)

### Changed

- **Video Core:** Updated the bundled `@newrelic/video-core` dependency to v5.1.1 and pinned it to this exact version (previously `^5.1.0`), so every build uses the same core release.
- **Dependency pinning:** `dependencies` and `devDependencies` are now pinned to the exact versions already resolved in `package-lock.json`, so a fresh install no longer picks up newly published releases of build tooling.

## [2.1.0](https://github.com/newrelic/video-hls-js/compare/v2.0.1...v2.1.0) (2026-10-26)

### New features

- Added `VegaTracker`, an HLS.js tracker for Amazon Vega (Kepler / Fire TV class)
  devices. Import it via the new `@newrelic/video-hls/vega` subpath entry point.
  `VegaTracker` extends `HLSTracker` and routes telemetry through the
  connected-device pipeline instead of the browser pipeline. Ships as both CJS
  and ESM.

### Bug fixes

- Corrected the tracker name reported by `VegaTracker` from `'vega-hls'` to
  `'hls'` so that the `trackerName` attribute in New Relic events matches the
  expected value.

## [2.0.1](https://github.com/newrelic/video-hls-js/compare/v2.0.0...v2.0.1) (2026-09-30)

### Bug fixes

- Fixed `getSrc()` returning the browser's temporary `blob:` URL instead of
  the actual manifest URL once HLS playback started. The tracker now reads
  the URL from the underlying Hls.js instance, so the real manifest URL is
  reported consistently during playback.

## [2.0.0](https://github.com/newrelic/video-hls-js/compare/v1.0.1...v2.0.0) (2026-09-22)

### New features

- **`/browser` subpath export:** A `@newrelic/video-hls/browser` entry point is
  now available that excludes unused Vega/connected-device code, reducing bundle
  size for browser consumers. A `browser.js` filesystem shim is also included for
  bundlers that don't honor the `exports` field.
- **Named export:** `{ HLSTracker }` is now available as a named export alongside
  the existing default export on both the root and `/browser` entry points.

### Improvements

- **`@newrelic/video-core` updated to 5.1.0**, which includes TypeScript
  declaration files, upstream bug fixes, and dependency patches.

## [1.0.1](https://github.com/newrelic/video-hls-js/compare/v1.0.0...v1.0.1) (2026-07-15)


### Bug Fixes

* align tests with updated tracker behavior ([73d4071](https://github.com/newrelic/video-hls-js/commit/73d407174d6742232fc51f5173f37debefd15312))
* instrumention version and tracker rectified ([9dadc5c](https://github.com/newrelic/video-hls-js/commit/9dadc5ce8f08f2fa892bb8ec9c275ad91596213b))

# CHANGELOG
