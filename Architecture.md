# Architecture

```
microterminal.pyw   entry point: single-instance handoff, tray/window bootstrap
mtm/
  config.py          Service/Config dataclasses, JSON persistence, argv building
  runner.py          ServiceRunner: spawn, capture, stop -- one instance per service
  winproc.py         Win32 primitives: port probing, job objects, process-tree kill
  ansi.py            minimal ANSI renderer for the log panes
  mainwindow.py       the Qt main window, tray icon, and menus
  dialogs.py         the Add/Edit service dialog
  autostart.py       Startup-folder shortcut management for MTM itself
selftest.py          headless end-to-end check (see Installation)
```

## Entry point — `microterminal.pyw`

Responsible for exactly three things before handing off to the rest of the
app:

1. **Single-instance handoff.** Tries to connect to a `QLocalServer` a
   previous instance might already be running; if one answers, it asks it to
   raise its window and exits. See
   [How It Works § single-instance handoff](How-It-Works#the-single-instance-handoff).
2. **Taskbar identity.** Calls `claim_taskbar_identity()` *before* any window
   exists — done late, Windows has already filed the process under "Python"
   in the shell and will keep showing that icon regardless of what the app
   sets afterward.
3. **Crash visibility.** Since `pythonw.exe` has no console, an unhandled
   exception would otherwise vanish silently. The top-level `try/except`
   writes a crash log to `~/microterminal-crash.log` and shows a message box.

## `mtm/config.py` — data and persistence

`Service` and `Config` are plain dataclasses, serialized to/from
`services.json` with `dataclasses.asdict` / manual field filtering (so an
old config with unknown fields doesn't crash on load — see
`Service.__dataclass_fields__` filtering in `Config.load`).

`argv_for_file()` and `split_command()` do the work described in
[Adding a Service](Adding-a-Service): turning a picked file into a correct
argv, and splitting a typed argument string the way Windows itself would
(via `CommandLineToArgvW`, not `shlex`, so quoted paths with spaces survive
intact).

## `mtm/runner.py` — one supervisor per service

`ServiceRunner` is a `QObject` wrapping a state machine
(`STOPPED / STARTING / RUNNING / STOPPING / CRASHED / ADOPTED`). It owns:

- the `winpty.PtyProcess`
- a background `_Reader` thread (pty reads block, so this can't live on the
  GUI thread)
- the Windows job object used for tree kills
- the per-service log file handle

All of the adoption/stop/isolation behavior described in
[How It Works](How-It-Works) lives here.

## `mtm/winproc.py` — Win32 primitives

No Qt, no application logic — just thin wrappers over `pywin32` and raw
`ctypes` calls: job object creation/assignment, process liveness via
`GetExitCodeProcess`, and the `GetExtendedTcpTable` call that makes port
detection correct on `0.0.0.0`-bound listeners.

## `mtm/ansi.py` — log pane rendering

A small, deliberately non-complete ANSI renderer — not a terminal emulator.
It handles exactly what real service output actually needs: SGR color
codes, erase-to-end-of-line, cursor show/hide (ignored), and carriage-return
handling so progress-bar-style output overwrites in place instead of
stacking up one line per update. See
[Troubleshooting](Troubleshooting#known-cosmetic-gap) for the one thing it
intentionally doesn't handle.

## `mtm/mainwindow.py` — the UI

The `MainWindow` class, the tray icon, the Manager menu, and the per-service
UI (list, log pane, autostart checkbox, Start/Stop/Restart buttons). This is
also where `icon_file()` and `claim_taskbar_identity()` live — the two
pieces of Windows-shell-identity plumbing that keep the taskbar icon and
Startup shortcut icon correct.

## `mtm/dialogs.py` — Add/Edit

The service form, including the file-type detection (`Browse…`) described in
[Adding a Service](Adding-a-Service) and the warnings for bare `.bat` paths.

## `mtm/autostart.py` — MTM's own autostart

Creates/removes a `.lnk` shortcut in the user's Startup folder pointing at
`pythonw.exe microterminal.pyw --tray`. Deliberately a Startup-folder
shortcut rather than a scheduled task or Windows service: it needs no admin
rights, and a user-session GUI-adjacent process starting at login is exactly
what the Startup folder is for.

## `selftest.py` — headless verification

Drives a real `ServiceRunner` end to end (spawn → capture output → Ctrl+C →
verify the port is released) against a throwaway service on a spare port,
plus checks on config loading, the ANSI renderer, port probing, command
parsing, and add/duplicate/remove in the actual `MainWindow`. See
[Installation](Installation#verifying-your-setup).
