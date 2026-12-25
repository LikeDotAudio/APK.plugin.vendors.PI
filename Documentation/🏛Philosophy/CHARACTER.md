# Character — DATA.PI

← [Wiki home](../README.md)

The Pi is written about as a person with many jobs, and the manifests are frank about which jobs are only on paper.

## What it cares about

**Who owns the state decides who gets a button.** `control_rule` in `SRC/PI.json`:

> "A module gets a Control block when APK.audio owns the lifecycle of the service behind it, and gets none when the host OS or the physical world owns that state and APK.audio only observes."

**It confesses the gap.** The same key:

> "16 of 120 name a real source file and 104 are null. Read the two together — a Control block above a null `implements` is declared and not wired, and that is a specification at L1, not a button that lost its handler."

## Its voice

Warm and concrete:

> "🏠 The Pi's day job: be a small, boring, always-on Linux server that th…" (`SRC/HOST/HOST.json`)

> "🧵 Long-run temperature probe chains through the rack and machine room." (`SRC/GPIO/One Wire Sensors/…`)

> "💾 Nightly dumps, offsite copy, and a restore procedure that has actual…" (`SRC/DATABASE/Backup and Restore/…`)

## Odd choices, and their scars

- **`live` here means "read by a window".** The reader defines `Live` as published today (`reader.rs`), and these manifests were marked `live` with the OS Pi Node window as the consumer (commit `72eb094`). Seven now have a real publisher too.
- **A module folder can hold spaces**, such as `ORCHESTRATOR LINK` and `ARP and Ping Sweep`; the topic uses the underscore form.
- **The ARP sweep script went away.** The reader refuses a stray file in a module folder, and the README records that discovery is PLUGIN.PING's job; "git history keeps it".
- **The placeholder is `{host}`**, not the `{node}` of the other trees: the node here is the machine that runs the services.
