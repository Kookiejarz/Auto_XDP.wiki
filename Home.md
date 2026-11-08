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

## Start here

- [Installation and upgrades](Installation-and-Upgrade)
- [Common commands](Common-Commands)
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

## Reference pages

- [Configuration reference](Configuration-Reference)
- [CLI reference](CLI-Reference)
- [Architecture and packet flow](Architecture-and-Packet-Flow)
- [Architecture decisions](Architecture-Decisions)
- [Security policies and rate limits](Security-Policies-and-Rate-Limits)
- [BPF maps and low-level API](BPF-Maps-and-Low-Level-API)

See the documentation baseline below when using these older reference pages.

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

On November 8, 2026, the README's common commands, compatibility/protection,
custom port-handler, packet-observation, benchmark, and important-behavior
sections were moved into the guides linked above. The command, protection,
handler, and telemetry guides describe the current working-source checkout,
including changes that may not yet be available in a published release. The
performance benchmark remains a historical measurement.

Other reference pages retain their September 2, 2026 baseline (`a125c4e`) unless
a page states otherwise. Those older pages can describe legacy automatic
admission, permanent ports, or commands that are no longer supported. For the
current service-approval workflow, use [Common commands](Common-Commands) and
[Compatibility and protection details](Compatibility-and-Protection-Details),
and check the help and configuration supplied by your installed version.
