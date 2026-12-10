# Changelog — phlix-plugin-phantom-violet-theme

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
Semantic Versioning. `plugin.json`'s `version` is the shipped marker. This file
was created on 2026-12-02 by the S-themes-12 theme-family convention step — the
sample theme is the reference holder of this history surface — so every later
change in this repo has a readable home beyond the git log. The 1.0.1 release
marker had no changelog record anywhere until this seed (finding
phlix-themes-014); git `b484cde` was its sole record and is transcribed below.

## [Unreleased]
### S-themes-19 — Dead-alias law, README palette drift guard, lifecycle standard (2026-12-10)

Family test laws ported per S-themes-19. (1) Dead colour-alias law — shipped
payloads must never set the ten alias tokens no shipped SPA rule reads (S228
origin; the S-themes-11 re-census of 2026-12-02 at phlix-ui 14eb7ca8 split the
original thirteen into ten dead and three re-livened; finding phlix-themes-024).
Repos whose suites already carry an equivalent or broader law (sample's
thirteen-name list, obsidian-flame's exact-set alias pin) keep it. (2) A
README-to-payload palette drift guard now re-checks every table and bullet hex
citation in this README against providedThemes(), with theme-id and alias arms
and an anti-vacuity floor pin (finding phlix-themes-025). (3) Lifecycle
standard — subscribedEvents() is pinned with a strict empty-array comparison,
and the remaining always-true assertion sites were replaced with real
postconditions (zero-container-interaction doubles plus state pins). Test-only;
zero token-value moves (colour values are owner-gated).


### S-themes-09 — test.yml checkout refs pinned to full SHAs (2026-12-10)

The two `actions/checkout` refs in .github/workflows/test.yml floated on the
mutable `@v6` tag; both now carry the estate canonical v6.1.0 full-SHA pin
`d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0` — a major-preserving pin,
zero behavior change; workflow-only diff.

### S-themes-02 — phlix-plugin-phantom-violet-theme (bank for closeout CHANGELOG fold)

#### Fixed

- `--text-faint` raised from the 3:1 non-text hint tier to the WCAG 1.4.3 AA
  text floor and lifted `#7c6f87` → `#8679a0`. The token paints
  placeholders and quiet hints at normal body size (`--text-md` / `text-2xs`)
  — SyncPlayModal/CommandPalette placeholders and the auth 'OR' divider
  captions — which is AA text, not a non-text affordance. The old ink
  measured 4.28:1 on `--bg`, below the 4.5:1 floor while passing the repo's
  former 3:1 law. `tests/TokenContrastTest` now enforces
  `testTextFaintMeetsAaAsPlaceholderInkOnTheAuthGrounds` on the traced
  grounds (bg 5.02:1, card surface 4.79:1, input composite 4.84:1), the
  jade/obsidian/mystic pattern; mutation-proven (reverting the hex reddens
  at 4.28:1). README token table carried to match. [phlix-themes-002]

### S-themes-08 — phantom-violet theme
Test-only: unified the family contrast template. tests/TokenContrastTest.php now binds the
WCAG AA laws on the seven shipped grounds, iterates every theme via foreach, pins the
per-theme token census with assertCount, and carries the stated-not-pinned carve-out table
with an anti-vacuity floor pin (--text-faint 4.41/--accent-active 4.16 on --surface-2;
--text-faint 3.87/--accent-active 3.65 on --surface-3). Ported the strict ramp, accent-text
identity and ink-on-every-accent-fill laws. Corrected the false provenance; added the
reconciliation line naming phlix-tokens src/css/colors.css and phlix-ui
src/tokens/contrast.test.ts as co-authorities. Zero token-value moves.

#### fix1 ([S-themes-08-r1] MAJOR cure — test-file docblock wording only)
Re-scoped the carve-out justification to truth: the command-palette placeholder pair
(--text-faint on --surface-2, painted today by phlix-ui src/components/CommandPalette.vue)
is recorded as a KNOWINGLY-SUB-AA painted pair at an owner-frozen value — debt pending the
owner-side token lift — not as an unreachable pair; never-painted rows (raw --surface-3,
pressed-background --accent-active, --text-subtle on --surface-3) keep their original
justification. The s2-faint row is marked inline. Zero token-value moves, zero src hunks,
zero assertion churn (targeted suite counts byte-identical to carrier-era); anti-vacuity
floor pin now reddens if a future owner lift ever clears the pair, forcing the row to be
re-bound. The corrected wording is identical within the ten table-bearing
TokenContrastTest.php headers; void-bloom ships an honest no-carve-out variant.

#### fix2 ([S-themes-08-r2] MINOR-1 forward-fix — bank prose only, zero repo commits)
Bank overclaims cured per verdict prescription: (1) the inline-mark statement is now scoped
truthfully — present only in the four banks whose repos carry the s2-faint row and its inline
mark (jade 4.23, mystic-jade 4.09, phantom-violet 4.41, sample 4.17); the six mark-less
table-bearing banks state that this palette ships no s2-faint row and no inline mark.
(2) The family-wide claim now reads "identical within the ten table-bearing
TokenContrastTest.php headers; void-bloom ships an honest no-carve-out variant".
(3) void-bloom's re-bound clause replaced with "nothing to re-bind here: the palette ships
no carve-out rows at all". Repo files untouched this round: verdict PASS(a)-(f) attests the
fix1 headers honest (CommandPalette.vue :362/:383/:390-391 re-verified at phlix-ui
f07d5abb; grep 'never paints' = 0 in all 11). The fix2 brief's claimed repo-side
targets ("never bound in any ui template" clause, canvas-alias/golden figures 4.29/3.21/2.81,
census-overclaim sentence) grep 0 across all eleven fix1-tip tests/TokenContrastTest.php
files — premises absent, so no header rewrite was owed; landing state for all 11 repos
remains the fix1 shas.

### S-themes-22 — phantom-violet theme
Boundary (non-text) contrast fold for card S-themes-22 / finding phlix-themes-031 (Low):
WCAG 1.4.11's 3:1 floor for the painted boundary roles is bound as law WITHOUT any token
value move — palette value lifts are owner-gated (themes-03 posture), so the measured hairline
posture is pinned as explicit debt with a drift tripwire. --border 1.04..1.35, --border-strong 1.34..1.74.

tests/TokenContrastTest.php (+127): header gains BOUNDARY_ROLES (--border, --border-strong)
and BOUNDARY_DEBT, the per-theme/per-ground measured hairline table (14 rows at 2dp, every
role x ground pair reproducing the template's own contrast math), plus three methods:
- testBorderRolesMeetNonTextContrastUnlessStatedAsHairlineDebt: each pair either meets 3:1 or its
  documented ratio holds within +/-0.02; a lift that clears a floor reddens the row and forces its
  retirement into the positive law (both branches assert, so the law is never vacuous).
- testTheBorderTiersFormAStrictLuminanceRamp: --border-subtle < --border < --border-strong strictly
  by relative luminance, per theme (the sample idiom, now family-wide).
- testColorBorderMirrorsTheBorderRole: --color-border string-equals --border for every theme id.

src/PhantomVioletPlugin: the bare border-group comment is replaced by the hairline-posture docblock
(measured ranges, 1.4.11 pending-owner state, tripwire pointer) (+13/-1); no hex moves.

README.md (+22): new boundary-contrast posture section — border hexes, measured ranges, and the
where-the-host-paints-it pointer: phlix-ui paints var(--border-strong) at 68 seats across 49 files at phlix-ui f07d5abb23f6
(MediaCard, UserMenu, AuthCard among them) while phlix-ui src/tokens/contrast.test.ts designates
--border* decorative and untested; this theme-side law now owns that floor in the PHP twin.

Measured: TokenContrastTest OK (16 tests, 1182 assertions); phpcs PSR12 0 errors on touched files; phpstan
phpstan.neon 'No errors' (rc=0); php -l clean; README border hexes set-checked against shipped
src values (all pass). Mutation probe (arctic carrier): a temporary large --border-strong lift reddened the
debt-RETIREMENT assert, and small drift beyond +/-0.02 reddens the drift tripwire (M2),
each exactly as designed, then reverted. Zero token-value moves; zero new wire
surface; owner lift path = BOUNDARY_DEBT retirement, already wired.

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
