# How It Works

## Adoption

Before starting anything, MTM checks whether the service's port is already
listening (reading the kernel TCP table — see
[below](#port-state-must-come-from-the-kernel-tcp-table)). If it is, MTM
**adopts** that process instead of starting a new one:

- It's shown as running, using the PID that owns the port.
- MTM refuses to start a second copy.
- MTM will not stop it — since MTM didn't start it, it doesn't own its
  lifetime. **Stop** on an adopted service just explains that and does
  nothing.

This is what makes it safe to run MTM alongside services that some other
mechanism already started — another terminal, a scheduled task, a different
supervisor — without producing a duplicate. It also means MTM can be
introduced into an existing setup gradually: run it alongside your existing
launch methods, confirm it adopts everything correctly, and only then switch
your autostart over to MTM.

## Stop

Stopping a service is a **timer-driven state machine**, never a blocking
sleep — a blocking stop would freeze the whole window for the entire grace
period.

1. MTM sends a real Ctrl+C (`sendintr()` via the pty).
2. It waits up to `stop_grace_ms` (default 6 seconds, configurable per
   service — see [Configuration](Configuration)) for the process to exit on
   its own.
3. If it hasn't exited by the deadline, MTM terminates the whole process tree
   via a Windows job object (falling back to `taskkill /T` if the job object
   couldn't be assigned).

Critically, a service is only reported **stopped** once its port is actually
free — not just when the process handle says the process is gone. A wrapper
process (like `cmd.exe` running a `.bat`) can exit while its child keeps the
socket bound; PID liveness alone would call that a successful stop when the
real service is still up.

## Isolation

Every stop is scoped to a **specific PID and its job object**. MTM never
kills by image name. That means unrelated `python.exe` or `node.exe`
processes, and any other terminals you happen to have open, are never
touched — even though MTM's own services are frequently Python or Node
processes themselves.

## Implementation notes

These were verified empirically against pywinpty 3.0.5 / Python 3.14 before
the app was written — each one was measured, not assumed.

### The WinPTY backend is required

On the ConPTY backend, a written `\x03` (Ctrl+C) is silently swallowed and
the child process never sees SIGINT — every stop would have to escalate
straight to a hard kill. On the WinPTY backend, the child gets a genuine
`KeyboardInterrupt`. This is why MTM pins `backend=winpty.Backend.WinPTY`
explicitly rather than taking pywinpty's default.

### Port state must come from the kernel TCP table

Two more obvious approaches are both wrong:

- A `connect()` probe misreads a listener with a small backlog as free.
- A `bind("127.0.0.1")` probe misreads a service listening on `0.0.0.0` as
  free — Windows allows both bindings to coexist on the same port. A service
  that binds the wildcard address silently defeats adoption under this
  check.

MTM instead reads `GetExtendedTcpTable` directly (via `ctypes`, in
`mtm/winproc.py`) to get the real `{port: owning pid}` map for both IPv4 and
IPv6.

### PID and liveness

`PtyProcess.pid` is the real child PID (not an agent-process wrapper), and
`isalive()` agrees with `GetExitCodeProcess`. Both are safe to build status
logic on.

### Reading is blocking, so it lives on its own thread

`read()` on the pty blocks with no timeout, so each service's reader runs on
its own daemon thread and signals output back to the Qt GUI thread via a
queued signal.

### All of this works with no parent console

Everything above works under `pythonw.exe` with no parent console attached,
which is exactly the environment MTM's own autostart runs in.

### Ctrl+C survives shell-wrapped services

A service launched as `bash.exe` → a shell script → `python` puts the real
target process **two levels below** the pty child, because MSYS `exec` does
not replace the process image on Windows the way it would on Linux. Tested on
a spare port: the Ctrl+C interrupt still reaches the real process through
that chain, and it exits cleanly without needing the tree-kill fallback. The
job object stays in place as the backstop regardless.

### The single-instance handoff

The first version of the single-instance handoff was racy: the second launch
would connect to the running instance's pipe and exit, but the running
instance never actually raised its window. The current sequence is verified
working end to end:

1. The server keeps a reference to the accepted socket (a garbage-collected
   socket silently drops the request).
2. It shows the window **synchronously** on `newConnection`.
3. The client waits for the server to disconnect before exiting, rather than
   exiting immediately after writing its request.

Which of the three was the actual fix for the original race was never
bisected — all three are load-bearing now. See
[Installation](Installation#single-instance-behavior) for the debug flag if
this ever regresses.

## See also

- [Configuration](Configuration) — the `port` and `stop_grace_ms` fields that drive this behavior
- [Troubleshooting](Troubleshooting) — symptoms that look like a bug but aren't
- [Architecture](Architecture) — where each of these lives in the code
