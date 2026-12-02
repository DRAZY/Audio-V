# Audio-V v0.4.51 — Security and dependency maintenance

Audio-V v0.4.51 updates Electron and the libraries behind report export, and
patches security advisories in the build toolchain. Oracle Engine v12 verdict
rules and evidence semantics are unchanged.

## What changed

- Electron 45.5.0, which carries the latest Chromium and Node.js security
  fixes for the 45 line.
- pdfkit 0.21.0 (PDF reports) and docx 9.16.1 (Word reports). PDF and Word
  exports read the same as before.
- Patched advisories in the tools used to build Audio-V: minimatch
  (GHSA-cf2h-pxjq-68xw), cross-spawn (GHSA-ghv9-86vm-4v8m) and node-tar
  (19 advisories, fixed in tar 8). These run only while the app is built and
  are not part of the installed app.

## Updating to this version

From 0.4.50 on, Audio-V shows a notice when this release is available.
**Update now** installs it and restarts by itself on signed macOS builds and
the Windows installer. The Windows portable build opens the release page.
0.4.48 and 0.4.49 need one manual download, as described in the 0.4.50 notes.

## Verification

- Dependency audit reports zero known vulnerabilities.
- All 214 automated tests, type checking, production build, accessibility,
  responsive layout, update notice, native corpus, Oracle worker, defect, and
  manual-acceptance checks pass.
- GitHub macOS, Windows, cross-platform parity, dependency review, and CodeQL
  checks passed before release preparation.

## Packages

- `Audio-V-0.4.51-mac-arm64.dmg` — macOS Apple Silicon
- `Audio-V-0.4.51-mac-universal.dmg` — macOS Universal
- `Audio-V-0.4.51-win-x64.exe` — Windows installer
- `Audio-V-Portable-0.4.51-x64.exe` — Windows portable

Both macOS DMGs, and the app inside them, are signed with the DRAZY Developer
ID and notarized by Apple. Windows builds are still unsigned. Verify package
checksums with `SHA256SUMS.txt` and follow `docs/UNSIGNED_INSTALLATION.md` for
Windows first-launch steps.
