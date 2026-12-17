# Plan RESIDUE-184 — Isolate the outside-process fixture

- Spec: `specs/active/residue-184.md`
- Status: Approved
- Approved by / on: auto / 2026-12-16

## Diagnosis

At 5a659e3 the marker-only assumption in scripts/selftest:138–139 breaks
at line 184. Both the status and CLEAN text cover the entire host.
scripts/residue:91 takes all POSIX processes. After warm-up and baseline,
a new PID still present on the second look reaches attribute (105–139).
PID 1 is always in ancestry. That test precedes live baseline membership,
so even a new service under launchd counts as a possible detached leak.

QA saw exactly this in sample 2 with PID 39572 and the watcher child
correctly external. One unchanged comparison passed. Host activity varies
across measurement windows. The helper's trigger and actual origin remain
unknown. PPID 1 alone cannot distinguish service startup from a detached
check child. There is no evidence of a watcher classification defect.
Keep production attribution conservative and isolate the fixture input.

## Files to change or add

- `scripts/selftest` only, outside-process fixture setup and cleanup.
  Keep all existing assertions and the live watcher, child and check.

## Ordered steps

1. On Darwin only, put a private temporary ps wrapper first on PATH for
   this residue invocation only. Resolve real ps before changing PATH.
   Forward the original arguments, capture raw rows, propagate failures.
   Use exact numeric fields to expose PID 1, WATCH and its direct children
   from those live rows. Preserve complete commands and actual parent IDs.
   Require the watcher row on every snapshot. Do not synthesize a verdict,
   infer membership by command substring or change the residue script.
2. Replace the watcher's polling and fixed three-second check delay on
   this path with a temporary FIFO request and acknowledgement handshake.
   Start the watcher before baseline. First check signals once and waits
   for the live child to record its PID and acknowledge before returning.
   Second check reuses the ready child. Bound blocking via a failure-only
   watchdog with explicit error and cleanup, never a delay for success.
   Ensure watcher and child stay live through both looks and stop them
   and the watchdog on success or failure. Leave other hosts unchanged.
3. Preserve line 184–186 expectations verbatim. Strengthen parent proof
   by matching the actual child and WATCH IDs. Keep the adjacent real
   leak scenario on unrestricted ps and the mixed external plus orphan
   fixture unchanged. Inspect the diff for PATH leakage and test weakening.

## Risks & open questions

- A scoped process table deliberately cannot measure unrelated leaks.
  Keep the independent live detached leak and fake PID 1, missing parent,
  zombie and mixed cases mandatory. Never allowlist a service or alter
  production measurement. Use POSIX sh and temporary fixture paths only.
- Environment at 5a659e3: ./scripts/doctor stops at line 126 on native
  macOS sh, so both fast and full verdicts are unavailable. No configured
  steps or unmet step prerequisites in scripts/check.conf. Full check
  is a greenfield no-op. Resolve DOCTOR-SH-126 separately for suite proof
  on an authorized combined base and record its SHA. Do not count partial
  passes, patch doctor here or treat the no-op as fixture evidence.
  If unavailable, report the proof blocker and keep REVIEW paused.

## Criterion ↔ test map

| Acceptance criterion | Proven by | Profile |
|---|---|---|
| Exit 0, clean full two-run verdict and real external child with parent | `scripts/selftest` outside-process scenario | manual full |
| Preserve genuine leak detection | `scripts/selftest` live leak and mixed orphan cases | manual full |
| R-03 stability and exit | Five consecutive unrestricted macOS invocations of `./scripts/selftest` on one fixed revision, then `./scripts/check` | manual full and full no-op |

Show each invocation's numbered result, relevant assertion lines, totals,
exit and SHA. Stop on failure and diagnose, without retries or skips.
Independent QA verifies the five actual runs from evidence and checks
the diff against the spec. Then show one full check output and exit.
Keep only evidence pointers in the plan. Fresh independent review follows
PROVE. No FIX until independent plan check and recorded approval.

## Plan check

### Plan check round 1 — auto, 2026-12-16

Independent Reviewer recommended approval after reassessment. Decision: auto approve.
No sensitive area, Critical finding or open plan blocker. The watcher precedes
warm-up and baseline. The child starts after baseline. Exact parent and PID
checks strengthen the fixture while unrestricted leak and mixed orphan tests
retain positive detection coverage. Full PROVE still requires a combined
revision containing DOCTOR-SH-126.

M-1 — Noise, withdrawn. The four-digit CLI restriction does not require
renumbering a bug report under docs/git.md and workflows/bug-fix.md.
Recorded by hand per scripts/gate lines 2–7 and CHECK-SH-69 precedent.

## Build evidence

Independent QA — PROVE passed on native macOS. Detached base
5a659e395cbb1d2ac57d8f2b9268bab960f5071b with combined DOCTOR-SH-126
and RESIDUE-184 staged tree 16c30e305848259b4179a44f63b8ae5412f36c0c.
Tree and HEAD verified before and after each command. No retries.

| ./scripts/selftest run | Passed | Failed | Exit |
|---|---:|---:|---:|
| 1 | 959 | 0 | 0 |
| 2 | 959 | 0 | 0 |
| 3 | 959 | 0 | 0 |
| 4 | 959 | 0 | 0 |
| 5 | 959 | 0 | 0 |

Local temporary evidence in /private/tmp/residueqa.1j96bY/ (1–5.log
and corresponding .meta files). Lines 81–88 and 97–101 in each log
prove live leak detection, exact watcher and child PID match, clean
external verdict with parent, and mixed orphan detection.
Subsequent standalone ./scripts/check exited 0 (check.log and check.meta).
No configured steps. Fixture coverage comes from the five selftests.
Fresh REVIEW pending.

## Amendments

## Triage

### Review round 1 — auto, 2026-12-17

Fix rounds so far: 0. Independent Reviewer clean across all dimensions.
Auto triage accepted, no findings. The scoped Darwin fixture preserves the
live leak and mixed orphan tests and strengthens PID checks. Reviewer
verified combined tree 16c30e305848259b4179a44f63b8ae5412f36c0c and relied
on the independent QA record for five 959/0 runs and full no-op check.
Temporary logs were unavailable to the Reviewer. Human SHIP approved (A) on 2026-12-17 for RESIDUE-184 under the combined integration strategy targeting chore/bootstrap. No merge authorized.
