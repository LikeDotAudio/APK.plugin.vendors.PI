# Delivery — DATA.PI

← [Wiki home](../README.md)

Not built, not baked into any image, not served; reference data read from a checkout. Its reader is the crate in `SRC/` (own workspace): `cd SRC && cargo test` reads and checks every manifest and the layout. Smoke: `python3 .apk.scripts/smoke.py PODS/POD.THICK/DATA/DATA.PI` (root; repo pushed) — [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md).

**Not automated:** no CI runs the reader, no service consumes the files, no live URL.

## Delivered 2026-10-31: portable file names (no `:` `|` or case twins)

- The monorepo now checks out on Windows and macOS: no tracked name holds `<>:"|?*`, a trailing dot or space, a device name or a case-only twin. Colon folders became dot folders (the POD.x convention).
- References to the renamed folders updated (`Baremetal.Manager`, `DOCS.verifier.LINKS`). Docs/comments only, no behaviour change.

## Delivered from the 2026-10-30 audit

- **One shared reader** — `build.rs` + `src/lib.rs` call `apkaudio-ocabin` (DATA.ESP32 `SRC/ocabin`, by `rev`); this crate names only `TREE` (`PI`, `{host}`), and now also validates every topic through the contract (`topics::parse`, root from `topics::baremetal("PI", [])`) — all 139 pass. Verified: `cd SRC && cargo test --locked` (2 pass; local patch → local ocabin + contracts 0.2.0) and the root lane `.apk.scripts/check.sh data-readers`; a standalone copy with no patch builds against `sdk-v0.5` and passes.
- **Orphan ARP sweep retired** — `SRC/DISCOVERY/ARP and Ping Sweep/arp_and_ping_sweep.py` deleted (git history keeps it; PLUGIN.PING owns ARP/echo discovery). The manifest stays, `phase: planned`; the layout check now refuses any stray non-JSON file in a folder.
- **Implementation status per manifest** — every manifest carries `"phase": "planned"` (`live` must name `implemented_by`); test `declared_not_served` fails the day one goes live without a publisher.
- **schema_version and no hand-kept count** — `schema_version: 1` in every manifest (reader refuses others); `EXPECTED_FILES = 139` replaced by the layout check; README no longer pins a count; crate 0.2.0.
- **CI as one local command** — `cd SRC && cargo test --locked`, run by the root lane `.apk.scripts/check.sh data-readers`.
- **DA-04 README part** — "Used by" now says "No runtime consumer — declaration-only"; the consumer itself waits on a handoff.
- **Runtime consumer (DA-04)** — the OS Pi Node window (`PODS/POD.THIN/OS/Pi Node/pi-node/read-pi-node.js`, display `Pi Node`, kind `pinode`) walks the whole tree over OsApi and draws every domain and module; all 139 manifests flipped to `"phase": "live"` with `implemented_by` naming it; `the_os_pi_node_window_is_named_as_the_consumer` replaces `declared_not_served`, and the OS's `read-pi-node.test.js` reads all 139 off the checkout. WEB.OsApi bakes `SRC/` at its checkout path for the image.
- **CC-02** — the marker is `phase`, not `status`; `check_state_words.py` 0 findings.
- **Standalone build from GitHub** — Verified 2026-10-30: `git archive HEAD` of DATA.NTP, DATA.PI and DATA.NETWORK, extracted alone, `cargo test` resolves `apkaudio-ocabin` (DATA.ESP32 35cc7e5) and the contracts (sdk-v0.6) from GitHub and passes (2 / 2 / 3).
- **DA-04 runtime consumer** — verified: `POD.THIN/OS/Pi Node/pi-node/read-pi-node.js` walks `SRC/` over OsApi and draws every module (peer 72eb094); `node --test OS/Pi Node/pi-node/read-pi-node.test.js` passes.
- **Reader pinned by release tag** — `apkaudio-ocabin` now comes from DATA.ESP32 `tag = "esp32-v0.2.0"` (was `rev = "35cc7e5…"`). Verified: `git archive HEAD` with the new Cargo.toml, extracted alone, no lockfile: `cargo test` resolves `apkaudio-ocabin` at `esp32-v0.2.0#06e33527` from GitHub and passes; the monorepo build passes too.
- **A Pi agent publishes PI/{host} (first cut)** — PLUGIN.DESKTOP_MONITOR (P01, `src/pi.rs`) publishes RETAINED BareMetalTelemetry tables for IDENTITY, HOST, TIME and NETWORK; the 7 manifests it serves now name it in `implemented_by` (`HOST/HOST.json`, `HOST/Filesystem Layout`, `IDENTITY/Device Manifest`, `NETWORK/Bandwidth Monitor`, `NETWORK/DNS Resolver`, `NETWORK/Interfaces and VLANs`, `TIME/TIME.json`; exact strings from P01's handoff). Verified: `cd SRC && cargo test --locked` (2 pass). The other 14 domains are deliberately later scope, built on a real Pi node (IMPROVEMENTS.md).
- **Reader at `esp32-v0.3.2`, one contracts copy** (ffef488, 9a2291e, 73efadd) — `apkaudio-ocabin` by tag `esp32-v0.3.2` (accepts the ESP32 heartbeat family), which builds on `sdk-v0.7`, the tag `apkaudio-contracts` pins here, so the lock holds one contracts copy. Verified 2026-10-31: `git archive HEAD`, extracted alone, `cd SRC && cargo test --locked` 2 passed; `.apk.scripts/check.sh data-readers` PASS. In a checkout with the local `.cargo/config.toml` patch, `cargo test --locked` refuses (the committed lock holds the git sources); run it without `--locked` there, or use the lane.
- **SDK `sdk-v0.9`** (PLAN-3432.01) — `SRC/Cargo.toml` takes the SDK at `tag = "sdk-v0.9"`; `apkaudio-ocabin` at `esp32-v0.4.0` (each released on `sdk-v0.9`); `SRC/Cargo.lock` re-resolved minimally against GitHub. Verified 2026-10-31: the tree alone (`git archive`, no `.cargo` patch) against GitHub, `cargo test --workspace --locked` in `SRC` — 2 pass; one `apkaudio-contracts` in the lock.

## Delivered 2026-11-11 – 2026-11-12

From this repository's own commits (the commit message is the record):

- pin sdk-v2.4 and the providers re-released on it (ROAD-3731: contracts 2.4.0 published) (`b8bab9c`)

## Releases
- **Released `2.0.0`, tag `v2.0.0`** (2026-11-01, ROAD-3452, the owner's V2) — on `sdk-v2.0` (contracts 2.0.0); every manifest says 2.0.0; GitHub release `v2.0.0`.
