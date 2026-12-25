# DATA.PI — manual

← [Wiki home](../README.md)

## Purpose

This repository describes a Raspberry Pi host node by subsystem. It holds 139 manifest files: one for the host, 18 for the domains and 120 for the modules. It also holds a small reader crate. It is data. No container runs from it.

## Before you start

- You need APK OS with OsApi to open the Pi Node window.
- You need Rust to run the reader.

## Read the node in APK OS

1. Open APK OS.
2. Open the `Pi Node` window.
3. Read the header. It shows the number of domains and modules.
4. Find the domain panel.
5. Read the module row: module, interface, topic and phase.
6. Point at a row to see the manifest path.

The picture shows the real Pi Node window code. It runs on the manifests of this repository in a test page.

![Pi Node window with the API, AUDIO, BROKER and DATABASE domains](../📸Shots/pi-node-window.png)

The window reads the manifests only. It does not subscribe to the topics. A row is not proof that a Pi publishes data.

## Which modules have a publisher

The plugin `PLUGIN.DESKTOP_MONITOR` publishes seven modules on any Linux host:

| Manifest | Topic below `PI/{host}` |
|---|---|
| `IDENTITY/Device Manifest` | `identity/device_manifest` |
| `HOST` | `host` |
| `HOST/Filesystem Layout` | `host/filesystem_layout` |
| `TIME` | `time` |
| `NETWORK/Interfaces and VLANs` | `network/interfaces_and_vlans` |
| `NETWORK/Bandwidth Monitor` | `network/bandwidth_monitor` |
| `NETWORK/DNS Resolver` | `network/dns_resolver` |

## Check the tree

1. Go to the repository folder.
2. Run the tests:

```bash
(cd SRC && cargo test)
```

3. Print the catalogue:

```bash
(cd SRC && cargo run -q)
```

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| `DATA.PI could not be read` | OsApi does not serve the folder | Check that the OsApi image holds `SRC/` |
| The header says `(snapshot)` | The window could not use OsApi and read a saved copy | Connect to OsApi and open the window again |
| `Not read:` lists a folder | The folder has no JSON with its name, or the JSON is broken | Correct the file |
| A topic stays silent | No program publishes that module | Read `implemented_by` in the manifest |

## Limits

- A `Control` block is a promise of a subscriber. No program subscribes to those topics now.
- `phase: live` on most manifests means that the OS window reads them. It does not mean that data is on the bus.
- The `implements` paths in some manifests name old source folders.
