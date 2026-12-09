# Changelog

## 2.8.3 — 2026-12-09

Release pipeline fix for GitHub Immutable Releases. No runtime CLI, curriculum,
or proof-pack format changes.

### CI & Release

- **Stage draft GitHub Release before binary upload and npm publish.** Refactor
  `.github/workflows/release.yml` into ordered `stage-release` (`--draft`
  release creation) -> `binaries` (`release-binaries.yml` via `workflow_call`)
  -> `publish-npm` (asset verification, `--draft=false` seal, and OIDC npm
  publish) jobs so platform binaries and checksums attach while the release is
  still mutable.
- **Upload assets via `gh release upload` in `release-binaries.yml`.** Replace
  `softprops/action-gh-release` and drop the post-publish trigger so binary
  uploads never mutate release metadata or fire on sealed immutable releases.
- **Align release manifests.** Bump package manifests, lockfiles, and launcher
  config to `2.8.3`.

## 2.8.2 — 2026-12-08

OpenSSF Scorecard and Best Practices alignment release. No runtime CLI,
curriculum, or proof-pack format changes.

### Security & Maintenance

- **Add OpenSSF Scorecard and Best Practices Passing badges.** Surface the
  project's passing OpenSSF Best Practices (`#17689`) and Scorecard badges in
  `README.md`.
- **Quiet Dependabot to security-updates-only mode.** Set
  `open-pull-requests-limit: 0` across all ecosystems in
  `.github/dependabot.yml` and remove `.github/CODEOWNERS` for solo-maintainer
  hygiene.
- **Align release manifests.** Bump package manifests, lockfiles, and
  launcher config to `2.8.2`.

## 2.8.1 — 2026-12-07

Supply-chain and OpenSSF Scorecard security hardening release. No runtime CLI,
curriculum, or proof-pack format changes.

### Security

- **Resolve 30 `filelock` OSV advisories in `uv.lock`.** Add a `filelock>=4.3.3`
  dev security floor in `pyproject.toml` and upgrade `uv.lock` (`4.2.10 -> 4.3.3`),
  clearing all 30 advisories (e.g. `GHSA-22wc-j8c9-7gxg`, `GHSA-386w-3w6q-9c53`).
- **Eliminate `workflow_run` untrusted checkout patterns.** Remove `workflow_run`
  triggers and untrusted `ref:` checkouts from `publish-pypi.yml` and
  `release-binaries.yml`; trigger `publish-pypi.yml` directly on version tags
  (preserving PyPI OIDC Trusted Publishing) and invoke `release-binaries.yml`
  via `workflow_call` from `release.yml` after GitHub Release creation.
- **Enforce least-privilege workflow token permissions.** Add explicit read-only
  or empty top-level `permissions:` across all workflows (`pages.yml`,
  `publish-pypi.yml`, `release-binaries.yml`, `release.yml`) and scope write
  permissions strictly to the jobs that require them.
- **Pin CI and release dependencies.** Install Python dependencies from frozen
  `uv.lock` hashes in `ci.yml` and `smoke.yml`, build distributions with
  `uv build` in `publish-pypi.yml`, use Node 24 LTS (bundling npm >= 11.5) in
  `release.yml`, and commit root `package-lock.json` for `npm ci`.
- **Add GitHub build provenance attestations.** Emit SHA-pinned
  `actions/attest-build-provenance` attestations for release binaries and
  checksums in `release-binaries.yml` and for wheel/sdist builds in
  `publish-pypi.yml`.
- **Add Dependabot and CODEOWNERS.** Configure `.github/dependabot.yml`
  (GitHub Actions, pip, uv, root npm, and site npm on a weekly cadence) and
  `.github/CODEOWNERS`.

## 2.8.0 — 2026-11-13

Testnet and Devnet are wiped on 2026-11-25. This release is for that: proof
packs issued before the wipe are judged honestly afterwards, and the lab tells
a learner what the wipe did to their work and how to carry on.

### Added

