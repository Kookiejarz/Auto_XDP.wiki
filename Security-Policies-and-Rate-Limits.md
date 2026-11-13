# Security Policies and Rate Limits

Updated November 12, 2026 for [v26.11.12a](https://github.com/Kookiejarz/Auto_XDP/releases/tag/v26.11.12a).

## Choose the narrowest control

| Requirement | Control |
|---|---|
| Expose an approved service while its listener exists | Subject grant for its zone, protocol and port. |
| Keep a private listener from becoming public | Omit the public grant; use an appropriate private bind/zone. |
| Exclude a listener from discovery | Discovery port or local bind-address exclusion. |
| Exempt a known source from selected mitigation checks | Trusted CIDR or protocol/port ACL after endpoint authorization. |
| Tune a specific service | Process/service rate override. |
| Require Minecraft protocol validation | Subject protection profile; requires XDP. |

Listener discovery, a profile, a trusted source and an ACL cannot independently
create service exposure. Changes take effect after detection and reconciliation;
they are not instantaneous. Auto XDP cannot recover upstream bandwidth already
saturated by a volumetric attack.

## Trust and ACL semantics

The endpoint's address/interface scope and authorization are checked before
service-traffic exemptions. A confirmed Linux conntrack reply to an outgoing
TCP/UDP connection has its own exception; it does not open the ephemeral port
to unsolicited traffic.

- For TCP SYNs, trusted or ACL-matching sources can bypass SYN mitigation.
  Required protection profiles and handler checks still apply.
- For UDP, trusted sources bypass selected limits and port handlers after
  authorization. ACL matches occur later in the path; blocklist and global
  limiter fast-path decisions can already have applied.
- An ACL match is an exemption for matching traffic, not an automatic denial
  rule for all other sources. Other sources may use the normal service policy.
- Neither trust nor an ACL bypasses the earlier structural packet validation.

A source-only restriction should not be inferred from `axdp acl add` alone.
Use the intended ingress zone/bind scope or a separately managed firewall
restriction when that is the requirement. See the release's
[XDP policy](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/bpf/xdp_firewall.c) for protocol-specific ordering.

## TCP SYN protection

The current base TCP policy has per-source and per-prefix SYN rate controls,
plus optional whole-port SYN-cookie protection. It does not maintain the old
three concurrent-established-connection counters.

| Default tier | Source SYN/s | Aggregate prefix SYN/s |
|---|---:|---:|
| Strict | 5 | 50 |
| Normal | 100 | 1000 |

An explicit positive process/service SYN rate at or below
`xdp.runtime.sensitive_port_threshold` (default 5) selects the strict tier.
A process override is authoritative, including zero. A low service-name value
acts as a sensitivity marker; absent a process override, the source limiter
uses the strict default. A higher service override is used directly. Aggregate
overrides prefer process, then service, then the selected tier.

```toml
[rate_limits.syn_by_proc]
sshd = 2
caddy = 500

[rate_limits.syn_agg_by_service]
http = 5000
https = 5000
```

Names in `*_by_proc` come from the observed process; `*_by_service` uses the
local `/etc/services` catalogue. Neither name lookup grants access.
Use `axdp ports` and audit/explain output to inspect the resolved policy.

`source_cidr_v4` and `source_cidr_v6` control per-source bucket grouping
(default `/32` and `/128`). The aggregate limiters use these same configured
prefix lengths with separate budgets; see the [rate-limit implementation](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/bpf/include/rate_limit.h).
Wider grouping can throttle legitimate clients sharing a network.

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

- `udp_by_*`: packets per second in each configured source bucket.
- `udp_agg_bytes_by_*`: aggregate bytes per second by source prefix and service port.
- `udp_global_byte_rate_mbps`: global untrusted UDP ceiling; zero disables it.
- XDP uses per-CPU accumulation and shared global state; nftables uses its
  own meters/limits, so exact implementation and burst behavior differ.

The values above are examples, not universal production sizing. Matching a
trusted source or ACL can change which later checks run, as described above.

## Per-port rate-map capacity

Each rate-limited port has separate IPv4/IPv6 LRU inner maps, isolating its
per-source state from other ports. The compiled templates require **16384 IPv4**
and **4096 IPv6** entries. Arbitrary sizes and nonempty per-process/service
capacity overrides are rejected. LRU eviction remains possible within a map;
capacity is not an unlimited memory or cardinality guarantee.

## Optional protocol protection

- Minecraft Java uses a subject protection profile, Linux conntrack and
  observed server progress. A missing required profile keeps its endpoints closed.
- SYN-cookie protection uses whole-port budgets and optional kernel listener
  handoff. It requires the supported helpers and a verifiably NAT-free namespace.
- ICMP Echo Reply protection is an optional module that checks a confirmed
  conntrack request/reply tuple.

See [Compatibility and protection details](Compatibility-and-Protection-Details)
for activation and limitations.

## ICMP, fragments, bogons and other protocols

- Untrusted ICMP/ICMPv6 echo requests use the configured token bucket.
- Supported ICMP errors and IPv6 Neighbor Discovery are handled separately.
- IP fragments and structurally invalid or truncated IP/transport packets are
  dropped; Auto XDP does not implement fragment reassembly.
- Bogon filtering can reject legitimate private source ranges on internal ingress.
  The shipped template disables it; review the actual configuration.
- Missing protocol slots use `slots.default_action`, `drop` by default.
  GRE/ESP handlers perform structural checks; they are not tunnel authentication.
- SCTP needs an authorized endpoint and the SCTP handler. Its built-in handler
  is stateless and does not implement a separate association table.
- IPv4 protocol 41 requires a configured outer source in `tunnel.sit4_endpoints`.

## Under-attack mode

```bash
sudo axdp under-attack on
```

This suppresses eligible XDP packet records while filtering and packet/drop
counters continue. Socket notifications may still be visible. Use
`sudo axdp under-attack off` to resume packet records.

## AbuseIPDB

```toml
[abuseipdb]
enabled = true
sources = ["s1003d"]
refresh_seconds = 3600
```

This optional integration consumes configured IPv4 feeds through the XDP
backend. Fetch failures or empty refreshes retain the previous data; candidate
updates are staged and failures roll back. Trust/ACL ordering is protocol
specific. See [the synchronizer](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/auto_xdp/abuseipdb.py).

## Tuning workflow

1. Inspect `axdp stats --watch --rates` and the TUI reason codes.
2. Identify whether the cause is authorization, source/prefix rate, global UDP,
   a protection profile, or the optional cookie guard.
3. Change a narrow, supported override and inspect the resolved policy.
4. Test both approved and denied connections from another host.

Packet events are bounded samples. Use dedicated counters for totals, and do
not sum overlapping diagnostic stages as packet counts.
