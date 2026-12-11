# KOS

[简体中文](README.md)

KOS is a homelab operating system project built on Kubernetes. It gives you a browser desktop for managing apps, checking what’s running, and maintaining your cluster.

This repository is the project index, not a distributable: it contains no install commands. For how to obtain each component, its applicable prerequisites, and its current capabilities, consult that component’s published documentation; this page does not restate those details.

## Start by role

- **New users**: start with [`kosadm`](https://github.com/tsic404/kosadm) for installation, bootstrap, upgrades, and status; check its published documentation for the cluster and node requirements. The browser desktop and app host are in [`kos-dashboard`](https://github.com/tsic404/kos-dashboard); control-plane responsibilities and object boundaries are in [`kosd`](https://github.com/tsic404/kosd).
- **Extension authors**: start with the manifest and packaging tools in [`kos-sdk`](https://github.com/tsic404/kos-sdk), then use [`kos-conformance`](https://github.com/tsic404/kos-conformance) to check whether capabilities, Providers, extensions, and apps meet their contracts.
- **Source readers**: pick a repository from the project map below. Platform capabilities live in `kosd` and `kos-node`, the desktop and app host in `kos-dashboard`, and each system app in its own repository.

## Support boundary

- Each component’s README owns its availability, limits, and maintenance instructions. This page only navigates; it does not extend one component’s status to the rest of the system.
- Licensing and support channels are not published yet; this page provides no license terms or support commitment.

## Architecture

- **Kubernetes** schedules and runs workloads, handles service discovery, and binds storage.
- **[`kosd`](https://github.com/tsic404/kosd)** is the KOS control plane. It models workloads, volumes, and network endpoints as objects you can manage, and provides the API, permissions, and extension interfaces.
- **[`kos-dashboard`](https://github.com/tsic404/kos-dashboard)** is the browser desktop. It uses the control-plane API and hosts app windows. System apps, such as the app store and settings, plug into KOS as extensions.

## Project map

The table below lists the repositories in the project and their responsibilities; each repository’s README covers its usage and current progress.

| Project | Type | Responsibility | Implementation |
|---|---|---|---|
| `kosd` | Platform | Control plane, object model, extension management, identity, and audit | [tsic404/kosd](https://github.com/tsic404/kosd) |
| `kos-node` | Platform | Collects and reports device information on each node | [tsic404/kos-node](https://github.com/tsic404/kos-node) |
| `kosadm` | Platform | CLI for installation, bootstrap, upgrades, uninstall, rescue, and status | [tsic404/kosadm](https://github.com/tsic404/kosadm) |
| `kos-sdk` | Platform | SDK, manifests, and packaging tools for extension and app authors | [tsic404/kos-sdk](https://github.com/tsic404/kos-sdk) |
| `kos-conformance` | Platform | Checks whether capabilities, Providers, extensions, and apps meet their contracts | [tsic404/kos-conformance](https://github.com/tsic404/kos-conformance) |
| `kos-dashboard` | Desktop | Browser desktop, windows, dock, launcher, and app host | [tsic404/kos-dashboard](https://github.com/tsic404/kos-dashboard) |
| `kos-appstore` | System app | App catalog and entry points for installing and upgrading apps | [tsic404/kos-appstore](https://github.com/tsic404/kos-appstore) |
| `kos-settings` | System app | Cluster and node settings, members and roles, app visibility, resource usage, and maintenance | [tsic404/kos-settings](https://github.com/tsic404/kos-settings) |
| `kos-taskmanager` | System app | App, Pod, and resource status, with common app actions | [tsic404/kos-taskmanager](https://github.com/tsic404/kos-taskmanager) |
| `kos-storage` | System app | View volumes, usage, and backup status, and start volume migrations | [tsic404/kos-storage](https://github.com/tsic404/kos-storage) |
| `kos-network` | System app | Network endpoints, certificates, port inventory, and DNS probes | [tsic404/kos-network](https://github.com/tsic404/kos-network) |
| `kos-devicemanager` | System app | Node hardware, devices, and usage | [tsic404/kos-devicemanager](https://github.com/tsic404/kos-devicemanager) |
| `kos-filemanager` | System app | Browse, upload, and download files on authorized volumes | [tsic404/kos-filemanager](https://github.com/tsic404/kos-filemanager) |
| `kos-backup` | System app | Set backup policies and start restores or recovery drills | [tsic404/kos-backup](https://github.com/tsic404/kos-backup) |
| `kos-updater` | System app | View versions, component capabilities, and extension compatibility | [tsic404/kos-updater](https://github.com/tsic404/kos-updater) |
| `kos-diagnostics` | System app | See what’s degraded or blocked and export a diagnostic bundle | [tsic404/kos-diagnostics](https://github.com/tsic404/kos-diagnostics) |
| `kos-notification` | System app | Sends event and status notifications to external channels | [tsic404/kos-notification](https://github.com/tsic404/kos-notification) |
| `kos-console` | System app | Open a browser maintenance terminal for a node or Pod container, subject to account permissions | [tsic404/kos-console](https://github.com/tsic404/kos-console) |
