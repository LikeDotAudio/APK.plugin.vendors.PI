# Principles — DATA.PI

Ecosystem rules are cited, not copied: [Data handoff](../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/DATA%20HANDOFF%20PHILOSOPHY.md), [Bare Metal](../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Bare%20Metal/goldenrule.md).

← [Wiki home](../README.md)

| Principle | Kept by | Where it breaks |
|---|---|---|
| **Data, not a container.** No `Docker/`; the reader crate is the only code. | the tree, `SRC/src/lib.rs` | — |
| **The tree is the taxonomy, shared with ESP32.** Domain → module → one JSON named after its folder, the same `OcaBin`/`OcaBlock` shape as `DATA.ESP32`, so a Pi and an ESP32 read the same way. | `SRC/PI.json`, `SRC/<DOMAIN>/<DOMAIN>.json`, `SRC/<DOMAIN>/<Module>/<Module>.json` | — |
| **Every module names its interface and topic** in its `Identity` block. | each module file | — |
| **Described is not implemented.** | — | Only the reader crate reads them; no running service consumes them (`POD.THIN/OS/system/pipeline.json` only places the folder, at `PODS/POD.THICK/DATA/DATA.PI/SRC`) |
