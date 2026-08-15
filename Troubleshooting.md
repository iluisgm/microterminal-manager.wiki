# Troubleshooting

## A quiet pane after a reboot is not a failure

Right after login, a service whose files live on a sync-folder drive
(OneDrive, Dropbox, etc.) can sit with an empty or half-written log pane for
minutes while it's actually serving traffic completely normally.

If those files are Files-On-Demand placeholders, reads block while the sync
client hydrates them in the background — so the service's own startup banner
arrives late. It is never *lost*, just delayed. Services that live entirely
on a local disk are unaffected.

MTM detects this rather than leaving the pane blank. After 15 seconds
without any output, it prints something like:

```
[mtm] running (PID 27256) and listening on port 5995, but it has not printed
      anything yet after 15s - it is up, just quiet.
```

**To remove the delay entirely:** right-click the affected service's folder
in File Explorer and choose **Always keep on this device**. That forces the
sync client to hydrate it eagerly instead of on first read.

## Known cosmetic gap: `\x1b[7A` redraws

Some CLI tools redraw multi-line output in place using `\x1b[7A` (cursor-up N
lines) rather than the simpler `\r` (carriage return) MTM's
[ANSI renderer](Architecture#mtmansipy--log-pane-rendering) handles. Since
cursor-movement escapes are intentionally not implemented (this is a log
pane, not a terminal emulator), those redraws get **appended** instead of
overwriting the previous lines.

The output itself is complete and correct — it's just more verbose in MTM's
pane than the same tool would look in a real console window.

## Understanding exit codes in the log

Exit code **1073807364** (`0x40010004`) is Windows terminating the process
during a system shutdown or reboot — not a crash. If you see it in a
service's log, it marks where your last session ended, not a bug to chase.

## `python selftest.py` fails

The self-test drives a real `ServiceRunner` against a throwaway service on
port 5997 (and briefly 5998 for port-probing checks). If it fails:

- **A port-binding check fails immediately** — something else on your
  machine is already using port 5997 or 5998. Free the port and re-run.
- **The live start/stop section times out** — check that `pywinpty` actually
  installed correctly (`pip install -r requirements.txt`) and that no
  antivirus/EDR software is intercepting the pty spawn.
- **A UI test in the "Add / duplicate / remove" section fails** — this
  drives an actual `MainWindow`, including duplicating and removing rows in
  your real config. The test always saves the original config back before
  exiting; if it's interrupted mid-run (e.g. killed rather than left to
  finish), your `services.json` may be left with an extra duplicated entry.
  Check **Manager → Edit services.json** and remove any leftover if so.

See [Installation § Verifying your setup](Installation#verifying-your-setup)
for what a clean run looks like.

## `connectToServer: Invalid name` in `--debug-handoff` logs

This is expected noise from the **first** instance on startup — it's Qt's
own wording for "no pipe there yet" when MTM checks whether another instance
is already running. It is not an error condition; only worry about the
handoff logic if the running instance actually fails to raise its window
when you launch a second time. See
[Installation § Single-instance behavior](Installation#single-instance-behavior).

## A service won't stop / gets hard-killed every time

- If it's a `.bat`, confirm it's actually going through `cmd.exe /c` (see
  [Adding a Service](Adding-a-Service#notes-on-bat-files-specifically)) —
  MTM's `Terminate batch job (Y/N)?` auto-answer only fires for that prompt
  specifically.
- If the service spawns further children (e.g. via a shell script), the
  Windows job object is what ultimately cleans up the whole tree on a hard
  kill — but the *graceful* path relies on Ctrl+C reaching the real target
  process. See
  [How It Works § Ctrl+C survives shell-wrapped services](How-It-Works#ctrl-c-survives-shell-wrapped-services)
  for the mechanism, and consider raising `stop_grace_ms` in
  [Configuration](Configuration) if the service just needs more time.

## Still stuck?

Open an [issue](https://github.com/iluisgm/microterminal-manager/issues) with
the relevant snippet from the service's log
(`%LOCALAPPDATA%\MicroTerminalManager\logs\<id>.log`) and, if it's a
startup/stop problem, whether `python selftest.py` passes cleanly on its own.
