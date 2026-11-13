# Auto XDP Wiki

Auto XDP is a Linux firewall that follows your services. You choose which
services and ports may accept incoming connections; Auto XDP watches the host
and updates firewall rules as those services start and stop. Discovering a
listener does not authorize it.

It is built for VPSes, cloud instances, homelabs, and other Internet-facing Linux
servers. XDP/eBPF provides filtering on supported hosts; nftables is available
when fallback is permitted. See [Compatibility and protection details](Compatibility-and-Protection-Details)
for the capability checks and protection-specific limits.

> Auto XDP can only filter packets that reach the host NIC. It cannot restore bandwidth already saturated by a volumetric attack. Use upstream scrubbing or DDoS-protected hosting for that threat.

## Dashboard preview

[![Auto XDP Overview in XDP Generic mode with traffic history, approved ports and packet counters](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-overview.png)](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-overview.png)

XDP Generic on isolated Linux, captured November 8, 2026. HTTP requests reach
approved ports 8080 and 9100 while the unapproved listener on 9090 stays blocked.
These are functional demonstrations, not throughput measurements.
See [all seven screenshots](Monitoring-and-Telemetry#screenshots) for events,
maps, authorization, requests, handlers and the nftables fallback.

## Start here

- [Installation and upgrades](Installation-and-Upgrade)
- [Common commands](Common-Commands)
- [How it works and comparison](#how-it-works)
- [Compatibility and protection details](Compatibility-and-Protection-Details)
- [Important policy behavior](Compatibility-and-Protection-Details#important-behavior)
- [Custom BPF and port handlers](Custom-BPF-Handlers)
- [Packet observations, TUI, and telemetry](Monitoring-and-Telemetry)
- [Performance benchmark](Performance-Benchmark)
- [Operations and troubleshooting](Operations-and-Troubleshooting)
- [Testing and development](Testing-and-Development)
- [Uninstall and recovery](Uninstall-and-Recovery)

## First run

Fresh installs remain audit-only until explicitly enabled. Start by discovering
services on the host:

```bash
sudo axdp discover
```

Approve the services you want to make reachable. On a remote host, approve SSH
first. These examples assume `ssh.service` listens on port 22 and
`nginx.service` is already configured to serve HTTPS on port 443; use the actual
service names and ports reported on your host (for example, `sshd.service`):

```bash
sudo axdp allow ssh.service tcp/22 --zone public
sudo axdp allow nginx.service tcp/443 --zone public
```

These commands record approvals; they do not install, configure, or start the
services. Review the resulting decisions, then enable enforcement:

```bash
sudo xdp-port-sync --mode audit --explain
sudo axdp enable
```

Auto XDP now synchronizes allow rules for approved listeners as they appear and
disappear. You can check the effective policy with `sudo axdp ports` and open
the live dashboard with `sudo axdp tui`.

## How it works

1. **You define access.** Approve a service, protocol, port, and network zone (such as `public`). The configuration calls this approval a *workload grant*.
2. **Auto XDP discovers listeners.** It checks which TCP/UDP endpoints exist and which services own them. Unknown or ambiguous ownership does not authorize access.
3. **It keeps the rules current.** A listener must match a grant before Auto XDP allows inbound service traffic. When the listener disappears, its active allow rule is removed; your approval remains for the next start.
4. **The backend filters packets.** Auto XDP uses XDP/eBPF when supported, or `nftables` when XDP is unavailable and fallback is permitted. Endpoints that require XDP-specific protection stay closed if that protection is unavailable.

Fresh installs start in **audit mode**: discover services and review approvals before explicitly enabling enforcement. See [First run](#first-run).

Auto XDP protects individual hosts. It can filter traffic that reaches the host, but an attack that saturates the upstream link still requires upstream DDoS mitigation.

## Auto XDP compared with other firewalls

| Solution | How it gets its policy | Where it filters | Who maintains the rules |
|---|---|---|---|
| **Auto XDP** | Your service approvals, matched against current listeners | XDP when available, `nftables` fallback | You approve access; Auto XDP synchronizes active rules |
| `nftables` | Explicit rules | Linux networking stack | The operator or another automation tool |
| UFW | Explicit rules through a simpler frontend | Its configured firewall backend | The operator or another automation tool |
| Raw XDP/eBPF | Custom program logic | XDP ingress | The program author |

## Reference pages

- [Configuration reference](Configuration-Reference)
- [CLI reference](CLI-Reference)
- [Architecture and packet flow](Architecture-and-Packet-Flow)
- [Architecture decisions](Architecture-Decisions)
- [Security policies and rate limits](Security-Policies-and-Rate-Limits)
- [BPF maps and low-level API](BPF-Maps-and-Low-Level-API)

See the documentation baseline below for the release and screenshot dates.

## Important paths

| Purpose | Default path |
|---|---|
| Main configuration | `/etc/auto_xdp/config.toml` |
| Installed environment | `/etc/auto_xdp/auto_xdp.env` |
| Interface selection/state | `/etc/auto_xdp/machine-state.json` |
| Committed backend state | `/etc/auto_xdp/runtime-state.json` |
| Install transaction | `/etc/auto_xdp/install-transaction.json` |
| Active release | `/usr/local/lib/auto_xdp/current` |
| Immutable releases | `/usr/local/lib/auto_xdp/releases/<generation>` |
| Management command | `/usr/local/bin/axdp` |
| BPF pins | `/sys/fs/bpf/xdp_fw` |
| Runtime state | `/run/auto_xdp` |
| Telemetry socket | `/var/run/auto_xdp/pkt_events.sock` |
| Persistent custom handlers | `/etc/auto_xdp/handlers` |

## Documentation baseline

The operational and technical references were reviewed on November 12, 2026
against [v26.11.12a](https://github.com/Kookiejarz/Auto_XDP/releases/tag/v26.11.12a). They describe explicit service grants,
current kernel conntrack integration and the current handler lifecycle.
The [release notes](https://github.com/Kookiejarz/Auto_XDP/releases/tag/v26.11.12a) cover the upgrade boundary;
[Installation and upgrades](Installation-and-Upgrade#upgrade) explains migration.

Screenshots were captured on November 8, 2026 and illustrate the interface and
basic authorization behavior; their counters are not measurements of the release.
The [performance benchmark](Performance-Benchmark) remains a separate historical
measurement. Consult `axdp --help` and the configuration bundled with your
installed version when using an older release.
