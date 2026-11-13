# BPF Maps and Low-Level API

Updated November 12, 2026 for [v26.11.12a](https://github.com/Kookiejarz/Auto_XDP/releases/tag/v26.11.12a).

The default pin root is `/sys/fs/bpf/xdp_fw`. The controller owns these maps;
manual changes can be overwritten by reconciliation. This page is an inspection
reference, not an alternate policy API.

The [required-resource manifest](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/auto_xdp/xdp_required_maps.txt) includes
maps and the main program pin. Exact definitions are in
[endpoint maps](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/bpf/include/endpoint_maps.h),
[core maps](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/bpf/include/maps.h),
[counter definitions](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/bpf/include/counters.h) and the shared handler headers.

## Admission and runtime maps

| Map | Type / capacity | Purpose |
|---|---|---|
| `tcp_whitelist` | ARRAY / 65536 | Public TCP endpoint policy: allow, profile ID, policy generation and profile generation. |
| `udp_whitelist`, `sctp_whitelist` | ARRAY / 65536 each | Public destination-port allow values. |
| `tcp_zone_whitelist`, `udp_zone_whitelist` | HASH / 4096 each | Interface-index/port policies; matching entries precede public fallback. |
| `endpoint_scopes` | HASH / 16384 | Address family, protocol, destination address/port and ingress interface scope. |
| `tcp_port_policies`, `udp_port_policies` | HASH / 1024 each | Per-port rate configuration, separate from endpoint authorization. |
| `xdp_runtime_cfg` | ARRAY / 1 | Runtime rates, flags and shared tuning fields. |

`endpoint_scopes` uses a 24-byte key and a 4-byte value. Port keys are native
host order where the headers specify it; IP addresses use network order.
`tcp_whitelist` is no longer a plain 32-bit allow-value map. Do not reuse an old
map writer or ABI just because a pin name is familiar.

## Rate and protection state

| Map family | Type / capacity | Purpose |
|---|---|---|
| `syn4`, `syn6`, `udprt4`, `udprt6` | ARRAY_OF_MAPS / 65536 outer | Per-port source-rate state. |
| Inner rate maps | LRU_HASH / 16384 IPv4, 4096 IPv6 | Fixed template-compatible per-source state. |
| `synag4`, `udpag4` | LRU_HASH / 49152 each | IPv4 aggregate prefix state. |
| `synag6`, `udpag6` | LRU_HASH / 16384 each | IPv6 aggregate prefix state. |
| `icmp_tb` | ARRAY / 1 | Echo-request token bucket. |
| `udp_global_rl` | ARRAY / 1 | Shared global UDP state. |
| `udp_percpu_acc` | PERCPU_ARRAY / 1 | Batched per-CPU UDP accumulation. |
| `tcp_synck_policy`, `sync_port_rate`, `sync_port_state`, `sync_port_limit` | Port-indexed arrays | Optional SYN-cookie mode, budgets and state. |
| `sync_run_cfg`, `sync_handoff4`, `sync_handoff6` | See [cookie map definitions](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/bpf/include/syncookie_maps.h) and core maps | Cookie configuration and request-socket handoff state. |

TCP/UDP connection lifetime is owned by Linux conntrack. The historical
`tcp_conntrack`, `udp_conntrack` and established-connection counter tables are
not the current data model. The built-in SCTP handler is stateless.

## Trust, ACL and handler state

- `trusted_ipv4`, `trusted_ipv6`: source-prefix tries for mitigation exemptions.
- `tcp_acl_v4/v6`, `udp_acl_v4/v6`: protocol/CIDR port rules.
- `sit4_endpoints`: authorized outer IPv4 sources for protocol 41.
- `hblk4/6`, `udp_hv4/6`: shared handler block/validation state.
- `abuseipdb_v4`: the optional IPv4 blocklist.

None of these creates a service exposure grant. Handler-private maps live
under owned handler pins and must follow that handler's state contract.

## Program dispatch and context

| Maps | Purpose |
|---|---|
| `proto_handlers` | XDP protocol slots, indexed by final protocol number. |
| `tcp_profile_handlers` | Required TCP service-profile dispatch. |
| `tcp_port_handlers`, `udp_port_handlers` | Custom destination-port dispatch. |
| `syncookie_prog_array` | Optional XDP SYN-cookie entry. |
| `tc_profile_handlers`, `tc_tcp_handlers`, `tc_udp_handlers`, `tc_proto_handlers` | TC egress dispatch. |
| `slot_ctx_map`, `profile_ctx_map`, `tc_handler_ctx` | Shared parsed context for the matching hook ABI. |
| `handler_egress`, `handler_flows` | Egress capability and bounded service-routing metadata. |
| `handler_eg_stats` | Per-CPU egress diagnostics. |

`handler_flows` does not create, age or authorize Linux connections. Service
egress dispatch rechecks policy and confirmed conntrack state. Protocol-only
handlers have a different context contract. See [Handler SDK](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/handlers/README.md).

## Counters and events

| Map | Current layout | Purpose |
|---|---|---|
| `pkt_counters` | PERCPU_ARRAY, 67 entries of 64-bit values | Append-only diagnostic reason/stage IDs; some slots reserved. |
| `byte_counters` | PERCPU_ARRAY, **1 entry of 32 bytes** | Four 64-bit fields: total bytes, drop bytes, total packets, drop packets. |
| `pkt_ringbuf` | RINGBUF | Eligible packet-event samples. |

Totals are cumulative per CPU and are not one atomic cross-CPU snapshot.
Diagnostic stages overlap; do not sum them into totals. Built-in terminal
handlers share the accounting contract; external handlers must implement it
explicitly. Older four-entry `byte_counters` layouts require coordinated reload.
See [Monitoring and telemetry](Monitoring-and-Telemetry#reason-and-counter-reference).

## Inspection examples

```bash
sudo bpftool map show pinned /sys/fs/bpf/xdp_fw/tcp_whitelist
sudo bpftool map dump pinned /sys/fs/bpf/xdp_fw/tcp_zone_whitelist
sudo bpftool map dump pinned /sys/fs/bpf/xdp_fw/endpoint_scopes
sudo bpftool map dump pinned /sys/fs/bpf/xdp_fw/tcp_port_policies
sudo bpftool map dump pinned /sys/fs/bpf/xdp_fw/byte_counters
```

The TUI Maps page identifies fixed-size arrays, sampled/cached entry counts and
kernel-reported memory. Its total covers listed pinned maps, with map-ID aliases
counted once; it does not include every unpinned or inner-map allocation.

## ABI safety

Check type, key/value sizes, flags, maximum entries and inner-map compatibility.
Upgrade the compiled programs, controller and handlers together. Never delete
live pins to work around a mismatch; use the installer's verified replacement
and rollback path. Public-map declarations require compatible existing pins;
private-map reuse requires a versioned handler state contract.
