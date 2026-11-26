# PLAN — meme-verify: a static type-checker for Memelang, in Memelang (self-hosting step 8)

A static checker over the parse tree: reads a .meme file, builds the tree
(vendored parser), infers expression types, and reports type/name errors —
the compiler's verification phase, as a zero-dependency native binary.
This is BATCH A of a two-batch rung: expressions, symbol tables, and the
core checks. Cross-module analysis and control-flow refinements are BATCH B
(a later run) — do not build them now.

Language docs: /mnt/ssd/projects/meme/docs/WRITING_GUIDE.md and
docs/TUTORIAL.md (read both first — the type rules you implement are the
WRITING_GUIDE's rules). Compiler commands: `uv run --project
/mnt/ssd/projects/meme meme ...` from this repo.

## Ground rules (non-negotiable)

- Work ONLY in this repo. NO git commits — leave changes for review.
- 100% Memelang for program logic.
- Every construct must parse with `--provider heuristic`.
- FOREGROUND runs for individual targets; coordinator runs the full matrix.
- Vendored modules (lexer, keywords, ast, expr, stmt — copied from
  meme-tools, already in this repo): do not refactor them. If you need a
  tiny helper added to ast.meme, keep it additive and note it.
- NO new language features. Clone-light design (step-5 lesson): no
  repeated string concatenation in loops; pass only per-line token groups.
- Opaque nodes are SKIPPED silently by the checker (document it) — you
  cannot type-check what the parser could not structure.

## Domain and CLI (thin argv router in main.meme; unknown command -> usage
+ exit 1; every error = one clear line + exit 1)

    verify <file.meme> [more.meme ...]   # per-file verdict; exit 1 if any file has errors

Output per file, one line per finding, then a summary:
    `<file>: OK (<N> statements checked)` — exit 0 for that file
    `<file>: line <L>: <message>` per error — exit 1 if any errors

## Type model (batch A — mirror the WRITING_GUIDE exactly)

Base types: Int, Float, String, Bool. Compound: `List<T>`, `Set<T>`,
`Map<K, V>`, `Optional<T>` (textual forms — parse them out of the type
annotations with string ops). Record names are types.

Inference rules for expressions (batch A scope — what the parser already
types as nodes; opaque nodes are skipped):
- int literal -> Int; float literal -> Float; string literal -> String;
  `nothing` -> a nothing-type that unifies with any Optional<T>.
- binary `+ - * %` on Ints -> Int; if either side is Float -> Float.
- `/` per the WRITING_GUIDE (Int/Int -> Int if that is the documented
  behavior — CHECK the guide and the TUTORIAL; do not guess).
- `==` `!=` `<` `>` `<=` `>=` -> Bool (operands must have comparable
  types: both numeric, both String, or same record — per guide).
- `and` `or` -> Bool, operands must be Bool. `not` -> Bool.
- `length of <list|string>` -> Int; `sha256 of <String>` -> String;
  `char at i of s` -> String; `slice` -> String; `index of .. in ..` -> Int.
- list literal `[a, b]` -> List<unified element type> (all elements must
  unify; empty list -> `List<unknown>`, tolerated: only fails if later
  checked against a concrete incompatible type — for batch A, treat
  empty-list literal as compatible-with-anything list).
- record init `Name(field=value, ...)` -> Name; field access `expr.field`
  -> the record's declared field type (unknown record or field -> error).
- indexing `list[i]` -> element type; `map[k]` -> value type.
- identifier -> look up the innermost scope's declared type; unknown ->
  error `unknown name <x>`.
- call to a function defined in the same file -> its declared return type;
  arity must match; argument types must match (numeric widening Int->Float
  allowed if the guide allows it — check and mirror).

## Checks (batch A)

1. define: if a type annotation is present, inferred type must match
   (numeric widening per guide rules; everything else exact).
2. set: target must exist (or be `list[i]` / `map[k]` / record field of a
   known variable), and the value type must match.
3. print/return/exit: return expr must match the enclosing function's
   declared return type (`return` bare is OK only in a function returning
   Nothing/Void).
4. record defs: duplicate field names are an error; field types must be
   known (base, list/set/map of known, or a record declared EARLIER in the
   file — declare-order, mirroring the compiler's rule).
5. functions: duplicate parameter names, unknown parameter types.
6. if/while conditions must be Bool; for-each iterable must be a list/set/
   map; for-range bounds must be numeric.
7. Scoping: function parameters + body defines; blocks nested inside
   if/for/while see outer scopes; a name redefined in the same scope is an
   error; shadowing in an inner scope is ALLOWED (mirror the guide if it
   says otherwise).

## Tests — tests/meme/*.meme, `meme test`

- ORACLE TESTS (the strongest ones): copy REAL examples from
  /mnt/ssd/projects/meme/examples/advanced/ into tests/tmp/ — 538,
  541, 512, plus two more that parse with zero opaque nodes — and assert
  `verify` says OK. The compiler accepts them; so must we.
- Negative fixtures (hand-written): unknown name; define type mismatch
  (String into Int); set mismatch; unknown record field; arity mismatch;
  non-Bool if condition; duplicate record field; unknown parameter type —
  each asserts the EXACT error line text (deterministic messages).
- Scoping: outer define visible in a block; inner shadow allowed; same-
  scope redefine rejected.
- Empty file -> OK (0 statements). File with ONLY opaque nodes -> OK with
  0 statements checked (documented skip).
- Fixtures in tests/tmp/, cleaned up.

## Acceptance ("done means")

1. `meme test` python — 0 failed; rust/cpp individually green (time
   self-operations < 5s); coordinator runs the full six-target matrix.
2. `meme build main.meme -o verify_bin` — demo transcript: verify the
   real examples (OK), then three corrupted copies showing the exact
   error lines and exit 1.
3. README: commands, the type model implemented, batch-A scope and the
   documented batch-B backlog, test instructions.
4. Final message: files, test counts, transcript, deviations.
