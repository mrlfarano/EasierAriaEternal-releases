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

## Shared library (`library.json`)

Scripts in `library.json` (this file, on `main`) are listed in the app's Library under **Shared**; users add them
from there. The app downloads a script only from this repo's release assets and verifies it against `sha256`
before writing it into the user's `Documents\EasierAriaEternal\scripts` folder. A mismatch is discarded, never installed.

Feed format (schema 1):

```json
{
  "schema": 1,
  "scripts": [
    {
      "id": "auto-heal",                 // stable, unique
      "title": "Auto Heal",
      "summary": "one line shown under the title",
      "author": "handle",
      "category": "Combat",
      "file": "auto-heal.lua",           // plain file name, no folders
      "version": "1.0.0",                // bump to offer an update
      "minApp": "1.8.5",                 // hidden on older apps
      "bytes": 2004,
      "sha256": "<64 hex of the asset>",
      "url": "https://github.com/mrlfarano/EasierAriaEternal-releases/releases/download/<tag>/<file>"
    }
  ]
}
```

Rules the app enforces: `url` must be a release asset of this repository; `file` must be a plain `.lua` name;
`sha256` must be 64 hex digits; `bytes` must match the download; 1 MiB per script. A bad entry is skipped, not fatal.
Scripts must not speak in chat. Never change an already-published entry's `url`/`sha256` in place: publish a new
asset tag and bump `version`.

To add or update a script, put the `.lua` file in the main repository's `checks/shared/` with a first line
`-- Title: summary`, plus `-- Version:`, `-- MinApp:` and `-- Author:` headers, then run `checks/publish-library.sh`
there. It syntax-checks the script with the real interpreter, regenerates and validates this file, uploads the asset
to the `library-v*` release and commits the result here. A script that changed under an existing tag is refused —
bump its `-- Version:` and pass `--tag library-v<N+1>`.
