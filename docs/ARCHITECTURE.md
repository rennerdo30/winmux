# WinMux — Architecture Contract

This document is the architecture contract for WinMux: the decisions that are made, the ones that are open, and the traps that will eat days if ignored. Read `README.md` for the product idea, `AGENTS.md` for working rules, `docs/development-guardrails.md` for measured failure modes, and `HANDOFF.md` for current state.

**State: Phase 5 complete; Phase 6 (the GUI) well under way.** `WinMux.exe` runs persistent ConPTY/VT terminal panes, foreign applications selected through a shipped quirks database and isolated in one top-level PaneHost per pane, and a built-in file browser — all three as **pane providers** behind the public `WinMux.Panes` contract, so a fourth kind needs no Core or layout change ([ADR 0012](adr/0012-phase-4-pane-providers-and-file-browser.md)). Both embed and attach modes, automatic refusal fallback, and live switching ship. The platform layer is extracted: `WinMux.Platform` states what an OS must provide and `WinMux.Platform.Win32` provides it, so the shell declares **zero P/Invoke** ([ADR 0013](adr/0013-phase-5-platform-layer.md)). Tab groups nest anywhere in the tree, each with its own strip on any edge, and every layout operation is a toolbar button as well as a key ([ADR 0014](adr/0014-nested-tab-groups-and-shell-chrome.md)). **Profiles** put any installed application in a pane, found through the Start Menu; an empty pane offers them, along with the windows already open, which it can adopt ([ADR 0015](adr/0015-profiles-app-catalog-and-empty-panes.md)).

Phase 0: ADRs [0001](adr/0001-out-of-process-pane-hosts.md), [0002](adr/0002-terminal-stack.md), [0003](adr/0003-foreign-app-compatibility.md), [0004](adr/0004-cwd-capture.md). Product code: `WinMux.Core` (layout, session model, TOML — ADRs [0005](adr/0005-layout-engine.md), [0006](adr/0006-session-file-format.md)), `WinMux.Pty`, `WinMux.Terminal`, `WinMux.Shell`, `WinMux.PaneHost`, and `WinMux.Cli`; see [ADR 0008](adr/0008-pane-host-ipc.md) and [ADR 0009](adr/0009-phase-1-terminal-runtime.md), with Phase 2 closed by [ADR 0010](adr/0010-phase-2-persistence-runtime.md), and Phase 3 by [ADR 0011](adr/0011-phase-3-foreign-app-runtime.md).

**Not done yet:** physical mixed-scale multi-monitor verification. It needs two displays set to different scales, so it needs a human.

---

## 1. Priorities, in order

When two goals conflict, the higher one wins. This ordering is the product.

1. **Session persistence.** Restoring the layout tree, tabs, per-pane program and working directory is the reason this exists. If a feature endangers reliable save/restore, it loses.
2. **Stability of the shell.** A misbehaving pane must never take down or freeze WinMux.
3. **Terminal panes that feel native.** Correct VT, fast, no input lag, sane copy/paste.
4. **Foreign-app panes.** High value, high risk. Must degrade gracefully, never crash the host.
5. **File browser pane.**
6. **Cross-platform.** A design discipline (keep the core portable), not a shipping commitment.

## 2. Stack

**Decided: .NET 10 + Avalonia UI, C#.** Confirmed by spike 1 — [ADR 0002](adr/0002-terminal-stack.md).

**Drawing backend selection** ([ADR 0026](adr/0026-optional-gpu-rendering.md)): load settings before creating Avalonia's platform backend. Automatic requests ANGLE GPU drawing with Software fallback; Software requests CPU drawing only. Settings -> Appearance -> Rendering persists the choice and states that restarting is required. Both modes draw the same terminal control. GPU-first drawing was already Avalonia's default; no speedup or input-compatibility improvement is claimed.

