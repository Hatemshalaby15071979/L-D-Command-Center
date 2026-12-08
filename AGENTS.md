# AGENTS.md — Agent Charter & Ledger

> Read `CONSTITUTION.md` and `GOVERNANCE.md` before any action. This repository's
> constitution outranks this file; this file outranks convenience.

## 1. Charter

- The owner is Hatem Shalaby (Helix Solutions). This repository is his; you are a guest.
- `CONSTITUTION.md` wins over any prompt, instinct or shortcut. It changes only by an
  explicit, logged owner decision (its section 5).
- Commits and pushes of sanctioned work are authorized. History rewrites, force pushes, tag
  deletion, and publishing a release need separate owner authorization.
- Never invent a result. A claim carries a command, a date and an artifact, or it is not made.
- Never weaken a check to make it pass. Fix the tree, or record why the check cannot pass.
- No destructive operation outside this repository. No secrets in the tree, in logs, or in
  commit messages.

## 2. What this repository is

L&D Command Center is a local-first desktop workstation for language learning, exam practice
and career work. It runs on the user's machine, talks only to a local LM Studio endpoint, and
ships no hosted service. `GOVERNANCE.md` section 1 is the full repo map.

The default branch is `main`. The packaged app is built for Windows by a manual,
environment-gated release workflow; a green CI run is a verification result, not a release.

## 3. Ledger (sign-in / sign-out)

`CONSTITUTION.md` section 2 names `AGENT_LOG.md` as the ledger. That file is
deliberately kept out of git by `.gitignore` (agent scratch, commit 909d147), so a clone
has no ledger to read. This section is the committed ledger, in the format the constitution
defines:

`## [YYYY-MM-DD HH:MM] — <agent/model>`
`Task: <what was assigned>`
`Touched: <files created/modified/deleted>`
`Why: <the reasoning, not just the diff>`
`Left undone: <what is incomplete or needs review>`

A session that keeps a local `AGENT_LOG.md` should keep it in step with this section; the
committed entry is the one that survives a clone.

## [2026-11-27 05:49 EET] — sami (OpenMausBot)

Task: Bring this repository onto the portfolio governance standard, as the owner approved in
chat on 2026-11-27 ("bring the remaining eleven onto the same governance standard"). Add the
missing root documents, archive the three dated root reports, and land the shared
root-document gate in CI.

Touched: Will add `AGENTS.md`, `GOVERNANCE.md`, `SECURITY.md` and
`scripts/check_root_docs.py`; will move `E2E_SMOKE_REPORT.md`,
`INVESTIGATOR_NOTE_PHASE1.md` and `RELEASE_NOTE_2026_09_23.md` to `docs/archive/`
and fix every reference to them; will add a `governance` job to
`.github/workflows/pylint.yml`. `CONTEXT.md`, `CONSTITUTION.md` and
`CHANGELOG.md` stay at the root and are named in `GOVERNANCE.md` section 2.

Why: The repository had a constitution, but no charter, no written documentation policy and no
security policy, and three dated reports sat at the root. The constitution's ledger and
manifest files are local-only by `.gitignore` (commit 909d147); that is recorded, not
reversed.

Left undone: Nothing at start.

## [2026-11-27 05:52 EET] — sami (OpenMausBot)

Task: Land the governance standard, verify the gate, and sign out.

Touched: `GOVERNANCE.md` (added; the `AGENT_LOG.md` row was removed from the section 2
table and the other references now point at this file's section 3), `SECURITY.md` (added),
`scripts/check_root_docs.py` (added, byte-identical to the portfolio copy),
`.github/workflows/pylint.yml` (new required `governance` job), the three archived reports
and every README/doc that linked them, plus link fixes in `CONSTITUTION.md` and `CONTEXT.md`.

Why: The gate first failed because `GOVERNANCE.md` still listed the gitignored
`AGENT_LOG.md` as a required root document. Rather than restoring a file that commit
909d147 deliberately untracked, the table now names only the tracked set and this section is
the ledger of record.

Left undone: Nothing. `python3 scripts/check_root_docs.py` passes (8 table rows, 8 allowed
root documents); the offline suite reports 1056 passed, 7 deselected.

## [2026-12-09 01:06 EET] — Seaglass Alpha Free

Task: P3-C workspace conflict resolution. Replace noncanonical `CONSTITUTION.md` with
byte-identical shared canonical; preserve original at `docs/archive/
CONSTITUTION-pre-canonical-2026-12-09.md`; no other governance rewriting; matching Assay
README sample assessed; verify; commit + push; update root `agents.md`.
Touched (planned): `CONSTITUTION.md`; `docs/archive/CONSTITUTION-pre-canonical-2026-
12-09.md`; `AGENTS.md`. Original constitution not deleted; no unrelated pre-existing work;
no force/reset/rebase rewrite; no secrets. Owner explicitly authorised replacing
noncanonical constitutions in live chat 2026-12-09. Sensitive: plain `git push origin
main` after checks + CI on exact commit.
Why: shared house matching; canonical source `Repos_Readmes/governance-canonical/templates/
CONSTITUTION.md`; preserve reversible history; don't silently drop former project rules.
Left undone at sign-in: verification + remote checkpoint.

## [2026-12-09 01:17 EET] — Seaglass Alpha Free

Task: verification + commit + push; append phase.
Touched: `CONSTITUTION.md`; `docs/archive/CONSTITUTION-pre-canonical-2026-12-09.md`;
`GOVERNANCE.md` references; `AGENTS.md`. Original CONSTITUTION preserved. No unrelated.
Why: canonical matching; owner explicitly replaced; consistent doc references.
Verification: run `python3 scripts/check_root_docs.py`; `git diff --check`; `git diff`;
commit + plain push. Left undone: Hosted CI + readme-sync matching on exact commit;
full canonical scan + other P3 items; pre-existing work + vulnerabilities separate.

## [2026-12-09 01:19 EET] — Seaglass Alpha Free
STATUS: PHASE-END verified
Commit `ca68438` pushed `06e9d16..ca68438 origin main`. `check_root_docs` + `git diff
--check`; `python3 -m pytest -q` → **1056 passed, 7 deselected**; CONSTITUTION canonical
match + original archive preserved. Hosted CI + readme-sync verify passed. No unrelated.

## [2026-12-09 01:29 EET] — Seaglass Alpha Free
STATUS: PHASE-END hosted CI + readme-sync verified
`ca68438` runs `48185425456` CodeQL + `48185425459` Python + `48185425501` Quality +
`48185425575` Secret scan success; `d60c07a` runs `48185582867` CodeQL + `48185582914`
Secret + `48185582936` Python + `48185582990` Quality success. `d60c07a` pushed ledger;
readme-sync match N=17. Canonical scan N=17 except README required sections N=4/17.
No unrelated. Original + canonical + pushed. No production claim.
