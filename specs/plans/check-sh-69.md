# Plan CHECK-SH-69 — Restore macOS verification

- Spec: `specs/active/check-sh-69.md`
- Status: Approved
- Approved by / on: auto / 2026-12-16

## Files to change or add

Only `scripts/check`. Preserve the shebang, executable mode, configuration and step scope.

## Ordered steps

1. Retain the failing macOS baseline. Even `x=$(case x in x) echo x ;; esac)` fails syntax checking under /bin/sh. The parser reads the pattern terminator as the end of the substitution at line 69.
2. Extract the prerequisite read loop into a shell function defined outside the substitution. Call it inside the existing substitution piped to the unchanged awk program. Preserve input redirection, selection, ordering and variable isolation.
3. Run the regression commands below. For fixtures copy the executable into a temporary scripts directory beside a temporary check.conf, then clean up.

## Risks & open questions

The empty configuration bypasses prerequisites. Exercise both success and failure in isolation to catch dropped checks. Doctor stops at its own line 126 syntax error before either profile verdict. No active prerequisites in this checkout. Track doctor separately to keep scope narrow.

## Criterion ↔ test map

| Acceptance criterion | Proven by | Profile |
|---|---|---|
| Native syntax | `/bin/sh -n scripts/check` exits 0 | Both |
| Zero steps | `./scripts/check` exits 0 with greenfield no-op | Full |
| Configured success | Fixture with `requires smoke: true` and `smoke: echo executed` prints prerequisite success, executed and CHECK GREEN (full, 1 steps, …), exits 0 | Full |
| Failure remains blocking | Change fixture prerequisite to false. Expect nonzero and no step execution | Full |

## Plan check
Round 1 — independent planreview clean. Decision: auto approve. Selection and ordering preserved, all four checks covered. No sensitive area.

## Build evidence

2026-12-16, uncommitted `scripts/check` blob `66f369196ed52e8fedf51fd2af6f47d745e03c0e`.
- Native syntax and direct full run exited 0 with the expected greenfield no-op.
- Isolated smoke fixture ran the step and reported CHECK GREEN (full, 1 steps, 0 s), exit 0.
- Failed prerequisite blocked smoke before execution, exit 1. `git diff --check` passed.

## Amendments

## Triage

Independent review round 1 clean. Auto triage accepted, no findings. Independent QA on macOS verified native syntax exit 0, ./scripts/check greenfield no-op exit 0, isolated smoke CHECK GREEN (full, 1 steps, 0 s) exit 0 and false prerequisite exit 1 without executing smoke. git diff --check passed. Human approved shipping via PR to chore/bootstrap on 2026-12-16.
