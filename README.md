# DATA.PI

**Wiki:** [Documentation/README.md](Documentation/README.md) — principles, architecture, delivery.

The Raspberry Pi node description — what a Pi host node carries, by subsystem, written as AES70-shaped frames.

| | |
|---|---|
| **Recipe** | none — data, not a container: other stacks read it or copy it in |
| **Source** | `SRC/` (this repository — https://github.com/LikeDotAudio/APK.plugin.vendors.PI.git) — no crate |
| **Manifests** | `SRC/PI.json` (the host) · one `<DOMAIN>/<DOMAIN>.json` per domain · one `<DOMAIN>/<Module>/<Module>.json` per module — 18 domains (API, AUDIO, BROKER, DATABASE, DIAGNOSTICS, DISCOVERY, FLEET, GATEWAY, GPIO, HOST, IDENTITY, NETWORK, ORCHESTRATOR LINK, SECURITY, STORAGE, TIME, VIDEO, WEB), 120 modules, 139 files |
| **Used by** | reference data; nothing builds it and no code in the tree opens it by path |

Was `Vendors/PI/` in the retired VENDORS repository.

## Check

```bash
python3 -c 'import json,glob; [json.load(open(f)) for f in glob.glob("SRC/**/*.json", recursive=True)]'   # every manifest parses, 2026-10-30
```

## Philosophy

- **Data, not a container.** No `Docker/`, no crate, nothing runs.
- **One folder per thing.** Domain folder → module folder → one JSON named after its folder, the same `OcaBin` / `OcaBlock` shape as `DATA.ESP32`, so a Pi and an ESP32 read the same way (`SRC/AUDIO/AES67 Receiver/…`).
- **Every module names its interface and topic** in its `Identity` block, as in `DATA.ESP32`.

Plans for this repo live in the house roadmap, `Documentation/🛣Roadmap/roadmap.htm` in APK.audio.

---

*© 2026 — Written & Maintained by Anthony P. Kuzub. MIT Licence.*

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
