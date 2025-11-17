# AI Working Instructions

This repository does not currently include any per-directory instructions, so use this root-level file for all directories unless a subdirectory adds its own `AGENTS.md` later.

## General Workflow
- Always open the `README.md` in the repository root first; it contains the high-level roadmap for Netch 2.0 and explains which components are intentionally missing.
- Before changing or referencing third-party binaries (xray-core, tun2socks, etc.), inspect `Storage/README.md` to verify the expected version, download URL, and packing method.
- All build scripts live under the repository root and are PowerShell (`build.ps1`, `clean.ps1`). If you need to run a build, invoke PowerShell via `pwsh -File build.ps1` from the repo root.

## Coding Style
- This is a C# / WinForms codebase. Follow the existing naming style (PascalCase for methods/classes, camelCase for locals, `_camelCase` for private fields).
- Prefer `async`/`await`-based APIs where available; avoid blocking calls in UI threads.
- Do not wrap `using` directives or imports in `try/catch` blocks.

## Adding New Protocols or Controllers
If you add a new proxy protocol (e.g., sing-box):
1. Place its binaries inside `Storage/<protocol>/` and update `build.ps1` so the files are copied into the release `bin/` folder.
2. Implement an `IServerController` (see `Netch/Servers/V2ray/V2rayController.cs`) that launches the external core and exposes a local Socks5/HTTP endpoint.
3. Create an `IServerUtil` implementation plus the corresponding `Server` model and WinForms `ServerForm` so the protocol can be edited via the UI and parsed from share links.

## Pull Requests / Commits
- Keep commits focused and include a summary plus relevant details (e.g., which protocol or UI area you touched).
- When updating third-party binaries, document the new version and upstream source in `Storage/README.md`.
