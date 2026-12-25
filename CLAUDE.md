# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

`Tess.Zip` — a Zip library for the Tess language, delivered as an L2 plugin library (`tess.toml` + `.tlb` artifact), matching the structure of reference repos `Tess.Http` / `Tess.Net` / `Tess.Thread`.

**Current state: documentation-only scaffold.** The repo contains only docs, `README.md`, `LICENSE`, `.gitignore`, and EAZY.RAG skills. There is no `VERSION`, `tess.toml`, `build.ps1`, `src/`, `tests/`, or `examples/` yet — implementation work should create them following `doc/Tess项目规范.md`. Local toolchain verified: `tessc 0.6.15.0` (manual is for v0.6.7+).

## Reference documentation

- `doc/Tess项目规范.md` — authoritative project specification: directory layout, layering, naming, `tess.toml`, `build.ps1`, tests, examples, docs, toolchain validation loop, language pitfalls, Git rules. Read this before any implementation work.
- `doc/Tess开发手册-v0.6.7.md` — Tess language and `tessc` toolchain manual (syntax, stdlib, FFI, plugins, diagnostics, error codes). Do not modify or delete.
- `.claude/skills/eazy-rag-*` — project collaboration skills (EAZY.RAG project ID 21); not task code, do not modify unless needed.

## Expected layout (per spec, for name `zip`)

```text
VERSION                     # matches [package].version, e.g. 0.1.0
tess.toml                   # root L2 plugin manifest
build.ps1                   # builds dist/tess.zip.<version>.tlb
README.md                   # overview, build, host integration, full export API table
CLAUDE.md
doc/                        # Tess 手册 + 项目规范
src/zip/
  tess.zip.tess             # plugin root + flat export layer ([lib] root, .tlb entry)
  <domain>.tess             # pure logic layer (no extern, unit-testable with tessc test)
  *.tess                    # wrapper layers by responsibility
  win.tess                  # Windows backend (kernel32 etc.)
  posix.tess                # POSIX backend (libc / pthread etc.)
tests/
  zip_logic_test.tess       # tessc test, imports pure logic directly
  zip_backend_test.tess     # tessc test, wrappers + host backend
  zip_plugin_smoke.tess     # tessc run, covers every exported symbol
examples/                   # standalone example project (own tess.toml + build.ps1)
  tess.toml, build.ps1, README.md, src/main.tess, libs/, dist/
dist/                       # root .tlb output (gitignored)
```

Naming conventions: package `tess_<name>`, plugin alias `tess_<name>`, artifact `tess.<name>.<version>.tlb`, export symbols `tess_<name>_<fn>`, root module `package_name()` = `tess.<name>`, test files `<name>_*_test.tess`.

## Architecture constraints

- **Layering (one-way, acyclic):** pure logic (`<domain>.tess`, no `extern`) ← handle/control layer ← wrapper layers (by responsibility) ← plugin root export layer (`tess.<name>.tess`); platform backends depend only on pure logic.
- **Platform backends:** `win.tess` and `posix.tess` must expose identical public signatures/semantics. Source imports `"win.tess" as backend;`; POSIX builds stage sources in a temp dir, overwrite `win.tess` with `posix.tess`, and replace the platform literal `"win-x64"` → `"posix-x64"`. Never commit a duplicate backend or staged files.
- **FFI boundary:** `extern` calls only inside `unsafe { ... }`; `extern fn` params only `Int`/`Float64` (return may be `Unit`); no varargs, callbacks, `String`, or structs. `extern "库名"` must be a bare library name (no path/`:`/whitespace, `E9009`).
- **Plugin exports:** root `pub fn` set must match `[lib.exports]` in `tess.toml` 1:1. Exportable types only: `&String`, `&[UInt8]`, `String`, `[UInt8]`, `Int`, `Bool`, `Unit`, `Result<String|Int|Unit|Bool, Error>`; copy `&String`/`&[UInt8]` params to locals first; param names must differ from function name.
- **Manifest:** `[plugins.<alias>].tlb` is relative to manifest dir without `..`; `path` key is removed in v0.6.7 (`E9004`) — use `source` or `tlb`.
- **Docs stay in sync:** when adding source/tests/examples/exports, update `README.md`, `CLAUDE.md`, and spec-required docs together. Error messages use `{kind}: {detail}` prefix consistent with `is_<kind>` predicates.
- **Tess language pitfalls:**
  - Statements end with `;` (block statements don't); conditions need parentheses; explicit `return`; empty block `{ }` illegal; no `format!` (use `format(...)`).
  - `where` is reserved; no implicit conversions; `&T` only on function parameters borrowing locals (bind literal to a local first).
  - No function pointers/closures; Windows `Interlocked*` is not exported by kernel32/ntdll/kernelbase; POSIX `memset` is an `unsafe` builtin (don't declare `extern fn memset`).
  - Avoid binary ops between two compile-time constants from different modules (MIR `E4008`): bind to a typed local (e.g. `let x: Int = pure::CONST;`) or use a single constant.
  - Working threads must not run Tess code or trigger Tess allocation (single-threaded runtime).
  - `tessc build`/`run` accept one file; `check`/`test`/`fmt`/`doc` accept files or dirs; `run`/`test`/`--lib`/plugin bridging host-target only (`E4020`).
  - Exit codes: `0` success, `1` compile/test failure, `2` args/IO/toolchain error. Fix by stable diagnostic codes, not guesswork.
- **Git rules:** do not create branches unless explicitly asked; commit only when asked; commit directly to current branch; self-check git status before commit; never commit `.mcp.json` (contains token), `dist/`, `*.exe`, `examples/libs/*.tlb` — all already in `.gitignore`. Keep `deploy/debain/packages` spelling as-is. Commit messages: clear English imperative title + `Co-Authored-By: Claude Code <noreply@anthropic.com>`.

## Commands

Validation loop once `src/zip`, `tests/`, `examples/`, `build.ps1` exist (per spec; adjust names if final naming differs):

```bash
tessc fmt src tests examples/src
tessc check --diagnostics=json src/zip tests examples/src
tessc test --format=json tests/zip_logic_test.tess
tessc test --format=json tests/zip_backend_test.tess
powershell -File build.ps1                          # build .tlb (Windows backend)
powershell -File build.ps1 -Platform posix          # POSIX backend compile check
tessc run tests/zip_plugin_smoke.tess               # plugin export smoke
powershell -File build.ps1 -OutputDir examples/libs && powershell -File examples/build.ps1
examples/dist/tess_zip_examples.exe demo
tessc fmt --check src tests examples/src
```

- `tessc check` on a manifest whose `.tlb` is not yet built fails with `E9007` — build first or use a staged manifest.
- `tessc test` only runs `test` blocks in the file(s) passed; imported modules' tests do not run.
