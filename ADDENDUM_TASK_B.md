# ADDENDUM_TASK_B: verifier batch B — cross-module + flow checks

Extend this repo's checker (self-hosting step 8, batch B). Batch A
(checker.meme) does expression inference and core checks on ONE file.
Batch B adds cross-module checking and flow refinements.

## Ground rules (unchanged)

- Work ONLY in this repo. NO git commits — leave changes for review.
- 100% Memelang; every construct parses with `--provider heuristic`.
- FOREGROUND runs for individual targets; coordinator runs the full matrix.
- Do not refactor the vendored parser modules or batch-A checker code;
  extend additively (new functions, new checks wired into the existing
  check flow).
- NO new language features. Clone-light design.

## THE METHOD (batch B's core discipline): EMPIRICAL MIRRORING

Wherever the WRITING_GUIDE/TUTORIAL do not state a rule, DETERMINE the
real compiler's actual behavior by writing small probe .meme files and
running the REAL verifier on them:

    uv run --project /mnt/ssd/projects/meme meme compile <probe.meme> \
        --provider heuristic --target python -o /tmp/probe.out

(compile succeeds = accepted; Static Verification Error = rejected, and
its message tells you the rule). Then implement EXACTLY that behavior and
PIN it with a test that also runs the real compiler on the same probe and
asserts agreement where the test can (real-compiler probes belong in the
README's provenance table, not in the six-target test suite — the suite
asserts OUR fixed verdicts).

## Features (batch B — exactly these three)

1. **Cross-module checking.** `use ../<module>` / `use <module>` / parent
   forms: locate the module file (same rules the compiler uses — mirror
   them; verify empirically with probes), parse it (recursively via the
   existing parser), extract its PUBLIC record definitions and function
   signatures, and type-check the importing file's calls/record inits/
   field accesses against them. Missing module file -> one clear error
   line (match the real compiler's message shape). Cycles (a uses b uses
   a): mirror the real compiler's behavior — probe it first. Orphan
   module files that are never imported are NOT checked (out of scope).
2. **Return-path rule.** Empirically determine the real compiler's rule
   for a function declaring a non-nothing return type whose body can
   reach the end without returning (probe: does `function f() -> Int:` +
   body without return compile?). Mirror the real rule exactly, whatever
   it is (enforced OR ignored), pin it with tests, and document it in the
   README. Also mirror the bare-`return` rule for Nothing/Void functions.
3. **Flow/shape refinements.** for-each over a Map iterates WHAT (keys?
   pairs?) — probe the real compiler and the guide, mirror it (the loop
   variable's type must match). add/remove target must be a List/Set of
   matching element type. `exit with code` requires Int. `print error`
   operands are free-form (no check) — probe and confirm.

## Tests — extend existing suites or new files, `meme test`

- Cross-module: a REAL multi-module fixture (copy the 521_modules trio
  from /mnt/ssd/projects/meme/examples/advanced/521_modules/ into
  tests/tmp/) verifies OK; a corrupted import (call with wrong arity,
  wrong argument type, unknown imported record) produces the exact error.
- Missing module file: exact error, exit 1.
- Import cycle: whatever the real compiler does — pinned.
- Return-path: probes mirrored — accepted and rejected variants pinned.
- Map iteration type, add/remove element mismatches, exit-with-code type.
- All batch-A tests stay green, unchanged.

## Acceptance ("done means")

1. `meme test` python — 0 failed; rust/cpp individually green; coordinator
   runs the full six-target matrix.
2. `meme build main.meme -o verify_bin` — demo transcript: verify the
   521 multi-module trio (OK), a corrupted import (error + exit 1), and
   the real-compiler agreement table for the probed rules.
3. README: batch-B scope, the empirically-mirrored rules WITH the probe
   evidence, test instructions.
4. Final message: files, test counts, transcript, deviations.
