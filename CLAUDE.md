# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

`Tess.Zip` — a Zip compression/decompression library for the Tess language, delivered as an L2 plugin library (`tess.toml` + `.tlb` artifact, package/alias `tess_zip`, artifact `dist/tess.zip.0.1.1.tlb`), following the structure of reference repos `Tess.Thread` / `Tess.Json` / `Tess.Net` / `Tess.Http`.

**Current state: implemented and verified** with `tessc 0.6.16.0` (manual is for v0.6.7+) on Windows x86-64:
- Pure-Tess DEFLATE encoder (LZ77 + fixed Huffman, STORED fallback) and decoder (STORED / fixed / dynamic Huffman), CRC-32, ZIP format (local headers, central directory, EOCD, data-descriptor reads, ZIP64 read + write), path-safety rules.
- 36 plugin exports; `.tlb` builds for `win` and `posix` (POSIX backend compile-checked on Windows host — not run on Linux).
- All tests, smoke check and examples `demo` pass: `tessc test` logic (11) + backend (6), `tessc run tests/zip_plugin_smoke.tess`, `examples/dist/tess_zip_examples.exe demo`.
- External compatibility verified with Python `zlib`/`zipfile` (our DEFLATE stream and archives read by zlib; dynamic-Huffman vectors decoded by our inflate in logic tests). Memory probe verified on Windows x64 (tessc 0.6.16) after the 0.1.1 leak fixes: long-path normalization, DEFLATE, INFLATE (`inflate_into`), file read/write and directory parse no longer scale with O(n²) or per-call buffer retention.

## Reference documentation

- `doc/Tess项目规范.md` — authoritative project specification: directory layout, layering, naming, `tess.toml`, `build.ps1`, tests, examples, docs, toolchain validation loop, language pitfalls, Git rules.
- `doc/Tess开发手册-v0.6.7.md` — Tess language and `tessc` toolchain manual. Do not modify or delete.
- `.claude/skills/eazy-rag-*` — project collaboration skills (EAZY.RAG project ID 21); not task code, do not modify unless needed.

## Layout and source responsibilities

```text
VERSION                     0.1.1 (matches [package].version)
tess.toml                   root L2 plugin manifest; [lib.exports] matches root pub fn 1:1
build.ps1                   builds dist/tess.zip.<version>.tlb; -Platform posix stages in temp dir
README.md                   overview, limits, build, host integration, full 36-export API table
CLAUDE.md
src/zip/
  tess.zip.tess             plugin root + flat export layer (copies &String/&[UInt8] params; metadata + error predicates + delegations)
  zip.tess                  pure logic: constants, error messages/predicates (is_error_kind byte compare), native memory helpers, string/bytes, UTF-8/UTF-16 conversion, push_int_dec/push_utf8_bytes/append_json_escaped_bytes byte builders, chunked bytes_to_string, sort_strings, path safety (normalize_entry_name_into), JSON escape
  crc32.tess                pure logic: CRC-32 (IEEE)
  deflate.tess              pure logic: BitWriter, LZ77 hash-chain + fixed Huffman encoder (borrowed head/prev, packed length/distance), STORED encoder, deflate() with STORED fallback
  inflate.tess              pure logic: BitReader (data passed by borrow), canonical Huffman build_huffman_into/decode, STORED/fixed/dynamic inflate_into(data, limit, out) + inflate(data, limit) wrapper
  format.tess               pure logic: ZipEntry/ZipDirectory, EOCD search, read_archive_directory_into (central directory + ZIP64 parse), read_entry_data_into (CRC/size checks), local/central/end record writers
  archive.tess              pure logic: ArchiveBuilder (builder_from_bytes_into, incremental add, finish), find_entry_index, read_entry_by_name_into, entries_to_json (byte buffer), add_entry helper
  handle.tess               control layer: native buffer handles (64-byte control block: magic/kind/closed/len/data); alloc/validate/len/bytes/close
  fileio.tess               wrapper: file read_into/read_file_bytes and write (std::fs; write borrows data and copies locally), recursive ensure_dir (backend::make_dir), directory walk (backend::list_dir)
  api.tess                  wrapper: high-level archive/entry/buffer/raw-algorithm operations
  win.tess                  Windows backend (kernel32: HeapAlloc/HeapFree, CreateDirectoryW, FindFirstFileW/FindNextFileW/FindClose)
  posix.tess                POSIX backend (libc: malloc/free/memset, mkdir, opendir/readdir/closedir, __errno_location)
tests/
  zip_logic_test.tess       tessc test; imports pure logic directly (CRC, errors, bytes, long text/path, JSON escape, inflate vectors, deflate roundtrip, archive/ZIP64/invalid archives, large listing JSON)
  zip_backend_test.tess     tessc test; imports wrappers + win backend (real fs IO, dir zip/unzip, append, handles, traversal/symlink, long name + large text roundtrip)
  zip_plugin_smoke.tess     tessc run; imports plugin::tess_zip; covers all 36 exports
examples/                   standalone example project (tess.toml, build.ps1, README.md, src/main.tess; libs/ & dist/ gitignored)
dist/                       root .tlb output (gitignored)
```

