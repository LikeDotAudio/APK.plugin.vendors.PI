# Principles — DATA.PI

Ecosystem rules are cited, not copied: [Data handoff](../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/DATA%20HANDOFF%20PHILOSOPHY.md), [Bare Metal](../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Bare%20Metal/goldenrule.md).

← [Wiki home](../README.md)

| Principle | Kept by | Where it breaks |
|---|---|---|
| **Data, not a container.** No `Docker/`, no crate, nothing runs. | the tree | — |
| **The tree is the taxonomy, shared with ESP32.** Domain → module → one JSON named after its folder, the same `OcaBin`/`OcaBlock` shape as `DATA.ESP32`, so a Pi and an ESP32 read the same way. | `SRC/PI.json`, `SRC/<DOMAIN>/<DOMAIN>.json`, `SRC/<DOMAIN>/<Module>/<Module>.json` | — |
| **Every module names its interface and topic** in its `Identity` block. | each module file | — |
| **Described is not implemented.** | — | No code opens these files by path; `POD.THIN/OS/system/pipeline.json` line 368 still lists the retired path `APK:PODS/POD:APK/APK:data:PI/SRC` |
