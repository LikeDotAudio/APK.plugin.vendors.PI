# Architecture — DATA.PI

← [Wiki home](../README.md)

The Raspberry Pi host node description, AES70-shaped, 139 JSON files, and the crate `apkaudio-data-pi` (`build.rs`, `src/`) that reads and checks them.

```
SRC/PI.json                            the host (one OcaBin)
SRC/<DOMAIN>/<DOMAIN>.json             18 domains: API AUDIO BROKER DATABASE DIAGNOSTICS DISCOVERY FLEET
                                       GATEWAY GPIO HOST IDENTITY NETWORK "ORCHESTRATOR LINK" SECURITY
                                       STORAGE TIME VIDEO WEB
SRC/<DOMAIN>/<Module>/<Module>.json    120 modules, e.g. SECURITY/Fail2ban, SECURITY/TLS Certificates
```

Each file is one `OcaBin` of `OcaBlock`s (Identity with `interface` and `topic`, then Control/Telemetry widgets carrying their AES70 class) — the shape documented in `DATA.ESP32`.

Check: `python3 -c 'import json,glob; [json.load(open(f)) for f in glob.glob("SRC/**/*.json", recursive=True)]'`.
