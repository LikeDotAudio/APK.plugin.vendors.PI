# Contracts — DATA.PI

← [Wiki home](../README.md)

## Manifest file format

The rules are those of `apkaudio-ocabin` (APK.plugin.modules.ESP32 `SRC/ocabin/src/reader.rs`): one `OcaBin` per file named after the file, `schema_version: 1`, `phase` `planned`/`live` (live needs `implemented_by`), `Identity` topic under `APK.audio/System/BareMetal/PI/{host}`, one manifest per folder named after the folder, no stray files, no shared topic.

Additional keys:

| Key | Where | Meaning |
|---|---|---|
| `control_rule` | `SRC/PI.json` | which domains are `controllable` (API, AUDIO, BROKER, FLEET, GATEWAY, VIDEO, WEB) and which are `observed_only` (11 others) |
| `implements` | modules | a source file, or `null` |
| `blocks.Control` | controllable modules | widgets on `…/enable` and `…/command` |
| `blocks.Telemetry` | all | `OcaTable`: `node`, `key`, `value`, `unit`, `quality`, `last_seen` |

## MQTT

Root `APK.audio/System/BareMetal/PI/{host}` (`SRC/src/lib.rs`). Telemetry is the contract's `BareMetalTelemetry` row table, a bare JSON array, retained.

Publisher: `PODS/POD.THICK/PLUGINS/PLUGIN.DESKTOP_MONITOR` (`SRC/src/pi.rs`, constant `SERVED`) for `identity/device_manifest`, `host`, `host/filesystem_layout`, `time`, `network/interfaces_and_vlans`, `network/bandwidth_monitor`, `network/dns_resolver`. It leaves `quality` out. It publishes a topic only when the manifest is present and names it in `implemented_by`.

No subscriber exists for the `Control` topics.

## Consumer

`PODS/POD.THIN/OS/Pi Node/pi-node/read-pi-node.js`: walks `PODS/POD.THICK/DATA/DATA.PI/SRC` over `GET /api/os/fs?root=repo&path=…` and `GET /api/os/file?root=repo&path=…`; falls back to `./system/pi.node.json` as a snapshot. Window declaration `OS/Pi Node/display.json` (topic `APK.audio/Gui/Display/Pi_Node`).

## Rust library `apkaudio-data-pi` 2.0.0

`TARGET` = `"PI"`, `NODE_PLACEHOLDER` = `"{host}"`, `TREE`, `topic_root()`, `read()` (`SRC/src/lib.rs`). `cargo run` prints `path  phase  topic  interface` (`SRC/src/main.rs`).

## Dependencies

`apkaudio-contracts` tag `sdk-v2.5`, `apkaudio-ocabin` tag `esp32-v2.5.0` (`SRC/Cargo.toml`).
