# Design ideas and directions — DATA.PI

← [Wiki home](../README.md)

Ideas that the code, its comments and its history show. Roadmap items live only in the root `Documentation/🛣Roadmap/roadmap.htm`.

- **Specification at L1.** The tree declares 120 modules with control surfaces before services exist. `control_rule` gives the reader of a panel the way to tell a wired button from a declared one.
- **Publish what holds on any Linux host first.** `pi.rs` fills only IDENTITY, HOST, TIME and NETWORK, the four domains that are true on this workstation as on a Pi (`f1247ef`).
- **A window that does not subscribe.** The Pi Node window shows the declared topics and says why it does not bind to them: "a panel bound to a topic nobody writes would be blank with no way to tell that from a dead node" (`mount-pi-node.js`).
- **A Pi reads like an ESP32.** Same shape, so one walker and one reader serve both.
- **The host as parent of the fleet.** The FLEET domain describes provisioning, OTA serving, naming and recovery flashing for every ESP32 in the building.
