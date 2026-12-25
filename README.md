<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="cloud-netconfig: cloud metadata in, routes out, for Azure, AWS and GCP instances on Linux.">

<p align="center"><b>Secondary IPs on a multi-NIC cloud VM, configured and routed correctly without a hand-written script.</b></p>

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

<table>
<tr>
<td width="50%" valign="top">

**Secondary IPs**<br>
Reads instance metadata and adds the addresses to the right interface.

</td>
<td width="50%" valign="top">

**Policy routing per NIC**<br>
A routing table per interface (from `table_base`) with its own default gateway, plus source-based rules.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Periodic refresh**<br>
Metadata is re-read on start and every `refresh_interval` (300s in the default config), with addresses and rules reconciled.

</td>
<td width="50%" valign="top">

**Cloud detection**<br>
Metadata clients for Azure, AWS EC2 and GCP (including IP aliases); detection also recognises Alibaba, Oracle and DigitalOcean.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Least privilege**<br>
Drops to the `cloud-network` user and keeps only `CAP_NET_ADMIN`, under a hardened systemd unit.

</td>
<td width="50%" valign="top">

**Status**<br>
`cnctl status`, and a local HTTP API on `127.0.0.1:5209` (`/health`, `/api/status`).

</td>
</tr>
</table>

## Maturity

Reconfiguration is driven by the periodic metadata refresh; subscribing to netlink link and address events is not implemented yet (`src/provider/watch.rs` is a placeholder).

## Documentation

| Topic | Pages |
|---|---|
| Use | [Configure and operate](docs/operate.md) · [User guides](docs/user/README.md) |
| Reference | [Annotated config](distribution/etc/cloud-network/config.yaml) · [Packaging](distribution/README.md) |
| Project | [Security](SECURITY.md) · [Issues](https://github.com/zyvorai/zyvor-cloud-netconfig/issues) · [Enterprise](docs/enterprise.md) |

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Source-available under the [Zyvor Production Licence v2.0](LICENSE.txt) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.
