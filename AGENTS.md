Read E:/Development/AGENTS.md first. Linked worktrees read live repo rules from E:/Development/winmux/AGENTS.md.

# WinMux — Repo Rules

## Read First (In Order)

1. `README.md` — product idea and honest limits.
2. `docs/ARCHITECTURE.md` — architecture contract, priority ordering, repo layout, foreign-app embedding traps, and Phase 0 gate.
3. `HANDOFF.md` — live rolling snapshot of current state.
4. `docs/development-guardrails.md` — standing constraints and measured "do not re-do" failure modes.
5. `docs/adr/` — architectural decisions and what failed on the way to making them.

## Priorities (In Conflict, Higher Wins)

1. **Session persistence** (layout tree, tabs, program, cwd — never endanger reliable save/restore)
2. **Shell stability** (a misbehaving pane must never freeze or crash WinMux)
3. **Native-feeling terminal panes** (fast VT, low latency, sane copy/paste)
4. **Foreign-app panes** (degrade gracefully via attach fallback, never crash host)
5. **File browser pane** (local, mounted UNC/SMB/NFS, SFTP/FTP)
6. **Cross-platform discipline** (keep core and platform contracts portable)

## Key Invariants

- **Stack:** .NET 10 + Avalonia UI (C#), `Terminal.Emulation` behind `ITerminalEngine` (never exposed in `WinMux.Core`), `Porta.Pty` in `WinMux.Pty` (never hand-roll ConPTY).
- **Strict project boundaries** (enforced by `PlatformBoundaryTests`):
  - `WinMux.Core` references **zero** platform assemblies.
  - `WinMux.Platform` targets `net10.0` with **zero** P/Invoke.
  - `WinMux.Shell` declares **zero** `DllImport` (`PlatformServices.cs` is the sole OS-naming file).
  - `WinMux.PaneHost` is the deliberate per-OS host executable.
- **CLI name is `wmux.exe`, NEVER `winmux.exe`:** Windows is case-insensitive; `winmux.exe` collides with the GUI `WinMux.exe` in flat publish output. Verify PE subsystem (2 = GUI, 3 = console), not just `Test-Path`.
- **Foreign-app safety:** Always isolate in top-level out-of-process `WinMux.PaneHost` (never `SetParent` into the shell window). Never make synchronous Win32 calls against a foreign HWND on the UI thread. Always **detach before terminating** so embedded windows are never destroyed. Never ship elevated for UIPI.
- **Persistence & honesty:** Atomic TOML saves to `%APPDATA%\WinMux\session.toml`; quarantine unreadable files and refuse rather than silently starting empty. Never fail silently on embedding or persistence. Keep `README.md` honest about app compatibility.
- **Four-surface parity:** Every capability must have a visible UI control (never TOML-only); key, toolbar button, command palette, and `wmux` CLI all dispatch the same named action.
- **ADRs & spikes:** Write an ADR (including a mandatory **"What failed"** section) when a decision is made. Delete throwaway `spikes/` once their ADR is settled. Update `docs/ARCHITECTURE.md` whenever architecture changes.

## Build, Test & Measurement Loop

```powershell
# Build the full solution (never bare single x64 project builds — avoids stale bin/x64/Release exes)
dotnet build WinMux.sln

# Focused tests (avoid heavy full runs when iterating; verify boundary/round-trip guards)
dotnet test WinMux.Tests/WinMux.Tests.csproj --filter "FullyQualifiedName~PlatformBoundaryTests"

# Package release locally (snapshots/restores packages.lock.json to avoid NU1004 CI drift)
pwsh -File scripts/publish.ps1
```

- **Version queries:** run `-t:MinVer` before `-getProperty:Version`; CI checkouts need `fetch-depth: 0` for tags.
- **UI & headless tests:** `WinMux.Shell.Tests` requires `[assembly: AvaloniaTestApplication]` and must assert realized rows. Capture UI visuals in-process (headless Skia / `RenderTargetBitmap`) or from a DPI-aware process; never trust DPI-unaware PowerShell screenshots.
- **Scripted UI safety:** clear `NO_COLOR` and `CLAUDE_CODE_*` before launching WinMux; verify `GetForegroundWindow()` matches the launched HWND before sending keys; close every instance your check starts; read `%LOCALAPPDATA%\WinMux\crash.log` first on exits.
- **Honest reporting:** state plainly what was measured vs unmeasured; every measurement harness needs a passing control case before trusting its result.

## `HANDOFF.md` Contract (Mandatory)

- Read `HANDOFF.md` before starting; if it disagrees with code, say so and fix it first.
- **Rewrite** (never append) `HANDOFF.md` in the same change whenever state moves materially; keep it under one page with exactly five sections: **Where we are**, **What just happened** (absolute dates), **The next action** (one concrete move), **Blocked / needs a human**, **Do not re-do**.
- Link to ADRs and `docs/ARCHITECTURE.md` instead of restating them; verify every number before writing it.