Layering (one-way, acyclic): pure logic (`zip`/`crc32`/`deflate`/`inflate`/`format`/`archive`, no `extern`) ← control (`handle`) ← wrappers (`fileio`/`api`) ← plugin root (`tess.zip.tess`); platform backends (`win.tess`/`posix.tess`) depend only on pure logic.

## Architecture constraints

- **Platform backends:** `win.tess` and `posix.tess` expose identical public API: `alloc_zero`, `free_mem`, `make_dir`, `list_dir`. Source imports `"win.tess" as backend;`; POSIX build stages sources in a temp dir (`build.ps1 -Platform posix`), overwrites `win.tess` with `posix.tess`, and replaces `"win-x64"` → `"posix-x64"`. Never commit a duplicate backend or staged files. `-Platform posix -OutputDir output/posix` keeps the win `.tlb` in `dist/` intact.
- **Directory listing:** do not use `std::fs::list_dir` for tree walks — its Windows runtime uses a single static enumeration context and fails with I/O errors when directories are listed repeatedly/nested. Use `backend::list_dir` (independent FindFirstFileW / opendir contexts, sorted bytewise, includes dotfiles except `.`/`..`).
- **`std::fs` gaps:** no `mkdir` / `read_bytes`; binary reads use `fs::read_text` (raw bytes preserved, including NUL/0xFF) then `zip::string_to_bytes`; writes use `fs::write_bytes`; `fs::remove` returns `Unit` (not Result). Directory creation goes through `backend::make_dir`.
- **FFI boundary:** `extern` calls only inside `unsafe { ... }`; `extern fn` params only `Int`/`Float64` (return may be `Unit`); no varargs, callbacks, `String`, or structs. `extern "库名"` must be a bare library name (`E9009`). POSIX `memset` is an `unsafe` builtin (do not declare); Windows `Interlocked*` is not exported.
- **Plugin exports:** root `pub fn` set must match `[lib.exports]` in `tess.toml` 1:1 (36 entries). Exportable types only: `&String`, `&[UInt8]`, `String`, `[UInt8]`, `Int`, `Bool`, `Unit`, `Result<String|Int|Unit|Bool, Error>`; copy `&String`/`&[UInt8]` params to locals first; param names must differ from function name. Host calls through `plugin::tess_zip` return `Result<T, Error>`.
- **Manifest:** `[plugins.<alias>].tlb` is relative to manifest dir without `..`; `path` key removed in v0.6.7 (`E9004`). `package_version` (`"0.1.1"`) and `package_platform` (`"win-x64"`) literals live in `tess.zip.tess`; keep `VERSION`/`tess.toml` in sync.
- **Memory / string building (0.1.1, tessc 0.6.16):** `String` `+`/`format` temporaries are reclaimed in normal functions, but these retain under the runtime's conservative policy: `Result<[UInt8]/Struct>` returns, arrays passed by value to helpers, `[String]` array elements, and String reassignment inside functions with early returns. Rules: use `&[UInt8]`/`&[Int]`/`&String` params in hot pure-logic paths; write buffer/struct results through `&var` out-params (`*_into` functions) for public API paths; build byte-oriented text in `[UInt8]` and convert once; chunk long text; never accumulate per-character/per-piece `+`; keep String reassignments in no-early-return helpers. See README「内存与字符串构建（0.1.1）」.
- **Docs stay in sync:** when adding exports/source/tests/examples, update `README.md`, `CLAUDE.md`, `examples/README.md` together. Error messages use `{kind}: {detail}` consistent with `is_<kind>` predicates (kinds: `invalid argument`, `invalid archive`, `unsupported method`, `encrypted entry`, `corrupt data`, `crc mismatch`, `io error`, `not found`, `closed`, `unsafe path`).
- **Format semantics:** STORED + DEFLATE only; encrypted entries (`flags & 1`) → `encrypted entry`; other methods → `unsupported method`; fixed DOS time 1980-01-01; UTF-8 flag `0x0800` for non-ASCII names; duplicate entry names on add → `invalid argument`; extraction rejects absolute/drive/`:`/NUL/`..` names (`unsafe path`), ignores symlinks, overwrites existing files; ZIP64 read + auto ZIP64 write.
- **Tess language pitfalls:**
  - Statements end with `;` (block statements don't); conditions need parentheses; explicit `return`; empty block `{ }` illegal; no `format!` (use `format(...)`); no `\x` escapes; no `i++`; no ternary; no chained `?`.
  - Struct fields mutated through `&var` require `pub var` fields; index assignment through `&var [T]` function params is not supported by MIR (`E4008`) — mutate local arrays or use methods (`push`); `&var self` cannot be forwarded to helper expecting `&var Struct` — use free functions with `&var` struct params.
  - `&T`/`&var T` only on function parameters borrowing locals; literals must be bound to locals first (applies to host code calling plugin exports too).
  - No const arrays indexed at runtime (`E4008`); avoid binary ops between compile-time constants from different modules — bind to typed locals; `String::is_empty` unsupported by MIR (use `len() == 0`); `match` keyword cannot be a variable name; `match` arms can't be empty (`err(_) => { return ...; }` or a statement).
  - `std::string::byte_at` takes `String` by value: inside `&String` params copy to a local first (`let body = text.to_string();`). Index assignment on a `pub var` array field of `&var Struct` works; index assignment directly on a `&var [T]` param is unsupported (`E4008`). Returning `Result<[UInt8], Error>` or `Result<StructWithArrays, Error>` retains buffers per call — prefer `&var` out-param functions returning `Result<Unit, Error>`; passing a local array by value to a helper also retains it. Avoid String reassignment in functions containing early returns.
  - `tessc build`/`run` accept one file; `check`/`test`/`fmt`/`doc` accept files or dirs; `run`/`test`/`--lib`/plugin bridging host-target only (`E4020`).
  - Exit codes: `0` success, `1` compile/test failure, `2` args/IO/toolchain error. Fix by stable diagnostic codes.
- **Git rules:** do not create branches unless explicitly asked; commit only when asked; commit directly to current branch; self-check git status before commit; never commit `.mcp.json` (contains token), `dist/`, `output/`, `*.exe`, `examples/libs/*.tlb` — all already in `.gitignore`. Keep `deploy/debain/packages` spelling as-is. Commit messages: clear English imperative title + `Co-Authored-By: Claude Code <noreply@anthropic.com>`.

## Commands

```bash
tessc fmt src tests examples/src
tessc check --diagnostics=json src/zip tests examples/src   # needs dist/tess.zip.0.1.1.tlb built (else E9007)
tessc test --format=json tests/zip_logic_test.tess
tessc test --format=json tests/zip_backend_test.tess
powershell -File build.ps1                                  # build dist/tess.zip.0.1.1.tlb (win)
powershell -File build.ps1 -Platform posix -OutputDir output/posix   # POSIX backend compile check (keeps win dist)
tessc run tests/zip_plugin_smoke.tess                       # plugin export smoke (prints "zip plugin smoke: ok")
powershell -File build.ps1 -OutputDir examples/libs && powershell -File examples/build.ps1
examples/dist/tess_zip_examples.exe demo                    # prints "zip: ok" / "demo: ok"
tessc fmt --check src tests examples/src
```

- `tessc check` on a manifest whose `.tlb` is not yet built fails with `E9007` — build first.
- `tessc test` only runs `test` blocks in the file(s) passed; imported modules' tests do not run. Backend tests write under gitignored `output/zip_backend_test_work/`.
- Running `build.ps1 -Platform posix` without `-OutputDir` overwrites `dist/tess.zip.0.1.1.tlb` with the posix-backend artifact; rebuild the win `.tlb` before smoke/examples.
