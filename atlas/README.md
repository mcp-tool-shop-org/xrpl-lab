# xrpl-lab: how it works

Mapped at 2026-12-07 from commit 66d940f by Atlas 1.28.0.

## What this is

10 parts, mostly Python (241 files), Astro (13), TypeScript (8), CSS (4), shell (3), JavaScript (2) and HTML (1). Work enters through 9 doors; the busiest is CI, which reaches 4 parts. It publishes to npm and PyPI. It deploys a site to GitHub Pages. People run xrpl-lab.

## What changed since 2026-12-05 (e5138ca)

- CI's push trigger now also names `package-lock.json`, `package.json` and `uv.lock`.
- Publish to PyPI now also starts when a tag matching `v*` is pushed.
- Publish to PyPI no longer starts when the workflow Release completes.
- And 4 more changes to doors.
- bin/xrpl-lab.js is now also read by package-lock.json.
- 4 files added and 13 changed content, across 4 parts.

## What comes in

1. **CI.** On a pull request; on a push touching 14 paths; or by hand. Runs tests/, site/src/lib/artifacts-panels.test.ts and site/src/lib/dashboard-ui.test.ts; checks xrpl_lab/.
2. **Deploy site to GitHub Pages.** On a push to main touching 2 paths; or by hand. Runs site/astro.config.mjs and site/src/.
3. **Release.** When a tag matching `v*` is pushed; or by hand. Builds xrpl_lab/__main__.py.
4. **Release Binaries.** When a release is published; on a `workflow_call` event; or by hand. Builds xrpl_lab/__main__.py.
5. **Smoke Test (Testnet).** By hand. Runs xrpl_lab/transport/xrpl_testnet.py.
6. **Publish to PyPI.** When a tag matching `v*` is pushed; when a release is published; or by hand. Checks xrpl_lab/.
7. **OpenSSF Scorecard.** On a `branch_protection_rule` event; on a schedule (`37 15 * * 2`), Tuesday at 15:37 UTC; or by hand. Runs no file this map can see.
8. **xrpl-lab** (a command people run, from package.json). Runs bin/xrpl-lab.js.
9. **xrpl-lab** (a command people run, from pyproject.toml). Runs xrpl_lab/cli.py.

## What happens through CI

1. The workflow runs site/src/lib/artifacts-panels.test.ts and site/src/lib/dashboard-ui.test.ts in the site and tests/ in tests; it checks xrpl_lab/ in xrpl_lab.
2. That reaches scripts (1 file).
3. It uploads coverage to Codecov.

## Who reads the results

CI writes nothing this map can see.

## The other doors

**Deploy site to GitHub Pages** runs site/astro.config.mjs and site/src/, and deploys the site.

**Release** publishes to npm, creates a GitHub release, and builds xrpl_lab/__main__.py into binaries for linux-x64 and win-x64 and uploads them to the release.

**Release Binaries** creates a GitHub release and builds xrpl_lab/__main__.py into binaries for linux-x64 and win-x64 and uploads them to the release.

**Smoke Test (Testnet)** runs xrpl_lab/transport/xrpl_testnet.py.

**Publish to PyPI** checks xrpl_lab/ and publishes to PyPI.

**OpenSSF Scorecard** runs no file this map can see and uploads a SARIF report to code scanning.

**xrpl-lab** (a command people run, from package.json) runs bin/xrpl-lab.js.

**xrpl-lab** (a command people run, from pyproject.toml) runs xrpl_lab/cli.py.

## What breaks what

- **xrpl_lab** is imported by 1 part (scripts), and by 1 more only from tests; it sits on the path of 6 doors.
- **the site** is imported by no other part and sits on the path of 2 doors.
- **scripts** is imported only from tests, by 1 part (tests), and sits on the path of 1 door.

## What tends to change together

- **bin/xrpl-lab.js** and **xrpl_lab/__init__.py** changed together in 5 of 6 commits, though neither part imports the other.
- **xrpl_lab/api/routes.py** and **xrpl_lab/state.py** changed together in 5 of 8 commits, inside the xrpl_lab part.
- **xrpl_lab/doctor.py** and **xrpl_lab/workshop.py** changed together in 4 of 7 commits, inside the xrpl_lab part.

Confidence is low: fewer than 25 source files reach 10 revisions in the window.

Window: 180 days; a pair counts from 3 shared commits, since 2 source files reach 10 revisions; the floor rises to 10 when 25 do.

## What no test touches

- **bin** is imported by no test.

verify.sh runs in no workflow.

## Written but never read

No place this map can see is written, so none goes unread.

## Helpers that look duplicated

No two parts export a helper that looks alike.

## Generated, never hand-edited

Nothing in this repository writes to a tracked place this map can see.

## Hand-authored

People write .github/, modules/, the repository root and site/. The data in docs/ and presets/ is written by no code this map names; 3 writes with paths built at run time may land here.

## Where to start

xrpl_lab/cli.py → xrpl_lab/curriculum.py → xrpl_lab/modules.py

Read those in order to follow one run of xrpl-lab end to end. This path follows xrpl-lab (a command people run, from pyproject.toml) from its entry, since CI runs only tests and checks.

## What this map cannot see

- 1 import could not be resolved: `tests/test_product_smoke.py` imports a path built at run time.
- 3 writes and 6 reads use paths built at run time and are not named here.
- 6 writes and 64 reads go to a path their caller passes, not to this repository.
- 1 write and 6 reads go to the home directory (.xrpl-lab/) or a path their caller passes, not to this repository.
- 7 reads go to the directory the command is run in, not to this repository.
- Statistics confidence is low: fewer than 25 source files reach 10 revisions in the window.

Regenerate with `npx --yes @dogfood-lab/atlas map`.
