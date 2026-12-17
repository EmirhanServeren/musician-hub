# Plan DOCTOR-SH-126 — Native doctor syntax failure

- Spec: `specs/active/doctor-sh-126.md`
- Status: Approved
- Approved by / on: auto / 2026-12-16

## Diagnosis

On 2026-12-16 native `/bin/sh` reported BASH_VERSION 3.2.57(1)-release.
`/bin/sh -n scripts/doctor` exited 2 at line 126 on the first `;;`.
Two parse-only controls isolate the cause without reading configuration.

- `/bin/sh -nc 'case x in x) ;; esac'` exited 0.
- `/bin/sh -nc 'a=$(case x in x) ;; esac)'` exited 2 at `;;`.

The prerequisite parser assumes this shell recognizes case pattern terminators
inside command substitution. It treats the first pattern's closing parenthesis
as the end of the substitution opened on line 124, leaving the arm terminator
unexpected. The shell must parse the whole conditional before evaluating the
guard at line 118. Even a configuration without prerequisites exposes this
on native macOS. The script has been unchanged since ea0a678.

## Files to change or add

- `scripts/doctor` only for FIX. Retain QA's existing regression in
  `scripts/selftest` lines 296–297 unchanged.

## Ordered steps

1. After plan approval, define a helper inside the existing prerequisite guard
   around the read loop at lines 125–145. Keep its body intact.
2. Call the helper inside the existing substitution with the same input
   redirection and awk pipeline. This moves every affected case arm out of
   the substitution while retaining subshell isolation and output handling.
3. Run the checks below and record exit codes and any independent blockers.
   Hand the diff to a fresh reviewer.

## Risks & open questions

- Preserve whitespace handling, deduplication and warning semantics by leaving
  the parser logic and awk untouched. Exercise the existing prerequisite fixtures.
- Doctor cannot produce profile verdicts before FIX. No active prerequisites
  or steps in `scripts/check.conf`. Repeat strict doctor after FIX and run
  full `scripts/check`, reporting a no-op separately because it provides no
  regression coverage. Keep the configuration unchanged.

## Criterion ↔ test map

| Acceptance criterion | Proven by | Profile |
|---|---|---|
| Native parsing succeeds | `/bin/sh -n scripts/doctor` exits 0 and the DOCTOR-SH-126 assertion in `./scripts/selftest` passes | Direct, outside check.conf |
| Strict checks complete with normal diagnostics | `./scripts/doctor --strict` reaches summary, retains no-steps warning and returns status consistent with findings. Run full `./scripts/selftest` including strict fixtures | Direct, outside check.conf |

## Plan check

Round 1 — Independent Reviewer recommended approval. Decision: auto approve.
The helper preserves the pipeline and isolates the affected case arms.
The syntax regression and strict fixtures cover both criteria.
No sensitive area, Critical finding or outstanding blocker applies.

M-1 — Noise. Reviewer withdrew the proposed numeric ID requirement.
The gate CLI accepts four digits, while docs/git.md assigns bugs report IDs.
Recorded the decision by hand per scripts/gate lines 2–7 and the CHECK-SH-69
precedent at 5a659e3. The report ID remains DOCTOR-SH-126.

## Build evidence

Independent QA, 2026-12-16 — PROVE blocked on CHECK-SH-69.

- Native parsing passed. /bin/sh -n scripts/doctor exited 0 versus 2 at
  line 126 on 28e270c. The permanent DOCTOR-SH-126 assertion passed.
- ./scripts/doctor --strict exited 0 with zero failures and two warnings
  (no steps, no adapter). Prerequisite fixtures passed, including strict
  warnings, deduplication and profile verdicts.
- Full ./scripts/check exited 2 at scripts/check line 69 on both the
  candidate and 28e270c. The separate PR #1 fix is absent from this base.
- ./scripts/selftest exited 1. Sandbox run 874 passed, 84 failed with ps
  denied. Unrestricted rerun 878 passed, 80 failed. All 80 showed the
  same check syntax error (46 check, 28 residue, 6 pre-push).
  Archived baseline totals excluded because the archive lacked Git metadata.
- Repeat PROVE on a base containing CHECK-SH-69 before REVIEW.

### Independent QA after A-1 — PROVE blocked under R-03

On 5a659e3 the native syntax check and permanent regression passed.
Strict doctor exited 0 with zero failures and warnings for no steps and
no adapter. Strict, prerequisite, deduplication and profile fixtures passed.
Full ./scripts/check exited 0 as a no-op (no steps configured).

Unrestricted ./scripts/selftest exited 1 (956 passed, 2 failed).
Both assertions at scripts/selftest:184 failed (outside process, clean verdict).
Sample 2 flagged efilogin-helper PID 39572, parent launchd PID 1,
as a survivor. The fixture process was correctly classified as external.
One unchanged diagnostic comparison exited 0 (958 passed). This confirms
nondeterminism and cannot count as proof under R-03. Keep REVIEW paused.
Recommend separate residue investigation, deterministic fix, five consecutive
fixture passes verified by QA, full check and renewed doctor PROVE.

### Independent QA after RESIDUE-184 R-03 proof — PROVE passed

Separate QA session on detached 5a659e3 with combined staged tree
16c30e305848259b4179a44f63b8ae5412f36c0c, unchanged after verification.
Native parse and permanent regression passed. Strict doctor exited 0 with
zero failures and two expected warnings (no steps, no adapter).
Full check exited 0 as a no-op. Unrestricted selftest exited 0 with
959 passed, 0 failed including strict and prerequisite fixtures.
No retries. Local temporary evidence in /private/tmp/doctor-proof.4bn3f5/.
Proof depends on both fixes. Fresh REVIEW pending.

## Amendments

A-1 — Human decision A, 2026-12-16. Resolve CHECK-SH-69 before repeating
PROVE. Local doctor branch advanced to reviewed PR #1 head 5a659e3.
Bootstrap remains at 28e270c. Proof on this base depends on PR #1.

## Triage

### Review round 1 — auto, 2026-12-17

Fix rounds so far: 0. Independent Reviewer clean across all dimensions.
Auto triage accepted, no findings. Native parse exited 0. Reviewer verified
the parser and regression against combined tree 16c30e305848259b4179a44f63b8ae5412f36c0c.
The 959 passing tests depend on CHECK-SH-69 and RESIDUE-184.
No standalone suite claim. Human SHIP approved (A) on 2026-12-17 for DOCTOR-SH-126
under the combined integration PR strategy targeting chore/bootstrap.
RESIDUE-184 requires separate approval. No merge authorized.
