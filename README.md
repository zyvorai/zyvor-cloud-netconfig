<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/cloud-netconfig-banner-dark.png">
  <img src="docs/social/cloud-netconfig-banner-light.png" width="840" alt="cloud-netconfig: cloud metadata in, routes out, for Azure, AWS and GCP instances on Linux.">
</picture>

[![CI](https://github.com/zyvorai/zyvor-cloud-netconfig/actions/workflows/ci.yml/badge.svg)](https://github.com/zyvorai/zyvor-cloud-netconfig/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/zyvorai/zyvor-cloud-netconfig?label=release&color=0071e3)](https://github.com/zyvorai/zyvor-cloud-netconfig/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE.txt)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Configure and operate](docs/operate.md) &nbsp;·&nbsp; [User guides](docs/user/README.md) &nbsp;·&nbsp; [Enterprise](docs/enterprise.md)

</div>

Automatic network configuration for Linux cloud instances from provider metadata: secondary IPs, routing tables and policy-based routing on multi-interface VMs. It runs unprivileged with `CAP_NET_ADMIN`.

![Metadata in, addresses and routes out](docs/ux/readme-how-it-works.jpg)

## Quickstart

Requirements: a Linux cloud VM on Azure, AWS or GCP, a Rust toolchain, and systemd.

```bash
git clone https://github.com/zyvorai/zyvor-cloud-netconfig.git
cd zyvor-cloud-netconfig
make build
sudo make install
sudo useradd -M -s /usr/bin/nologin cloud-network 2>/dev/null || true
sudo systemctl enable --now cloud-netconfigd
```

Then check what it found:

```bash
cnctl status system
cnctl status network
```

Packaging for Debian/Ubuntu, Fedora/RHEL/CentOS and Arch Linux, per-cloud example configs and shell completions live under [`distribution/`](distribution/README.md).

## What you get

| Feature | What it does |
|---|---|
| **Secondary IPs** | Reads instance metadata and adds the addresses to the right interface. |
| **Policy routing per NIC** | A routing table per interface (from `table_base`) with its own default gateway, plus source-based rules. |
| **Periodic refresh** | Metadata is re-read on start and every `refresh_interval` (300s in the default config), with addresses and rules reconciled. |
| **Cloud detection** | Metadata clients for Azure, AWS EC2 and GCP (including IP aliases); detection also recognises Alibaba, Oracle and DigitalOcean. |
| **Least privilege** | Drops to the `cloud-network` user and keeps only `CAP_NET_ADMIN`, under a hardened systemd unit. |
| **Status** | `cnctl status`, and a local HTTP API on `127.0.0.1:5209` (`/health`, `/api/status`). |

## Maturity

Reconfiguration is driven by the periodic metadata refresh; subscribing to netlink link and address events is not implemented yet (`src/provider/watch.rs` is a placeholder).

## Documentation

| Topic | Pages |
|---|---|
| Use | [Configure and operate](docs/operate.md) · [User guides](docs/user/README.md) |
| Reference | [Annotated config](distribution/etc/cloud-network/config.yaml) · [Packaging](distribution/README.md) |
| Project | [Security](SECURITY.md) · [Issues](https://github.com/zyvorai/zyvor-cloud-netconfig/issues) · [Enterprise](docs/enterprise.md) |

## License

Source-available under the [Zyvor Production Licence v2.0](LICENSE.txt) (SPDX `LicenseRef-Zyvor-Production-2.0`). Copyright © 2026 Zyvor AI Labs Private Limited.

**Free, with no order** ([Cloud Netconfig Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. Other use needs a paid Order.

**Zyvor Enterprise** adds what production teams ask for: supported releases, deployment and upgrade guidance, priority incident triage, a named technical contact and 24x7 critical intake. Plans and terms: [docs/SUBSCRIPTION-MODEL.md](docs/SUBSCRIPTION-MODEL.md) · [Pricing](https://zyvor.dev/pricing?utm_source=github&utm_medium=cloud-netconfig&utm_campaign=readme_license) · [sales@zyvor.dev](mailto:sales@zyvor.dev).
