# Configure and operate cloud-netconfig

Configuration, CLI, development, troubleshooting, and the enterprise offering.

[Back to the README](https://github.com/zyvorai/zyvor-cloud-netconfig/blob/main/README.md)

## Configuration

Default path: `/etc/cloud-network/cloud-network.yaml`

```yaml
logging:
  level: info
  format: text

server:
  listen:
    address: 127.0.0.1
    port: 5209

metadata:
  refresh_interval: 300s
  request_timeout: 10s

network:
  interfaces:
    enabled:
      - eth1
      - eth2
  routing:
    table_base: 9999
    policy_routing: true
```

Annotated reference: [distribution/etc/cloud-network/config.yaml](https://github.com/zyvorai/zyvor-cloud-netconfig/blob/main/distribution/etc/cloud-network/config.yaml). Examples: [AWS](https://github.com/zyvorai/zyvor-cloud-netconfig/blob/main/distribution/etc/cloud-network/examples/aws.yaml) · [Azure](https://github.com/zyvorai/zyvor-cloud-netconfig/blob/main/distribution/etc/cloud-network/examples/azure.yaml) · [GCP](https://github.com/zyvorai/zyvor-cloud-netconfig/blob/main/distribution/etc/cloud-network/examples/gcp.yaml) · [multi-interface](https://github.com/zyvorai/zyvor-cloud-netconfig/blob/main/distribution/etc/cloud-network/examples/multi-interface.yaml) · [production](https://github.com/zyvorai/zyvor-cloud-netconfig/blob/main/distribution/etc/cloud-network/examples/production.yaml).

## CLI

```bash
cnctl status system      # cloud provider and instance details
cnctl status network     # managed interfaces and addresses
cnctl status             # daemon, system and network (default: all)
cnctl apply --dry-run    # validate /etc/cloud-network/cloud-network.yaml
cnctl reload             # reload daemon configuration
cnctl version
```

## Development

```bash
cargo build --release
cargo test
```

## Troubleshooting

```bash
sudo journalctl -u cloud-netconfigd -f
cnctl status system
```

Enable debug logging in the config file (`logging.level: debug`) when diagnosing metadata or routing issues.

User guides: [docs/user/README.md](user/README.md).

## Enterprise

| | Enterprise ([zyvor.dev](https://zyvor.dev/?utm_source=github&utm_medium=cloud-netconfig&utm_campaign=readme_edition)) |
|---|---|
| **Support** | SLA, [sales@zyvor.dev](mailto:sales@zyvor.dev), professional services |
| **Scope** | Supported multi-cloud production rollouts |
| **Features** | Multi-cloud metadata clients, metadata-driven reconfiguration, policy-based routing; Same codebase + fleet automation and rollout support |
| **Platform** | Zyvor Platform migration and operations suite |

| | |
|---|---|
| **Demo** | [zyvor.dev/demo](https://zyvor.dev/demo?utm_source=github&utm_medium=cloud-netconfig&utm_campaign=readme_edition) |
| **ROI** | [zyvor.dev/roi](https://zyvor.dev/roi?utm_source=github&utm_medium=cloud-netconfig&utm_campaign=readme_edition) |
| **Pricing** | [zyvor.dev/pricing](https://zyvor.dev/pricing?utm_source=github&utm_medium=cloud-netconfig&utm_campaign=readme_edition) |
| **Contact** | [zyvor.dev/contact](https://zyvor.dev/contact?utm_source=github&utm_medium=cloud-netconfig&utm_campaign=readme_edition) · [sales@zyvor.dev](mailto:sales@zyvor.dev) |

Supported multi-cloud rollouts, SLAs, and Zyvor Platform migration integration → contact Zyvor (not GitHub Issues). Details: [docs/enterprise.md](enterprise.md).

## Part of the Zyvor stack

| Product | Role next to cloud-netconfig |
|---|---|
| **cloud-netconfig** | Secondary IPs and policy routing from cloud metadata |
| **[netevd](https://github.com/zyvorai/zyvor-netevd)** | Linux network event daemon (netlink events to hook directories, policy routing); pairs with cloud-netconfig on the same host |
| **[netctl](https://github.com/zyvorai/netctl)** | Netlink network configuration CLI for links, addresses, routes and DNS; a manual tool next to the daemon |
| **[Transiva](https://github.com/zyvorai/zyvor-transiva)** | Workload export control plane in the Zyvor migration suite |

→ [zyvor.dev](https://zyvor.dev)

## Support the project

cloud-netconfig is source-available, maintained by **Susant Sahani** · [Zyvor AI Labs](https://zyvor.dev/?utm_source=github&utm_medium=cloud-netconfig&utm_campaign=readme_footer)

- **Enterprise / production:** [zyvor.dev/contact](https://zyvor.dev/contact?utm_source=github&utm_medium=cloud-netconfig&utm_campaign=readme_footer) · [sales@zyvor.dev](mailto:sales@zyvor.dev)
- **Issues:** [GitHub Issues](https://github.com/zyvorai/zyvor-cloud-netconfig/issues)
