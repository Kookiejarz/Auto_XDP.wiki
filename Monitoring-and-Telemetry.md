# Monitoring and Telemetry

## Operator views

```bash
sudo axdp stats
sudo axdp stats --watch --rates --interval 2
sudo axdp ports --watch
sudo axdp conntrack all --limit 20
sudo axdp tui
```

`stats` reads per-CPU BPF counters in XDP mode and nftables counters in fallback mode, then adds interface RX information. When an XDP reload changes the map ID, the CLI accumulates totals for the same interface in `/run/auto_xdp/axdp_stats.json`. `ResetHint` indicates a raw counter reset.

## TUI data

The TUI combines:

- backend, interface, and BPF map health;
- packet/byte counters and rates;
- admitted ports, process/service names, and rate policy;
- relay events and retained history;
- conntrack and top-traffic views.

If the TUI reports a missing socket:

```bash
sudo systemctl restart auto-xdp-relay
sudo systemctl status auto-xdp-relay
sudo ls -l /var/run/auto_xdp/pkt_events.sock
```

Use `rc-service auto-xdp-relay restart` on OpenRC.

## Unix socket protocol

The default socket is `/var/run/auto_xdp/pkt_events.sock`, a Unix stream socket carrying one JSON object per line. A new client can receive a history message followed by live packet and port-change messages.

Packet event:

```json
{
  "type": "event",
  "ts_ns": 172382918239182,
  "src": "198.51.100.42",
  "dst": "203.0.113.10",
  "sport": 54321,
  "dport": 22,
  "proto": "TCP",
  "family": 4,
  "verdict": "DROP",
  "verdict_id": 1,
  "reason": "SYN_RATE_DROP",
  "reason_id": 11
}
```

Socket-state event:

```json
{
  "type": "port_change",
  "ts_ns": 172382918239182,
  "port": 8080,
  "proto": "tcp",
  "action": "open",
  "family": 4,
  "seen_at": 1788300000.0
}
```

Minimal client:

```python
import json
import socket

sock = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
sock.connect("/var/run/auto_xdp/pkt_events.sock")
for line in sock.makefile("r"):
    message = json.loads(line)
    if message.get("type") == "event":
        print(message["verdict"], message["reason"], message["src"], message["dport"])
```

The relay uses a pidfile, restricts its directory/socket permissions, and checks Unix peer credentials. The installer manages an `auto-xdp` group; add only explicit monitoring users to that group and require a new login for membership to take effect.

## Reason and counter reference

| Reason/counter | Meaning |
|---|---|
| `TCP_NEW_ALLOW` | New TCP SYN admitted. |
| `TCP_ESTABLISHED` | TCP conntrack hit. |
| `TCP_DROP` | Closed/unadmitted TCP destination. |
| `TCP_CT_MISS` | Non-SYN TCP without state. |
| `UDP_PASS` / `UDP_DROP` | Base UDP admission result. |
| `FRAG_DROP` | IPv4/IPv6 fragment. |
| `ICMP_DROP` | Echo token-bucket limit. |
| `SYN_RATE_DROP` | Per-source SYN rate. |
| `SYN_AGG_RATE_DROP` | Per-prefix SYN rate. |
| `TCP_CONN_LIMIT_DROP` | Per-source concurrent connection limit. |
| `TCP_CONN_PREFIX_LIMIT_DROP` | Per-prefix connection limit. |
| `TCP_CONN_PORT_LIMIT_DROP` | Per-port total connection limit. |
| `UDP_RATE_DROP` | Per-source UDP packet rate. |
| `UDP_AGG_RATE_DROP` | Per-prefix UDP byte rate. |
| `UDP_GLOBAL_RATE_DROP` | Global UDP byte rate. |
| `BOGON_DROP` | Reserved/spoofed source. |
| `ABUSEIPDB_DROP` | IPv4 source in the threat-intel map. |
| `HANDLER_BLOCK_DROP` | Source in a handler-maintained block map. |
| `TCP_MALFORM_NULL` | All TCP flags zero. |
| `TCP_MALFORM_XMAS` | FIN+PSH+URG. |
| `TCP_MALFORM_SYN_FIN` | SYN+FIN. |
| `TCP_MALFORM_SYN_RST` | SYN+RST. |
| `TCP_MALFORM_RST_FIN` | RST+FIN. |
| `TCP_MALFORM_DOFF` | Invalid/truncated TCP data offset. |
| `TCP_MALFORM_PORT0` | TCP source/destination port zero. |
| `UDP_MALFORM_PORT0` | UDP source/destination port zero. |
| `UDP_MALFORM_LEN` | UDP length below 8 or beyond packet bounds. |
| `VLAN_DROP` | VLAN nesting exceeds the supported depth. |
| `SLOT_CALL` | Protocol handler dispatch. |
| `SLOT_PASS` / `SLOT_DROP` | Missing-slot default action. |
| `NON_IP` | Passed ARP or other non-IP traffic. |

## Under-attack data gaps

When under-attack mode is enabled:

- aggregate counters remain available;
- detailed new XDP drop events stop;
- relay history contains only earlier or other event types;
- new drop events resume after disabling the mode.

Check `axdp under-attack` before diagnosing the relay.

## Low-level inspection

```bash
sudo bpftool map show pinned /sys/fs/bpf/xdp_fw/pkt_counters
sudo bpftool map dump pinned /sys/fs/bpf/xdp_fw/tcp_whitelist
sudo bpftool map dump pinned /sys/fs/bpf/xdp_fw/xdp_runtime_cfg
sudo nft list table inet auto_xdp
```

Manual map changes are temporary and may be repaired by the next reconciliation. Use TOML or `axdp` for persistent policy.

