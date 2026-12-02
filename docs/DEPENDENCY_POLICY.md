# Dependency update policy

Most security alerts on Audio-V hit the tools that build and test the app
(electron-builder, Vite, Vitest and their dependencies), not code that ships
in it. Those fixes go to `main` and ship with the next normal release. Only
changes to what users actually run trigger a release on their own.

## What needs a release

| Dependabot group | What it covers | After merging |
|---|---|---|
| `electron-security` | Security fixes for Electron | Release soon |
| `electron` | Routine Electron updates, which ship Chromium and Node.js inside the app | Release soon when the Electron notes list security fixes, otherwise with the next normal release |
| `security-runtime` | Security fixes for `dependencies` (docx, pdfkit, music-metadata, electron-updater, jszip, vue) | Release soon |
| `security-development` | Security fixes for build and test tools | Merge only. Ships with the next normal release |
| `routine-runtime`, `routine-development` | Minor and patch updates | Merge only. Ships with the next normal release |
| `actions-maintenance` | GitHub Actions used by CI | Merge only. Never part of a release |

A build-tool advisory can still justify a release if it could change what
ends up in the packages, for example a compromised packaging step. Judge that
from the advisory, not the severity label.

## Cadence

- Version updates arrive monthly. Security updates arrive as soon as GitHub
  publishes an advisory.
- Every PR runs the full CI gate (macOS, Windows, parity, dependency review,
  CodeQL) before merging, whatever the group.
- `npm audit --omit=dev` is part of `npm run verify`, so a release cannot go
  out with a known advisory in shipped code.

## Overrides

`package.json` `overrides` pin patched versions where upstream has not caught
up:

- `tar` 8.x for app-builder-lib and node-gyp (node-tar advisories are fixed only
  in 8.x). Remove it when electron-builder depends on tar 8.
- `minimatch` 11.0.9 for app-builder-lib.

Check these whenever electron-builder is updated, and drop any that upstream
now covers.
