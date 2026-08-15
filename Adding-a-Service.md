# Adding a Service

Use **＋ Add** under the service list, **Manager → Add service…**, or
right-click any existing service for **Edit / Duplicate / Remove**.

## The fast path: Browse

Click **Browse…** next to *Command* and pick the file. MTM inspects the
extension and builds the right command line for you — you never have to
remember the right interpreter or wrapper:

| You pick | It runs |
|---|---|
| `script.bat` / `.cmd` | `cmd.exe /c "C:\full\path\script.bat"` |
| `script.py` | `python.exe "C:\full\path\script.py"` |
| `script.sh` | `bash.exe "C:\full\path\script.sh"` |
| `script.ps1` | `powershell.exe -ExecutionPolicy Bypass -File "…"` |
| `server.exe` | the exe directly |

Working folder and display name are filled in from the file automatically.
Add any extra arguments to the end of the **Command** box.

Everything else on the form is optional — but setting **Port** is worth it:
it's what powers [adoption](How-It-Works#adoption), the honest
running/stopped indicator, and verified stops. Without a port, MTM can only
go on whether the process handle looks alive.

## Notes on `.bat` files specifically

Three things are handled for you, each found by testing rather than assumed:

- **A `.bat` cannot be launched directly.** Windows `CreateProcess` refuses
  to exec a batch file; it needs the `cmd.exe /c` wrapper. The dialog warns
  if you paste a bare `.bat` path without one.
- **Use the full path to the `.bat`.** With `NoDefaultCurrentDirectoryInExePath`
  set in the environment — which is common — `cmd.exe` will not find a batch
  file named relative to the working directory. Browse always inserts an
  absolute path for this reason.
- **Stopping a `.bat` works properly.** `cmd.exe` intercepts Ctrl+C with its
  own `Terminate batch job (Y/N)?` prompt. MTM watches the output stream for
  that exact prompt while stopping a service and answers `Y` automatically,
  so the service exits cleanly instead of sitting through the whole grace
  period and getting hard-killed.

## Editing

Editing is disabled while a service is running — stop it first, so any
change you make applies to a clean start rather than a running process with
stale settings.

## Removing

Removing only takes the service out of MTM's list. **No files on disk are
ever deleted.** You can always add the same service back later with
**＋ Add**.

## Duplicating

**Duplicate** copies every field except:

- **Port** — two services can't share one, so the clone starts with no port
  set. Give it a different one before starting it.
- **Autostart** — a duplicate never inherits autostart, so cloning a service
  never silently doubles what launches at login.

## See also

- [Configuration](Configuration) — the underlying `services.json` shape, if
  you'd rather edit it directly than use the dialog
- [How It Works](How-It-Works) — what Port actually enables under the hood
