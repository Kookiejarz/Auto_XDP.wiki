# Monitoring and Telemetry

Updated November 12, 2026 for [v26.11.12a](https://github.com/Kookiejarz/Auto_XDP/releases/tag/v26.11.12a).

## Operator views

```bash
sudo axdp stats
sudo axdp stats --watch --rates --interval 2
sudo axdp ports --watch
sudo axdp tui
```

`stats` reads per-CPU BPF counters in XDP mode and the nftables drop counter in
fallback mode, then adds interface RX information. When an XDP reload changes
the map ID, the CLI accumulates totals for the same interface in
`/run/auto_xdp/axdp_stats.json`. `ResetHint` indicates a raw counter reset.

## Screenshots

These real terminal captures were made on isolated Linux on November 8, 2026.
The first six use XDP Generic; the final view shows a separate nftables fallback
installation. Approved HTTP listeners on 8080 and 9100 accept requests; the
unapproved listener on 9090 remains blocked. These are functional examples,
not performance results for the current release. Click an image for full size.

### XDP overview

[![XDP Generic Overview showing live traffic and approved services](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-overview.png)](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-overview.png)

Traffic history, host resources, allowed ports and BPF counters.

### Packet events

[![Events showing sampled TCP_NEW_ALLOW and PORT_NOT_AUTHORIZED decisions](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-events.png)](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-events.png)

Retained packet samples explain allow and drop decisions. This is not a log of every packet.

### BPF maps

[![BPF Maps showing types, occupancy and reported memory](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-maps.png)](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-maps.png)

Map capacity and reported memory. A ~ marks sampled or cached counts; displayed link speed is not measured throughput.

### Authorization audit

[![Audit showing approved services and an unapproved listener](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-audit.png)](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-audit.png)

Discovered listeners and their authorization decisions remain separate.

### Approval requests

[![Requests showing a pending request for TCP port 9090](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-requests.png)](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-requests.png)

A pending request does not open its proposed port.

### Handlers and modules

[![Handlers showing available protection modules and their runtime status](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-handlers.png)](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/xdp-handlers.png)

Available catalog entries are not necessarily loaded. Optional modules are disabled in this basic HTTP demonstration.

### nftables fallback

[![Overview showing nftables fallback and two approved TCP ports](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/linux-overview.png)](https://raw.githubusercontent.com/Kookiejarz/Auto_XDP/f288da87f553e2fd9cb3b25aafe1c006e4af4b1e/assets/readme/linux-overview.png)

The fallback shows interface traffic and policy inventory. It does not supply XDP map inventory or the XDP packet-event stream.

## Packet observations

### Dashboard and responsive layout

`sudo axdp tui` opens a dashboard with RX/TX history, current packet and bit
rates, protection mode, CPU/memory meters, allowed services, recent events, and
BPF map capacity. The layout adapts to terminals of at least 80 columns by 20
rows. Interface traffic comes from Linux network counters; XDP totals and drops
come from dedicated BPF counters. Initial or unavailable rates display `--`.
Fixed-size array maps display `fixed`, rather than a capacity warning; `~` marks
sampled or cached map counts.
All pages use the current terminal width and height, including Overview,
Sources, Events, Health, Maps, Audit, Requests, Handlers and handler forms.
Tables redistribute their columns as the window grows or shrinks; taller
windows show more rows. Overview panels and the navigation bar also expand
with the terminal. Input pages preserve typed text when resized, scroll long
paths horizontally, and support Enter, Esc, arrow keys and Ctrl-U.

### BPF map capacity and memory

The full Maps page sizes columns to the current terminal and map names. Wider
screens show map IDs, count sources and occupancy bars; narrow screens retain
the map name, type, used/max counts, usage and memory. Long names use an ellipsis
when they cannot fit. Resizing reallocates column widths immediately, and the
overview's smaller map panel also uses all its available width.
The memory column uses the kernel's `bytes_memlock` report, including
preallocated map storage. Press `b` on Maps to switch each row to exact bytes;
the footer also shows the total in bytes. Nested handler map pins are included,
and aliases to the same map ID count once. This is the reported memory of the
listed pinned maps; unpinned and map-in-map inner allocations are not included.
An unavailable memory report stays unknown rather than becoming zero.

### Navigation and handler inventory

Use `Tab` to focus ports, maps, or events, then the arrow keys to scroll. `t`/`u`
toggle TCP/UDP ports; `Enter` on a port filters retained events. `m` opens the
full maps table, `e` packet events and detailed DROP reasons, `v` retained source
samples and optional country/ASN information, and `c` SYN cookie diagnostics and
observation health. `h` opens Handlers & slots: actual protocol slots, TCP/UDP
port handlers, TCP profiles and the SYN-cookie dispatch entry, with program IDs,
names, ownership pins and configured paths. `loaded` means a live dispatch-map
entry; `pin only` and `configured` do not imply that packets reach the program.
SYN Cookie is managed as one module containing XDP and TC ingress programs.
Its load, replacement, disable, shared-map validation and rollback use the common
handler lifecycle. Configuration uses `[modules.syncookie]` and
`[modules.icmp]`. Old module settings are rejected and old program pins are not
adopted. Its row reports an incomplete or
unverified TC companion instead of treating an XDP dispatch entry alone as active.

`ROLE` describes the handler's purpose (for example, SYN cookie, App profile
or Protocol); `HOOK / TARGET` shows its hook and protocol, port or
profile binding. Catalog candidates show their intended target without claiming
an active hook. Navigation tabs stay compact even on wide terminals.
The main firewall, socket tracker, TC dispatcher and SYN handoff infrastructure
are hidden from this handler list; configurable modules remain visible.
The inventory refreshes while this page is open, without changing attachments.
`a` opens the authorization audit, `p` approval requests,
`o` returns to the overview, and `q` exits.
Events retain live following across page changes and resizes; scrolling up
pauses the list, and scrolling back to the bottom resumes it.
Mouse support is enabled when the terminal supports it: click a tab to switch
pages, click a panel to focus it, click a port to select it, double-click a port
to open its retained events, and use the wheel to scroll the panel under the
pointer. Click the filtered event view's title to clear its port filter.
Clicking an approval request only selects it; approval actions retain
their keyboard controls. Hold `Shift` to select terminal text with the mouse,
or press `F2` for copy mode: the TUI releases the mouse and freezes the display
so ordinary dragging can select text without refreshes clearing the selection.
Use your terminal's copy shortcut, then press `F2` again to resume the display
and its previous mouse mode. Background collection and relay consumption
continue; other navigation and approval keys are ignored while copying.
Resizing redraws the paused display once, and `q` still exits.

### Under-attack mode and event coverage

When `[under_attack].enabled = true`, packet event recording is suppressed to
reduce overhead; packet/drop counters continue updating. The TUI checks the
runtime flag and shows why records are absent. Socket state notifications are
displayed separately from packet fields. Use `sudo axdp under-attack off` to
resume packet records when desired. `skip` in a map's entry count means its
contents were deliberately not sampled in this performance mode. Metadata is
matched by the full BPF pin path, so truncated or duplicate kernel map names do
not lose the type, capacity, or map ID.

The red `EVENTS SUPPRESSED` badge refers to packet records; socket notifications
can still arrive. Socket notifications are event history, not current listener
state; TCP4/TCP6 identify the address family. The kernel tracepoint also observes
other network namespaces, and these records do not identify the namespace or
prove which current service owned the event. Distinct events remain visible;
replaying the same relay event does not add another row. A new relay session
clears the old retained window so notices from an earlier helper generation do
not linger after an upgrade. With recording enabled, Recent events shows packet time,
PASS/DROP, protocol, source address/port, destination port and service, plus the
reason when space permits.
The full Events page also shows destination address, ingress interface index,
recorded packet length and reason details. The standard path records new TCP
SYN allows, drops and selected SYN cookie results; established TCP passes and
normal UDP passes are not a per-packet log. Custom handlers may have different
event coverage. The service label uses current discovered endpoints, matched by
protocol, destination address and port. `unknown`/`ambiguous` avoid guessing an
owner; `port:name` is only a services-database label for an active port. These
labels are current inventory, not historical ownership. Service inventory and
authorization decisions remain available in Ports and Audit independently of
packet recording.

### Interpreting totals, samples, and health

Packet totals come from dedicated BPF counters. Event lists and source rankings
are bounded, potentially lossy samples, not full traffic or attacker attribution.
The health page separates BPF event loss, relay queue loss, and truncated replay.
Cookie ACK validation and successful TC handoff do **not** prove application
acceptance. These changes do not enable SYN cookies or alter exposure grants.

### GeoIP and further source documentation

GeoIP is disabled by default and uses local MMDB files only. Install the
`geoip` extra in the Python environment used by `axdp tui`, set `[geoip]` with
local `country_db` and `asn_db` paths, and restart the TUI after replacing the
databases. There is no online lookup or automatic database download.

See [GeoIP configuration](Configuration-Reference#geoip), the
[architecture reference](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/architecture.md), and the
[event decoder](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/auto_xdp/telemetry/events.py)
for observation boundaries and the v1/v2 event format.

## Relay service and missing observations

For an XDP installation where the packet relay is expected but the TUI reports
a missing socket, inspect or restart the relay:

```bash
sudo systemctl restart auto-xdp-relay
sudo systemctl status auto-xdp-relay
sudo ls -l /var/run/auto_xdp/pkt_events.sock
```

Use `rc-service auto-xdp-relay restart` on OpenRC. Check `axdp under-attack`
before diagnosing missing packet records; suppression is described above.

The nftables fallback does not provide the XDP ring buffer, BPF map inventory,
or XDP packet-event stream. Restarting a relay cannot create those XDP-only
resources on a host using the fallback backend.

## Unix socket protocol

The default socket is `/var/run/auto_xdp/pkt_events.sock`, a Unix stream socket
carrying one JSON object per line. A current relay sends a `history` message and
`telemetry_status` to a newly connected client, then streams live `event` and
`port_change` messages plus periodic status updates.

History is bounded by retention time, event count, and serialized message size.
Its `events` array contains the available replay, `available_events` reports the
retained count before replay limits, and `truncated` indicates omitted records.
`session_id` identifies a relay generation; events also carry `seq`, allowing
clients to avoid counting replayed records twice. A new session replaces the
previous observation window.

Packet-event example (illustrative values):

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
  "reason_id": 11,
  "reason_category": "rate",
  "reason_detail": "Source group SYN allowance exhausted for this port",
  "event_version": 2,
  "ifindex": 2,
  "pkt_len": 74,
  "source_evidence": "unverified"
}
```

The decoder supports the legacy 48-byte packet record and the 64-byte version 2
record. Version 2 adds ingress interface index and recorded packet length;
legacy records leave those fields unknown. `ts_ns` is a kernel monotonic
nanosecond timestamp. The relay adds `seen_at` as a wall-clock receipt time,
along with `session_id` and `seq`. An `ALLOW` verdict or
`source_evidence="cookie_validated"` does not prove that an application accepted
a connection or authenticate the source.

Socket-state event (illustrative values):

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

These are listener transition notices, subject to the namespace and historical
ownership limits described above. They are not service authorization grants.

Minimal live-event client:

```python
import json
import socket

with socket.socket(socket.AF_UNIX, socket.SOCK_STREAM) as sock:
    sock.connect("/var/run/auto_xdp/pkt_events.sock")
    with sock.makefile("r") as stream:
        for line in stream:
            message = json.loads(line)
            if message.get("type") == "event":
                print(message["verdict"], message["reason"], message["src"], message["dport"])
```

This minimal example prints new packet events only. A client that also consumes
`history.events` should use `session_id` and `seq` for replay deduplication and
handle a new relay session. `telemetry_status` exposes packet-ring readiness,
queue loss, invalid records, disconnected clients, retained events, and queue
depth independently of the packet samples.

The relay uses a pidfile, restricts its directory/socket permissions, and checks
Unix peer credentials. The installer manages an `auto-xdp` group; add only
explicit monitoring users to that group and require a new login for membership
to take effect.

## Reason and counter reference

The following catalogue matches the release
[event decoder](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/auto_xdp/telemetry/events.py) and
[counter definitions](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/bpf/include/counters.h). Diagnostic counters
can overlap: never sum them to obtain packet or drop totals. The dedicated
`byte_counters` map supplies packet/byte totals; `pkt_counters` contains these
diagnostic counters. The CLI retains some historical display aliases for
compatibility, while the event stream uses the names below.

The old `TCP_ESTABLISHED`, `TCP_CT_MISS`, and concurrent-connection-limit labels
are not current counter names. `TCP_PASS` records packets passed by the main
TCP policy; unused legacy counter slots remain reserved rather than being
reassigned.

| ID | Reason/counter | Meaning |
|---:|---|---|
| 0 | `TCP_NEW_ALLOW` | New TCP SYN admitted; connection not yet established. |
| 1 | `TCP_PASS` | TCP packet passed the main policy. |
| 2 | `TCP_DROP` | TCP packet dropped; legacy event has no specific cause. |
| 3 | `UDP_PASS` | UDP packet admitted. |
| 4 | `UDP_DROP` | UDP packet dropped; legacy event has no specific cause. |
| 5 | `IPV4_OTHER` | IPv4 control or other protocol processing. |
| 6 | `IPV6_OTHER` | IPv6 control or other protocol processing. |
| 7 | `FRAG_DROP` | IP fragments are not admitted by this firewall. |
| 8 | `NON_IP` | Non-IP Ethernet traffic. |
| 10 | `ICMP_DROP` | ICMP echo request token bucket exhausted. |
| 11 | `SYN_RATE_DROP` | Source group SYN allowance exhausted for this port. |
| 12 | `UDP_RATE_DROP` | Source group UDP packet allowance exhausted for this port. |
| 13 | `UDP_GLOBAL_RATE_DROP` | Global untrusted UDP byte allowance exhausted. |
| 14 | `TCP_MALFORM_NULL` | TCP packet has no flags set. |
| 15 | `TCP_MALFORM_XMAS` | TCP FIN, PSH and URG flags are set together. |
| 16 | `TCP_MALFORM_SYN_FIN` | TCP SYN and FIN flags are set together. |
| 17 | `TCP_MALFORM_SYN_RST` | TCP SYN and RST flags are set together. |
| 18 | `TCP_MALFORM_RST_FIN` | TCP RST and FIN flags are set together. |
| 19 | `TCP_MALFORM_DOFF` | TCP header length is invalid or truncated. |
| 20 | `TCP_MALFORM_PORT0` | TCP source or destination port is zero. |
| 21 | `VLAN_DROP` | VLAN nesting exceeds the supported depth. |
| 22 | `SLOT_CALL` | Protocol handler dispatch attempted. |
| 23 | `SLOT_PASS` | Unhandled protocol passed by configured policy. |
| 24 | `SLOT_DROP` | Protocol rejected by slot or legacy tunnel policy. |
| 25 | `UDP_MALFORM_PORT0` | UDP source or destination port is zero. |
| 26 | `UDP_MALFORM_LEN` | UDP length is invalid or exceeds the received packet. |
| 27 | `BOGON_DROP` | Source address rejected by the configured bogon filter. |
| 29 | `SYN_AGG_RATE_DROP` | Source prefix aggregate SYN allowance exhausted. |
| 30 | `UDP_AGG_RATE_DROP` | Source prefix aggregate UDP byte allowance exhausted. |
| 31 | `HANDLER_BLOCK_DROP` | Source is temporarily blocked by a protocol handler. |
| 34 | `ABUSEIPDB_DROP` | Source matched the configured AbuseIPDB blocklist. |
| 35 | `PROFILE_UNAVAILABLE_DROP` | Required service protection profile is unavailable. |
| 36 | `PROFILE_ALLOW` | Packet admitted by the service protection profile. |
| 37 | `PROFILE_DROP` | Service protection profile rejected this packet. |
| 38 | `SYN_COOKIE_CHALLENGE` | SYN-cookie challenge processing started. |
| 39 | `SYN_COOKIE_SENT` | Cookie SYN-ACK returned with XDP_TX. |
| 40 | `SYN_COOKIE_VALID` | Cookie ACK validated; this does not prove application acceptance. |
| 41 | `SYN_COOKIE_INVALID` | ACK failed SYN-cookie validation. |
| 42 | `SYN_COOKIE_BUDGET_DROP` | Combined SYN-port and cookie-ACK budget drops. |
| 43 | `SYN_COOKIE_HELPER_ERROR` | Kernel SYN-cookie generation helper failed. |
| 44 | `SYN_COOKIE_TAILCALL_MISS` | SYN-cookie program absent; packet continued on the normal path. |
| 45 | `SYN_GUARD_SHED_ENTER` | Port entered SYN load-shedding state. |
| 46 | `PORT_NOT_AUTHORIZED` | Destination port is not authorized on this ingress interface. |
| 47 | `SYN_COOKIE_PORT_BUDGET_DROP` | SYN port guard refused: budget exhausted, shedding cooldown, or budget state unavailable. |
| 48 | `SYN_COOKIE_ACK_BUDGET_DROP` | Cookie ACK budget refused: source allowance exhausted or budget update failed. |
| 49 | `PACKET_TRUNCATED` | Packet is too short for the required protocol header. |
| 50 | `IP_HEADER_INVALID` | IPv4 header length is invalid. |
| 51 | `IPV6_EXTENSION_INVALID` | IPv6 extension chain is malformed or too deep. |
| 52 | `SYN_COOKIE_PACKET_INVALID` | Packet cannot be processed by the SYN-cookie handler. |
| 53 | `SYN_COOKIE_ADJUST_ERROR` | Packet resizing for the cookie reply failed. |
| 54 | `SYN_COOKIE_STATE_STORE_ERROR` | TCP option handoff state could not be stored; diagnostic only. |
| 55 | `TUNNEL_ENDPOINT_NOT_AUTHORIZED` | Outer IPv4 source is not an authorized 6in4 endpoint. |
| 56 | `EVENT_EMITTED` | Eligible packet events submitted to the ring buffer. |
| 57 | `EVENT_LOST` | Eligible packet events lost because ring buffer reservation failed. |
| 58 | `EVENT_SUPPRESSED` | Eligible packet events suppressed by the observability switch. |
| 59 | `SYN_COOKIE_HANDOFF_ATTEMPT` | TC found handoff state and validated its cookie ACK. |
| 60 | `SYN_COOKIE_HANDOFF_SUCCESS` | TC assigned the request socket; not application accept success. |
| 61 | `SYN_COOKIE_HANDOFF_NO_LISTENER` | Validated handoff candidate has no usable listening socket. |
| 62 | `SYN_COOKIE_HANDOFF_ERROR` | Request-socket conversion or assignment failed. |
| 63 | `GRE_VERSION_INVALID` | GRE version is unsupported. |
| 64 | `ESP_SPI_RESERVED` | ESP security parameter index is reserved. |
| 65 | `SCTP_PORT_NOT_AUTHORIZED` | SCTP destination port is not authorized. |
| 66 | `ICMP_REPLY_UNTRACKED` | Echo reply has no matching confirmed Linux conntrack request. |

Counter IDs are append-only. Reserved IDs are omitted above; diagnostic stages
overlap and must not be added together as packet totals.

## Low-level inspection

For the default XDP pin directory:

```bash
sudo bpftool map show pinned /sys/fs/bpf/xdp_fw/pkt_counters
sudo bpftool map dump pinned /sys/fs/bpf/xdp_fw/byte_counters
sudo bpftool map dump pinned /sys/fs/bpf/xdp_fw/tcp_whitelist
sudo bpftool map dump pinned /sys/fs/bpf/xdp_fw/tcp_port_policies
sudo bpftool map dump pinned /sys/fs/bpf/xdp_fw/endpoint_scopes
sudo bpftool map dump pinned /sys/fs/bpf/xdp_fw/xdp_runtime_cfg
```

`tcp_whitelist` stores structured public TCP endpoint policies;
`tcp_zone_whitelist` supplies interface-specific policies. `tcp_port_policies`
stores separate SYN rate controls. None alone describes the entire admission
decision: `endpoint_scopes` also limits address family, destination address and
ingress interface. Use [BPF maps](BPF-Maps-and-Low-Level-API) for the current ABI.

For the nftables fallback:

```bash
sudo nft list table inet auto_xdp
```

Manual map changes are temporary and may be repaired by the next reconciliation.
Use `axdp` for persistent policy changes; managed BPF maps and nftables rules are
derived runtime state.
