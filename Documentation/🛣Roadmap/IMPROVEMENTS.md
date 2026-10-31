# 🛣 Improvements — DATA.PI (from the 2026-10-30 architecture audit)

What this repo should change to meet the standard, most valuable first. Source: [🔍Audits/ARCHITECTURE-AUDIT.md](../%F0%9F%94%8DAudits/ARCHITECTURE-AUDIT.md).
← [Roadmap](INDEX.md)

| # | Improvement | Category | Effort (S/M/L) | Evidence |
|---|---|---|---|---|
| 1 | A Pi agent that publishes the declared `APK.audio/System/BareMetal/PI/{host}/…` topics, so the Pi Node window can bind live values, not only the declared surface — needs owner (no Pi agent exists). | Boundary Integrity | L | every manifest's `Identity.topic` |
| 2 | Push DATA.ESP32 so the pinned `rev` resolves standalone — needs owner. | Change management | S | `SRC/Cargo.toml` |

Everything else from the audit is delivered — see [🌍Publishing/DELIVERY.md](../%F0%9F%8C%8DPublishing/DELIVERY.md).
