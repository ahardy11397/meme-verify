# meme-verify

A static type-checker for Memelang written in 100% Memelang (Self-Hosting Step 8).

`meme-verify` analyzes the parse tree constructed by the Memelang parser, infers expression types, manages lexical scopes and symbol tables, resolves multi-file cross-module imports, verifies control-flow return path exhaustiveness, and validates declarations, assignments, function calls, collections, and control flow before emitting any code. It runs both through the Memelang runner and as a zero-dependency standalone native executable.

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

- Files with type, declaration, module, or control-flow errors:
  ```text
  <file>: line <L>: <message>
  ```
  Exits with code `1`.

---

## Demo Transcript

### 1. Multi-Module Fixture (Advanced 521 Modules Trio - Clean)

```bash
$ ./verify_bin verify tests/tmp/demo_521/main.meme tests/tmp/demo_521/geometry.meme tests/tmp/demo_521/math_ops.meme
tests/tmp/demo_521/main.meme: OK (11 statements checked)
tests/tmp/demo_521/geometry.meme: OK (5 statements checked)
tests/tmp/demo_521/math_ops.meme: OK (3 statements checked)
$ echo $?
0
```

### 2. Corrupted Module Import (Function Arity Mismatch)

```bash
$ ./verify_bin verify tests/tmp/demo_521/bad.meme
tests/tmp/demo_521/bad.meme: line 3: function make_point expects 2 arguments, got 1
$ echo $?
1
```

### 3. Parent Directory Import (`use ../<module>`)

```bash
$ ./verify_bin verify tests/tmp/demo_parent/sub/bad_parent.meme
tests/tmp/demo_parent/sub/bad_parent.meme: line 3: function square expects 1 arguments, got 2
$ echo $?
1
```

### 4. Missing Module File

```bash
$ ./verify_bin verify tests/tmp/demo_parent/sub/test_missing.meme
tests/tmp/demo_parent/sub/test_missing.meme: line 1: Module file not found: tests/tmp/demo_parent/sub/nonexistent.meme
$ echo $?
1
```

---

## Empirical Mirroring: Real-Compiler Probe Evidence Table

Batch B was constructed following the core discipline of **Empirical Mirroring**: every semantic rule was determined by probing the reference compiler (`/mnt/ssd/projects/meme`), observing the exact compiler diagnostic and accepted/rejected forms, implementing the mirrored behavior, and locking it with deterministic tests.

| # | Feature / Semantic Rule | Probe Input (`meme compile --target python`) | Real Compiler Verdict / Diagnostic | `meme-verify` Implementation & Status |
|---|---|---|---|---|
| 1 | **Module Path Resolution** (`use <mod>`) | `use math_ops` in `/dir/geom.meme` | Resolves relative to `/dir/math_ops.meme` | `resolve_module_path` normalizes path relative to importing file's directory. Matched. |
| 2 | **Parent Directory Resolution** (`use ../<mod>`) | `use ../math_ops` in `/dir/sub/test.meme` | Resolves to `/dir/math_ops.meme` | `normalize_file_path` pops stack on `..` segments and handles relative parent imports. Matched. |
| 3 | **Missing Module File** | `use nonexistent` | `Static Verification Error: Module file not found: .../nonexistent.meme` | Emits `Module file not found: <resolved_path>` on line of `use`. Matched. |
| 4 | **Circular Imports** | `a.meme` imports `b.meme`, `b.meme` imports `a.meme` | `Static Verification Error: Circular import detected: a -> b -> a` | Tracks `call_stack` and `stack_names`, reports circular chain diagnostic. Matched. |
| 5 | **Import Visibility** | Module `main` imports `geom` which imports `math_ops`. `main` calls `square()` | `Static Verification Error: Unknown function square` (Strictly non-transitive) | Direct imports only; `load_module` exposes only records/functions declared in target module. Matched. |
| 6 | **Allowed Module Statements** | Top-level executable statements (`define`, `print`) inside an imported module | `Static Verification Error: Module foo may only contain functions, records, and use statements` | Validates top-level statements of loaded modules; rejects top-level executable code. Matched. |
| 7 | **Return Path Reachability** | `function f() -> Int:` body without `return` | `Static Verification Error: Function f has return type Int but does not return on all control paths` | `block_returns_on_all_paths` checks all branches. Rejects missing returns. Matched. |
| 8 | **If-Else Return Paths** | `function f() -> Int:` `if cond: return 1` without `else` branch | `Static Verification Error: Function f has return type Int but does not return on all control paths` | Requires `else` branch; every branch must terminate in `return` or `exit with code`. Matched. |
| 9 | **Loop Return Paths** | `function f() -> Int:` `while cond: return 1` | `Static Verification Error: Function f has return type Int but does not return on all control paths` | Loops can execute 0 times; loop bodies do not satisfy exhaustive return guarantee. Matched. |
| 10 | **Exit With Code as Return** | `function f() -> Int: exit with code 1` | Accepted (terminates control flow on all paths) | `exit with code` recognized as terminal statement in `stmt_returns_on_all_paths`. Matched. |
| 11 | **Void Function Bare Return** | `function f() -> Void: return` and `function f() -> Void:` (no return) | Accepted | Void functions allow falling off end or bare `return`. Matched. |
| 12 | **Void Function Value Return** | `function f() -> Void: return 42` | `Static Verification Error: Function f returns Void; cannot return a value` | Rejects non-void return expression in Void function. Matched. |
| 13 | **Non-Void Function Bare Return** | `function f() -> Int: return` | `Static Verification Error: Function f expects return type Int; bare return not allowed` | Rejects bare `return` in non-Void function. Matched. |
| 14 | **Map Iteration Variable Type** | `for each k in m:` where `m: Map<String, Int>` | `k` is inferred as `String` (the key type `K`) | `map_key_type_of` binds key type to loop variable. Matched. |
| 15 | **Collection `add` Typing** | `add "bad" to set s` where `s: Set<Int>` | `Static Verification Error: cannot add String to Set<Int>` | Checks element type matches collection parameter for `Set<T>` and `List<T>`. Matched. |
| 16 | **Collection `remove` Typing** | `remove "bad" from set s` / `remove "bad" from list l` | `cannot remove String from Set<Int>` / `list remove index must be Int` | Validates `Set<T>` element type and `List<T>` `Int` index type. Matched. |
| 17 | **`exit with code` Type** | `exit with code "err"` | `Static Verification Error: exit code must be Int, got String` | Enforces `Int` type on exit code expression. Matched. |
| 18 | **`print error` Operands** | `print error 123` / `print error [1, 2]` | Accepted (free-form operands) | `infer_expr` runs without enforcing type constraints. Matched. |

