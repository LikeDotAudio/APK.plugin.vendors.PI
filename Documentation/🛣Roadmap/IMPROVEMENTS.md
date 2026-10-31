# 🛣 Improvements — DATA.PI (from the 2026-10-30 architecture audit)

What this repo should change to meet the standard, most valuable first. Source: [🔍Audits/ARCHITECTURE-AUDIT.md](../%F0%9F%94%8DAudits/ARCHITECTURE-AUDIT.md).
← [Roadmap](INDEX.md)

| # | Improvement | Category | Effort (S/M/L) | Evidence |
|---|---|---|---|---|
| 1 | A Pi agent that publishes the declared `APK.audio/System/BareMetal/PI/{host}/…` topics — needs owner. Not small: 139 manifests, 117 widget topics across 18 domains, many needing real Pi hardware (GPIO, NeoPixels, 1-Wire, fan, AES67), and an agent is a container, which this data repo deliberately is not. Scope: a new plugin (PLUGINS/, apk-plugin-runner) or an extension of PLUGIN.DESKTOP_MONITOR / PLUGIN.MACHINE, which already publish host probes under `BareMetal/MonitorProbes/LinuxDesktop/<host>`. First cut = IDENTITY + HOST + TIME + NETWORK on any Linux host: take `apkaudio-ocabin` by `tag = "esp32-v0.2.0"` plus this crate's `TREE`, publish only topics `TREE.bind` accepts, and flip just those modules' `implemented_by` to the agent. | Boundary Integrity | L | every manifest's `Identity.topic` |

Everything else from the audit is delivered — see [🌍Publishing/DELIVERY.md](../%F0%9F%8C%8DPublishing/DELIVERY.md).