Why:
- Win32 interop is the bulk of the hard work here, and C# + [CsWin32](https://github.com/microsoft/CsWin32) gives typed P/Invoke with no hand-written signatures.
- Avalonia's `NativeControlHost` is purpose-built for embedding native handles, and it has both a Win32 and an X11 implementation — the cross-platform door stays open for free.
- ConPTY, process inspection and window manipulation all have direct, well-documented .NET paths.

**Terminal rendering (retired risk, spike 1):** `Terminal.Emulation` is a VT500 engine that parses at 14–36 MiB/s — 3–10x faster than ConPTY delivers — with correct reflow, alternate screen, double-width cells and OSC 8. **Adopt it behind our own `ITerminalEngine` interface**, because it is a single-author package whose declared source repository does not resolve. Its types must never reach `WinMux.Core`. Re-examined 2026-09-15 in [ADR 0018](adr/0018-terminal-emulation-supply-chain.md): MIT, five weeks of history, ~1.2K downloads, repository URL pinned to a 404 commit. The build carries `packages.lock.json` with content hashes to eliminate silent replacement under the same version without pre-empting the v1 call.

Two numbers worth carrying forward:
- **ConPTY's round-trip floor is ~0.08 ms** (`cmd`). A full 60 Hz frame is available for rendering.
- **PowerShell's own echo latency is ~15.6 ms** through the identical pty (PSReadLine, not WinMux). Benchmark our input path against `cmd` or it will be masked.

For the pty itself: **adopt, do not hand-roll.** Hand-rolled ConPTY has a silent failure mode (section 5 of ADR 0002) that will cost days. `Porta.Pty` is used for `WinMux.Pty` — independently maintained, widely used, and carrying Linux/macOS backends.

Rejected stacks:
- **Tauri / WebView2 + xterm.js** — embedded apps become native child HWNDs composited *over* a webview; permanent Z-order and input routing fights.
- **WinUI 3 / WPF** — best-in-class interop, but forecloses portability entirely.
- **Rust + custom GPU renderer** — most control and most work; reconsider only if terminal rendering forces a rewrite.

## 3. Repository layout

Names are indicative; the *separation* is the requirement.

```text
WinMux.Core/             layout tree, session model, config, keymap, persistence — NO platform APIs
WinMux.Pty/              ConPTY / pty abstraction, terminal process lifecycle
WinMux.Terminal/         owned VT-engine contract and adapter
WinMux.Panes/            public IPaneProvider / IPaneRuntime contract — Core + Avalonia only
WinMux.Platform/         IHostWindowService + friends: the platform contract, net10.0, no P/Invoke
WinMux.Platform.Win32/   Windows/: the implementations. ForeignApps/: quirks database
WinMux.PaneHost/         the out-of-process pane host executable (section 5)
WinMux.Shell/            Avalonia app: chrome, rendering, input, overlays
WinMux.Cli/              `wmux` — the command line surface
WinMux.Tests/
assets/                  winmux.svg (mark source) and .ico built from it
samples/                 WinMux.SampleProvider: a pane kind loaded from outside the app
installer/               WinMux.iss: per-user Inno Setup program (ADR 0030)
docs/adr/                one short file per architectural decision
```

**The CLI is `wmux.exe`, not `winmux.exe`, and must never be renamed back.** Windows filenames are case-insensitive, so a CLI called `winmux.exe` and the shell's `WinMux.exe` are *one file* in the flat package directory. `publish.ps1` once overwrote the shell with the console CLI and both `Test-Path` and `UpdateInstaller`'s `File.Exists` passed without checking PE subsystem (2 = GUI, 3 = console).

See [ADR 0005](adr/0005-layout-engine.md) for layout engine decisions and invariants. The `Columns`/`Rows` vocabulary in `SplitDirection` is deliberate — never `Horizontal`/`Vertical`, which every multiplexer defines differently.

**`WinMux.Core` must not reference any platform assembly.** Enforced by test. Everything portable lives there; if the layout engine ever needs an `HWND`, the design has gone wrong.

