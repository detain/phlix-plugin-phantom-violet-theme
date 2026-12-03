# Changelog — phlix-plugin-phantom-violet-theme

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
Semantic Versioning. `plugin.json`'s `version` is the shipped marker. This file
was created on 2026-12-02 by the S-themes-12 theme-family convention step — the
sample theme is the reference holder of this history surface — so every later
change in this repo has a readable home beyond the git log. The 1.0.1 release
marker had no changelog record anywhere until this seed (finding
phlix-themes-014); git `b484cde` was its sole record and is transcribed below.

## [Unreleased]

## [1.0.1] — bumped 2026-10-29 (`b484cde`), tagged 2026-11-02

### Changed
- `plugin.json` version `1.0.0` -> `1.0.1` to unblock the catalog roll-forward
  channel: the phlix-plugins release entry was frozen at the stale pre-guard
  1.0.0 artifact (ref `2ca39c5`, artifact sha256 `73adf9bb`), and a release row
  is replaced only when a newer semver tag carries a higher manifest version —
  while the manifest still declared 1.0.0, a tag at HEAD could never displace
  that row, so the installable channel served the pre-hardening tree forever.
  The class docblock `@since 1.0.0` is history prose and stays. Measured at the
  bump: phpunit 38 tests / 452 assertions OK. (git `b484cde`; changelog gap
  recorded here 2026-12-02 per phlix-themes-014.)
- The annotated `v1.0.1` tag was cut in the 2026-11-02 estate theme-tag wave,
  peeling to `c4d47ab` (repo tip at tag time, 2026-10-30 — the W-min150 minors
  cluster). This repo has no `v1.0.0` tag: `v1.0.1` is its first-ever tag and
  carries the catalog release entry.

## [1.0.0] — 2026-08-07 (`2902a3a`)

### Added
- Initial release: Phantom Violet theme plugin (`2902a3a`, 2026-08-07), built on
  the estate's reference `ui-theme` plugin shape (`ThemeSourceInterface`).
  Everything between the initial commit and the 1.0.1-era remediation wave is
  recorded in the git log.
