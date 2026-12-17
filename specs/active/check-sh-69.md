# CHECK-SH-69 — Standard verification fails before the first step

QA report on chore/bootstrap at 28e270c, Darwin 25.6.0 arm64.
Expected the executable to parse under its declared /bin/sh and run the full
profile successfully. Both direct runs exited 2 at line 69 with an unexpected
token `;;`. The isolated syntax check also exited 2.

## Regression test

Run from the repository root on macOS. Both commands must exit 0 and
the second must report the documented greenfield no-op with zero configured steps. An isolated fixture with a successful configured step must exit 0 and report CHECK GREEN (full).

```sh
/bin/sh -n scripts/check && ./scripts/check
```

Keep the standard entry point and existing checks unchanged in scope.

Human reproduction gate approved (A) on 2026-12-16. Proceed to Developer diagnosis.
Human approved the zero-step expectation and isolated full-profile fixture (A).
