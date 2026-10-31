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
| POD.THIN/OS (Pi Node window) | `OS/Pi Node/pi-node/read-pi-node.js` walks `SRC/` over OsApi `/api/os/fs` + `/api/os/file` (WEB.OsApi bakes `SRC/` at its checkout path) | Customer/Supplier: the window draws every manifest as declared |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 3 | Own workspace, in no image; reader + contracts by `rev` / SDK tag (local patch git-excluded). |
| Boundary Integrity | 3 | Every manifest says what it is (`phase: live` + `implemented_by`, the OS Pi Node window), every topic checked against the contract's `PI` bareMetal grammar. |
| Duplication Control | 3 | Shared `apkaudio-ocabin` reader; the ARP sweep copy of PLUGIN.PING is retired. |
| Testing & Contracts | 2 | `cargo test` + root `check.sh data-readers`; the OS Pi Node window's `read-pi-node.test.js` walks the real tree. |
| Change management | 3 | `schema_version: 1`; no hand-kept count (layout check); standalone build verified against sdk-v0.5 (needs DATA.ESP32 pushed). |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Good — "write the reader first".** `apkaudio-ocabin` compiles every `*.json` in and refuses a manifest off-shape, off-root, outside the contract grammar, unversioned, without a `phase`, or colliding; and a folder without exactly one JSON named after it, or holding a stray file.
2. **Done — runtime consumer (DA-04).** The OS Pi Node window (`POD.THIN/OS/Pi Node/`) walks the whole tree and draws every domain and module; every manifest is `"phase": "live"` with `implemented_by` naming it. What remains: no agent publishes the declared `BareMetal/PI/{host}` topics (there is no Bare Metal Pi agent in the tree).
3. **Needs owner: push DATA.ESP32** so the pinned `apkaudio-ocabin` `rev` resolves from GitHub for a clone of this repo alone.
