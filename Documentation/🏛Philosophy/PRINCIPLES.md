# Principles — DATA.PI

Ecosystem rules are cited, not copied: [Data handoff](../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/DATA%20HANDOFF%20PHILOSOPHY.md), [Bare Metal](../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Bare%20Metal/goldenrule.md).

← [Wiki home](../README.md)

| Principle | Kept by | Where it breaks |
|---|---|---|
| **Data, not a container.** | no `Docker/`; `SRC/src/lib.rs` is the only code | — |
| **The tree is the taxonomy, shared with ESP32.** Domain, module, one JSON named after its folder. | `SRC/PI.json`, `SRC/<DOMAIN>/…` | — |
| **Every module names its interface and topic.** | each `Identity` block | — |
| **A button needs an owner.** `Control` only where APK.audio owns the service. | `SRC/PI.json` `control_rule` | No program subscribes to any `Control` topic |
| **Described is not implemented.** | `implements: null`; `control_rule` states the count | `phase: live` is set on all manifests, although only seven have a publisher; the other names are the window that reads them |
| **A publisher publishes only what the manifest names.** | `PLUGIN.DESKTOP_MONITOR/SRC/src/pi.rs` `SERVED` | — |
| **One reader for every DATA tree.** | `SRC/Cargo.toml` pins `apkaudio-ocabin` | A rule change needs a new tag and a bump here |
