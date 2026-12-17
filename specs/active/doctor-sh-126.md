# DOCTOR-SH-126 — Native doctor syntax failure

QA · REPRODUCE · Human approved (A) on 2026-12-16. Proceed to DIAGNOSE.

On macOS 26.6.2 (25G83), arm64, at chore/bootstrap 28e270c,
doctor should parse under its declared /bin/sh and finish its checks.
Both runs of ./scripts/doctor --strict stopped at line 126. The first
returned 2. The separate /bin/sh -n scripts/doctor check also returned 2.
Both commands reported the same error after the filename.

    line 126: syntax error near unexpected token `;;'

Strict mode also warned that scripts/check.conf has no steps.
Preserve normal strict diagnostics and exit semantics.

Regression in scripts/selftest: /bin/sh -n scripts/doctor must exit 0.
Repeat ./scripts/doctor --strict to confirm it completes without a syntax error.
