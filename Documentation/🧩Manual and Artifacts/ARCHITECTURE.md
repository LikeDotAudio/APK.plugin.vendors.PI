# Architecture — DATA.PI

← [Wiki home](../README.md)

The Raspberry Pi host node description, AES70-shaped, and the crate `apkaudio-data-pi` (`build.rs`, `src/`) that reads and checks them.

```
SRC/PI.json                            the host (one OcaBin)
SRC/<DOMAIN>/<DOMAIN>.json             18 domains: API AUDIO BROKER DATABASE DIAGNOSTICS DISCOVERY FLEET
                                       GATEWAY GPIO HOST IDENTITY NETWORK "ORCHESTRATOR LINK" SECURITY
                                       STORAGE TIME VIDEO WEB
SRC/<DOMAIN>/<Module>/<Module>.json    120 modules, e.g. SECURITY/Fail2ban, SECURITY/TLS Certificates
```

Each file is one `OcaBin` of `OcaBlock`s (Identity with `interface` and `topic`, then Control/Telemetry widgets carrying their AES70 class) — the shape documented in `DATA.ESP32`.

Check: `python3 -c 'import json,glob; [json.load(open(f)) for f in glob.glob("SRC/**/*.json", recursive=True)]'`.

## The reader (since the 2026-10-30 audit)

`build.rs` is one call, `apkaudio_ocabin::build::compile_manifests()`; `src/lib.rs` names only the tree
(`TREE`: target `PI`, placeholder `{host}`) and calls the shared reader `apkaudio-ocabin`, which lives in
DATA.ESP32 (`SRC/ocabin`) — see DATA.ESP32's ARCHITECTURE.md "The shared reader". This crate takes it by
`git = "https://github.com/LikeDotAudio/APK.plugin.modules.ESP32", tag = "esp32-v2.5.0"` (DATA.ESP32's release
tag); the contracts come from APK.plugin.SDK `tag = "sdk-v2.5"`, the tag that ocabin builds on. In the monorepo a
locally generated, git-excluded `SRC/.cargo/config.toml` patches both to the local checkout, so `cargo test`
here builds the reader and contracts being edited. The root is built from the contract
(`topics::baremetal("PI", [])` + `/{host}`) and every topic is checked with `topics::parse`. Each manifest
carries `schema_version: 1` and `phase` (`live` here, `implemented_by` the OS Pi Node window
`POD.THIN/OS/Pi Node/pi-node/read-pi-node.js`, which walks the whole tree over OsApi; `PLUGIN.DESKTOP_MONITOR` publishes seven
of the `BareMetal/PI/{host}` topics). The layout check
(one JSON per folder, named after it; no stray files) replaced the hand-kept count.
