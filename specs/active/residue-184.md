# RESIDUE-184 — Outside-process fixture intermittently reports residue

## QA report

Independent DOCTOR-SH-126 QA recorded two unrestricted macOS runs at
`5a659e3` in the original checkout's `specs/plans/doctor-sh-126.md`
(lines 85–97). In the outside-process scenario, residue should exit 0,
report `RESIDUE CLEAN (full, 2 runs)` and list the watcher’s child as
external with its parent.

- Red — `./scripts/selftest` exited 1 with 956 passed and 2 failed.
  Both assertions at `scripts/selftest:184` failed. Sample 2 listed
  efilogin-helper PID 39572 (parent launchd PID 1) as a survivor.
  The watcher’s child was correctly listed as external.
- Green — one unchanged diagnostic comparison exited 0 with 958 passed.

One failure in two observations establishes intermittency under R-03.
The comparison cannot serve as proof of a fix.

## Permanent regression test

Run `./scripts/selftest` from the repository root on macOS with unrestricted
process visibility. Keep the existing outside-process scenario at
`scripts/selftest:176–186` and all three expectations above. QA verified
the linked checkout’s entire script matches the recorded revision’s Git
blob `47dc0794b6402d91e4f6fbe986512ca86bad5654`. No additional runs
were made during this handoff.

After a fix, show five consecutive green fixture runs for independent QA
verification, followed by one green full `./scripts/check`. No skips,
retry loops or timing workarounds.

Human reproduction gate approved (A) on 2026-12-16. Proceed to DIAGNOSE.
