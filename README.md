# EasierAriaEternal releases

Public release channel for EasierAriaEternal. Source lives in a private repository; this repository only hosts
**GitHub Releases** that the desktop app's built-in updater reads.

## Release contract (read by the updater)

- Tag: `vMAJOR.MINOR.PATCH` (e.g. `v1.5.1`), matching the desktop `AssemblyVersion` `MAJOR.MINOR.PATCH.0`.
- Not a draft. Pre-releases are ignored unless the user opts into pre-releases.
- Assets:
  - `EasierAriaEternal.exe` — the single-file desktop build (x64, .NET Framework 4.8.1).
  - `EasierAriaEternal.exe.sha256` — lowercase hex SHA-256 of the exe, optionally followed by the file name.
- Release body: changelog shown in the app's update dialog.

The updater queries `https://api.github.com/repos/mrlfarano/EasierAriaEternal-releases/releases/latest`.
Do not rename assets or retag published releases.
