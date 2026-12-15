# MMC-50 verification and rollback

Verified 15 December 2026 against main `b65da57b7f506aef6dbba1e2356420a6b8c38ee6`.

## Scope

`index.html` adds the مصاريفي / English by M&M Cloud header, English founder credit with HTTPS company link, embedded SVG favicon and Terrace light palette. Muted, success, warning and placeholder colours meet text contrast requirements. Existing IBM Plex Sans Arabic, dark theme, grid, forms and application script remain.

Cut M follows the approved Terrace [mark-light.svg](https://github.com/Hamoodasalim/portfolio/blob/web/mmc-16-terrace-site/public/brand/terrace/mark-light.svg); the favicon uses that mark on a paper tile in the MMC-25 kit style. It is embedded because the Worker build copies only index.html.

## Worker delivery: GitHub-connected main builds

Read-only Cloudflare inspection found a Workers Builds trigger connected to `Hamoodasalim/Subscription-Expense-Tracker-Web-App-`, branch includes `["main"]`, no branch exclusions, root `/`:

- Build: `mkdir dist && cp index.html dist/`
- Deploy: `npx wrangler deploy --name mmcloud-expenses --compatibility-date 2026-12-01 --assets ./dist`

Worker has static assets; latest version #4 was created 14 December 2026 with source `wrangler`. This is a repo-connected delivery path, not manual-upload-only. Treat merging to main as a production deployment trigger. No Cloudflare settings or deployments were changed. GitHub Pages also uses the dynamic `pages-build-deployment` workflow, with legacy source `main` at `/`, serving https://hamoodasalim.github.io/Subscription-Expense-Tracker-Web-App-/. These settings were read only.

## Verification

- Configured static build reproduced locally in separate output directory; copied index.html matches. Deploy command was never run.
- Main has only index.html: no package.json, lint config or test suite. `node --check` and `git diff --check` pass.
- Complete inline script is byte-identical to main; SHA-256 `9a49c84045cbe0fba67dbf061be1e9023fdc669263001483694c44ed95deb1aa`. Keys `tracker-v2`, `tracker-theme` and their formats are unchanged.
- Browser Arabic `lang=ar`, RTL; English brand isolated LTR; footer English LTR. No separate English UI exists. Mixed Arabic/English synthetic item names checked.
- Sample: two subscriptions (10 monthly, 120 yearly), December expenses (15 food, 5 transport), budget 100. Expected/actual totals: grand 40, subscriptions monthly 20, expenses 20, subscriptions yearly 240 JOD.
- Loading leaves stored JSON byte-identical. Filtering food gives one item. Existing subscription/expense edit forms load correct name/amount. Adding a temporary subscription gives three items and survives reload; restoring backup returns the exact original JSON and two items.
- Backup Blob matches existing JSON; CSV has five rows including header and both Arabic/English samples. Download completion did not emit an event in this attached browser, so generation checks inspected actual Blob payloads. Restore used a synthetic file through the existing file input. The normal confirmation was exercised and accepted in automation; a second round trip bypassed only the dialog for deterministic result collection. Actual-device download completion remains unverified.
- Theme switching/persistence pass. Favicon decodes successfully. Footer target is exactly https://mmcloud.online. Fresh updated page reports no console errors/warnings.
- Computed WCAG text contrast across 95 rendered text/form/placeholder entries per theme: minimum 5.28:1 light, 5.65:1 dark; no ratios below 4.5:1. Includes stat-label opacity. Decorative chart colours are unchanged.
- Screenshots: 1440×1000 desktop / 390×844 mobile, before/after, both themes. Additional layout checks at 360 and 768. Known pre-existing issue: toolbar content extends to 388px at a 360px viewport, identically before/after. Some existing emojis show missing-glyph boxes in this browser, unchanged by the PR.

## Screenshots

Same saved synthetic sample on the same local origin; no real user data.

| View | Before | After |
| --- | --- | --- |
| Desktop light | [Before](evidence/before-desktop-light.png) | [After](evidence/after-desktop-light.png) |
| Mobile light | [Before](evidence/before-mobile-light.png) | [After](evidence/after-mobile-light.png) |
| Desktop dark | [Before](evidence/before-desktop-dark.png) | [After](evidence/after-desktop-dark.png) |
| Mobile dark | [Before](evidence/before-mobile-dark.png) | [After](evidence/after-mobile-dark.png) |

## Handoff and rollback

Chief routes independent QA, then reviews; Mohammad decides on merge/deployment separately. Merging main can deploy automatically through Workers Builds; GitHub Pages may also build. No manual favicon upload or Cloudflare configuration change is needed. No merge or deployment performed.

If Mohammad authorizes release and later rollback, revert this PR's commit through a new reviewed PR. The configured main build will copy the restored index.html on authorized release. No localStorage migration/reset/conversion is needed; do not clear user data. Production deployment remains unverified.
