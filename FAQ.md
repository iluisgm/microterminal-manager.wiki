# FAQ

**Is this a replacement for systemd / pm2 / NSSM?**
No. Those give you restart policies, dependency ordering, and (for NSSM)
real Windows-service registration. MTM has none of that on purpose — it
supervises exactly what you tell it to, the way you'd supervise it by hand
from a terminal, just consolidated into one window. If you need automatic
restart-on-crash or service dependencies, those tools are a better fit.

**Does closing the window stop my services?**
No. Closing the window hides MTM to the tray; every service it started keeps
running. Only **Quit** (from the tray menu or the Manager menu) stops
everything MTM started.

**What happens to services MTM didn't start?**
MTM checks each service's port before starting it. If something's already
listening there, MTM **adopts** it — shows it as running, won't start a
duplicate, and won't stop it either, since it doesn't own something it
didn't start. See [How It Works § Adoption](How-It-Works#adoption).

**Can I run MTM alongside my existing way of starting these services?**
Yes — that's exactly what adoption is for. You can introduce MTM gradually:
run it alongside your current setup, confirm everything shows up correctly
as adopted (or starts cleanly, for services not yet running), and only then
switch your autostart over to MTM if you want to.

**Does removing a service from MTM delete anything?**
No. Removing only takes the entry out of MTM's list. No files on disk are
ever touched, so you can always add the same service back.

**Why does MTM need Git for Windows?**
Only if you register a `.sh` service — those run through Git Bash
(`bash.exe`), since Windows has no native shell script interpreter. If none
of your services are `.sh` scripts, you don't need it.

**Why `pythonw` instead of `python`?**
`pythonw.exe` has no attached console, so launching MTM (or anything it
spawns through it) never pops open a background console window. The `.pyw`
extension reinforces this — Windows treats `.pyw` files as console-less by
association.

**What does "adopted" mean if I never manually started anything?**
It usually means some other autostart path — a scheduled task, another
Startup-folder shortcut, a different launcher — got to the port first. MTM
adopting it rather than double-starting is the point; check
**Manager → Launch MicroTerminal at login** and whatever else might be
starting that service if you want MTM to own it going forward.

**Is my `services.json` safe to hand-edit?**
Yes — `argv` is a real list, not a shell string, so there's no quoting to get
wrong, and unknown/missing fields don't crash the app on load. See
[Configuration](Configuration).

**Something else?**
Open an [issue](https://github.com/iluisgm/microterminal-manager/issues).
