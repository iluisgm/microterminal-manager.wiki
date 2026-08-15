# Installation

## Requirements

- Windows 10 or 11
- Python 3.12+
- [Git for Windows](https://git-scm.com/download/win) — only needed if any of
  your services are `.sh` scripts, since MTM runs those through Git Bash

## Install

```bash
git clone https://github.com/iluisgm/microterminal-manager.git
cd microterminal-manager
pip install -r requirements.txt
```

That installs the three dependencies MTM is built on:

| Package | What it's for |
|---|---|
| [PySide6](https://pypi.org/project/PySide6/) | the Qt-based window, tray icon, and dialogs |
| [pywinpty](https://pypi.org/project/pywinpty/) | real pty-backed process capture, so a real Ctrl+C reaches the child |
| [pywin32](https://pypi.org/project/pywin32/) | Windows job objects (for tree kills) and Startup-folder shortcuts |

## Run it

```bash
pythonw microterminal.pyw
```

Using `pythonw` rather than `python` matters: the `.pyw` extension and the
`pythonw.exe` interpreter together keep Windows from attaching a console, so
launching MTM never adds a sixth black window to the taskbar.

First run creates one placeholder **Example Service** so the list is never
empty. Edit it or remove it, then see [Adding a Service](Adding-a-Service) to
register your own.

## Launching hidden (for autostart)

```bash
pythonw microterminal.pyw --tray
```

This is what **Manager → Launch MicroTerminal at login** wires up for you via
a Startup-folder shortcut — you shouldn't need to run this manually unless
you're setting up your own autostart mechanism instead.

## Single-instance behavior

Launching MTM while it's already running doesn't start a second copy — the
new process detects the running instance over a local named pipe, asks it to
raise its window, and exits. This is what makes it safe to have both a
Startup-folder shortcut *and* a Start Menu / desktop shortcut without ending
up with two supervisors fighting over the same ports.

If this ever seems to hang or fail to raise the window, run with
`--debug-handoff`, which writes a trace to `~/mtm-handoff.log`. A
`connectToServer: Invalid name` line logged by the *first* instance on
startup is expected noise (Qt's own wording for "no pipe there yet"), not a
fault.

## Verifying your setup

```bash
python selftest.py
```

Runs a few dozen assertions covering config loading, ANSI rendering, port
probing, and a real start → capture → Ctrl+C → port-released cycle against a
throwaway service on a spare port. Takes about 20 seconds and touches nothing
in your real config — see [Troubleshooting](Troubleshooting) if anything
fails.