- **Proof packs survive a test network reset.** Testnet and Devnet are wiped
  on 2026-11-25 ([xrpl.org notice](https://xrpl.org/blog/2026/testnet-devnet-reset)).
  Before this change, `verify-artifact --live` on a pack issued before the wipe
  would report every transaction as "not found", which reads as a forgery.
  - Live verification now reports such a transaction as `RESET`: "can no longer
    be checked on-ledger". The verdict is **can't be checked (ledger reset
    after issuance)** and the exit code is **4**. It is not a pass: a pack with
    `RESET` transactions is never reported as verified, in the CLI, in `--json`
    (`ledger_reset`, `live.reset`) or on the dashboard's verify page.
  - A reset is known from a list of announced resets (`xrpl_lab/resets.py`) or
    from the ledger going backwards: each run on Testnet or Devnet now records
    the highest validated ledger index it saw (`ledger_marks` in `state.json`),
    and new proof packs carry it inside their hash.
  - Packs sealed by 2.7.9 and earlier verify exactly as before.
  - **New exit code 4** for `verify-artifact --live` (and the deprecated
    `proof verify` / `cert-verify`): the hash is intact and nothing was found
    false, but the network was reset after issuance. `0` still means verified
    and `1` still means a failure. A script that treats any non-zero exit as a
    failure keeps working; one that tests for exactly `1` should also handle `4`.
  - **Accepted edge.** The notice gives the reset's day, not its hour, so the
    reset covers every transaction recorded before the 25th has ended
    everywhere, which is **2026-11-26 12:00 UTC**. A transaction recorded
    after the wipe but before that time, and missing from the ledger, reads
    `RESET` where it would otherwise read `FAIL`. It is never a pass either
    way. A lab that sees the reset for itself (below) records the exact moment
    and does not have this window.
- **A reset verdict names what it rests on.** `verify-artifact --live` now
  says who says there was a reset, in the output and in `--json`
  (`reset_signal`, per transaction and for the whole result):
  - `announced`: a listed reset covers the transaction's recorded time.
  - `seen_by_this_lab`: the lab running the check saw the reset in its own
    state. `verify-artifact` and the dashboard's verify page read that state.
  - `pack_claim`: only the pack says so (its `ledger_marks` or
    `ledger_resets_seen`). That is a claim, not evidence, so the verdict is
    **UNCONFIRMED: the pack claims a reset that nothing else confirms**. It
    is counted on its own (`live.unconfirmed`) and still exits 4.
  - **Changed from the unreleased behaviour of the two entries around this
    one:** a pack's own marks or its own record of a reset used to give
    `RESET`. They now give `UNCONFIRMED`. Only the two independent signals
    give `RESET`. No path is ever a pass.
  - A pack ledger mark above the network's current index, with no reset
    known, is flagged (`suspicious_ledger_marks`). It is a flag, not a
    verdict: the transactions are still judged on what the ledger shows.
- **The lab notices a reset and says what to do.**
  - Each run on Testnet or Devnet now reads the ledger before its first step.
    A validated ledger index far below the one seen before (more than 1,000
    ledgers, so server lag does not count) means the network was reset; the
    lab records it (`ledger_epochs` in `state.json`) and new proof packs carry
    it (`ledger_resets_seen`). In the lab's own state it is an independent
    reset signal; in a pack it is that pack's claim (see the signals above).
  - `xrpl-lab doctor` has a **Network reset** check. It warns when a reset
    erased the on-ledger results of completed modules, and it catches a reset
    no run has seen yet by comparing the live ledger with the last index seen.
  - `xrpl-lab recovery` lists the steps: fund the wallet again (a reset
    deletes the account; the address and wallet file are unchanged), then
    re-run each affected module with `--force`. Progress, reports and the
    proof pack's offline hash are kept.

### Fixed

- **AppleDouble `._*` files are skipped** (#1). On exFAT, FAT and network
  volumes written from macOS, a `._name.md` sidecar sits beside every module
  and report. `lint`, module loading, the status report count, the track
  artifact lists and the dashboard's reports listing read it as text and
  failed or miscounted. They now share one filter (`glob_visible` in
  `modules.py`) that ignores them.

- **"Last completed" names the right module on a clock tie.** When two
  modules carried the same completion time, `status`, the dashboard's last run
  and the doctor summary named the first of them. They now name the one
  completed last (`LabState.latest_completed`). Ties happen on Windows before
  Python 3.13, where the clock moves in ticks of about 15 ms; there a status
  test failed.

### Changed

- **npm wrapper** now depends on `@mcptoolshop/npm-launcher` `^1.2.0` (was
  `^1.0.0`).

### Security

- **Dependency advisories fixed by upgrade; none ignored.** `uv.lock` moves to
  anyio 4.14.2, certifi 2026.10.23, filelock 4.2.10, msgpack 1.2.4, urllib3
  2.8.0 and pip 26.3. The dev extra's urllib3 floor rises from `>=2.7.0` to
  `>=2.8.0` (PYSEC-2026-4175, -4176, -4177). These are development and audit
  tools' dependencies; the package's own runtime requirements are unchanged.

### Verified, no change needed

- **Doctor page "Issues detected" banner** (#1). The banner and the rows come
  from the same `/api/doctor` response and the page re-renders both on every
  run, so stale state is not possible. `overall` is `error` only when a row is
  `fail`; the new `tests/test_doctor_banner_contract.py` pins that. A banner over
  four green rows means a failing row below the fold.
- **Coverage bar** already adopted: coverage 97%, floor 90 (target 90), CI
  `--cov-fail-under=90`, Codecov project and patch at 90%.

## 2.7.9 — 2026-10-22

### Fixed

- **The state-version warning prints once** (#45). With state saved by an
  older version, a command printed "Warning: state from vX, current is vY.
  Some fields may differ." once for every time it loaded state: three times
  for `feedback` and `support-bundle`. It now prints once per command for
  each state file and version.

## 2.7.8 — 2026-10-22

### Removed

- **`feedback.py`'s `generate_feedback()`** (#42). Nothing called it but its
  own tests: the deprecated `feedback` command and `support-bundle` both
  print the support bundle. Its tests go with it, and the doctor checks they
  shared stay covered by doctor's own tests. Nothing a learner runs changes.

## 2.7.7 — 2026-10-22

### Fixed

- **`doctor` no longer reports a failure that a later run fixed** (#39).
  After a `run --force` recovery, its "Last error" check, and the support
  bundle and feedback block that carry it, still named the failed first run.
  A failure older than its module's passing latest run is history, the rule
  live verification has used since 2.7.5.
- **A step that never reached the network gets a useful hint.** For such a
  failure, `doctor` suggested `xrpl-lab verify --tx failed`, using the
  placeholder as a hash. It now says the step failed before reaching the
  network and suggests rerunning the module.

## 2.7.6 — 2026-10-21

### Fixed

- **`verify-artifact --live` checks the ledger** (#34). `proof verify` and
  `cert-verify` tell you to use `verify-artifact` instead, but it had no
  `--live`, so following that advice silently dropped the on-ledger check.
  It now passes `--live` through, with the same output and exit codes as
  the commands it replaces. For an audit pack or a support bundle, which
  have no on-ledger check, `--live` says so and changes nothing. The help
  now says that a support bundle's structure is checked, not a hash (it
  carries none).
- **Hints no longer send learners to deprecated commands.** The main
  `--help`, the "wrong kind of file" messages and the certificate's `--live`
  note named `proof verify` or `cert-verify`; they now name `verify-artifact`.

## 2.7.5 — 2026-10-21

### Fixed

- **A passing `run --force` gives a clean live verification** (#32). The
  proof pack keeps every run's records, so after a failed run and a passing
  rerun, `proof verify --live` still failed on the first run's failures. A
  failure older than its module's passing latest run is now checked as
  history: skipped when it never reached a ledger, and otherwise it must be
  on the ledger as recorded. A module whose latest run failed still fails.
  Packs made by earlier versions verify the same way, since the pack already
  carries what this needs.
- **One module's never-submitted records no longer hide another's.** Live
  verification collapsed every `failed` placeholder in a pack into one
  claim; each module's are now checked separately.

## 2.7.4 — 2026-10-21

From the first full live sweep (#28): all 32 lessons in one home, in
curriculum order, on testnet. Three lessons broke later ones in the same
home, and two failed on their own.

### Fixed

- **custodial_crediting_101 turns RequireDest off when it's done.** The
  lesson's treasury is the learner's own wallet, and it left
  `lsfRequireDestTag` on, so every later untagged payment to the learner was
  refused (`tecDST_TAG_NEEDED`): deposit_gate, the two DEX lessons, the AMM
  and the capstone all failed after it. A closing step clears the flag and
  reads the account back. A lesson that pays the learner warns when an older
  run left it on.
- **clawback_101 makes an issuer of its own.** The ledger allows clawback only
  on an issuer that owns nothing, and the shared issuer the lessons reuse
  already owned objects, so enabling it failed (`tecOWNERS`). The new issuer
  is for that run only; the shared issuer file is untouched.
- **checks_101 tops the learner up.** A workshop runs every lesson on one
  faucet grant, and by checks_101 the learner held just under the 50 XRP the
  Check pays out (`tecPATH_PARTIAL`). Below 60 XRP the lesson asks the faucet
  once for more.
- **mpt_distribution_101's issuer wallet creates the issuance.** The learner
  signed it, and an issuer can't hold its own MPT, so the learner's opt-in
  (`tecNO_PERMISSION`) and the payment (`tecNO_AUTH`) both failed.
- **account_hygiene uses a valid currency code.** `HYGIENE` is neither 3
  characters nor 40 hex, so xrpl-py refused it before signing and five
  steps failed. It is now `HYG`. The fault predates 2.7.
- **The dry run checks currency codes the way xrpl-py does** on every path
  that takes one, and refuses clawback on an issuer that owns objects and an
  MPT opt-in by its own issuer, so offline runs catch these classes too.
- **The dry run applies RequireDest and deposit authorization to token
  payments**, and RequireDest to escrows, checks and payment channels, as the
  network does. Before, only XRP payments were gated, so an offline course run
  missed most of custodial's knock-on failures.
- **The checks_101 top-up retries** a transient faucet failure, as first
  funding does.
- **`run --force` updates the module's record.** A rerun left the first
  run's record as it was, so a passing retry of a run that had failed still
  read `verified: false` and exited 3. The latest run's verdict now stands,
  and the earlier run's transactions are kept.
- **Removing a trust line deletes it.** The limit-0 TrustSet left NoRipple
  off on the learner's side, which isn't that side's default, so the line
  stayed on the ledger (balance 0, limit 0) and kept its owner reserve:
  account_hygiene's cleanup check failed. The removal now sets NoRipple back
  to the account's default.
- **A step that never reached the network says so in live verification**,
  instead of "not found on the public ledger", which read as a fake hash.

### Tests

- **The whole course runs in one home, on one offline ledger**, in
  curriculum order, so a lesson that breaks a later one fails the suite. A
  CLI dry run starts a fresh ledger each time and could never show it. On
  2.7.3 this test fails checks_101 and deposit_gate_101. A second run without
  custodial's cleanup step reproduces the live sweep's failures.

## 2.7.3 — 2026-10-21

### Fixed

- **A validated failure keeps its explorer link in the saved record**
  (#20 item 14). Every expected-failure record in `state.json` had an empty
  link, validated `tec`s included, while the proof pack (which builds its
  own links) had them. The failed-record sites now pass the result's link
  through; a transaction that never reached a ledger still stores none.

## 2.7.2 — 2026-10-21

The two deposit_gate_101 defects 2.7.1 listed as known issues (#20 items 15
and 16), from its helper-account live check.

### Fixed

- **deposit_gate_101 turns deposit authorization off when it's done.** It
  left `lsfDepositAuth` on the learner's wallet, so a later lesson in the
  same home that paid the learner was refused (`tecNO_PERMISSION`):
  amm_liquidity_101's issuer couldn't issue its token, and the pool had
  nothing to fund. Two closing steps now remove the credential
  preauthorization and clear `asfDepositAuth`, and the last one reads the
  account back to check.
- **deposit_gate_101 runs again on the same wallet.** After
  `reset --module`, its first run's credential preauthorization was still on
  the ledger, so the rerun failed with `tecDUPLICATE`. The cleanup removes
  it, and a wallet an older run left it on is accepted as already set up.
- **A wallet left with deposit authorization on is flagged.** A lesson that
  pays the learner warns when an older deposit_gate run left the flag on,
  and says how to clear it.

## 2.7.1 — 2026-10-21

The last two 2.6.x follow-ups from issue #20 (items 12 and 13), from the 2.6.2
live sweep.

### Fixed

- **Live verification of a rejection lesson's proof pack passes.** Since 2.6.2
  a rejection lesson's pack records its expected `tec`, `tem` or `tef`, and
  live verification (`proof verify --live`, the dashboard's verify view)
  checked every claim for `tesSUCCESS`, so an honest pack failed: the `tec`
  as "not tesSUCCESS", the `tem` as "not found". An expected rejection is
  now checked as one: a validated `tec` must be on the ledger as one, and a
  rejection that never reaches a ledger is skipped. A claimed rejection the
  ledger shows as a success fails. Successes and unexpected failures are
  checked as before.
- **Live verification accepts the lesson's own helper wallets.** It required
  every success to be signed by the learner, so a lesson that creates its own
  issuer or counterparty could never pass: 17 of 25 honest packs from the
  2.6.2 and 2.7.0 release sweeps failed, all on helper-signed successes
  (module #30's issuer among them). Every run of a lesson, finished or
  stopped, now records the accounts it used (the learner and its helper
  wallets); the proof pack carries them, and a transaction from the learner
  or one of that lesson's recorded accounts is accepted, for successes and
  expected rejections alike. Records made before 2.7.1 name no helper
  accounts and keep the learner-only check: reset that lesson with
  `xrpl-lab reset --module <id>` and run it again to make its pack
  verifiable. Nothing is deleted without that command.
- **A record says whether its transaction is on a ledger.** Transaction
  records carry `validated`: true for a success or a validated `tec`, false
  for one that never reached a ledger (a `tem`, a `tef`, a timeout), unknown
  for older records. The proof pack carries it per transaction and receipt
  row, and gives no explorer link for a transaction that never validated or
  for the `failed` placeholder: deposit_gate's `tem` linked to a page for a
  transaction on no ledger, and multisig's `tef` linked to
  `/transactions/failed`.
- **A multisigned transaction keeps its hash.** The fully signed
  transaction was sent to be signed again with no wallet, so its hash was
  lost, and a `tefBAD_QUORUM` was recorded as `failed`.
- **An offline lesson stays offline.** A lesson marked `mode: dry-run` now
  runs in the dry-run sandbox whatever it's started with, with a note.
  `xrpl-lab run dex_vs_amm_risk_literacy` without `--dry-run` went to
  testnet.
- **The record and the dry run agree on what reached a ledger.** A failure
  whose code can't be on a ledger (`tem`, `tef`, `ter`, `tel`, a local
  error) is never marked validated, so the dry run's `tem`/`tef` read the
  same as testnet's. A record that never validated stores no explorer link,
  the dashboard's verify view builds none, and its session shows an offline
  lesson as a dry run.

### Known issues

- **deposit_gate_101 leaves deposit authorization on the learner's wallet,**
  so a later lesson in the same home that pays the learner is refused
  (`tecNO_PERMISSION`), and the lesson can't be re-run on the same wallet
  after `reset --module` (its earlier authorization gives `tecDUPLICATE`).
  Both predate 2.7.1 and are fixed in 2.7.2 (#20 items 15 and 16). Until
  then, run deposit_gate_101 last, or in its own home.

## 2.7.0 — 2026-10-21

### Changed

- **xrpl-py 5.2** (was 4.x; #20 item 10). 5.2 serialises `credential_ids`
  as `CredentialIDs` itself, so 2.6.1's shim for 4.5 is gone. It needs
  websockets < 16, so the lock resolves websockets 15.0.1.
- **A seed signs as the account it's recorded under.** xrpl-py 5 infers a
  seed's algorithm from its prefix; 4.x derived ED25519 from every seed.
  Every wallet xrpl-lab creates is `sEd…` and derives the same address on
  both. A secp256k1 `s…` seed imported under 4.x (an XRPL Camp wallet, say)
  was recorded under its ED25519 address. One helper, `wallet_from_seed`,
  now derives by prefix and keeps the ED25519 account when that's the
  recorded one. It's used by `load_wallet` (against the wallet file's
  address), the Camp import (against the Camp file's address) and every
  testnet signing method (against the address the runner or handler bound,
  else the caller's address, including the role-named ones such as
  `issuer_address`). Payment-channel claims are signed with the same key.
- **The configured wallet is the one checked.** Loading a wallet from its
  configured path now updates the recorded address, and a run loads and
  binds that wallet at its start, so signing is never left unchecked.

### Fixed

- **A seed that matches neither account fails closed.** `load_wallet` used
  to log a warning and return the other account. It now raises
  `STATE_WALLET_KEY_MISMATCH` (exit 1), and nothing is signed. It raises
  rather than returning None, because a caller treats None as "no wallet"
  and would create a new one over the learner's file.

### Fixed (found by the 2.7.0 live sweep)

- **A time-locked escrow waits for the ledger, not the clock.** On testnet,
  escrow_finish_101's EscrowFinish failed `tecNO_PERMISSION`: the wall clock
  read past FinishAfter while the validated ledger's close time still equalled
  it, so the lesson never waited. It now waits until a validated ledger closed
  strictly after FinishAfter (`Transport.get_validated_close_time`), capped as
  before.
- **A run that stops early exits non-zero.** A wallet that doesn't sign as its
  address stopped the run but exited 0. Now: 1 for that, 2 for a step that
  raised, 130 for an interrupt (including a closed stdin at a "Press Enter"
  prompt).
- **`run --force` redoes a completed module on testnet.** It printed "Run with
  --force to redo it" and did nothing, since the first scaffold.
- **The report counts every successful transaction the run recorded.**
  dex_market_making's two OfferCancels were in the record and the proof pack
  but not in the report ("4 successful" against 6).

## 2.6.2 — 2026-10-21

The 2.6.2 follow-ups from issue #20 (items 8, 9 and 11), found in 2.6.1's
live sweeps and coverage work.

### Fixed

- **A lesson's deliberate rejection is in the record.** Twelve of the 19
  expected-failure steps validated their expected `tec` on the ledger but
  left it out of the transaction record, so the report's "Transactions …
  failed (M expected)" line and the proof pack left it out, and a receipt
  couldn't show that the rejection was the expected one (failure_literacy,
  token_escrow, deposit_gate, custodial, checks, NFT, multisig). All 19 now
  record it, and the step's judge acknowledges it by hash, so the lesson
  still passes.
- **Expected rejections are marked.** A transaction record carries
  `expected: true` when its lesson's judge acknowledged it. The proof pack
  carries the flag per transaction and receipt row, with an
  `expected_failures` count; `feedback`, the workshop status and `xrpl-lab
  status` say "N failed (M expected)"; `doctor`'s last-error check,
  feedback's Last Error, the repeated-failures hint and doctor's last-module
  check skip them, and the support bundle lists them as `FAIL (expected)`.
- **The `xrpl-lab` command writes UTF-8 on Windows.** With its output
  redirected under cp1252, custodial_crediting_101 crashed on an arrow in its
  text. `python -m xrpl_lab` already did this.

### Fixed (dry run)

- **The dry-run faucet grants testnet's 100 XRP,** not 1000, so a lesson
  sized beyond one grant fails offline too. `dex_vs_amm_risk_literacy`'s
  100 XRP pool, which a fresh testnet wallet can't fund, is now 25/25, as
  module #30's was in 2.6.0.
- **Helper wallets are bound.** The buyer, sender, issuer, signers and other
  helper wallets the lessons create had their writes booked against the dry
  run's one synthetic address. Every lesson now leaves it untouched.
- **Escrow amounts are in drops,** as testnet reports them: `verify_escrow`
  printed "10 drops" for a 10 XRP escrow. It now reads
  "10 XRP (10000000 drops)".

### Not in this release

- The xrpl-py 5.2 upgrade (#20 item 10) gets its own release. 5.x derives a
  secp256k1 `s…` seed (an XRPL Camp import, say) as a different account than
  4.x did, so it needs a compatibility path for wallets imported under 4.x.
  xrpl-lab's own `sEd…` wallets derive the same address on both.

## 2.6.1 — 2026-10-21

### Fixed

- **Every helper wallet waits for the validated ledger.** Eleven handlers
  created a counterparty or second issuer and funded it from the faucet, then
  went on as soon as the faucet answered. That's the race that held module
  #30's issuer AccountSet in 2.6.0's first live run. They now share
  `_fund_new_wallet`, which waits for a validated balance and records a
  failed step if the wallet never appears. A test checks every faucet call
  in the handlers waits.
- **`xrpl-lab fund` prints the validated balance,** not the faucet's reply
  (which read "unknown" on Testnet).
- **The report counts failed transactions from the run's transaction
  records,** the same source as the failed-step signal. AMM deposit and
  withdraw failures were missing from it.
- **An AMM-less transport marks the pool missing,** so the deposit and
  withdraw steps skip, and the step counts as failed.
- The registry sweep asserts that the six deliberate-failure lessons record
  no failed transaction, instead of skipping them.

### Fixed (found by the helper-wallet sweep of 2.6.0)

A live sweep of the 10 testnet modules that fund a helper wallet found these.
Its receipts are in `docs/receipts/2.6.1-helper-wallet-sweep/`.

- **Lessons whose point is a rejected transaction no longer read as failed.**
  2.6.0 counts a step failed when it records a failed transaction, so a
  lesson that teaches `tecDUPLICATE` or `tecNO_PERMISSION` read as failed
  (credentials, permissioned domains, clawback). The 19 expected-failure
  steps now judge their outcome through `_judge_expected_failure`. Each is
  pinned to the code its lesson teaches, as seen live or in the verified KB:
  the expected code acknowledges the step, and anything else is a failed
  step. The runner matches each acknowledgement to its failed transaction by
  hash, and the report says "N failed (M expected)".
- **An expected `tec` must be on the ledger.** The checks lesson's outsider
  "got" its expected `tecNO_PERMISSION` from a transaction that never
  validated, because its window closed on a preliminary result. Results now
  carry `validated`. A preliminary result, a timeout or a `tem` is not
  validated, and a lesson expecting a `tec` needs a validated one.
- **Payment-channel claims verify and redeem.** The channel's public key was
  read from `account_channels`' base58 `public_key`; claim signatures and
  `PaymentChannelClaim` need its `public_key_hex`.
- **Credential-gated payments can be signed.** xrpl-py 4.5 serialises
  `credential_ids` as `CredentialIds`, which its own binary codec rejects.
  xrpl-lab now registers the `IDs` abbreviation; xrpl-py 5.2 already has it.
- **The NFT lessons fit one faucet grant.** The marketplace and the capstone
  listed an NFT at 100 XRP to a buyer funded once with 100 XRP; listings are
  now 10 XRP (resale 20).
- **The unfunded-subject credential step uses a fresh address.** Its fixed
  default was an example address that is funded on testnet, so the step
  succeeded instead of teaching `tecNO_TARGET`.

### Fixed (the first lessons, and the dry run)

- **The first lessons' practice payments work on the ledger.**
  - `receipt_literacy`, `failure_literacy` and `receipt_audit` paid
    `destination=self`. Nothing resolved "self", so testnet couldn't sign the
    payment.
  - Paying your own address wouldn't work either, because XRPL rejects that
    as `temREDUNDANT`.
  - Practice payments now go to a fresh address made once per run; the payment
    creates it.
  - `failure_literacy`'s deliberate failure now really is underfunded (more XRP
    than the wallet holds, `tecUNFUNDED_PAYMENT`). The lesson text is
    corrected.
- **Every module passes in dry-run.** Five failed their own checks offline,
  also on 2.6.0: `account_hygiene`, `dex_market_making_101`,
  `escrow_finish_101`, `receipt_audit` and the capstone.
  - The dry-run transport booked most of the learner's writes against a
    synthetic address the faucet never funded. So owner counts missed offers,
    and an escrow couldn't be found to finish.
  - It also let that address's balance go negative, and charged a royalty on
    the creator's own sale.
  - The runner now binds the learner's seed to their real address
    (`Transport.bind_wallet`, a no-op on testnet), and offers take the same
    address hint as trust lines.
- **`xrpl-lab send` exits 2 on a failed payment,** like `fund`. `fund`
  also exits 2 when the faucet answered but the wallet isn't on a validated
  ledger yet.
- **From Argon's review:**
  - an expected failure is acknowledged only when its failed transaction
    was recorded, so it can't hide a genuine one;
  - `validated` is opt-in on the testnet transport (only a validated ledger
    outcome sets it);
  - the three helpers that submit right after funding their wallet stop if
    the wallet never appears.
- **`audit --csv` writes one line ending per row on Windows** (it wrote
  CR CR LF).

## 2.6.0 — 2026-10-20

External-audit pass (F1–F7, F10): packaging, curriculum accuracy, CLI surface,
the long-planned AMM testnet upgrade, and a Host and Origin gate on the API.

### Security

- **A cross-site page can no longer start a run (F10).** CORS stops a page
  from reading a response, not from sending a simple request, and
  `POST /api/run/{module_id}` takes no body: a `no-cors` POST from any page a
  learner opened started a run, live on testnet unless `serve` ran with
  `--dry-run`. A new guard (`xrpl_lab/api/guards.py`) refuses a POST, PUT,
  PATCH or DELETE whose `Origin` is present and not on the allow-list, with
  `403 ORIGIN_REJECTED`. A missing Origin (CLI, curl) is still allowed.
- **DNS rebinding is closed.** The same guard refuses any request whose `Host`
  isn't loopback or the address `serve` bound to, with `400 HOST_REJECTED`.
  A wildcard bind (`0.0.0.0`, `::`) turns the Host gate off; the Origin gate
  stays on. Starlette's `TrustedHostMiddleware` isn't used because it cuts
  the Host header at the first `:` (so `[::1]:8321` becomes `[`) and answers
  in plain text, not the API's `{code, message, hint}` envelope.

### Fixed (found by the live-fire runs)

Module #30's first two live runs on XRPL Testnet created no AMM. Their
receipts are in `docs/receipts/2.6.0-amm-live-fire/`. Each run reached one
layer further than the last. Run 1's fixes:

- **Funding is decided on the validated ledger.** The faucet's reply carried
  no usable balance, so three real fundings read as failures, and the issuer
  path didn't wait at all: its `AccountSet` went out before the new account
  was on a validated ledger and never landed. After a faucet success, the
  learner's wallet and the issuer now wait for a balance on a validated ledger
  (about 30 s at most), and the faucet is never asked twice after a success.
- **A held result keeps its code and hash.** rippled holds a provisional `ter`
  result (here `terNO_RIPPLE`) until the transaction's 20-ledger window
  closes, about 80 s, and the client gave up at 60 s, so every failure read
  as a bare timeout. Transactions are now signed locally before submitting,
  so the hash is known; the client waits up to 150 s; and when the window
  closes on a held result, the step reports that code and the hash and isn't
  retried. A timeout now reads `submit_timeout`, not "rejected before
  reaching the network". The doctor explains `terNO_RIPPLE`, `terNO_AMM`,
  `terNO_ACCOUNT` and `submit_timeout`.
- **A failed step shows in the module's status.** A failed submit or funding
  now counts like a failed verification: the module is recorded with
  `verified: false`, the completion panel reads "Completed with failures" and
  lists them, and the report counts failed steps. Each report step lists only
  its own transactions, numbered as the module numbers them.

Run 2 held all of those on the ledger, and found:

- **Module #30 didn't fit one faucet grant.** A fresh wallet gets 100 XRP
  once, and the module pooled 100 XRP plus a 10 XRP deposit, so AMMCreate
  validated `tecUNFUNDED_AMM`. Run 1's triple funding had hidden it. The pool
  is now 25 XRP / 25 LAB with a 5 / 5 deposit. Before creating a pool, the
  step reads the ledger's reserves and the wallet's balance, and stops with
  "needs N XRP, has M" if the XRP leg won't fit.
- **A failed step is now one that records a failed transaction.** Run 1's
  rule keyed on `last_submit`, which only 2 of 66 submitting handlers set, so
  the AMM failures still counted as passed. It also misfired the other way:
  the failure-literacy lesson's deliberate failed payment read as a failed
  step. A test now checks every submitting handler in the registry records
  its failures, and `place_safe_sides` and `ensure_amm_pair` now do.
- **A failed AMMCreate keeps its hash.** It's printed and indexed, and the
  deposit and withdraw steps that need the pool are skipped, as failed steps,
  instead of being broadcast.
- **`xrpl-lab run` exits 3** (the existing `PARTIAL_` code) when a module
  completes with failed steps; the module record is unchanged.
- `verify_withdrawal` no longer prints "All LP tokens returned" beside "no
  withdrawal detected" when there were none to return, and a `tec` result no
  longer says its fee is charged "on mainnet".
- **The `issueMalformed` warning in both runs is gone.** A failed create left
  pool details with no issuers, and the verify step's pool refresh then asked
  `amm_info` for LAB with an empty issuer. The pair's issuers are now kept,
  and the verify steps fail at once, without a ledger query, when there's no
  pool. `amm_info`'s own `actNotFound` ("no pool for this pair") no longer
  logs a warning.
- A failed AMM submit prints its hash and says whether it validated (a `tec`,
  on the ledger) or never did (the network may not know the hash).

### Feature

- **Module #30 (AMM Liquidity 101) runs on testnet.** The testnet transport's
  AMM stubs are now real: `AMMCreate` (fee pinned to the ledger's owner-reserve
  increment per XLS-30), `AMMDeposit` (two-asset), `AMMWithdraw` (LP-token or
  withdraw-all), and `AMMInfo`. `--dry-run` remains the offline fallback and
  module #31 stays dry-run. The FT-003 “AMM requires --dry-run” gate is gone.
- **New `enable_default_ripple` action** — issuer-side `AccountSet`
  (`asfDefaultRipple`), idempotent on re-runs, so `AMMCreate` no longer fails
  with `terNO_RIPPLE` on a fresh issuer. Wired into module #30 as a taught step.
- **`xrpl-lab verify-artifact <file>`** — one command that detects the artifact
  kind from its own JSON markers and verifies the embedded SHA-256 via the
  existing per-kind verifiers. `proof verify`, `cert-verify`, `audit-verify`,
  and `support-bundle --verify` still work but print a deprecation note;
  `self-check`, `feedback`, and `proof generate` are hidden from `--help`
  (still functional, with deprecation notes).

### Packaging

- **`fastapi>=0.133.0` floor** — first FastAPI line compatible with the
  `starlette>=1.0.1` security floor; eliminates resolver backtracking.
- **PyPI sdist shrank 5.5x** (2.70 MB → 0.50 MB, now ~1.08x the wheel) by
  excluding repo-side content (docs, site, tests, scripts, translated READMEs)
  from the source tarball that the wheel never ships.

### Docs

- **Track legend accuracy (F4).** nfts now cites XLS-20 + XLS-46; tokens cites
  XLS-33 + XLS-39; payments lists checks, payment channels, partial payments,
  and destination tags; identity lists credentials (XLS-70), permissioned DEX
  (XLS-80/81), and deposit auth. Regenerated across README + handbook.
- **`## Install` documents `npx @mcptoolshop/xrpl-lab`** (Node 18+, downloads
  the standalone binary) alongside pipx/pip — the npm badge is now honest.
- Linter rule “AMM ⇒ dry-run only” removed; dry-run-only-without-AMM still warns.

### Repo structure

- `design/` folded into `docs/design/` (plus `.gitignore` path update).

## 2.5.1 — 2026-10-14

### Security

- **The binary-release workflow no longer interpolates the triggering ref into shell.**
  `release-binaries.yml` (Build binary, Generate checksums) put
  `github.event.workflow_run.head_branch`, the dispatch `tag` input and the release tag
  straight into a `run:` script, where a ref name carrying shell syntax would have run
  as code. They now arrive through `env:` and are read as a shell variable. Closes the two
  critical `actions/code-injection/critical` code-scanning alerts.

### Changed

- Test fixtures build their fake Windows home paths from parts at run time, and a comment in
  `xrpl_lab/api/runner_ws.py` uses a placeholder user, so the studio identity scan reads the
  tree clean. Every test receives the same string it had before.

## 2.5.0 — 2026-08-25

**Fifth dogfood re-swarm** — health pass (Stages A–C) plus two feature waves on
the shipped v2.4.0 surface. **1663 → 1897 tests** (skipped 26 → 24), plus
**17 vitest** in CI. Dashboard JS coverage is no longer a laptop-only gate.
Every Stage A blocker was verified red against the unfixed tree.

The dominant defect class was not missing features — it was **fixes whose tests
could not fail**, then incomplete generalization of the fix to every call site.

### Feature

- **Issuer reuse is no longer silent.** Reuse prints a cleanup hint;
  `remove_trust_line` / `verify_trust_line_removed` take optional `issuer=`.
  All 14 `create_issuer_wallet` modules say reuse/orphan and point at
  account_hygiene (dex_literacy no longer says “re-creates”).
- **`xrpl-lab audit-verify`** calls existing `verify_audit_pack` (non-zero
  on mismatch). Support-bundle doctor icons distinguish `[WARN]` vs `[FAIL]`.
  `cohort-status` exposes `all_verified`.
- **vitest + jsdom** for `esc`, `openModal`, `runBadge`. Artifacts panels
  read live proof/cert keys (`completed_modules` / `sha256` / `address`),
  pinned in JS. CI `site-test` job runs `npm test` in `site/`.

### Humanization

- **Shipped modules wire `expected_*` on asserting verify_*.** Lessons that
  claim a directional fact now pass `expected_owner_delta` /
  `expected_direction` (and offer deltas where that is the lesson). Hedged
  “may increase” sites stay observed-only, enumerated.
- **Errors name the fix.** Faucet 429 prints `{code}: {message}` plus Hint.
  CONFIG_NON_TESTNET no longer retries 14s — it names `XRPL_LAB_FAUCET_URL` /
  `XRPL_LAB_RPC_URL` and stops. Recovery-save renders `STATE_LOCKED` instead
  of a bare exception type.
- **Run page: stalled, reconnect, dry-run vs live are visible.** Mode chip,
  `aria-busy`, live-region stalled announce, reconnecting terminal state,
  session restore without auto-start. LabException code/message/hint on WS
  and HTTP start failures. API `RunInfo` carries `mode` / connection signals.

### Proactive health

- **`verify_reserve_change` / `verify_position_delta` now assert (opt-in).**
  Unconditional `_record_verification(..., True)` is gone. Modules that only
  observe a delta had `checks:` reworded so they do not claim a fact the check
  does not prove. `reserves_101` no longer claims owner-count decreased after
  a removal the module never performs.
- **Dry-run fee-debit mapping.** Ten write methods that reserved-for-fee but
  never debited now call `_debit_fee`. Conservation tests assert the fees the
  network actually charges.
- **Credit banners no longer lie `drops`.** Issued-currency credits print
  `credited_value` + currency; `credit_check_cash` no longer hardcodes drops
  onto `delivered_amount`.
- **Lint errors on zero-action `## Step` headings** (`len(found)==0`). Parser
  still first-match, one action per heading. `<!-- narrative-only -->` opt-out
  for prose steps.

### Stage A residuals (reopened and closed)

- **Windows `icacls` self-lockout when `USERDOMAIN` is unset (CRITICAL).** Grant
  used the bare `USERNAME`; listing returns `DOMAIN\user`; `/remove:g` stripped
  the only ACE and raised nothing. Compare on the qualified name icacls echoes;
  never strip the last grantee — raise `PERM_WALLET_ACL_FAILED`.
- **`create_issuer_wallet` always minted (CRITICAL).** Resume/re-run overwrote
  `.xrpl-lab/issuer_wallet.json`, orphaned the learner's trust line, locked
  reserve XRP (13/32 modules). Load-and-reuse if the file exists.
- **`FundResult.message` still dumped a credentialed faucet URL at ~10 CLI
  sites (HIGH).** Stage A had closed WS/runtime only. Every `fund_from_faucet`
  print now goes through `sanitize_endpoint`.
- **`_pin_sequence` silent revert (HIGH).** Exception path logged at debug and
  returned the unpinned tx — F-ad982e08 restored. Unpin = no retry; warning
  matches TXBCD-003. Tested the failure path, not only the happy pin.
- **WS redactor covered 1 of 3 credential shapes (HIGH).** Path tokens and
  query keys leaked; the test was userinfo-only. All three shapes now locate
  and hand to `sanitize_endpoint`.
- **`wallet_create` `save_state` unwrapped (HIGH).** Same miss as the CLI wrap
  inside the function `88c0a4e` just patched.

### Security / correctness (Stage A)

A health pass over the shipped v2.4.0 surface. Seven parallel domain agents audited
31,759 lines of Python plus the 3,677-line facilitator dashboard — a surface that had
never been audited before, because it had always sat inside the coordinator-owned docs
domain. 41 findings. Severities were re-rated by a five-seat, family-diverse OpenRouter
panel (deepseek-v3.2, qwen3.7-plus, llama-3.3-70b, command-a-03-2025,
nemotron-3-super-120b) with authorship and self-assigned severity stripped; the panel
moved 11 findings up and 2 down. Every fix below has a regression test that was
**verified red against the unfixed tree**, individually, by reverting its fix file.

**The dominant defect class was not unfixed bugs — it was fixes whose tests could not
fail.** Six previously-shipped remediations had regression tests that mocked around the
mechanism they claimed to protect: a symlink test one directory too shallow that passed
only via a Python 3.13 stdlib default, a sanitizer provably blind by design to the data
class it guarded, a duplicate-submit test asserting object identity instead of sequence
safety, a reserve-floor discipline applied to 2 of ~32 call sites, a drift gate covering
5 of N interfaces while advertised as blanket, and a test asserting a false library
behaviour to justify skipping coverage.

### Fixed / Security

- **`session-export` could exfiltrate another learner's secrets (CRITICAL).** The
  realpath containment gate rooted itself at `workspace.resolve()`, computed *after*
  `.is_dir()`/`.resolve()` had already followed a symlink planted at `.xrpl-lab` itself
  — making the check tautological. A directory symlink walked straight past it and a
  secret file was confirmed riding into a produced `.tar.gz`. The containment root is
  now the learner submission directory, and symlinked directories are **skipped, not
  followed**. Not fixed by adding names to a denylist: a name denylist is not a
  containment control.
- **`support-bundle` and `feedback` leaked RPC/faucet credentials (CRITICAL).**
  `generate_support_bundle()` sealed `rpc_url`/`faucet_url` verbatim into a shareable
  artifact — while the same bundle's doctor-check fields showed the correctly redacted
  URL right beside the raw one. The v2.4.0 fix for this exact data class had been
  applied everywhere except this one sibling, and the function had no test at all.
- **A credential-bearing faucet URL reached the console and the WebSocket stream
  (CRITICAL).** `ensure_funded()` printed `FundResult.message` verbatim; the non-testnet
  faucet refusal interpolates the operator's raw `XRPL_LAB_FAUCET_URL`, which can embed
  basic-auth userinfo or a query token.
- **The WebSocket output sanitizer could not see the leak (HIGH).**
  `_redact_output_text` was the sole sanitizer on that channel and is path-only by
  construction — its own regression test asserts URLs pass through untouched. It now
  also strips embedded userinfo, delegating to the same `sanitize_endpoint` the rest of
  the codebase uses. Credential-free explorer links still pass through byte-for-byte.
- **Wallet-seed file protection was never applied on Windows (HIGH).** `SECURITY.md`
  promised owner-only permissions unconditionally; on win32 the code logged a warning
  and continued, and all seven regression tests for the property were skipped on that
  platform. Now enforced with real ACLs via `icacls` — inherited ACEs stripped, current
  user granted, surviving explicit principals removed — verified against real `icacls`
  output, raising `PERM_WALLET_ACL_FAILED` rather than continuing. `SECURITY.md` now
  states what each platform actually guarantees, and what it does not.

### Fixed — safety defaults that failed open

- **`--dry-run` could be defeated by a hyphen (HIGH).** `start_run()` treated the mere
  *presence* of a `dry-run` query key as "the caller was explicit" and skipped the
  server-wide safety default — but only `dry_run` ever binds to the route parameter, so
  the value was silently discarded. `create_app(dry_run=True)` plus `?dry-run=true`
  produced a **live** run. The key is now read explicitly and aliased, or the request
  is rejected.
- **The dashboard auto-started runs from a URL, and failed open to live (HIGH).**
  `run/[id].astro` began a run on page load from a query param with no confirmation, and
  every value other than the literal `'true'` meant live — while the module page's own
  primary button constructed exactly that URL. It re-fired on every reload, restore, or
  shared link. Auto-start is removed: a run now begins only from an explicit click.

### Fixed — correctness

- **A retry could still land a duplicate transaction (HIGH).** `Transaction` is a frozen
  dataclass and `autofill()` re-fetches a fresh `Sequence` regardless of object
  identity, so the prior fix — and its identity-only test — never covered the real
  mechanism. The Sequence is now pinned once before the retry loop.
- **Non-XRP `delivered_amount` was credited as drops (HIGH).** `credit_player_deposit()`
  labelled any issued-currency delivery as drops; credit is now derived from the real
  delivered value with its currency and issuer.

### Fixed — dry-run fidelity and curriculum honesty

Several shipped lessons failed their own closing checkpoint on every `--dry-run`, for
reasons no test covered. These are the same class as the above: the product asserting
something it had never verified.

- **The dry-run reserve floor reached 2 of ~32 write methods (HIGH).** Escrow, Checks,
  Payment Channels, NFT, DID, Credentials, Permissioned Domains, MPT, Freeze,
  SignerListSet and AMM could all report `tesSUCCESS` for operations the real ledger
  rejects with `tecUNFUNDED`/`tecINSUFFICIENT_RESERVE`. For a training product that is
  not a fidelity gap but a false lesson. The reserve check now applies to every write
  method.
- **The dry-run transport collapsed every seed to one synthetic address**, so ledger
  state written under one identity was read back under another. Trust lines merged the
  holder's and recipient's buckets (`token_escrow_101` escrowed and credited the same
  bucket, so the recipient's balance "changed by 0"); AMM LP tokens were keyed where the
  verify step could never read them (`amm_liquidity_101` and `dex_vs_amm_risk_literacy`
  both printed "No LP tokens received" after a successful deposit); MPT authorizations
  landed under a different key than the payment looked up
  (`mpt_distribution_101` failed `tecNO_AUTH` against a holder who *had* authorized).
  Callers now pass the real address; fixture callers keep the old behaviour.
- **`token_escrow_101` could never teach its own advertised lesson (HIGH).** Step 10
  promised `tecNO_PERMISSION`, but `asfAllowTrustLineLocking` is account-wide, so once
  the module's issuer opted in no token it issued could ever produce that error. The
  required setup action existed but no step called it, so learners hit `tecNO_LINE`
  every time while the run reported success. The handler now fails loud and named when
  the prerequisite is absent, and the module wires the missing step so the real lesson
  fires.
- **A step carrying two actions silently ran only the first.** The module parser takes
  the first action comment per heading, so `token_escrow_101`'s combined
  trust-and-receive step never issued the token — breaking its own later escrow. The
  step is split, and a lint now fails any heading carrying more than one action so this
  cannot recur silently. (The parser convention is unchanged and deliberate: one action
  per heading.)

### Changed

- The module page offers a single "Run Module" action; the dry-run/live choice is made
  on the run page itself, by a click.
- `xrpl-lab lint` gains the one-action-per-heading check.

### Tests

1663 → 1897 passing; skipped 26 → 24 (two win32 wallet tests hidden behind a
blanket `skipif` now actually execute). Plus 17 vitest in CI.

## 2.4.0 — 2026-07-12

**Fourth dogfood re-swarm** — a deep health pass on the shipped v2.3.0 surface (2 CRITICAL +
15 HIGH fixed, every finding confirmed on primary source or the installed library and
cross-checked on a disjoint-family cloud panel), then a four-module **"run a real game-studio
treasury on XRPL"** curriculum expansion. **28 → 32 modules, 1346 → 1663 tests.** Every new
module was verified against the live XRPL testnet where its transaction path could be reached.

### Added — the treasury bundle (4 mainnet-live modules)
- **Multisig Treasury** — `multisig_treasury_101` (**foundations**): put N-of-M signer control on
  a studio hot wallet with a native `SignerListSet`, move funds with a multi-signed Payment the
  treasury key never touches, and hit the `tefBAD_QUORUM` wall below quorum. Teaches weighted
  quorum arithmetic, the empty-`SigningPubKey` multisign shape, the fee-per-signature cost, and
  the exact `SignerQuorum=0`-plus-entries-omitted delete (half a delete is `temMALFORMED`).
- **Custodial Player Crediting** — `custodial_crediting_101` (**payments**, composes
  `delivered_amount_101`): one pooled treasury, many players attributed by a 32-bit
  `DestinationTag`. Enable `asfRequireDest` so untagged deposits bounce `tecDST_TAG_NEEDED`,
  resolve tag→player in your own off-ledger registry (a tag is a routing hint, not
  authentication), and credit from `delivered_amount`, never `Amount`.
- **Credential-Gated Deposit Gate** — `deposit_gate_101` (**identity**, composes
  `credentials_101`): completes the XLS-70 arc. Enable Deposit Authorization so the treasury
  rejects unsolicited Payments (`tecNO_PERMISSION`), then clear senders by address
  (`DepositPreauth Authorize`) and by held credential (`AuthorizeCredentials` + `CredentialIDs`).
  Teaches both clearance paths, their guardrails (`temCANNOT_PREAUTH_SELF` / `tecDUPLICATE` /
  `tecNO_ENTRY`), the `CredentialIDs`-vs-`DomainID` distinction, and payout/treasury separation.
- **Checks** — `checks_101` (**payments**): deferred pull-payments — the claimable-reward
  pattern. Write a Check authorizing a player to pull up to `SendMax`, prove on-ledger the funds
  are **not** locked (unlike Escrow), cash it, credit from `delivered_amount`, and cancel an
  unredeemed one. Teaches that `CheckCreate` success is never a guaranteed payout and that only
  the Destination may cash (`tecNO_PERMISSION`).

### Fixed / Security
- **DEX market-making taught the wrong on-ledger direction (CRITICAL).** The strategy "ask" leg
  built an `OfferCreate` with `TakerPays=LAB` / `TakerGets=XRP` — a *buy* of the token — while the
  console and all three DEX modules narrated *selling* it; nothing verified direction and the
  inventory guardrail gated the wrong asset. Fixed (the bid was already correct), with a permanent
  direction assertion so an inversion can't pass silently again.
- **`state.json` could silently lose progress under concurrency (CRITICAL).** The
  load→mutate→save cycle had no lock or compare-and-swap, so the CLI racing the `serve` dashboard
  clobbered recorded modules/transactions with no error surfaced. Now cross-process lock + merge
  protected.
- **The live-testnet path was broken against xrpl-py 4.5.** `submit_and_wait` raises on a
  validated `tec` (the tec-handling branch was dead code, and a landed transaction was resubmitted
  — 3× fees); `fetch_tx` parsed the pre-API-v2 response shape, so the honest-pack verifier branded
  learners' own real receipts as forged. Both fixed against the installed library; the all-dry-run
  suite could not have caught either.
- **Token escrow built a `temMALFORMED` transaction.** `create_token_escrow` set neither
  `FinishAfter` nor a `Condition`, which `fix1571` rejects on real testnet (the dry-run masked it).
  Fixed with a `finish_seconds` field and dry-run parity.
- **Credential leakage into shareable artifacts.** A user-configured RPC/faucet URL — which can
  embed basic-auth or path/query tokens — was sealed verbatim into proof/audit packs and, via the
  doctor's check details, into the shareable support bundle. All sites now sanitize to
  `scheme://host[:port]` before sealing.
- **`session-export` followed symlinks**, so a planted `→ wallet.json` symlink could exfiltrate a
  facilitator's seed into the shared cohort archive. Symlink entries are now skipped with a
  workspace-containment gate.
- Plus: dry-run XRP-conservation and negative-amount fidelity fixes; a WebSocket output-channel
  that bypassed the error-envelope sanitizer; escrow/offer sequence capture by identity instead of
  `[-1]`; non-atomic artifact writes; an audit-pack integrity verifier; CSV formula-injection
  hardening; and a centralized, configurable dashboard `API_BASE` with honest hosted-preview
  messaging.

### Internal
- The health pass ran as a control-plane-coordinated dogfood swarm: six isolated-worktree fix
  agents with mechanical ownership enforcement (0 violations), each finding's protocol facts
  cross-checked on a disjoint-family Ollama Cloud panel. Two latent bugs surfaced by the new
  modules were fixed in passing (a `_SecretValue`-in-a-list rollback-snapshot crash; a
  drops-vs-XRP unit mismatch in the checks credit path).

## 2.3.0 — 2026-07-05

**Third dogfood re-swarm** — a full health pass (bug/security → proactive → humanization →
visual polish, every finding adversarially cross-verified), then the honest-pack feature
finished end-to-end and four new mainnet-live curriculum modules. **21 → 28 modules, 1105 →
1346 tests.**

### Added
- **Token Escrow** — `token_escrow_101` (**payments** track): escrow *issued currency*, not
  just XRP (TokenEscrow / XLS-85, mainnet-live 2026-02-12). Teaches the mandatory per-asset
  issuer opt-in (`asfAllowTrustLineLocking` — missing it → `tecNO_PERMISSION`), the
  issuer-cannot-be-source rule, and the mandatory `CancelAfter` (no open-ended token escrow).
- **Credentials** — `credentials_101` (**identity** track): on-ledger KYC / age attestations
  (XLS-70, mainnet-live 2025-09-04). The two-party model — an issuer creates a provisional
  attestation, the *subject* accepts it (transferring the owner reserve to the subject) — with
  the `tecNO_TARGET` / `tecDUPLICATE` / subject-only-accept teaching paths.
- **Permissioned Domains & Gated DEX** — `permissioned_domains_101` (**identity** track,
  advanced): compose credentials into a compliant gated economy (XLS-80/81). A domain lists
  accepted credentials; a credentialed account trades in it, an un-credentialed one is refused.
  Teaches the full-replace revocation gotcha, the `CredentialIDs`-vs-`DomainID` conflation, and
  the `PermissionedDomainDelete` compensator.
- **Delivered Amount: the partial-payment exploit** — `delivered_amount_101` (**payments**):
  the #1 XRPL backend footgun. A `tfPartialPayment` Payment returns `tesSUCCESS` while
  delivering far less than its `Amount` claims; a backend that credits `Amount`/`DeliverMax`
  instead of the metadata `delivered_amount` loses money. Submit-and-learn demonstration.
- **Verified status, visible everywhere** — the honest-pack verification state now surfaces in
  `xrpl-lab status` / `list` / `tracks`, `/api/status`, `/api/modules`, and the dashboard
  (a completed-but-unverified module reads distinctly from a proven one), not just in
  `proof verify`.

### Fixed / Security
- **The proof pack could claim a verification that never happened.** The pack now carries a
  per-module `verified` flag and a top-level `all_verified` folded into its SHA-256 seal, and a
  module whose on-ledger verification **failed** (or could not run because a prior step didn't
  produce its output) is recorded as UNVERIFIED — no longer a silently-green "completed". 20
  verify handlers that short-circuited on a missing prerequisite now record the honest verdict.
- **The flagship payment-channel module taught a transaction rippled would reject** — the
  `PaymentChannelClaim` redeem step omitted the required `Amount` field (`temMALFORMED` on real
  testnet; the dry-run masked it). Fixed, with a dry-run guard so it can't regress.
- **A 10×-stale reserve fact** — `doctor` and the strategy estimate taught the pre-2024 10 XRP
  base / 2 XRP owner reserve (the network reduced them to 1 / 0.2 on 2024-12-02, and the
  curriculum already taught the correct figure). Corrected, single-sourced in `reserves.py`, and
  guarded so it can't drift again (code *and* module prose).
- **Deep Freeze (XLS-77d) was taught as not-yet-mainnet-live** — it activated on 2025-05-05;
  the freeze module now teaches it as the real compliance-grade tier.
- **Dry-run ↔ testnet parity** — the dry-run now rounds >6-decimal XRP amounts to the nearest
  drop exactly like the network (the prior release rejected them on a factually-wrong premise),
  rejects negative / over-max amounts the network rejects, and no longer lets a negative AMM
  deposit silently corrupt the pool.
- **`audit --dry-run` minted a hash-sealed "verified" pack over fabricated results** — the audit
  pack now stamps its dry-run provenance into the seal and renders a SIMULATED banner;
  `xrpl-lab audit` exits non-zero on a failed verdict; `verify --tx` does too.
- **DoS / hardening** — `/api/verify` gained request-body and claim-count caps; a transitive
  `msgpack` CVE (GHSA-6v7p-g79w-8964) was floored to 1.2.1; `cohort-status` no longer leaks an
  absolute `--dir` path into a shareable roster.

### Changed
- The `doctor` regained its **warning** tier — informational checks (curriculum drift, a safe
  env override) no longer read as red failures under an "environment is broken" banner.
- The dashboard landing surfaces the blockers / next-step the server already computed; the module
  page cautions before running with unmet prerequisites; proof/certificate verify failures now
  say *how to fix* them; mobile-drawer focus-trap + `Escape` + a skip-to-content link close the
  dashboard a11y gaps.
- `xrpl-py` transaction construction for all four new tx types verified against xrpl-py 4.5 via
  `.to_xrpl()` serialization; every new signing method is covered by the reflection-based
  testnet-only mainnet-refusal completeness gate.

### Tests + tooling
- **1105 → 1346 tests** (deterministic, 3× stable), ruff clean, `pip-audit` clean, site builds,
  `gen_docs --check` current. **21 → 28 modules.** Every stage adversarially cross-verified;
  the honest-pack proof-contract change and all four new modules independently re-audited.

## 2.2.0 — 2026-06-22

**Re-swarm release** — a full dogfood re-swarm over the shipped v2.0.0: a four-stage
health pass (every finding cross-family verified), then six new capabilities. Three new
curriculum modules round out the game-economy tracks, the proof-by-artifact loop becomes
checkable in the browser, and the facilitator/CLI surface gains the exports workshops
actually need.

### Added
- **Payment Channels** — `payment_channel_101`, a new **payments**-track module teaching XRP
  micropayments: lock XRP once, sign many **off-ledger** claims for free, and let the receiver
  settle the latest on-ledger (`PaymentChannelCreate` / `Fund` / `Claim`). The native rail for
  tipping, pay-per-action, and streaming rewards — "sign many, settle once". XRP-only on
  mainnet, taught honestly.
- **Token Freeze** — `token_freeze_101` (**tokens** track): the issuer's two non-destructive
  sanction levers below clawback — **Individual Freeze** (`TrustSet` tfSetFreeze, one holder)
  and **Global Freeze** (`AccountSet` asfGlobalFreeze, the whole currency), both reversible.
  Deep Freeze (XLS-77d) is deliberately excluded as not-yet-mainnet-live.
- **MPT distribution** — `mpt_distribution_101` (**tokens** track): the missing half of the MPT
  story — a holder opts in (`MPTokenAuthorize`), then the issuer actually **pays** the token to
  a player (Payment with an MPT amount). The issued game currency finally moves.
- **Browser proof verifier** — a new **Verify** dashboard page (and `POST /api/verify`) checks a
  pasted proof pack or certificate: offline SHA-256 integrity plus optional on-ledger `--live`
  re-fetch of every transaction. The "anyone can re-check this proof against the public XRPL"
  promise is now reachable without the Python CLI.
- **Download artifacts** from the dashboard (proof pack / certificate / reports), and
  `xrpl-lab cohort-status --format csv` for a gradebook-ready cohort roster.

### Fixed / Security
- **The "no secrets in proof pack / certificate" gate was vacuous.** It planted a sentinel seed
  in a `wallet.json` the artifact generators never read, so it could not have failed. Replaced
  with a real closed public-field allowlist plus a meta-test that proves the gate fires on a
  leak regression. The product's headline "no secrets" guarantee is now actually tested.
- **Three modules taught a 10×-wrong XRPL reserve.** The owner reserve was stated as 2 XRP; it
  was reduced to **0.2 XRP** on 2024-12-02. Corrected in the trust-line, DEX-literacy, and
  market-making modules.
- **`doctor` no longer leaks filesystem paths** (which carry the OS username/home) into the
  shareable feedback bundle — the path-redaction fix is extended to the local-filesystem checks
  it previously missed.
- **`verify_escrow_finished` no longer falsely reports an escrow "gone"** when the testnet
  create-sequence lookup can't be resolved; it now reports indeterminate and paginates the lookup.
- **Dry-run ↔ testnet parity**: the dry-run now rejects the same inputs testnet rejects — XRP
  amounts finer than 6 decimal places, and issued payments over the trust-line limit — so a
  dry-run "pass" can't mask a real-network failure.

### Changed
- `doctor` and the WebSocket runner gained diagnostic breadcrumbs for previously-silent failure
  paths; the dashboard Network status indicator now reflects the real network; a dead, less-
  resilient WebSocket client was removed from the dashboard library; the CI drift gate now also
  guards doc-only edits.

### Tests + tooling
- **1062 → 1105 tests** (deterministic, 3× stable), ruff clean, site builds. **21 → 24 modules.**
  Every new signing method is covered by the testnet-only mainnet-refusal completeness gate.

## 2.0.0 — 2026-06-16

**Prove It For Real** — a major release that makes the "prove by artifact" thesis literally true, completes every transaction lifecycle the curriculum teaches, and adds a game-economy controls track. Driven by a full dogfood swarm (health pass A/B/C/D + a three-wave feature pass + final test), every change adversarially verified.

### Added
- **Ledger-anchored proof verification.** `xrpl-lab proof verify <file> --live` and `cert-verify <file> --live` now re-fetch every claimed transaction from the public XRPL and confirm it is `validated`, succeeded (`tesSUCCESS`), and matches the pack's recorded account/type — so a proof is checkable against the ledger by anyone, with no trust in the learner's machine and no server. A pack with a fabricated txid still passes the offline SHA-256 hash but now **fails** the live check. Dry-run packs honestly report "no on-ledger transactions to verify"; mixed packs verify only their real-network legs. The original (no-`--live`) hash check is unchanged.
- **Complete transaction lifecycles** — no module teaches half a story anymore:
  - **Escrow finish & cancel** (`EscrowFinish` / `EscrowCancel`) + a new `escrow_finish_101` module: create a time-locked escrow, release it after `FinishAfter`, or reclaim it after `CancelAfter`. (Previously XRP could be locked in an escrow with no way to release it.)
  - **DID delete** (`DIDDelete`) — `did_101` now closes the identity lifecycle (anchor → verify → revoke).
  - **NFT burn** (`NFTokenBurn`) — `nft_minting_101` now teaches freeing the reserve by burning the asset.
- **Game Economy Controls** — a new content wave for studios running a live token + asset economy (v1.8.0 taught *creation*; v2.0.0 teaches *control + trade*), all mainnet-live capabilities:
  - **`clawback_101`** — an issuer recalls issued tokens from a holder (`Clawback`, XLS-39) — the anti-exploit / anti-RMT lever.
  - **`nft_marketplace_101`** — list and atomically settle a game-asset sale (`NFTokenCreateOffer` / `NFTokenAcceptOffer`) with protocol-enforced creator royalties (`TransferFee`) on resale.
  - **`dnft_evolving_item_101`** — mint a mutable NFT (`tfMutable`) and upgrade it (`NFTokenModify`, XLS-46): the on-ledger "leveling game item" pattern.
- **`game_economy_capstone`** — a culminating module (new `capstone` track) that composes the tracks into one build — issue a currency, mint and trade an asset, escrow a reward, audit the trail — producing a single ledger-verifiable proof.
- **Single-source curriculum** — the module table, track list, ordering, and counts in the README, landing page, and handbook are now **generated** from one canonical manifest (`xrpl-lab curriculum manifest`) via `scripts/gen_docs.py`, with a CI **drift gate** (`tests/test_docs_drift.py`) that fails if any surface diverges. Adding a module can no longer leave docs stale.
- **`kb_source` provenance binding** — KB-sourced modules carry a `kb_source` capability slug in front-matter, emitted in the proof pack, so a learner's real testnet receipt self-describes which xrpl-knowledge capability it proves (proof-by-artifact loop into the `v_proven` tier). The linter cross-checks `kb_source` against the knowledge base when present (gracefully skipped without it), catching fabricated slugs that would be silently dropped at ingest.

### Security
- **Testnet-only mainnet-refusal coverage now spans all signing methods.** The fail-closed guard test was extended from 5 to all 9 (now 13, with the v2.0.0 additions) signing methods, plus a reflection-based completeness gate that fails if any future signing method is added without mainnet-refusal coverage. Every new signing method (escrow finish/cancel, DID delete, NFT burn, clawback, NFT offers/modify) refuses a mainnet or unknown RPC/faucet override before the wallet seed loads.
- **`serve --host 0.0.0.0` now warns.** Binding to all interfaces was misclassified as loopback, silently suppressing the "no authentication on the network" exposure warning; `0.0.0.0` and `::` now warn correctly.
- **No path leakage on a locked state file** — `load_state` (and the cohort scan) now handle an unreadable `state.json` with a path-free message instead of a raw traceback.

### Fixed
- **Version desync (shipped in 1.8.0).** The npm wrapper hard-coded `1.7.1`, so `npx @mcptoolshop/xrpl-lab@1.8.0` downloaded the **1.7.1** binary; `__version__` was also stale and sealed into every proof pack / certificate / audit pack. The runtime version now single-sources from package metadata, all literal surfaces are bumped together, and `release.yml` gates the npm wrapper version against the release tag so this cannot recur.
- **Dry-run ↔ testnet parity** — issued-currency payments now credit the correct destination's trust line; `owner_count` is tracked per-address; escrow sequence is populated for finish/cancel.
- **`fetch_tx` no longer reports a succeeded transaction as failed** when the read-back times out — a network fetch error is surfaced as a distinct "couldn't reach the ledger" reason, not a verification failure.
- A single malformed `account_nfts` / `account_offers` entry no longer drops the whole list; a faucet `200` with a non-JSON body now retries with an actionable message; `get_network_info` failures log at a visible level.
- Curriculum modules trapped in a prerequisite cycle are surfaced (with a warning) instead of silently vanishing from `start` / `status`; `module init` accepts all nine tracks; the runner's module report includes every transaction-producing action.

### Changed
- Failure paths in the NFT / escrow / DID / MPT handlers now teach the XRPL result code inline (Category / Meaning / Action), matching the rest of the workbook.
- Dashboard: the module-detail fetch and read-only pages report honest HTTP-error vs offline states; the run page announces progress to screen readers and uses the design-system tokens; handbook/landing reflect 21 modules across ten tracks.

### Tests + tooling
- **813 → 1062 tests** (3× stable), ruff clean, shipcheck 100%. **16 → 21 modules**, **9 → 10 tracks**. New `xrpl-lab curriculum manifest` command; pytest now surfaces new deprecations (`error::DeprecationWarning`).

## 1.8.0 — 2026-06-14

KB-sourced module expansion — four new tracks and four new modules, built from the verified
xrpl-knowledge corpus, plus a transport fix that restores the live-network path.

### Added
- **Four new tracks** (nfts, tokens, payments, identity) with four new modules, each teaching one
  capability and verifying it on-ledger:
  - `nft_minting_101` (nfts) — mint a native NFT game asset (NFTokenMint, XLS-20): taxon, URI, royalty.
  - `mpt_issuance_101` (tokens) — issue a Multi-Purpose Token game currency (MPTokenIssuanceCreate, XLS-33).
  - `escrow_101` (payments) — lock XRP in a time-based escrow (EscrowCreate).
  - `did_101` (identity) — anchor a Decentralized Identifier (DIDSet, XLS-40).
- Transport support for `NFTokenMint`, `EscrowCreate`, `DIDSet`, `MPTokenIssuanceCreate` (+ `account_nfts` /
  `account_objects` queries) in both the dry-run and testnet transports; new `nft` / `escrow` / `did` / `mpt`
  actions. All four verified live on XRPL Testnet.
- Modules are sourced from the [readouts](https://github.com/mcp-tool-shop-org/readouts) **xrpl-knowledge**
  corpus (verified, mainnet-status-tagged capabilities); on-ledger receipts feed back as a "proven" tier.

### Fixed
- **Real-network path restored.** xrpl-py 4.5.0's `AsyncJsonRpcClient` is not an async context manager, so the
  transport's `async with AsyncJsonRpcClient(...)` raised on every live call. Wrapped in a stateless
  `@asynccontextmanager` (`_rpc_client`). The all-dry-run suite never caught it; now spot-checked on testnet.

### Tests
- +28 offline tests (NFT / token / escrow / DID) — 813 passing. ruff clean.

## 1.7.1 — 2026-06-14

Packaging + CI follow-up to v1.7.0 — completes the npm distribution channel, patches three dependency CVEs, and fixes the dependency-audit gate.

### Security
- **Dependency security floors.** Patched three known CVEs by pinning to fixed releases and re-locking. Two are **runtime** floors shipped to users: `idna>=3.15` (CVE-2026-45409, transitive via httpx) and `starlette>=1.0.1` (PYSEC-2026-161, transitive via fastapi). One is a **dev** floor: `urllib3>=2.7.0` (PYSEC-2026-141/142, transitive via pip-audit/requests). The audited tree now carries no known CVEs.

### Packaging
- **npm distribution now publishes via OIDC trusted publishing.** `@mcptoolshop/xrpl-lab` is published from this repo's new `release.yml` (on tag push) using npm provenance + OIDC — **no tokens**. The binary-launcher wrapper (`package.json` + `bin/xrpl-lab.js`) now lives in-repo beside the Python package; `npx @mcptoolshop/xrpl-lab` downloads the SHA-256-verified release binary for the matching tag.

### CI
- **`pip-audit` gate fixed.** Dropped `--strict`: it makes pip-audit exit non-zero whenever a dependency is *skipped*, including the editable self-package we skip with `--skip-editable`, so the audit failed even with zero vulnerabilities (`distribution marked as editable`). Without `--strict` the audit still fails on any *real* vulnerability. The single residual advisory against `pip` itself — the installer toolchain, not a declared dependency — is explicitly ignored; `verify.sh` updated to match.

## 1.7.0 — 2026-06-14

Testnet-Only Enforcement, Network Honesty, and a Dashboard Redesign — a re-audit dogfood swarm (Stage A security, Stage B/C proactive + behavioral health, Stage D visual polish via Claude Design), each wave audit → amend → adversarially verified.

### Security
- **Testnet-only is now enforced in code, not just by default + docs.** A new `classify_network()` (fail-closed, suffix-spoof resistant) gates all five signing methods **and** the faucet: a mainnet or unrecognized `XRPL_LAB_RPC_URL` / `XRPL_LAB_FAUCET_URL` override is refused before the wallet seed touches the network. `network_name`, `get_network_info`, and `doctor` now report the real endpoint instead of a hard-coded `"testnet"`.
- **PyPI publish action SHA-pinned** (`pypa/gh-action-pypi-publish@…` v1.14.0) — the sole un-pinned action, on the only `id-token: write` job.
- **No path leakage across the WS boundary** — the session-export `MANIFEST.json` no longer embeds the facilitator's absolute path; the runner's recovery- and completion-save guards surface only the exception type name (full detail to the server log).

### Network honesty (artifacts)
- Proof packs, certificates, reports, the feedback bundle, `/api/status`, and the dashboard no longer mislabel dry-run/devnet runs as `"testnet"`. `state.network` is stamped per-run from the active transport; per-tx explorer links resolve from each transaction's own network (`testnet.xrpl.org` / `devnet.xrpl.org` / none) — **no more dead `testnet.xrpl.org` links baked into a sealed dry-run proof pack.** The top-level pack network reads `"mixed"` when a session spanned networks.
- **`GET /api/status`** now returns `network` + `version`; **new `GET /api/health`** is an instant, network-free liveness probe (distinct from the network-bound `/api/doctor`).

### Dashboard redesign
- A full **"calm instrument panel"** visual redesign (via Claude Design): a sidebar shell, a real type system (Space Grotesk / Hanken Grotesk / JetBrains Mono, embedded offline), status encoded as shape + glyph + label + hue, an accessible ARIA tablist for Artifacts, and a **branded, focus-trapped modal that replaces the native `confirm()`/`alert()`** kill dialog.
- **`xrpl-lab serve` mounts the built dashboard in-process** (`./site/dist` or `$XRPL_LAB_DASHBOARD_DIR`) — a single command serves both the API and the dashboard; warns on a non-loopback bind.
- `serve` configures application logging (facilitator breadcrumbs now surface); a 45s WS **liveness watchdog** flags a silently-hung server; fresh-install empty-state guidance; `doctor.log` retains each check's hint.

### Reliability
- Windows atomic-write race fixed (`os.replace` bounded retry under concurrent `state.json` reads); faucet 429 backoff bounded; fire-and-forget session-cleanup tasks retained against asyncio GC.

### Tests + CI
- **702 → 785 tests** — testnet-only enforcement (incl. host-spoof + faucet-override), network honesty (no dead dry-run links), atomic retry, adversarial no-secret / no-path-leak, `/api/health`, WS back-pressure. CI adds a `pip-audit` dependency scan; the testnet smoke test gains failure observability.

## 1.6.0 — 2026-05-01

Hardening + Workshop Resilience — security tightening, structured error envelopes, AMM math correction, and four new facilitator commands. Driven by a 10-phase dogfood swarm covering Stage A bugs/security, Stage B proactive defense, Stage C humanization, Stage D visual polish, and a Feature Pass over deliberate workshop gaps.

### Security
- **WebSocket Origin enforcement** — `/api/run/{id}/ws` rejects non-allow-listed origins with close code 4003 + structured close-reason citing the allow-list. Mitigates cross-origin attack surface against the dashboard runner.
- **Wallet seed atomic write** — `actions/wallet.py` now uses `os.open(O_WRONLY|O_CREAT|O_TRUNC, 0o600)` instead of `write_text`+`chmod`. Closes the TOCTOU window where another process could read the file between create and chmod.
- **Workspace mode policy** — home directory `~/.xrpl-lab/` enforced 0o700 (private secrets); workspace `./.xrpl-lab/` left 0o755 (designed-shareable for facilitator review). Two-tier policy documented in `SECURITY.md`.
- **Structured error envelopes** — every WS error frame now emits `{code, message, hint, severity, icon_hint}` via the canonical `_error_envelope()` producer. No path leakage, no internal-state leakage. Pedagogically routed: `severity` drives dashboard styling, `icon_hint` drives glyph choice.
- **`RUNTIME_FAUCET_RATE_LIMITED` end-to-end delivery** — testnet faucet 429 responses are humanized at the transport layer, raised as `LabException(faucet_rate_limited())` from runtime `ensure_funded`, and reach the WS envelope with severity=warning + icon_hint=clock. Distinct UI treatment from generic network errors.
- **Bounded WS queue** — `_safe_put` drops oldest-then-newest under back-pressure; documented per-connection memory ceiling.

### Workshop resilience
- **State.json atomic writes** — `state.py` write-to-tmp + `os.replace` for crash-safe persistence; stale `.tmp` siblings cleaned up before write to avoid partial-write reuse.
- **WS reconnect with lifetime cap** — dashboard run page reconnects on transient disconnects with exponential backoff and a 20-attempt lifetime ceiling. Per-cycle budget resets on first successful message.
- **`doctor` depth** — pedagogical messages for `tecNO_DST` (10-XRP base reserve activation), `tecINSUF_RESERVE` (per-object reserve scaling), `tecNO_LINE` (token opt-in security model), `telINSUF_FEE_P` (testnet fee dynamics).
- **Recovery + status humanization** — `xrpl-lab status`, `xrpl-lab recovery`, `xrpl-lab tracks` rewritten for warmth and clarity. Trust-line failures explain directionality + opt-in. Already-completed messages clarify `--force` semantics.
- **Color-independence** — projector-friendly icon + color + text on every status surface (`doctor`, `list`, `status`, `tracks`). Verified under `NO_COLOR=1`.

### New facilitator features
- **`xrpl-lab cohort-status`** — aggregates per-learner status across a cohort directory. Tolerates corrupt state.json per-learner with a warning row. Table + JSON output.
- **`xrpl-lab session-export`** — archives all learner artifacts (proofs, reports, audit packs, certificates) with a SHA-256 manifest. Excludes `wallet.json`, `state.json`, `doctor.log` by design. tar.gz + zip formats.
- **`xrpl-lab reset --module MODULE_ID`** — granular per-module reset that preserves wallet, audit packs, and other modules. Closes the "stuck on one module" recovery gap.
- **`xrpl-lab module init`** — scaffolds a lint-passing module skeleton with frontmatter, step section, and TODO markers. Validates against curriculum catalog.
- **DELETE `/api/runs/{run_id}`** — facilitator can cancel a stuck learner run; emits `RUNTIME_CANCELLED` envelope, closes WS with code 1000, frees concurrency slot. Idempotent on already-cleaned runs.
- **Facilitator dashboard page** — new `/app/facilitator/runs/` lists active learner runs with kill button and cohort capacity badge. Auto-refreshes; pauses polling when tab hidden; cleans up listeners on Astro client-side nav.

### Distribution
- **Auto-publish to PyPI** — `.github/workflows/publish-pypi.yml` triggers on `release: published`, with prerelease guard (`!github.event.release.prerelease`) preserving `workflow_dispatch` manual fallback.
- **`verify.sh` uses `uv build`** — single command produces sdist + wheel; works in uv-managed venvs without pip on PATH.

### Pedagogy
- **AMM math correction** — first-LP deposit uses Uniswap V2 `sqrt(a*b)` (not arithmetic mean); subsequent deposits use binding-ratio `min(da/pa, db/pb)` with refund of the over-provided side. Zero-pool deposits return zero LP per the V2 invariant. Receipt audit module's verdict logic now matches.
- **Error message humanization with XRPL concepts** — every error path teaches the concept it surfaces (reserves are minimum balance not fee; trust lines are directional; fee dynamics scale per testnet load). Mechanical strings replaced with pedagogically-routed text.

### Documentation
- **`CONTRIBUTING.md`** — community contributor guide for module authors, including the new `xrpl-lab module init` workflow.
- **`SECURITY.md` workshop-setup section** — facilitator-facing setup guidance (per DD-4 carry-in resolution).
- **README Commands block** — 4 new v1.6.0 commands listed with accurate help text.
- **README threat model paragraph** — refreshed to reflect WS Origin enforcement, atomic writes, workspace mode policy, and the "protected by file permissions, not encrypted" correction.

### Tests
- **+162 tests across the swarm** (564 → 726). Highlights: `TestErrorEnvelopeBackwardCompat` (parametrized severity-mapping per code prefix), `TestDeleteRunEndpoint` (DELETE → WS message delivery), `TestSessionExport` (extraction round-trip + secret-leakage scan), `TestInputModuleNotFoundEmissionPath` (Pattern #3 production-emission-path closure), `TestWalletParentDirMode` (DD-1 0o700 enforcement), 14 focused tests for the new `_atomic_write_json` helper.
- **0 xfailed sustained throughout** — strict gate held across all 60+ commits.

### Refactors (Phase 10 carry-in closures)
- `_atomic_write_json` helper extracted from `wallet.py` + `state.py` (DRY).
- `_ALLOWED_ORIGINS` single source of truth in `xrpl_lab/api/runner_ws.py`; imported by `xrpl_lab/server.py`.
- Test-side `._*` AppleDouble glob skip in `tests/test_linter.py` (T9 exFAT defense).
- Session-isolation fixture applied to `TestRunWebSocket` and `TestStartRun` classes.

## 1.5.0 — 2026-04-15

Humanization Pass — clearer, steadier, more motivating copy across every learner-facing surface.

### Voice Lock (5A)
- Canonical voice definition: "clear, steady, respectful, lightly encouraging"
- Voice constant added to `workshop.py` module docstring as the single reference

### Module Openers + Closers (5B)
- Removed mechanical "Welcome to X" pattern from all 12 module openers
- Varied checkpoint closers — no more identical footer boilerplate
- Dropped repetitive "Your report and transaction IDs are saved" from all modules
- Each module now opens with what you'll learn and closes with what comes next

### Fear-Point Reassurance (5C)
- Added "nothing here is permanent" and "testnet costs nothing" at trust line, DEX, reserve, and AMM entry points
- AMM and DEX vs AMM modules note "no real assets at risk" (dry-run mode)
- Account hygiene opener: "routine maintenance, not surgery"

### Recovery + Blocker Copy (5D)
- Humanized all blocker messages in `workshop.py` — less mechanical, more reassuring
- Recovery hint situations and explanations rewritten for warmth and clarity
- "No wallet configured" → "No wallet yet"; "Module X requires" → "X builds on Y"

### Completion + Track Recaps (5E)
- Runner completion panel: cleaner title, grammar-aware transaction count
- CLI tracks and recovery panel titles simplified ("Tracks", "Recovery")

### CLI/Dashboard Copy Pass (5F)
- Status panel: "Next up" instead of "Next", "Last completed" instead of "Last"
- Doctor output: dropped "Hint:" prefix, cleaner pass/fail language
- Error hints humanized: shorter sentences, warmer tone
- `tx_failed` message simplified from "Transaction failed with result: X" to "Transaction failed: X"

### Docs Tone Alignment (5G)
- README tagline: added "no cloud" alongside "no accounts, no fluff"
- README and handbook workshop sections: "Everything runs locally"

### Tests
- 564 tests, 0 failures, ruff clean

## 1.4.0 — 2026-04-15

Workshop Spine — facilitator status, support bundles, track summaries, and recovery guidance.

### Facilitator Status Truth (4A)
- `workshop.py` — `LearnerStatus` dataclass and `get_learner_status()`
- CLI `status` command with `--json`, curriculum position, blockers, track progress
- API `/api/status` enriched with curriculum fields
- TS `Status` interface updated with matching fields

### Support Bundle Truth (4B)
- `SupportBundle` dataclass with `to_json()`, `to_markdown()`, `verify_support_bundle()`
- CLI `support-bundle` command with `--json` and `--verify`
- `feedback` command rewired to use support bundles

### Track Completion Summaries (4C)
- `TrackSummary` dataclass and `get_track_summaries()`
- CLI `tracks` command with per-track completion, skills, mode, transactions, artifacts

### Workshop Recovery Guidance (4D)
- `RecoveryHint` dataclass and `diagnose_recovery()`
- Detects: no wallet, dry-run modules, missing prereqs, camp wallet mismatch, repeated failures, missing proof pack
- CLI `recovery` command

### Docs + Surface Alignment (4E)
- README commands section and Workshop Use section updated
- Handbook commands.md and getting-started.md workshop sections added

### Tests
- 534 → 564 tests (+30 workshop tests)

## 1.3.0 — 2026-04-15

Curriculum Spine — module structure, progression, and learner navigation as first-class truth.

### Module Metadata Lock (3A)
- New required frontmatter fields: `track`, `summary`, `mode`
- Five canonical tracks: foundations, dex, reserves, audit, amm
- `mode` field (testnet/dry-run) replaces inferred `dry_run_only` boolean
- `requires` cleaned to reference only module IDs (removed `wallet` as implicit)
- All 12 modules standardized with uniform metadata shape

### Progression Truth (3B)
- `curriculum.py` — directed graph of modules with prerequisite edges
- Topological sort respecting track order and module order
- `next_module(completed)` — deterministic next valid module
- Cycle detection, orphan detection, transitive prerequisite queries
- `CurriculumGraph.validate()` — checks tracks, summaries, prereqs, modes, cycles

### Curriculum-Aware Lint (3C)
- `xrpl-lab lint` now validates curriculum structure (prereqs, cycles, tracks, modes)
- `--no-curriculum` flag to skip cross-module checks
- `lint_curriculum()` function for programmatic use
- Broken prerequisite references, missing tracks, and cycles caught at author time

### Learner Navigation Surfaces (3D)
- `list` command shows track column, curriculum-ordered modules, `▸` next-module indicator
- `start` command uses curriculum graph for next-module selection with summary/track/mode info
- API `/api/modules` returns curriculum-ordered list with `track`, `summary`, `mode`, `is_next`
- `ModuleSummary` schema updated (TS + Python in sync, drift test passing)

### Docs Alignment (3E)
- README modules table updated with track and mode columns
- Tracks and modes sections added to README
- `lint` command added to README commands section
- Handbook modules page reorganized by track with prerequisites
- Handbook getting-started page documents curriculum, tracks, and lint command

### Tests
- 502 → 534 tests (+29 curriculum, +3 curriculum-lint = +32)

## 1.2.0 — 2026-07-24

Authoring Spine — registry-based dispatch, structured payloads, module linter.

### Action Registry (2A)
- Central `registry.py` with `ActionDef`, `PayloadField`, `PayloadSchema`, `register()`, `resolve()`
- All 37 actions registered with metadata (description, wallet_required, payload_fields)
- `handlers.py` — extracted all action handlers from runner.py into standalone async functions
- `runtime.py` — shared utilities (_SecretValue, ensure_wallet, ensure_funded)
- `runner.py` shrunk from ~1750 to ~330 lines: thin `_execute_action()` does registry lookup → wallet gate → validate → dispatch

### Structured Payloads (2B)
- Quote-aware parser: `_parse_action_args()` supports `key="value with spaces"` and `key='value'`
- Typed payload validation (str, int, decimal, bool, enum, list) via `PayloadSchema.validate()`
- Validation wired into dispatch — bad payloads caught before handler runs

### Module Linter (2C)
- `linter.py` — validate frontmatter, action names, payloads, dry_run_only labeling
- `xrpl-lab lint [glob] [--json]` CLI command for author-time and CI validation
- 6 test fixture modules (3 error types + dry-run labeling mismatches + good baseline)
- JSON output for CI integration

### Tests
- 478 → 502 tests (+17 registry, +12 payload, +13 linter = +42 net, minus test renumbering)

## 1.1.0 — 2026-07-23

Truth + Continuity pass — no new modules, tighter semantics.

### Camp Continuity
- `start` imports camp wallet seed for real (reads `~/.xrpl-camp/wallet.json`, validates via `Wallet.from_seed()`, saves to lab wallet path)
- Honest messaging: no "Starting with your existing wallet" unless import succeeds

### Proof Verification CLI
- `proof verify <file>` — verify proof pack integrity (SHA-256 hash check)
- `cert-verify <file>` — verify certificate integrity
- Both support `--json` for machine-readable output
- Exit code 1 on failure

### Dry-Run Semantics
- All `--dry-run` help strings updated from "Run without network" to "Offline sandbox: simulated transactions, real local persistence"
- Start banner explains sandbox behavior clearly

### Dry-Run-Only Modules
- `dry_run_only: true` frontmatter flag for AMM modules (amm_liquidity_101, dex_vs_amm_risk_literacy)
- `list` command shows Mode column (testnet / dry-run)
- `start` command shows `(dry-run only)` tag for labeled modules

### Tests
- 456 → 461 tests (+5 verify command tests)

## 1.0.6 — 2026-04-05

Dogfood Swarm v2 — deep quality hardening, 456 tests.

### Stage A — Bug/Security Fix (65 findings, 4 amend waves)
- Locked API contract: Pydantic response models as single source of truth
- XSS defense: escapeHtml() on all frontend innerHTML injections
- Secret handling: _SecretValue wrapper prevents seed leakage in tracebacks
- Per-address scoping in DryRunTransport (trust lines, offers)
- Float safety: try/except on all numeric conversions from network data
- CORS restricted to localhost dev origins only
- Modules included in pip wheel via hatch force-include

### Stage B — Institutional Hardening (4 waves)
- B1 Contract Law: Pydantic schemas + TypeScript drift detection tests
- B2 Runner Law: console injection, callback isolation, no monkey-patching
- B3 Secret + Numeric Law: Decimal-only financial math, pickle-proof secrets
- B4 Product Proving: 29 end-to-end smoke tests

### Stage C — Humanization
- Structured HTTP errors with code/message/hint (not bare strings)
- CLI help text with quick-start examples
- Runner step failures show exception type + doctor hint

### Feature Pass
- Fixed 2 mismatched module IDs in frontend static paths

### Test Coverage
- 355 → 456 tests (+101)
- New test files: api_contract, schema_drift, runner_isolation, numeric_law, product_smoke

## 1.0.5 — 2026-04-05

Version alignment — bump to match upstream and npm wrapper versions.

- Bump version to 1.0.5 to align with @mcptoolshop/xrpl-lab npm wrapper
- Include module markdown files in wheel via hatch force-include (pip installs now get all 12 modules)
- Fix PyInstaller --add-data separator for cross-platform builds (Windows uses `;`, Linux uses `:`)

## 1.0.4 — 2026-03-29

Translations and documentation update.

- Added 8-language translations for v1.0.3 release notes

## 1.0.3 — 2026-03-29

Dogfood Swarm — comprehensive health pass, web dashboard, and 127 new tests.

### Health Pass (Stage A-C)
- Fixed 9 HIGH-severity logic bugs (trust line, AMM, runner, state, doctor, audit)
- SHA-pinned all CI workflow actions across 4 workflows
- Added defensive guards for all float/int conversions on network data
- Exception boundary around module runner with state preservation
- Graceful faucet failure handling with actionable messages
- Corrupted state backup before reset
- Step-level progress indicators and retry visibility
- Wired XRPL_LAB_HOME env var for state directory override
- Added `network_name` property to Transport ABC

### Web Dashboard
- FastAPI server layer with 9 REST endpoints + WebSocket module runner
- `xrpl-lab serve` command starts API server with --dry-run support
- Astro dashboard: module catalog, interactive runner, artifact viewer, doctor page
- Real-time module execution via WebSocket with terminal-style output
- 36-page site build (landing page + handbook + dashboard)

### Feature Improvements
- Module ordering by explicit order field (not alphabetical)
- AMM modules require --dry-run with clear warning
- Prerequisite enforcement with --force bypass
- Richer module reports with action outcomes
- Certificate includes titles, tx counts, summary line
- `audit --no-pack` option to skip JSON pack
- Fixed dex_market_making_101 step ordering bug

### Test Coverage
- 228 → 355 tests (+127)
- New test files: wallet, verify, send/fund, errors, server, runner_ws, CLI serve
- Fixed dry-run fidelity: per-address balances, instance-level counter, valid base58

## 1.0.2 — 2026-03-25

- SHA-pinned CI actions (checkout, setup-python)
- Version test now uses dynamic `__version__` instead of hardcoded string

## 1.0.1 — 2026-03-03

Binary launcher fix: Windows UTF-8 encoding for Rich console output.

- Fix: `UnicodeEncodeError` on Windows when Rich renders Unicode symbols (○, ✓, ✗)
- `__main__.py` reconfigures stdout/stderr to UTF-8 before any imports
- PyInstaller + npm-launcher: `npx @mcptoolshop/xrpl-lab` now works on Windows

## 1.0.0 — 2026-03-03

Shipcheck + Full Treatment — production-ready release.

- Structured error contract: `LabError` + `LabException` with code/message/hint/cause/retryable
- Exit code mapping: INPUT/CONFIG/STATE → 1, IO/DEP/RUNTIME → 2, PARTIAL → 3
- Verify script: `verify.sh` (lint + test + build in one command)
- README: logo, badges, full 12-module table, trust model paragraph
- SECURITY.md: complete security policy with trust boundaries
- SHIP_GATE.md: all hard gates (A-D) passing
- Landing page: @mcptoolshop/site-theme
- Translations: 8 languages via polyglot-mcp

## 0.10.0 — 2026-03-03

Strategy Track Complete: Inventory Guardrails + DEX vs AMM Capstone.

- New module: DEX Inventory Guardrails — threshold-based quoting, only safe sides placed
- New module: DEX vs AMM Risk Literacy — side-by-side comparison of DEX and AMM strategies
- `check_inventory` — evaluate XRP spendable and token balance against thresholds
- `InventoryCheck` dataclass with `can_bid`, `can_ask`, `sides_allowed`
- Runner: `check_inventory` and `place_safe_sides` action handlers
- New command: `xrpl-lab last-run` — show last module run info + audit command
- Module completion panel now shows audit verification one-liner
- Audit presets: `presets/strategy_inv.json`, `presets/strategy_compare.json`
- 12 modules total — full strategy track (beginner → intermediate → advanced)

## 0.9.0 — 2026-03-02

DEX Market Making 101: Strategy Track Foundations.

- New module: DEX Market Making 101 — bid/ask offers, position snapshots, cleanup hygiene
- Strategy foundations: `PositionSnapshot`, `PositionComparison`, `HygieneSummary`
- `snapshot_position` — extended account state (trust lines, offers, owner count, spendable estimate)
- `compare_positions` — track owner count and offer deltas between snapshots
- `cancel_module_offers` — batch cancel strategy offers by sequence
- `hygiene_summary` — end-of-module cleanup verification (offers cleared, owner count baseline)
- `write_last_run` — outputs `last_run_txids.txt` + `last_run_meta.json` for audit integration
- Strategy memo convention: `XRPLLAB|STRAT|<MODULE>|<ACTION>|<RUNID>`
- Audit preset: `presets/strategy_mm101.json` (OfferCreate/OfferCancel types, memo prefix)
- Runner: 8 new action handlers (snapshot_position, strategy_offer_bid/ask, verify/cancel module offers, verify_position_delta, hygiene_summary)

## 0.8.0 — 2026-03-02

AMM Liquidity 101: Providing Liquidity and Earning Fees.

- New module: AMM Liquidity 101 — create pool, deposit, verify LP, withdraw, verify
- Transport: `get_amm_info`, `submit_amm_create`, `submit_amm_deposit`, `submit_amm_withdraw`, `get_lp_token_balance`
- `AmmInfo` dataclass: pool balances, LP token, trading fee
- Dry-run transport: full AMM simulation (pool registry, LP minting/burning, proportional math)
- Actions: `ensure_amm_pair`, `amm_deposit`, `amm_withdraw`, `verify_lp_received`, `verify_withdrawal`
- Runner: 7 new AMM action handlers
- Testnet transport: AMM stubs (dry-run only for now, pending AMM amendment availability)

## 0.7.0 — 2026-03-02

Audit Mode: Verify Receipts at Scale.

- New command: `xrpl-lab audit --txids txids.txt` — batch verify transactions
- Expectation configs: JSON with defaults + per-tx overrides (require_validated, require_success, memo_prefix, types_allowed, expected_engine_result)
- Failure vocabulary: NOT_FOUND, NOT_VALIDATED, ENGINE_RESULT_MISMATCH, TYPE_DISALLOWED, MEMO_MISSING
- Reports: Markdown table, CSV, JSON audit pack with SHA-256 integrity hash
- New module: Receipt Audit — hands-on audit mode walkthrough
- Dry-run transport: tx fixture support for deterministic audit testing
- Runner: `run_audit` action handler for module-driven audits

## 0.6.0 — 2026-03-03

Account Hygiene: Freeing Reserves and Cleaning Up Objects.

- New module: Account Hygiene — create objects, cancel offers, remove trust lines, verify cleanup
- Trust line removal: `submit_trust_set` with `limit=0` removes trust lines (balance must be 0)
- Dry-run transport: smart trust line handling — no duplicates, limit updates, owner count decrement on removal
- Actions: `remove_trust_line`, `verify_trust_line_removed`
- Runner: `remove_trust_line` and `verify_trust_line_removed` action handlers
- Non-zero balance guard: removal fails with `tecNO_PERMISSION` if tokens still held

## 0.5.0 — 2026-03-02

Reserves 101: Where Your XRP "Went" — account snapshots and owner count tracking.

- New module: Reserves 101 — snapshot before/after, owner count delta, reserve explanation
- Transport: `get_account_info` returns `AccountSnapshot` (balance, owner count, sequence)
- `AccountSnapshot` dataclass for point-in-time account state
- Actions: `snapshot_account`, `compare_snapshots` with `ReserveComparison` result
- Runner: `snapshot_account` and `verify_reserve_change` action handlers
- Dry-run transport tracks `_owner_count` across trust lines and offers
- Helper: `_drops_to_xrp` for human-readable balance display

## 0.4.0 — 2026-03-02

DEX Literacy module — offers, order books, and cancellations.

- New module: DEX Literacy — create offer, verify active, cancel, verify absent
- Transport: `submit_offer_create`, `submit_offer_cancel`, `get_account_offers`
- `OfferInfo` dataclass for DEX offer representation
- Actions: `create_offer`, `cancel_offer`, `verify_offer_present`, `verify_offer_absent`
- Runner: handles DEX action types (create_offer, cancel_offer, verify_offer_*)
- Dry-run transport tracks offers with sequence numbers and supports cancellation
- DEX notes: `docs/dex_notes.md` — taker pays/gets, partial fills, why cancel matters

## 0.3.1 — 2026-03-03

Debugging Reality: trust line failure module + ecosystem alignment.

- New module: Debugging Trust Lines — intentional failure, error decode, fix, verify
- Dry-run transport validates trust lines realistically (no trust line = tecPATH_DRY)
- `xrpl-lab self-check` — alias for `doctor` (ecosystem verb alignment)
- Proof pack receipt table: human-readable per-tx summary (txid, module, status, timestamp)
- Runner: `issue_token_expect_fail` action with result code explanation

## 0.3.0 — 2026-03-02

Trust Lines module + feedback command.

- New module: Trust Lines 101 — create issuer, set trust line, issue tokens, verify
- Transport: `submit_trust_set`, `submit_issued_payment`, `get_trust_lines`
- Trust line actions: `set_trust_line`, `issue_token`, `verify_trust_line`
- `xrpl-lab feedback` — generates issue-ready markdown (doctor + env + proof pack)
- Runner handles trust line action types (create_issuer_wallet, fund_issuer, etc.)

## 0.2.0 — 2026-03-02

Clinic & Proof Pack release.

- `xrpl-lab doctor` — checklist diagnostic (wallet, state, RPC, faucet, env, last error)
- XRPL result code reference with categories + actionable hints
- Transport: timeouts, retries (max 2), friendly error messages
- Proof pack upgrade: per-tx detail, endpoint, success/fail counts
- `status` shows env overrides (XRPL_LAB_RPC_URL, XRPL_LAB_FAUCET_URL)
- `reset` requires "RESET" (uppercase), adds `--keep-wallet` flag
- Manual testnet smoke test workflow (workflow_dispatch)

## 0.1.0 — 2026-03-02

Initial release.

- 2 modules: Receipt Literacy, Failure Literacy
- CLI: `start`, `list`, `run`, `status`, `reset`, `proof-pack`, `certificate`
- Standalone commands: `wallet create/show`, `fund`, `send`, `verify`
- XRPL Testnet transport + dry-run (offline) transport
- Proof packs and certificates (no secrets, SHA-256 integrity hash)
- XRPL Camp soft-integration (certificate file detection)
