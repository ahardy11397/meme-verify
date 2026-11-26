# meme-verify

A static type-checker for Memelang written in 100% Memelang (Self-Hosting Step 8).

`meme-verify` analyzes the parse tree constructed by the Memelang parser, infers expression types, manages lexical scopes and symbol tables, and validates declarations, assignments, function calls, and control flow before emitting any code. It runs both through the Memelang runner and as a zero-dependency standalone native executable.

---

## CLI & Usage

### Running via Compiler

```bash
uv run --project /mnt/ssd/projects/meme meme run main.meme --provider heuristic -- verify <file.meme> [more.meme ...]
```

### Compiling to a Native Executable

```bash
uv run --project /mnt/ssd/projects/meme meme build main.meme -o verify_bin --provider heuristic
```

### Running Native Executable

```bash
./verify_bin verify <file.meme> [more.meme ...]
```

### Output Format

- Clean files:
  ```text
  <file>: OK (<N> statements checked)
  ```
  Exits with code `0`.

- Files with type or declaration errors:
  ```text
  <file>: line <L>: <message>
  ```
  Exits with code `1`.

---

## Type Model (Batch A)

### Types Supported
- **Base Types**: `Int`, `Float`, `String`, `Bool`, `Void`
- **Compound Types**:
  - `List<T>`: homogeneous dynamic arrays
  - `Set<T>`: homogeneous sets
  - `Map<K, V>`: key-value maps
  - `Optional<T>`: null-safe optionals
- **Record Types**: User-defined struct types (`record Name: field: Type`)
- **Special Types**:
  - `nothing` / `Optional<Void>`: unifies with any `Optional<T>`
  - `List<unknown>`: unifies with any `List<T>`

### Core Inference Rules
- Literal expressions: `Int`, `Float`, `String`, `Bool`, and `nothing`.
- Binary arithmetic: `+`, `-`, `*`, `/`, `%` on `Int`s yield `Int`. Floating-point operations yield `Float`. `+` concatenates `String`s. Integer division `/` preserves truncation-toward-zero integer semantics per the Writing Guide.
- Comparisons: `==`, `!=`, `<`, `>`, `<=`, `>=` yield `Bool` between compatible operand types.
- Logical operators: `and`, `or`, `not` strictly require and return `Bool`.
- Builtins:
  - `length of <list|string>` -> `Int`
  - `sha256 of <string>` -> `String`
  - `char at <idx> of <string>` -> `String`
  - `slice <string> from <a> to <b>` -> `String`
  - `index of <sub-expr> in <string>` -> `Int`
  - `value of <opt>` -> unwrapped payload `T`
  - `value of <opt> or else <default>` -> unwrapped payload `T`
  - `<opt> is nothing` / `<opt> is not nothing` -> `Bool`
- Collections:
  - Indexing: `list[i]` -> `T`, `map[k]` -> `V`
  - List literals: `[a, b]` -> `List<T>` where element types unify
- Records:
  - Field access: `record_expr.field` -> declared field type
  - Instantiation: `RecordName(field=value, ...)` -> validates field names, types, and required fields
- Functions:
  - Function calls: matches declared parameter count and argument types, resolves to declared return type. Forward calls and mutual recursion supported via two-pass declaration resolution.
- Scoping:
  - Lexical display stack tracking variable depth.
  - Same-scope redeclaration rejected.
  - Inner scope shadowing permitted.
  - Outer scope variables accessible in nested blocks (`if`, `while`, `for-range`, `for-each`).

---

## Batch-A Scope and Batch-B Backlog

### Batch A (Current Scope)
- Expression type inference for base, compound, and record types.
- Two-pass top-level function and record declaration processing.
- Type-checked variable definitions (`define`), assignments (`set`), in-place operations (`add`, `remove`), returns, exits, assertions, and prints.
- Control-flow condition checks (`if`, `while`, `for-range`, `for-each`).
- Deterministic single-line diagnostics with exact source line numbers.
- Opaque parse nodes silently skipped.

### Batch B Backlog (Future Scope)
- Cross-module multi-file import resolution (`use <module>`).
- Control-flow reachability analysis and return path exhaustiveness verification across all branching paths.
- Match / switch statement case pattern exhaustion.
- Advanced flow-sensitive type narrowing (e.g., automatic unwrapping inside `if x is not nothing:` blocks).

---

## Test Instructions & Measured Timings

Run tests across individual backends via `meme test`:

```bash
# Python backend
uv run --project /mnt/ssd/projects/meme meme test --target python --provider heuristic tests/meme

# Rust backend
uv run --project /mnt/ssd/projects/meme meme test --target rust --provider heuristic tests/meme

# C++ backend
uv run --project /mnt/ssd/projects/meme meme test --target cpp --provider heuristic tests/meme
```

### Measured Test Timings (14 test cases across 4 test suites, 0 failures)
- **Python target**: `10.55s` (14 passed, 0 failed)
- **Rust target**: `41.18s` (14 passed, 0 failed)
- **C++ target**: `1m01.14s` (14 passed, 0 failed)

### Self-Operation Performance
- Native binary (`verify_bin`) checking 10 comprehensive files (including real advanced examples 538, 541, 512, 511, 525, ast, and stmt):
  - Execution time: **`0.363s`** (well below the < 5s threshold).
