# Changes for the Asciiverse catalog

Packaging changes only; the game is unchanged.
- Windows ARM64 (aarch64-pc-windows-gnu) since v1.23-2: cross-built on Linux
  with llvm-mingw 20261202 (pinned), beside the x64 MinGW-w64 build; no
  code change.
- macOS archives in v1.23-2 are carried over unchanged from v1.23-1 (Mac
  runners oversubscribed; no Mac-side change). The workflow's macos-carry
  job downloads them; the real macos job is kept, switched off.