---

## Type Model & Verification Rules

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

### Core Inference & Flow Rules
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
  - Iteration: `for each x in list` yields `T`; `for each k in map` yields `K`
  - In-place modifications: `add <elem> to [set] <coll>` and `remove <elem> from [set] <coll>` strictly enforce element/index types
- Records:
  - Field access: `record_expr.field` -> declared field type
  - Instantiation: `RecordName(field=value, ...)` -> validates field names, types, and required fields
- Functions & Modules:
  - Cross-module multi-file resolution (`use <mod>`, `use ../<mod>`).
  - Strict circular import detection.
  - Non-transitive symbol scoping.
  - Return path exhaustiveness verification on all control paths for non-Void functions.
  - Void vs. non-Void return checking.
- Scoping:
  - Lexical display stack tracking variable depth.
  - Same-scope redeclaration rejected.
  - Inner scope shadowing permitted.
  - Outer scope variables accessible in nested blocks (`if`, `while`, `for-range`, `for-each`).

---

## Test Instructions & Measured Timings

Run test suites across individual backends via `meme test`:

```bash
# Python backend
uv run --project /mnt/ssd/projects/meme meme test --target python --provider heuristic tests/meme

# Rust backend
uv run --project /mnt/ssd/projects/meme meme test --target rust --provider heuristic tests/meme

# C++ backend
uv run --project /mnt/ssd/projects/meme meme test --target cpp --provider heuristic tests/meme
```

### Measured Test Timings (34 test cases across 6 test suites, 0 failures)

| Backend Target | Test Cases | Result | Measured Time |
|---|---|---|---|
| **Python** | 34 | **0 failed** (34 passed) | `8.45s` |
| **Rust** | 34 | **0 failed** (34 passed) | `38.21s` |
| **C++** | 34 | **0 failed** (34 passed) | `54.82s` |

### Test Suites Included
1. `tests/meme/01_oracle_test.meme`: Validates advanced real-world compiler examples (538, 541, 512, 511, 525, etc.) through the checker.
2. `tests/meme/02_negative_fixtures_test.meme`: Pinpoints exact line numbers and single-line error messages for type errors.
3. `tests/meme/03_scoping_test.meme`: Tests lexical scoping, nested block visibility, variable shadowing, and same-scope redeclaration rejection.
4. `tests/meme/04_edge_cases_test.meme`: Empty files, comment-only files, opaque parse tree skip validation.
5. `tests/meme/05_cross_module_test.meme` (Batch B): Multi-module 521 trio resolution, corrupted import arity, corrupted import argument types, corrupted import unknown records, missing module files, and circular import cycle detection.
6. `tests/meme/06_flow_refinements_test.meme` (Batch B): Return-path exhaustiveness (missing returns, if-without-else, if-with-else, exit terminal paths), bare returns in Void vs non-Void functions, Map key iteration typing, Set/List add and remove element type checking, and `exit with code` typing.

### Standalone Performance
- Native binary (`verify_bin`) checking multi-module 521 trio:
  - Execution time: **`0.012s`** (instantaneous, zero external runtime dependencies).
