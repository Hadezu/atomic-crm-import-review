# Verification — 2026-10-04

## Dependency security refresh — 2026-12-11

This candidate refreshes the lockfile and the directly affected build/runtime packages without using `npm audit fix --force`. The clean public baseline at `ad22db1190d227f56fd48d017c39232c301e752b` reported 51 advisories in the complete dependency graph (3 low, 26 moderate, 19 high, 3 critical) and 13 advisories in the production graph (1 low, 3 moderate, 9 high). After the refresh, `npm audit --omit=dev` reports zero advisories and the complete graph reports four moderate advisories, with no high or critical findings.

The four remaining findings are confined to two build-tool chains: `vite-plugin-pwa` → `workbox-build` → `glob`/`minimatch`, and `@storybook/react-vite` → `@joshwooding/vite-plugin-react-docgen-typescript` → `glob`/`minimatch`. npm proposes `vite-plugin-pwa@1.1.0` for the PWA branch, but that release does not declare support for Vite 8, while the repository uses Vite 8; it also does not resolve the independent Storybook branch. The incompatible downgrade and dependency overrides that would leave invalid nested packages were rejected. These residual findings are not presented as fixed or as evidence that the whole application is secure.

Fresh verification after a clean `npm ci`:

| Check | Observed result |
| --- | --- |
| Production dependency audit (`npm audit --omit=dev`) | PASS — 0 advisories |
| Complete dependency audit (`npm audit`) | BOUNDED — 4 moderate build-tool advisories; 0 high; 0 critical |
| TypeScript typecheck | PASS |
| Application unit/browser-component tests | PASS — 30 files; 228 passed; 1 skipped |
| Contact-import regression suites | PASS — 5 files; 55 tests |
| Functions tests | PASS — 5 files; 130 tests |
| ESLint | PASS; existing ignore-file deprecation warning |
| Production build | PASS; existing chunk-size and sourcemap warnings |
| FakeRest demo build | PASS; existing chunk-size and sourcemap warnings |
| Storybook build | PASS with Storybook 10.6.10 |
| Contact-import Chromium acceptance | PASS — 1 scenario |

Repository-wide Prettier remains a pre-existing failing gate (560 files reported by the unmodified formatter configuration), so this is not an all-gates-green claim. The Claude harness tests are also not used as application evidence on this Windows worktree because their path construction produces `C:\\C:\\...` module paths. No live Supabase project, production deployment or external account was changed.

## Full browser acceptance gate — 2026-10-06

The standard workflow now also runs `npx playwright test --config playwright.import.config.ts` against its built, telemetry-disabled FakeRest demo. The complete flow includes cancel-without-write, duplicate/invalid classification, deselection, two creations, downloaded six-row results and a repeat preview that marks created contacts as existing. Mobile verification covers the real contact list; upstream mobile has no import-review control.

Local build and TypeScript checks passed. The final full-browser scenario passed, then passed two consecutive fresh-context repetitions (20.1 seconds total). The harness captures the dialog directly: full-page screenshots can resize responsive layouts and are inappropriate inside this modal workflow. No application behavior or provider implementation was altered to pass the test.

CI uploads JUnit, screenshots, video, downloaded results and failure traces under `contact-import-browser-evidence` for 14 days. Hosted success must be checked on the actual commit; this paragraph records local evidence only.

## Historical baseline

Environment: Windows, Node 24.15.0, npm 11.12.1. Upstream baseline `b23289b46734d796e74edd3ef224cbf23792ff82`; lockfile installation, no live Supabase project.

| Check | Observed result |
| --- | --- |
| Contact import suites, real Chromium | PASS — 5 files / 55 tests after the final date-validation change |
| TypeScript typecheck | PASS |
| ESLint on changed application files | PASS; upstream ESLint ignore-file deprecation warning |
| Demo build | PASS; upstream large-chunk and Tailwind sourcemap warnings |
| Manual browser demonstration | 6 synthetic records → 2 created, 4 skipped, 0 requiring checking |
| Wider upstream application suite before the final extra calendar-date case | 223 passed, 4 failed, 1 skipped |

The four failures in the wider run are in the unchanged `getContactAvatar.test.ts`. That suite still uses real `fetch` for Gravatar URLs and its results depend on external image responses. The import suites all passed. This is not an all-project green test result; no production correctness is inferred from it.

New coverage includes malformed/unknown headers, size bounds, case-insensitive in-file duplicates, collisions across email types, existing/multiple/conflicting records, missing identity, invalid dates including calendar rollover, phone prefixes, stale snapshot recheck, no automatic retry, stop-after-current-record, no contact/company/tag writes during preview/cancel, and repeat-import skip behavior.

Limits: no live Supabase verification, no multi-user transaction/lock, no global uniqueness assurance, no rollback of company/tag creation if a contact fails, no production load test. Snapshot scans see only records available to the current account. The original importer remains alongside the new review workflow.

Upstream automation files were moved to inert documentation. The active workflow only installs, tests, typechecks and builds. It does not deploy, message upstream maintainers or use paid AI services.
