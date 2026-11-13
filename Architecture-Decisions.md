# Architecture Decisions

Updated November 12, 2026 for [v26.11.12a](https://github.com/Kookiejarz/Auto_XDP/releases/tag/v26.11.12a).

These records explain the current implementation choices and their limits.
They do not claim to reconstruct every original design discussion. Detailed
contracts live in the [architecture reference](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/architecture.md) and
[Handler SDK](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/handlers/README.md).

## Explicit grants are separate from discovery

A listening socket is evidence of a service, not authorization. The controller
combines live endpoints with ownership, a zone/protocol/port grant and required
protection. A wildcard bind, service-name catalogue entry, trusted source or
handler cannot create exposure. Unknown or incompatible shared ownership stays
closed. This adds policy setup but avoids automatically exposing new listeners.

## Port arrays coexist with endpoint scope and zone maps

Public admission uses 65536-entry arrays indexed by port. TCP values are
structured endpoint policies with profile and generation fields; UDP/SCTP
values are simple allow flags. Interface-specific TCP/UDP hash maps and the
address/interface `endpoint_scopes` map preserve the richer authorization model.

Direct indexing gives a predictable public-port lookup with fixed allocation.
It does not make a bare port write a complete policy update. Separate hash maps
hold TCP/UDP rate settings. See [BPF maps](BPF-Maps-and-Low-Level-API).

## Per-port rate state uses map-in-map

`syn4`, `syn6`, `udprt4` and `udprt6` use port-indexed outer arrays with LRU
hash inner maps. A busy port cannot evict per-source state from another port's
inner map. Memory grows with configured rate-limited ports.

Inner metadata must match the compiled template: 16384 IPv4 and 4096 IPv6
entries. Arbitrary runtime sizes are rejected; the previous dynamic-capacity
examples do not apply. LRU eviction still exists within each port's map.

## Linux owns TCP/UDP transport state

XDP queries Linux conntrack for confirmed reply tuples. It does not maintain a
parallel transport-state table, refresh Linux timeouts or emulate TCP teardown.
This avoids divergent custom connection state but requires working kernel
lookup/release kfuncs and namespace-local conntrack activation.

Only REPLY-direction matches receive the outgoing-reply exception. ORIGINAL
service traffic still requires current authorization. The current ABI is limited
to conntrack zone 0 in the ingress namespace. TC's handler-routing cache is not
a transport-state replacement. See [Stateful return traffic](Architecture-and-Packet-Flow#stateful-return-traffic).

## Optional protocol logic uses handlers

BPF tail calls separate protocol slots, TCP/UDP port handlers and required
service profiles. A service handler can also have a TC egress entry and private
versioned maps. Compatible replacement preserves that state; incompatible
contracts reject the replacement. The XDP/TC switch is verified and rollback
is supported, but publication across hooks is not atomic.

Modularity limits the core program's complexity. It also requires explicit ABI,
map-ownership and terminal-counter contracts. Loading arbitrary external code
does not imply complete accounting or correct protocol validation.

## nftables applies the same authorization intent

Both backends receive approved endpoint targets. nftables uses an atomic table
transaction for supported policy; it does not reproduce XDP-specific handlers,
packet samples or driver-hook performance. Required protection that cannot be
provided leaves the affected endpoint closed.

This allows compatibility without silently broadening a protected service's
policy. Backend cutover verifies the candidate and preserves the previous
protection when the transition cannot be completed safely.

## Reconciliation separates intent from verified state

Desired policy, planned operations, successful writes, cached records and kernel
readback are different facts. Reconciliation orders revocation, preparation,
admission and cleanup; missing or unreadable evidence remains unknown.
Notifications prompt work but never authorize endpoints. Periodic reconciliation
repairs missed events, and concurrent hints request a follow-up round.

This makes failures explainable while acknowledging a finite detection/apply
window. No UI status alone proves instantaneous enforcement.

## Observability is bounded and cannot authorize traffic

Dedicated per-CPU counters provide totals. Event rings, relay queues and retained
client windows provide lossy samples with separate health diagnostics. A traffic
record, cookie validation or TC handoff does not prove application acceptance.
Under-attack mode suppresses packet records while enforcement and counters
continue. See [Monitoring and telemetry](Monitoring-and-Telemetry).

## Updates preserve recoverable generations

Installed files and BPF resources use candidate/committed/rollback generations.
Compatible program and map layouts are verified together before cutover. An
interrupted install can restore the previous `current` target; unresolved
cleanup retains recoverable state instead of claiming success.
