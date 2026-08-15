# MicroTerminal Manager

One window and one tray icon for the local services that would otherwise need
one terminal each. Start and stop them individually, read their live output,
and choose per service whether it comes up with Windows.

MicroTerminal Manager (MTM) is not a process supervisor in the systemd/pm2
sense — no restart policies, no dependency graphs. It supervises what you
tell it to, the way you'd supervise it by hand, just without a row of
terminal windows to do it in.

## Start here

- **[Installation](Installation)** — requirements and getting the app running
- **[Adding a Service](Adding-a-Service)** — registering your first service, the `.bat`/`.py`/`.sh`/`.exe` rules
- **[Configuration](Configuration)** — the `services.json` schema, every field explained
- **[How It Works](How-It-Works)** — adoption, honest stop/start, process isolation, and the implementation details that were verified empirically rather than assumed
- **[Architecture](Architecture)** — how the code is organized, module by module
- **[Troubleshooting](Troubleshooting)** — quiet log panes after reboot, known cosmetic gaps, and what a given exit code actually means
- **[FAQ](FAQ)** — questions that don't fit anywhere else

## The elevator pitch

If you run more than one or two local services — a dev server, a background
worker, a bot that long-polls an API, anything you'd normally launch from a
terminal window and forget about — you end up with a row of console windows
you can't tell apart, can't reliably Ctrl+C, and can't audit six months later
when you don't remember why one of them exists.

MTM replaces that row with one window: a list of services, a live ANSI log
pane per service, and start/stop that verifies against the actual TCP port
instead of trusting a process handle. Closing the window hides it to the
tray — the services keep running until you actually quit.

See the [project README](https://github.com/iluisgm/microterminal-manager#readme)
for the quick-start version of all of this.
