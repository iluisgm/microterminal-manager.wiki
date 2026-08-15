# Configuration

MTM's UI writes to a single JSON file:

```
%LOCALAPPDATA%\MicroTerminalManager\services.json
```

You can edit it directly too, via **Manager → Edit services.json** — it's
plain JSON, not a generated format you need to leave alone.

## Why `%LOCALAPPDATA%` and not next to the app

Config and logs deliberately live outside sync folders like OneDrive or
Dropbox. Those services take sync locks on files that are being appended to
continuously, which is exactly what a live log file is. Keeping state under
`%LOCALAPPDATA%` avoids fighting the sync client for the file. See
[Troubleshooting](Troubleshooting#a-quiet-pane-after-a-reboot-is-not-a-failure)
for how this interacts with services that *do* live in a sync folder.

## Service fields

```json
{
  "id": "my-service",
  "name": "My Service",
  "argv": ["C:\\path\\to\\python.exe", "server.py"],
  "cwd": "C:\\path\\to",
  "autostart": false,
  "env": {"KEY": "value"},
  "port": 1234,
  "url": "http://127.0.0.1:1234",
  "stop_grace_ms": 6000,
  "note": ""
}
```

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Stable internal identifier. Auto-generated from the name when you add a service via the UI; must stay unique. |
| `name` | string | Display name in the service list and log pane header. |
| `argv` | list of strings | The command to run, **as argv, not a shell string**. No quoting rules to get wrong — each element is exactly one argument, spaces and all. |
| `cwd` | string | Working directory the process is spawned in. |
| `autostart` | bool | Whether this service starts automatically when MTM itself starts (including at login, if MTM's own autostart is on). Independent per service. |
| `env` | object | A **delta** merged over the real environment — not a replacement. See below. |
| `port` | int or null | Optional, but see [How It Works](How-It-Works#adoption) for what it unlocks. |
| `url` | string or null | Optional convenience link shown in the UI; purely informational. |
| `stop_grace_ms` | int | Milliseconds MTM waits after sending Ctrl+C before escalating to a hard kill. Default `6000`. |
| `note` | string | Free-text note shown in the UI. Purely for your own reference. |

## `env` is a delta, not a replacement

Passing only your custom keys straight to `CreateProcess` would hand the
child an environment with no `PATH`, no `SystemRoot`, no `APPDATA` — which
breaks nearly everything. MTM instead takes a full copy of its own
environment and merges your `env` object over it:

```python
def resolved_env(self) -> dict[str, str]:
    merged = dict(os.environ)
    merged.update(self.env)
    return merged
```

So `env` in `services.json` should only contain the variables you actually
want to *add or override* — everything else is inherited automatically.

## Logs

Logs mirror to:

```
%LOCALAPPDATA%\MicroTerminalManager\logs\<id>.log
```

Each log is capped at 5 MB; MTM deletes and restarts a log file that's grown
past the cap rather than truncating it mid-write.

## See also

- [Adding a Service](Adding-a-Service) — the UI-driven way to populate this file
- [How It Works](How-It-Works) — what `port` enables (adoption, honest stop-verification, the status indicator)
