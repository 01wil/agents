---
name: reverse-engineering
description: Work out how a compiled or shipped artifact behaves when you have no source for it — Electron and web bundles, native Mach-O/ELF/PE, Go/Rust/.NET binaries, APKs, SQLite files, packet captures, firmware, a running process. Use to explain a feature, extract versions and dependencies, compare two builds, recover a wire protocol, or reimplement from the artifact. Not for ordinary work on a source repo you already have.
---

# Reverse Engineering

The fast path: which command answers each kind of target, and the traps. The agent runs the real
commands — the value is knowing which one, and in what order.

## Authorization first

Proceed when the artifact is yours, you have the owner's permission, or it is a CTF or research
target — lawful interoperability and security research on software you possess.

Decline, do not merely ask, when the aim is to break DRM or a licence check, defeat another party's
protection, or inspect an artifact you have no right to. A user's go-ahead does not grant authority
the user does not hold. Ask only when the right to inspect is genuinely unclear; otherwise state
which basis applies in one line and move on.

## Placeholders and rules

`T` is the target file, `X` an extraction dir, `D` a scratch dir for dumps.

- **Work on a copy.** Each extraction goes in its own fresh dir: `X=$TMPDIR/re/<name>; mkdir -p $X`.
  Reuse a dir only within this session; a second build gets its own, so inventories never mix.
- **Route first.** `file -b T` and the magic bytes decide the path. Run the cheapest inventory next
  (strings, symbols, imports). Decompile or read code only when inventory is not enough.
- **Slice, never cat.** Big or minified files get sliced: `rg -o '.{0,200}NEEDLE.{0,200}' T | head`.
  Dump a disassembly to a file once, then grep the file. Bundlers hide code, so search extracted
  trees with `rg -uu`.
- **Batch probes.** Independent probes go in one shell call joined with `;` (not `&&` — one probe
  failing must not stop the rest) and `echo '--- name'` markers. Cap every output with `head` or
  `-m`.
- **Evidence discipline.** Mark each claim **seen** (cite file:offset, a symbol, a string) or
  **inferred**. A fact you did not find is **unknown**, not "absent". Static reading is not observed
  execution — do not claim runtime behaviour you only read.
- **A missing tool is not a blocker.** Use the fallback for that target, or install on request.
- **Turns cost more than bytes.** Aim for one batched recon call, one or two targeted slices, then
  the answer. Stop when every item asked has evidence; do not re-verify what you already saw.

## Router

In the commands below, `\|` is a markdown-escaped pipe — type a plain `|` when you run it.

| Target (how to detect) | Fastest path |
|---|---|
| Electron (`*.app/Contents/Resources/app.asar`) | `npx -y @electron/asar extract app.asar X`; entry `jq .main X/package.json`; surface = grep `ipcMain`/`ipcRenderer`/`contextBridge`/`webPreferences` with `rg -uu --glob '!node_modules'`. App IPC wrappers hide channels, so also `rg -uu -o '"[a-z]+:[a-z0-9:-]+"'`. Fuses: `npx -y @electron/fuses read --app Foo.app`. |
| Minified / web bundle | Find `sourceMappingURL`. If the map has `sourcesContent`, the code is there: `jq -r '.sourcesContent[] // empty'`, or `jq -r '[.sources,.sourcesContent]\|transpose[]\|@tsv'` to pair each path with its code. Else `npx -y prettier --parser babel T > T.pretty.js`, read by line range. |
| Mach-O | `lipo -info` (thin first); `otool -L` libs; `nm -gU` exports / `nm -u` imports = capability map; `strings -a -n 6`; entitlements `codesign -d --entitlements - --xml T`; ObjC `otool -ov`; `xcrun swift-demangle`. Logic: `otool -tV T > D/dis.txt`, then grep the function label and its call/string trail (`bl` targets are arm64; x86 uses `call`). Real pseudocode only: Ghidra headless or `r2 -qc 'aaa; pdc @ sym.X'`. |
| ELF / PE | macOS has `objdump` (LLVM, in the Command Line Tools) but no `readelf`; for `llvm-readelf` use `$(brew --prefix llvm)/bin/llvm-readelf` (keg-only) or `brew install binutils` → `greadelf`. Headers `objdump -x` or `llvm-readelf -hlSW`, NEEDED `llvm-readelf -dW`, `nm -D --defined-only`, `objdump -d -M intel`. PE: `objdump -x`; resources via `pefile` (a Python library — `python3 -c 'import pefile; …'`, not a CLI). checksec: `pwn checksec`. |
| Go (`.go.buildinfo`) | `go version -m T` gives toolchain, module, deps, flags in one call. Unstripped symbols: `go tool nm T \| rg 'main\.'`. Stripped (`-ldflags=-s`): `go tool nm` shows nothing useful — names survive in pclntab, so recover them with GoReSym or redress. |
| Rust | Deps only if built with `cargo-auditable`: `cargo audit bin T`. Compiler: `strings -a T \| rg -o '/rustc/[0-9a-f]{40}'` (identifies rustc, not crates). Crates: `strings -a T \| rg -o 'cargo/registry/src/[^/]+/[^/]+' \| sort -u`. |
| .NET (Mono/.Net) | `ilspycmd -p -o X T.dll`, then `rg`. P/Invoke: `rg DllImport X`. NativeAOT/IL2CPP are native — use the native rows. |
| Android APK | `jadx -d X --show-bad-code a.apk` then `rg`. Manifest/resources only: `apktool d --no-src`. `libflutter.so` = Flutter; `libhermes.so` = React Native. |
| SQLite | Copy the db and its `-wal` and `-shm` sidecars. `sqlite3 'file:/path/to/db?mode=ro' '.schema'`, then `SELECT … LIMIT 20`. |
| pcap / HAR | `tshark -r T -q -z conv,tcp`; extract SNI/DNS/URIs with `tshark -r T -T fields -e …`. HAR: `jq -r '.log.entries[].request \| .method+" "+.url'`. |
| Firmware | `binwalk -e T` or `unblob -e X T`, then route each extracted binary back through this table. |
| Website | `curl -sL URL` for HTML and script srcs, fetch and slice the JS. Runtime: headless browser with a network log, or Chrome `--remote-debugging-port`. |
| Live process | macOS: `lldb -p PID`, `dtrace`, `fs_usage`, `log stream`. Trap: SIP and the hardened runtime block `lldb`/`dtrace` against signed and system processes, and `fs_usage` needs `sudo` — expect this on anything but your own unsigned build. Electron main: `--inspect` (only if fuses allow). Android: `adb logcat`, `frida`. |

## Patterns

- Strings + imports + exports usually answer "what does it do" with no disassembly.
- To find who uses a string: get its address from `otool -tV` "literal pool" comments, then read the
  enclosing function. A C++ name in a `bl` target already names the protocol — read the call
  sequence, not every instruction.
- Comparing builds: diff the inventories (`nm`, module list, `go version -m`) before diffing code.
- Rebuilding: write the minimal reimplementation, then test it against the original — same inputs,
  same outputs — and close the gaps.

## Install (only on request)

`brew install jadx apktool radare2 binwalk binutils wabt wireshark ghidra llvm` ·
`npm i -g @electron/asar` · `dotnet tool install -g ilspycmd` · `cargo install cargo-audit`.
