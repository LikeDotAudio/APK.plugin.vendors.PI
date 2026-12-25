# Contracts — DATA.PI

Every entry, one by one: [Manifest tables](COMMAND-TABLES.md).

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

## Extra keys and widgets

`control_rule` also holds `observed_only`, `controllable_because` and `observed_only_because` (`SRC/PI.json`). Widgets: `_Label`, `_ValueBox`, `_SmartToggle`, `_GuiActuator`, and `_SmartMeter` (`level`) in three modules. All 139 manifests are `live`: 132 name `read-pi-node.js` and 7 name `PLUGIN.DESKTOP_MONITOR` in `implemented_by`. "Live" here means that a program reads the manifest. Only the 7 topics of `SERVED` have a publisher.

The text of `SRC/PI.json` `implemented_by` says that nothing publishes the `PI/{host}` topics. That text is out of date for the seven served topics.

## Audit coverage

Read for this audit (comment-only and blank lines and test modules skipped): `README.md`, `SRC/Cargo.toml`, `SRC/src/{lib,main}.rs`, `SRC/PI.json` (in part). A script read all 139 manifests for keys, widget types, headers, phases and topics.

Not read line by line: the other 138 manifest JSON files (bulk data), `SRC/build.rs`, `SRC/.gitignore`, `SRC/Cargo.lock`, test modules.
