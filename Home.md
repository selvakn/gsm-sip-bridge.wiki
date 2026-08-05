# Documentation

Start with the [project README](https://github.com/selvakn/gsm-sip-bridge#readme)
for an overview and the Docker Compose quick start, then come back here for
depth.

## Getting started

| Doc | What it covers |
|---|---|
| [Quick Start](https://github.com/selvakn/gsm-sip-bridge#quick-start-docker-compose) | Deploy the full stack with Docker Compose |
| [supported-hardware.md](supported-hardware) | Which modems/readers work, which call modes each supports, and one-time device setup |
| [configuration.md](configuration) | Every `config.toml` key, with defaults, ranges, and example configs |

## Guides

| Doc | What it covers |
|---|---|
| [operations.md](operations) | Day-2 runbook: `card` CLI, database queries/prune/backup, troubleshooting, the [VoLTE bridge reference](operations#host-side-ims-over-lte-volte), the [SIP server mode runbook](operations#sip-server-mode), and the [outbound calling runbook](operations#outbound-calling) |
| [observability.md](observability) | Prometheus metrics reference, Grafana dashboard, database schema |
| [ec20-volte-setup.md](ec20-volte-setup) | Enabling the EC20's *own* modem-internal VoLTE (MBN profile deactivation, AT commands) — distinct from the host-side VoLTE bridge below |
| [migrating-config-to-strict-parsing.md](migrating-config-to-strict-parsing) | Upgrading to strict config parsing: unknown keys now fail startup, and derived per-line fields are no longer accepted at the top level |
| [migrating-config-reorg.md](migrating-config-reorg) | Upgrading to the restructured `config.toml` (`[audio]`/`[modem_audio]` split, per-line `[[vowifi.line]]`/`[[volte.line]]`) |
| [development.md](development) | Building from source, Makefile targets, pre-commit checks |
| [migrating-from-v4.1.x.md](migrating-from-v4.1.x) | Upgrading from the C++ v4.1.x to the Rust v5.x |

## Architecture

| Doc | What it covers |
|---|---|
| [architecture.md](architecture) | Crate layout, all three call flows (CS, VoWiFi, VoLTE), the [two SIP-side topologies](architecture#two-sip-side-topologies) (PBX trunk or the bridge as SIP server), [outbound calling](architecture#outbound-calling), audio pipeline, multi-card/multi-line design |
| [vowifi-bridge.md](vowifi-bridge) | The VoWiFi-to-SIP bridge in depth: two-agent design, codecs, control protocol |
| [omnikey-pcsc-vowifi.md](omnikey-pcsc-vowifi) | A VoWiFi line backed by a physical PC/SC reader (e.g. OmniKey AG 3x21) instead of a modem — config, IMSI/IMEI handling, verification checklist, troubleshooting |

## Design notes & engineering history

Kept for the reasoning and findings, not as how-to guides.

| Doc | What it covers |
|---|---|
| [vowifi-epdg-research-notes.md](vowifi-epdg-research-notes) | ePDG tunnel, IMS-AKA registration, Gm IPsec debugging, per-carrier findings (historical) |
| [gm-ipsec-xfrm-plan.md](gm-ipsec-xfrm-plan) | Design plan for the kernel-XFRM Gm IPsec implementation (implemented) |
| [audio-tuning-log.md](audio-tuning-log) | Running log of modem/SIP audio parameter changes and their outcomes |

Per-feature specs, plans, and task breakdowns live under
[`specs/`](../specs/) — most recently `026-disable-circuit-switched` for
turning the circuit-switched call path off entirely on VoWiFi/VoLTE-only
deployments, `025-outbound-calling` for placing calls out through the
mobile network on request, `024-sip-server-mode` for the bridge acting as
the SIP server itself, `023-omnikey-pcsc-vowifi` for PC/SC
card-reader-backed VoWiFi lines, `015-volte-host-ims` through
`020-volte-line-netns` for the host-side VoLTE bridge (registration, calls,
inbound bridging, multi-modem, per-line network isolation), and
`011-vowifi-sip-bridge` through `014-vowifi-metrics-restore` for the VoWiFi
work.