**`WinMux.Platform` is the shape of an operating system, never an implementation of one** ([ADR 0013](adr/0013-phase-5-platform-layer.md)). It targets `net10.0` with no OS suffix, references Core alone, and contains no P/Invoke. Platform calls go through `IHostWindowService`, `IProcessInspector`, or `IUserNotifier`, stated as intent. `WinMux.Shell` declares zero `DllImport`, and `WinMux.Shell/PlatformServices.cs` is the one file in it that names a concrete OS. `WinMux.PaneHost` is the deliberate exception: reparenting *is* a platform implementation and needs its own process (ADR 0001), so an X11 port gets its own host binary rather than a shim. `PlatformBoundaryTests` enforces all of this (mutation-tested — `GetReferencedAssemblies()` alone cannot fail).

## 4. Model

```text
Session
 └── Window (top-level; one OS window)
      └── LayoutNode (tree)
           ├── Split   { orientation, children[], ratios[] }
           ├── Stack   { children[], activeIndex }   // tabs
           └── Leaf    { Pane }

Pane = { id, kind, title, PaneState }
Stack additionally carries `TabStrip`: Top | Bottom | Left | Right
  kind: validated, case-normalized string — "terminal" | "file-browser" | "foreign-app" | "com.example.…"
```

**`PaneKind` is a string, not an enum** ([ADR 0012](adr/0012-phase-4-pane-providers-and-file-browser.md)). Built-in identifiers are stable; unknown ones round-trip through TOML untouched, so a descriptor is never destroyed merely because its provider is absent. A pane and its restore descriptor must carry the same kind.

Every pane kind is a **provider** implementing `IPaneProvider`/`IPaneRuntime` from `WinMux.Panes`: create, attach to a rect, resize, focus, capture state, prepare to close, dispose. Providers are **loaded from `providers/` beside the executable**, one directory each, in their own `AssemblyLoadContext` — see `samples/README.md`. Contract assemblies unify with the shell's copies; shipping your own breaks type identity. `MainWindow` owns only layout, action routing, chrome, and generic runtime coordination. Adding a pane kind must not touch Core, the tree, persistence, or the CLI.

The file browser is the documented exception to "a pane is a process": it is trusted in-process WinMux UI. Terminal and foreign-app panes keep their process boundaries.

**WinMux implements no network filesystem protocol** ([ADR 0019](adr/0019-network-filesystems.md)). Windows mounts SMB and NFS; a share is then an ordinary UNC path or drive letter and the file browser walks it unchanged. Do not add an SMB or NFS client — it puts an untrusted network parser inside the shell process.

