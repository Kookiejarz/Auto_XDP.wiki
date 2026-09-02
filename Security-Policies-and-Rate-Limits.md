# Security Policies and Rate Limits

## Choose the narrowest control

| Requirement | Control |
|---|---|
| Expose a service only while it listens | Automatic discovery |
| Keep a port open while its process restarts | Permanent port |
| Never auto-expose a listener | Discovery exclusion |
| Allow one network to a private TCP port | TCP ACL |
| Let a network bypass limits on an admitted UDP service | UDP ACL |
| Give an administration source broad TCP access | Trusted CIDR, used cautiously |
| Tune one application | Per-process or per-service rate table |

## Trust and ACL semantics

### Trusted CIDRs

- TCP: a matching pure SYN can pass even when the destination was not discovered, and it bypasses SYN limits.
- UDP: trust never opens a closed port. On an admitted port, it bypasses UDP limits and the port handler.
- AbuseIPDB: trust is evaluated before the blocklist.

Trust is intentionally broad. Prefer an ACL when a source needs only a few ports.

### ACLs

- A TCP ACL admits its listed ports for the matching source CIDR and bypasses SYN limiting.
- A UDP ACL still requires the destination port in the UDP whitelist, then bypasses limits and the handler.
- Each protocol/CIDR rule supports at most 64 ports.

### Permanent ports and discovery exclusions

- A permanent port is independent of process lifetime.
- A discovery exclusion only blocks automatic admission and does not override a permanent entry.
- Bind-CIDR exclusions evaluate local listener addresses, not remote client sources.

## Five default TCP layers

A discovered TCP port receives either a normal or strict tier. A port is sensitive when its process/service has an explicit `syn_by_*` rate at or below `sensitive_port_threshold`.

| Layer | Configuration | Strict | Normal |
|---|---|---:|---:|
| L1 per-source SYN/s | `default_tcp_syn_rate_*` | 5 | 100 |
| L2 per-prefix SYN/s | `default_tcp_syn_agg_rate_*` | 50 | 1000 |
| L3 established per source | `default_tcp_established_per_src_*` | 5 | 50 |
| L4 established per prefix | `default_tcp_established_per_prefix_*` | 20 | 200 |
| L5 established total per port | `default_tcp_established_per_port_*` | 200 | 5000 |

Lookup normally prefers process name, then `/etc/services` name, then the tier default:

```toml
[rate_limits.syn_by_proc]
sshd = 2
caddy = 500

[rate_limits.syn_agg_by_service]
http = 5000
https = 5000

[rate_limits.tcp_conn_by_proc]
sshd = 5
caddy = 200

[rate_limits.tcp_conn_prefix_by_service]
http = 2000

[rate_limits.tcp_conn_port_by_service]
https = 50000
```

`source_cidr_v4` and `source_cidr_v6` define aggregation. `32/128` is per address; `24/64` groups a whole IPv4 /24 or IPv6 /64. Wider grouping resists distributed sources but increases collateral throttling for NATs and large client networks.

## UDP protection

```toml
[rate_limits.udp_by_proc]
named = 5000
openvpn = 200

[rate_limits.udp_by_service]
domain = 5000
ntp = 500

[rate_limits.udp_agg_bytes_by_proc]
my_dns = 50000000

[xdp.runtime]
udp_global_window_seconds = 1
udp_global_byte_rate_mbps = 1000
```

- `udp_by_*`: packets/s per source bucket.
- `udp_agg_bytes_by_*`: bytes/s per source prefix for a matching service port.
- `udp_global_byte_rate_mbps`: aggregate across all admitted UDP ports; 0 disables.
- XDP uses per-CPU accumulation plus shared state to reduce hot-path locking. nftables uses meters/limits to approximate the policy.

## Per-port rate-map capacity

Each rate-limited port gets separate IPv4/IPv6 LRU inner maps, so an attack on one port cannot evict another port's per-source state.

```toml
[rate_limits]
map_entries_v4 = 16384
map_entries_v6 = 4096

[rate_limits.map_entries_by_proc]
named = 32768

[rate_limits.map_entries_by_service]
domain = 32768
```

Capacity lookup prefers process, then service, then the global size. Larger maps consume more kernel memory; increase them only after observing source cardinality or eviction pressure.

## ICMP, fragments, bogons, and other protocols

- ICMP/ICMPv6 echo requests share a token bucket configured by `icmp_burst_packets` and `icmp_rate_pps`.
- Required ICMP errors and IPv6 Neighbor Discovery are not treated as echo flood traffic.
- IPv4 and IPv6 fragments are dropped. Fix MTU/PMTUD problems instead of relying on fragmentation.
- `firewall.bogon_filter = true` is appropriate on public ingress but may reject legitimate RFC1918 traffic on internal interfaces.
- `slots.default_action = "drop"` makes other IP protocols an explicit allowlist; load GRE/ESP/SCTP handlers before using them.
- 6in4 packets must match `[tunnel].sit4_endpoints`.

## Under-attack mode

```bash
sudo axdp under-attack on
```

This disables XDP drop-event ring-buffer writes. Filtering and counters continue; the TUI stops receiving detailed new drop events but still shows aggregate statistics.

## AbuseIPDB

```toml
[abuseipdb]
enabled = true
sources = ["s1003d"]
refresh_seconds = 3600
```

The integration consumes borestad's 100%-confidence IPv4 feeds and needs no API key.

- IPv4 only.
- Minimum refresh interval: 60 seconds.
- A fetch failure or empty result retains the previous map.
- New input is validated and staged before stale entries are removed.
- A failed map update rolls back staged changes.
- The runtime active flag is enabled only for a valid nonempty map.

## Safe tuning workflow

1. Observe `axdp stats --watch --rates` and TUI reason codes.
2. Identify the exact layer: source, prefix, connection, or global UDP.
3. Add a narrow process/service override before changing global defaults.
4. Confirm the process/service identity and displayed policy with `axdp ports`.
5. Test allowed and denied paths from an external host.

