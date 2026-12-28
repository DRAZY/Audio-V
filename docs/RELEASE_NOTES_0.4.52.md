# Audio-V v0.4.52 — Security maintenance

Audio-V v0.4.52 resolves the open dependency advisories in the updater and
build/test tooling. Oracle Engine verdict rules, evidence semantics, and user
workflows are unchanged.

## What changed

- `semver` is pinned to 7.8.6 throughout the dependency tree, including the
  copy used by `electron-updater`. This resolves GHSA-rfgr-cjwv-66j6
  (CVE-2026-137201), a potential regular-expression denial of service in
  untrusted version-range parsing.
- Development-only `axios` is updated from 1.20.0 to 1.23.0, resolving
  GHSA-6746-99mh-37fc and GHSA-26pv-57r2-4g6r.
- The `app-builder-lib` `minimatch` override is updated to 11.0.10, resolving
  GHSA-3924-r96c-gp9w in the packaging toolchain.
- The versioned defect register was re-audited; it contains no unresolved P0
  or P1 defects.

## Updating to this version

From 0.4.50 on, Audio-V shows a notice when this release is available.
**Update now** installs it and restarts by itself on signed macOS builds and
the Windows installer. The Windows portable build opens the release page.
0.4.48 and 0.4.49 need one manual download, as described in the 0.4.50 notes.

## Verification

- Dependency audit reports zero known production vulnerabilities.
- The full source, native package, and release-candidate gates pass before
  publication.
- GitHub macOS, Windows, cross-platform parity, dependency review, and CodeQL
  checks pass before release preparation.

## Packages

- `Audio-V-0.4.52-mac-arm64.dmg` — macOS Apple Silicon
- `Audio-V-0.4.52-mac-universal.dmg` — macOS Universal
- `Audio-V-0.4.52-win-x64.exe` — Windows installer
- `Audio-V-Portable-0.4.52-x64.exe` — Windows portable

Both macOS DMGs, and the app inside them, are signed with the DRAZY Developer
ID and notarized by Apple. Windows builds are still unsigned. Verify package
checksums with `SHA256SUMS.txt` and follow `docs/UNSIGNED_INSTALLATION.md` for
Windows first-launch steps.