**SFTP and FTP are the opposite case and WinMux speaks them** ([ADR 0020](adr/0020-sftp-and-ftp.md)), because Windows offers no client to delegate to. Each is one `IFileBrowserFileSystem` (SSH.NET and FluentFTP, both MIT) and nothing above that interface knows the difference. SCP gets no kind of its own (cannot list directories). Remote paths go through `RemotePath`, never `System.IO.Path`. A paste between two different filesystems streams through `FileBrowserTransfer` (ADR 0020's 2026-09-23 addendum); the clipboard carries the source filesystem, never a bare path. Drag and drop uses the same transfer, and every pane states what it is a view of — local, share, or server ([ADR 0021](adr/0021-file-browser-details-and-drag-and-drop.md)).

A `Stack` may appear anywhere a node may, including inside another `Stack` ([ADR 0014](adr/0014-nested-tab-groups-and-shell-chrome.md)). Its tab strip is **reserved geometry**, not decoration: `Layouter` carves the band out of the stack's rectangle before placing the active child and reports it on the `Arrangement`.

**Restore descriptor** — the persisted per-pane payload:
- `kind`, `title`
- `program` (resolved absolute path), `args`, `env` overrides
- `cwd` — the single most important field
- kind-specific extras (file browser: current directory + selection; foreign app: match rules)

Restore recreates processes from descriptors; it does **not** restore process state. Say so plainly in the UI.

### Capturing the working directory

Layered strategy, best available wins (Windows Terminal [issue #14270](https://github.com/microsoft/terminal/issues/14270)):

1. **`OSC 9;9` / `OSC 7`** — the shell reports its cwd via opt-in profile snippets (`WinMux.Shell/Cwd/Profiles/`) for PowerShell, pwsh, cmd, and bash. Only accurate method when child processes run.
2. **Query the process** — walk to the deepest child of the pane's process and read its cwd via the PEB (needs matching bitness and access rights).
3. **Fall back to launch cwd.** Never fail the whole save because one pane is unknown.

**Measured in spike 4** ([ADR 0004](adr/0004-cwd-capture.md)) — layered strategy succeeds **85% (34/40)**:

| shell | OSC (with snippet) | PEB (root) | PEB (deepest) |
|---|---|---|---|
| pwsh / powershell | 80% | **20%** | 60% |
| cmd | 100% | 80% | 100% |
| bash under WSL | 80% (stock too, on Debian) | **0%** | **0%** |

- **PowerShell's PEB is permanently stale:** `Set-Location` updates the provider location, not the process cwd (20% is only the never-moved case).
- **For WSL the PEB is meaningless:** returns Windows paths (`C:\WINDOWS`) for a Linux shell. Mark WSL panes OSC-only.
- **Profile snippets are mandatory, not a power-user extra.** Offer to install them and state plainly what is lost without them.
- **OSC survives ConPTY intact**, including spaces and non-ASCII.
- **OSC goes stale inside a nested non-cooperating shell;** deepest-child PEB covers that case. `cmd`'s `PROMPT` env var inherits; a PowerShell prompt function does not.
- **Record strategy and timestamp** for every value; persist continuously on debounced layout change and cwd change so a crash does not lose the session.
- Unsolved: stock PowerShell after `cd` with no child process.

### Session file

**Decided: TOML** ([ADR 0006](adr/0006-session-file-format.md)). Versioned from the first write with a migration path. Layout tree is **flattened** into `[[windows.nodes]]` with generated ids; panes are flat `[[windows.panes]]` tables (explicitly hand-editable). Paths use TOML literal strings so backslashes stay unescaped.

**Default session path:** `%APPDATA%\WinMux\session.toml` beside settings, never relative to cwd ([ADR 0023](adr/0023-session-location-and-in-place-updates.md)).

**Per-user install & in-place updates** ([ADR 0030](adr/0030-installer-and-about-window.md)): folder stays user-writable; setup never offers machine-wide install; zip remains the update package. Installer `AppId` GUID is shared with `UpdateInstaller.InstallerAppId` — never change either. Updating lives in About via one shared `UpdateController`.

Implemented in `WinMux.Core/Session` (`SessionFile.Save`/`Load`): atomic saves; unreadable files are quarantined and refused rather than silently starting empty; reader rejects dangling references, duplicate ids, unreachable nodes, and cycles by name.

## 5. Embedding foreign apps — read before writing any code

Required reading: [Raymond Chen: cross-process parent/child windows](https://devblogs.microsoft.com/oldnewthing/20130412-00/?p=4683). Measured traps:

- **Synchronous cross-process window calls** (spike 3, [ADR 0001](adr/0001-out-of-process-pane-hosts.md)): `SetWindowPos` on a wedged app blocks the caller for the entire wedge (sends `WM_WINDOWPOSCHANGING` synchronously). Hits **attach mode** as hard as embed mode. Rule: *the UI thread never makes a synchronous window call against a foreign window.* Geometry goes through a dedicated layout thread or `SWP_ASYNCWINDOWPOS`; `SendMessage`, `SetFocus`, `DestroyWindow`, `SetParent` have no async flag.
- **Input queue attachment** (spike 5, [ADR 0017](adr/0017-input-queue-attachment.md)): `SetParent` across processes attaches input queues transitively. Keystrokes are not starved (10/10 at ~1 ms), but **taking focus blocks for the entire remaining wedge** (201 ms detached vs 4,386 ms attached across 6 runs) — including on our own windows. This is why pane hosting is out-of-process and top-level.
- **DPI mismatch:** enable `SetThreadDpiHostingBehavior(DPI_HOSTING_BEHAVIOR_MIXED)`, declare per-monitor-v2, and verify on a real mixed-DPI multi-monitor setup.
- **Window styles:** `SetParent` does not fix styles. Add `WS_CHILD`, clear `WS_POPUP` and caption/border bits, then `SetWindowPos(..., SWP_FRAMECHANGED)`. Snapshot and restore exact original style, ex-style, parent, and rect on detach.
- **UIPI:** non-elevated processes cannot manipulate elevated windows. Never ship WinMux elevated to work around it. Task Manager refuses `SetParent` with `ERROR_ACCESS_DENIED` (5) (note: `OpenProcess` query succeeds, so only `SetParent`'s error tests UIPI). UWP refuses with `ERROR_INVALID_PARAMETER` (87). Map both to plain words and fall back to attach mode.
- **Verifying a reparent:** capture `GetLastError` immediately on the line after `SetParent`. Never use `GetParent` (returns OWNER for `WS_POPUP`); verify with `GetAncestor(hwnd, GA_PARENT)`.
- **Window selection:** adopt only visible, top-level, non-owned windows with a real title; poll with timeout (Notepad alone spawns 12 top-level helper windows). **Match on process image name and window class, never launched PID** (`notepad.exe` on Windows 11 is a shim for packaged `Notepad.exe`). `explorer.exe` window reuse requires matching by class and excluding windows already claimed by another pane.
- **Actual rect != requested rect:** DPI virtualization rounding (e.g. 700 -> 701 at 150%) and app minimum sizes mean layout code must never assert exact rect equality.
- **Detach must always work:** killing a pane host that still owns an embedded window **destroys that window**, leaving the app alive and invisible. Always detach *then* terminate (on clean exit, crash, and panic hotkey).

### Out-of-process pane hosts ([ADR 0008](adr/0008-pane-host-ipc.md))

Each foreign-app pane gets its own **`WinMux.PaneHost`** process owning a borderless top-level host window positioned over its pane; the foreign app is reparented into *that*. The shell never calls a foreign HWND and never `SetParent`s `WinMux.PaneHost` into the shell window. Communication uses line-oriented redirected stdio (named-pipe upgrade optional). Graceful `DETACH` restores parent/styles/ex-styles/rect; `CLOSE` restores first, then asks the app to close.

### Attach mode & Quirks database

Attach mode leaves the foreign window top-level and tracks the pane rect like a tiling WM. Every app is switchable between embed and attach at runtime (`Prefix A` / `toggle-foreign-host-strategy`) without relaunching; explicit overrides persist. An embed refusal restores first, then attaches the same HWND and surfaces the reason.

The quirks database (`WinMux.Platform.Win32/ForeignApps/foreign-app-quirks.json`, copied beside `WinMux.exe`, user-editable) matches on executable image, class, and optional title substring -> strategy, window-selection rule, launch delay, limitations, and `verified` block (date, OS build, result). Defaults: UWP/packaged and higher-integrity apps -> attach; ordinary Win32, Chromium, and shell -> embed. Malformed/future files stop foreign-app launch visibly rather than being silently ignored.

## 5a. Profiles & Notifications

**If WinMux can do something, there is a way to ask for it without editing a file.** A capability with no interface is a bug.

- **Profiles** are user data stored beside settings (shipped terminals seeded on first run, editable/deletable). Created from the installed-application catalog (Start Menu via `IAppCatalog` in `WinMux.Platform`/`WinMux.Platform.Win32` to keep zero `DllImport` in Shell), browsing for a program, or typing one. Toolbar, palette, CLI, and empty-pane launcher all share the same profile list. A profile chooses which `PaneKind` provider runs and what it runs; it is not a new `PaneKind`.
- **Empty panes** are first-class: show profiles, app catalog, and running windows available to adopt.
- **Terminal notifications** ([ADR 0022](adr/0022-terminal-notifications.md)): OSC 9, 777, 99, or bell trigger a Windows notification when the pane is out of sight via `IDesktopNotifier` (notification-area balloon, avoiding WinRT toast SDK/AUMID coupling).

## 6. UI constraints

- **Native child windows always paint above host drawing:** keep chrome (tab bar, status line) outside pane rectangles.
- **Transient overlays** (command palette, pane picker, split preview) must be **separate top-level layered windows**, not in-canvas elements.
- **Focus is explicit:** maintain WinMux's own focused-pane state and reconcile with OS `WM_ACTIVATE` rather than trusting the UI framework.
- **Keymap & four-surface parity:** one binding table (tmux-style prefix by default, configurable, no-prefix allowed). Key, toolbar button, command palette, and CLI (`wmux`) all dispatch the same named action. Every action has a visible control unless explicitly exempted in keymap tests.
- **Theme & Fluent 2 ramp** ([ADR 0016](adr/0016-windows-11-chrome.md)): colors and sizes live in `WinMux.Shell/Chrome/Theme.cs` / `Palette` (body 14px, caption 12, subtitle 20, controls 32 tall, gaps 8/12/20). Style interaction states via Avalonia styles — never set `Background` directly on a `Button` (breaks Fluent hover/pressed animations).
- **Caption & Snap layouts:** `WindowDecorations.BorderOnly` gives border/shadow/grips to Avalonia and title bar to `Chrome/TitleBar.cs`. `ISnapLayoutService` owns the maximise button rect/hover/clicks (see ADR 0016 2026-09-15 addendum before touching either).
- **Concurrent terminal reads** ([ADR 0024](adr/0024-reading-a-terminal-while-it-is-written-to.md)): the pty thread writes while the UI paints (e.g. alternate screen drops scrollback). Per-member locks do not make frames coherent; row reads must be **total** (gone rows read empty rather than throwing).
- **Headless UI tests** require `[assembly: AvaloniaTestApplication]` so theme/templates load and `ListBox` rows realize; verify by asserting realized rows.
- **DPI-aware screenshots:** capture in-process via `RenderTargetBitmap` / headless Skia or DPI-aware process; sample pixels rather than judging colors by eye.

## 7. Phase 0 Spikes (Completed Gate Record)

All Phase 0 spikes have settled ADRs:
1. **ConPTY pane** (2026-09-10, [ADR 0002](adr/0002-terminal-stack.md)) — .NET 10 + Avalonia confirmed; `Terminal.Emulation` adopted behind `ITerminalEngine`.
2. **Reparent four apps** (2026-09-10, [ADR 0003](adr/0003-foreign-app-compatibility.md)) — Win32/Chromium/shell embed & detach byte-exactly; Task Manager (`5`) & UWP (`87`) refuse detectably. True mixed-DPI multi-monitor still needs human test.
3. **Hang test** (2026-09-10, [ADR 0001](adr/0001-out-of-process-pane-hosts.md)) — confirmed shell survives wedged app with top-level out-of-process host; discovered `SetWindowPos` freeze on attach mode.
4. **CWD capture** (2026-09-10, [ADR 0004](adr/0004-cwd-capture.md)) — 85% (34/40) across pwsh/powershell/cmd/WSL; proved PowerShell/WSL PEB limits and snippet necessity.
5. **Input-queue attachment** (2026-09-15, [ADR 0017](adr/0017-input-queue-attachment.md)) — keystrokes unaffected, focus blocks for full wedge (201 ms -> 4,386 ms).

**Measurement discipline:** every measurement harness needs a passing control case before its interesting number is believed.

## 8. Open questions

- **Detached/daemon sessions** (shell surviving restart with panes intact): deferred past v1, keep process model compatible.
- **Multi-monitor:** one WinMux window per monitor, or one spanning window with per-monitor tabs?
- Answered: terminal rendering -> adopt (ADR 0002); session format -> TOML (ADR 0006); adopting running apps -> built via `Ctrl+Shift+P o` tray (dragging desktop windows directly onto WinMux is impossible on Windows); input-queue attachment -> focus blocks, chaining `SetParent` stays forbidden (ADR 0017).
