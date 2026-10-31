# 🔍 Architecture audit — DATA.PI (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
The Raspberry Pi host-node description: 139 AES70-shaped `OcaBin` JSON manifests (18 domains, 120 modules) plus a reader/checker crate `apkaudio-data-pi` (`build.rs`, `src/lib.rs`, `src/main.rs`, ~175 lines) and one stray Python script. Sampled: the crate, the Python file, `AUDIO/AES67 Receiver/AES67 Receiver.json` and the file inventory.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| DATA.ESP32 / DATA.NTP / DATA.NETWORK | same `OcaBin` shape; same reader crate copied | Duplicate shared kernel |
| Bus namespace `APK.audio/System/BareMetal/PI/{host}/…` | declared in every manifest's `Identity.fields.topic.lbl` — but nothing publishes or subscribes to it | Published Language (unimplemented) |
| NODE.BareMetal `DOCS:verifier:LINKS` | mentions the namespace (docs checking) | — |
| Consumers ("other stacks read it or copy it in", README) | none found in the tree | — |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 3 | Own workspace, in no image; reader + contracts by `rev` / SDK tag (local patch git-excluded). |
| Boundary Integrity | 3 | Every manifest says what it is (`phase: planned`), every topic checked against the contract's `PI` bareMetal grammar. |
| Duplication Control | 3 | Shared `apkaudio-ocabin` reader; the ARP sweep copy of PLUGIN.PING is retired. |
| Testing & Contracts | 2 | `cargo test` + root `check.sh data-readers`; no consumer yet. |
| Change management | 3 | `schema_version: 1`; no hand-kept count (layout check); standalone build verified against sdk-v0.5 (needs DATA.ESP32 pushed). |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Good — "write the reader first".** `apkaudio-ocabin` compiles every `*.json` in and refuses a manifest off-shape, off-root, outside the contract grammar, unversioned, without a `phase`, or colliding; and a folder without exactly one JSON named after it, or holding a stray file.
2. **Waiting on a consumer (DA-04).** Nothing loads these manifests at run time; every one says `"phase": "planned"` and the README says declaration-only. A handoff asks for a consumer or for DA-04 to accept a declared, reader-checked description.
3. **Needs owner: push DATA.ESP32** so the pinned `apkaudio-ocabin` `rev` resolves from GitHub for a clone of this repo alone.
