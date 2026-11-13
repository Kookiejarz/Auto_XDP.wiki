# Configuration Reference

Updated November 12, 2026 for [v26.11.12a](https://github.com/Kookiejarz/Auto_XDP/releases/tag/v26.11.12a).

The main configuration is `/etc/auto_xdp/config.toml`. Start with the
[installed template](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/auto_xdp/default_config.toml); the
[configuration parser](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/auto_xdp/config.py) defines accepted policy values.

```bash
sudo axdp config show
sudo axdp config init
sudoedit /etc/auto_xdp/config.toml
sudo axdp restart
```

`config init` creates a missing file. Management commands save configuration
and notify the controller. Direct editor changes are not watched automatically;
restart the controller or send it SIGHUP. A rejected reload retains the last
valid configuration. Interface attachment changes also require the appropriate
installer/activation workflow; editing the file does not attach new devices.

## Minimal service policy

This audit-only example approves the actual `ssh.service` listener on TCP 22.
Use the unit and port reported by `axdp discover`; some systems use
`sshd.service`. A grant does not install or start the service.

```toml
[firewall]
bogon_filter = false

[policy]
mode = "audit"

[zones.public]
interfaces = []

[unknown_subjects]
public = "deny"

[subjects.ssh.resolve]
systemd_unit = "ssh.service"

[subjects.ssh.exposure.public.tcp]
ports = [22]
```

Review with `sudo xdp-port-sync --mode audit --explain`, then activate with
`sudo axdp enable` after approving all required access. See [First run](Home#first-run).

## Policy, zones and subjects

| Section | Meaning |
|---|---|
| `[policy]` | `mode` is `observe`, `audit` (default), or `enforce`. Observe/audit inspect without reconciling the backend. |
| `[zones.NAME]` | `interfaces` defines named ingress interfaces; the public zone defaults to an empty list. A named-interface grant waits while its interfaces are absent. |
| `[unknown_subjects]` | Only `deny` is accepted. Unidentified ownership does not create exposure. |
| `[subjects.NAME.resolve]` | Explicit ownership selectors such as `systemd_unit`, `process_name`, or Docker/Podman identity. |
| `[subjects.NAME.exposure.ZONE.PROTOCOL]` | `ports` contains authorized destination ports, 1–65535. Supported policy protocols are `tcp`, `udp`, and `sctp`. |
| `[subjects.NAME.protection]` | Optional `profile`, such as `minecraft`, applied only to an already authorized endpoint. |

A live endpoint, matching ownership, a matching zone/protocol/port grant and
available required protection are all needed. Shared or ambiguous ownership is
not a reason to broaden access. A process-name selector is explicit delegation,
not per-packet process authentication. Container grants also require runtime
publication evidence; a port number alone is insufficient.

Use `axdp allow` and `axdp deny` for routine grants. Use
[approval requests](CLI-Reference#approval-requests) when a proposal should be
reviewed before it becomes a grant. See the [architecture reference](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/architecture.md)
for the full endpoint and reconciliation model.

## Firewall and daemon

| Setting | Default | Meaning |
|---|---|---|
| `firewall.bogon_filter` | Template: `false`; omitted-key fallback: `true` | Drop reserved/private source ranges covered by the bogon filter. Review internal ingress before enabling. |
| `under_attack.enabled` | `false` | Suppress XDP packet-event recording; filtering and counters continue. |
| `daemon.log_level` | `warning` | `debug`, `info`, `warning`, or `error`. |
| `daemon.debounce_seconds` | `0.4` | Coalesce process/socket notifications; periodic reconciliation remains independent. |
| `daemon.preferred_backend` | `auto` | `auto`, `xdp`, or `nftables`. See [backend selection](Installation-and-Upgrade#backend-selection). |

## Interfaces

```toml
[interfaces]
mode = "auto"
include = []
exclude = []
allow_container = false
xdp_mode = "auto"
```

Automatic selection uses kernel interface types. It excludes loopback,
veth/dummy/ifb/netkit and unsupported non-Ethernet links. Bridges, including
Docker/CNI bridges, bonds, VLANs and TAP remain candidates. Use `exclude` for
interfaces managed elsewhere. Explicitly including an excluded virtual Ethernet
interface requires `allow_container = true`; it does not enable TUN/WireGuard
or loopback support.

`xdp_mode` is `auto`, strict `native`, or strict `generic`. Auto prefers generic
on explicitly included veth and otherwise restores the verified mode or tries
native first. See [interface selection and reloads](Compatibility-and-Protection-Details#interface-selection-xdp-modes-and-reloads).

## Discovery

```toml
[discovery]
exclude_loopback = true
exclude_bind_cidrs = ["10.0.0.0/8", "fd00::/8"]
exclude_ports = [3306, 6379]
```

Bind CIDRs describe local listener addresses, not remote client sources.
A wildcard bind is not classified as private merely because the host also has
a private address. Exclusions remove discovery candidates; they do not replace
the service-grant model.

## Trusted sources and ACLs

```toml
[trusted_ips]
"192.0.2.10/32" = "example monitoring client"

[[acl]]
proto = "tcp"
cidr = "198.51.100.0/24"
ports = [443]
```

These examples use documentation-only addresses. Both controls require an
already authorized endpoint. Matching traffic can bypass selected mitigation
checks. An ACL match is not a blanket source restriction: nonmatching sources
can still use the normal authorized-service path. Do not use an ACL alone to
make a public grant private. See [Trust and ACL semantics](Security-Policies-and-Rate-Limits#trust-and-acl-semantics).

## Rate limits

Supported rate tables under `[rate_limits]`:

| Tables | Meaning |
|---|---|
| `syn_by_proc`, `syn_by_service` | Per-source TCP SYN rate. |
| `syn_agg_by_proc`, `syn_agg_by_service` | Aggregate TCP SYN rate by source prefix. |
| `udp_by_proc`, `udp_by_service` | UDP packet rate by source bucket. |
| `udp_agg_bytes_by_proc`, `udp_agg_bytes_by_service` | Aggregate UDP byte rate by source prefix. |

`source_cidr_v4 = 32` and `source_cidr_v6 = 128` are the defaults for source
bucket grouping. See [Security and rate limits](Security-Policies-and-Rate-Limits)
for tier defaults and lookup order. The current source and aggregate limiters
use the configured source-prefix lengths. Rate tables do not authorize services.

Per-port inner-map capacities are fixed by the compiled ABI: 16384 entries for
IPv4 and 4096 for IPv6. Different `map_entries_v4/v6` values and nonempty
`map_entries_by_proc/service` overrides are rejected.

## Modules and handlers

```toml
[modules.icmp]
enabled = false

[modules.syncookie]
enabled = false
default_mode = "auto"
activation_percent = 90
auto_max_percent = 200
challenge_cooldown_seconds = 5
invalid_ack_rate_pps = 1000
port_rate_default = 0
```

SYN-cookie modes are `off`, `auto`, and `always`. Its `by_port`, `by_proc` and
`by_service` tables select modes; `port_rate_by_port`, `port_rate_by_proc` and
`port_rate_by_service` select whole-port SYN budgets. Specific-port overrides
precede process and service overrides. A zero default derives a base of
`max(1000, per-source SYN limit)`; an explicit zero in an override disables the
rate trigger. `always` still challenges every SYN.

Use `sudo axdp handler apply icmp --set enabled=true` or the Handlers page to
activate optional ICMP reply protection. Kernel/module requirements and
SYN-cookie NAT constraints are described in [Compatibility and protection](Compatibility-and-Protection-Details).

`[slots]` selects protocol handlers (`gre`, `esp`, `sctp`) and the missing-slot
`default_action` (`drop` by default). `[port_handlers.tcp]` and
`[port_handlers.udp]` map port strings to custom object/source paths. The
Minecraft profile belongs in a subject's protection settings, not a legacy
per-port handler entry. See [Custom BPF handlers](Custom-BPF-Handlers).

## Ring buffer

| `[ringbuf]` key | Template default |
|---|---|
| `socket_path` | `/var/run/auto_xdp/pkt_events.sock` |
| `retention_seconds` | 300 |
| `max_events` | 100000 |
| `max_history_send` | 5000 |
| `tui_max_events` | 500 |

Retention controls bounded observation history, not enforcement. See
[Monitoring and telemetry](Monitoring-and-Telemetry).

## GeoIP

```toml
[geoip]
enabled = false
country_db = ""
asn_db = ""
cache_size = 4096
```

Enable only after installing the `geoip` Python extra and local MMDB databases.
The cache is bounded to 1–65536 entries. Restart the TUI after database changes.
No online lookup or automatic database download occurs.

## Runtime and backend settings

| `[xdp.runtime]` key | Default |
|---|---:|
| `icmp_burst_packets` | 100 |
| `icmp_rate_pps` | 100 |
| `udp_global_window_seconds` | 1 |
| `udp_global_byte_rate_mbps` | 0 (disabled) |
| `rate_window_seconds` | 1 |
| `sensitive_port_threshold` | 5 |
| `default_tcp_syn_rate_strict` / `default_tcp_syn_rate` | 5 / 100 |
| `default_tcp_syn_agg_rate_strict` / `default_tcp_syn_agg_rate` | 50 / 1000 |

`[xdp].bpf_pin_dir` defaults to `/sys/fs/bpf/xdp_fw`.
`[nftables].family` and `.table` default to `inet` and `auto_xdp`.
Changing these affects backend ownership and should use the normal lifecycle
workflow. Linux conntrack owns TCP/UDP connection timers; the old custom
conntrack timeout and established-connection-count knobs are not current
protection controls.

`[tunnel].sit4_endpoints` lists authorized outer IPv4 sources for protocol 41.
`[abuseipdb]` controls the optional XDP-only IPv4 feed, disabled by default;
see [AbuseIPDB](Security-Policies-and-Rate-Limits#abuseipdb).

## Legacy configuration

- Nonempty `[permanent_ports]` is rejected. Replace it with subject grants and
  verify actual listener ownership before activation.
- `[icmp]`, `[syncookie]`, and `[handler_settings]` are rejected. Use
  `[modules.NAME]` and the current handler lifecycle.
- Arbitrary inner-map capacity overrides are rejected because they cannot
  match the compiled map template.
- Old custom conntrack and concurrent-connection-limit settings do not describe
  this release. Do not carry those examples forward as effective controls.

Upgrade the controller, BPF objects, handler objects and maps together with the
installer. Keep a configuration backup and review audit output before enabling
new policy. Test approved and denied connections from another host.
