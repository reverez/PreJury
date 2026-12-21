# PERJURY — Submission Evidence

Consolidated evidence record for the submission: what was executed, when, on which commit, and
where each result lives. `docs/DEMO_RUNBOOK.md` is the operational script (preflight, rehearsal,
demo, recovery); this file indexes the evidence behind the M3 exit gates (issue #21) and records
the freeze-consistency re-verification.

## Submission identity

| Item | Value |
| --- | --- |
| Repository | `reverez/PreJury` (default branch `main`) |
| Frozen executable backend | `1429b6a47b0edd883807f74c631077405b2707b7` |
| Rollback point | `72985a082d03bcc912a2543c25e50aace83bcd3a` (backend-identical to the frozen SHA) |

Freeze consistency (re-verified at the 2026-12-21 closeout): `git diff --name-only
1429b6a..main` touches only documentation and `perjury/ui/*` (dashboard presentation) — zero
executable Python changes — and `dev/integration` is fully merged into `main`. Every commit after
the freeze point is therefore presentation/documentation only; the execution pipeline, API
contract, scoring semantics, and verification rule are unchanged (the same rule the README
"Proven results" section states).

## M3 exit gates (issue #21)

| Gate | Status | Evidence |
| --- | --- | --- |
| Deterministic quality gates green (#22) | Green | `deterministic-ci` success at every post-freeze commit, including `main` HEAD (table below); local gate re-run at the 2026-12-21 closeout (below). |
| Fresh-clone setup rehearsed | Done (maintainer) | Fresh clone at `72985a0`: `scripts/bootstrap.sh` in a clean environment exit 0 in 2m41s, 463 tests passed, no tracked changes; recorded on issue #24. The delta since then is UI/docs only. |
| Live Gemini + Modal preflight green | Done (maintainer) | Full preflight passed at `72985a0` and at the frozen `1429b6a` (config, live Gemini structured output, Modal auth + canary, local + Modal baseline parity, applicator self-check, evidence directory), 0 leaked Sandboxes; issue #24. Not re-run at closeout: the backend is byte-identical to the frozen SHA. |
| Full demo run captured against a known SHA | Done (maintainer) | Live VERIFIED run `run-2e7df7037679` (54.067 s) plus two safe-rejection runs at `1429b6a` — see measured results below. |
| Architecture and correctness invariants match implementation | Audited | Issue #23 doc audit (section B); the two-world verification invariant is stated identically in SPEC, ARCHITECTURE, and README. |
| Before/after mutation evidence captured | Done (maintainer) | Canonical same-batch re-score 0.625 → 0.750; live same-batch re-score 0.000 → 0.125; README "Proven results" table. |
| Partner technologies shown as load-bearing | Yes | ARCHITECTURE "Where each partner technology sits" and the README trust boundaries: Gemini proposes, Modal executes in isolation, neither decides correctness; only deterministic pytest evidence does. |
| Known limitations and recovery paths explicit | Yes | DEMO_RUNBOOK §4 (recovery by subsystem and during runs), README scope table, and the limitations/findings list recorded on issue #24. |
| Demo commit frozen unless preflight re-run | Enforced | Freeze rule above plus DEMO_RUNBOOK §5 change control: any change after a successful rehearsal requires deterministic checks, preflight, rehearsal, and a new evidence bundle before the frozen SHA recorded here is updated. |

## Deterministic CI at and after the freeze point

Workflow `deterministic-ci` (GitHub Actions), all on 2026-09-19:

| Commit | Run | Result |
| --- | --- | --- |
| `72985a0` (rehearsal / rollback point) | 35450755051 | success |
| `1429b6a` (frozen backend) | 35452564164 | success |
| `f8f3a54` (#23 docs) | 35453938815 | success |
| `1295d8a` (UI overhaul) | 35456836072 | success |
| `36b66d2` (README rewrite; `main` HEAD at closeout) | 35458615683 | success |

## Measured results

Three evidence categories, deliberately never combined or presented as one batch (full details in
DEMO_RUNBOOK §1). Live runs were maintainer-run against real services on 2026-09-19:

| Category | Run | Result |
| --- | --- | --- |
| Canonical reproducible rehearsal (`--mock-models`, real Modal) | fixed 8-mutant refund batch | 5 killed / 3 survived → **0.625**; M01 candidate VERIFIED; same-batch re-score 6 / 2 → **0.750** (~18–21 s) |
| Fully live Gemini + Modal — VERIFIED | `run-2e7df7037679` @ `72985a0` | VERIFIED in **54.067 s**; live same-batch re-score **0.000 → 0.125**; evidence `sha256:0b29c589ff93…` (80,838 B); 0 leaked Sandboxes |
| Fully live Gemini + Modal — safe rejections | `run-b3705a55cea6` (47.655 s, `sha256:3c5b32c7df26…`); `run-5d3839cf1daa` (51.958 s, `sha256:3b127030c415…`) @ `1429b6a` | Both `rejected` / `candidate_failed_original`: the generated test failed against the original program, so no candidate was accepted — the invariant working as designed; 0 leaked Sandboxes |

## Closeout re-verification (2026-12-21, docs-only)

Scope: issue #21 closeout. Zero Python, test, or script changes on this branch — documentation
only — so the deterministic suite results above are unaffected by it.

Local gate re-run on this machine (Windows, Python 3.12.16, pinned dependencies from
`pyproject.toml`):

- Static/import gates (`scripts/check.sh` components): `pip check`, `ruff check .`,
  `compileall`, and the import smoke all pass.
- UI tests: `node --test tests/ui/store.test.mjs` → 11/11 pass.
- Python suite: `python -m pytest -q` → see RESULT record on issue #21's card. The
  executor-based tests spawn a nested pytest subprocess with a deliberately sanitized
  environment (`LocalPytestExecutor`); on this Windows host such a subprocess fails to import
  `asyncio` (`OSError [WinError 10106]`), a pre-existing environment incompatibility unrelated to
  this documentation-only change (minimal repro: `subprocess.run([sys.executable, "-c",
  "import asyncio"], env={"PYTHONDONTWRITEBYTECODE": "1"})` fails while the same command with an
  inherited environment succeeds). The authoritative gate is the CI table above, which is green on
  every relevant commit.

## Provenance

- Live model/execution runs, preflight, fresh-clone rehearsal, and browser smokes: maintainer,
  2026-09-19 (issues #20, #23, #24; run IDs and SHAs above).
- This record, the freeze-consistency re-verification, and the local gate re-run: issue #21
  closeout audit, 2026-12-21. No live model or Modal calls were made for this record.