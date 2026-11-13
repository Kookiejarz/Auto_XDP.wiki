# Architecture and Packet Flow

Updated November 12, 2026 for [v26.11.12a](https://github.com/Kookiejarz/Auto_XDP/releases/tag/v26.11.12a).

## Component map

```text
Sockets / systemd / Docker or Podman publications
                       |
                       v
            Runtime endpoint observation
                       |
            Ownership + explicit grants + zones
                       |
                       v
             Policy reconciliation
                /              \
       XDP policy maps      Atomic nftables table
              |
NIC ingress -> XDP -> Linux networking / conntrack / application
              |                   |
              |             TC egress dispatcher -> optional handler
              v
      counters / event ring -> relay -> CLI / TUI
```

The full data contract is in the [source architecture reference](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/architecture.md).

## Control plane

A round uses one immutable configuration snapshot. Discovery supplies facts;
the policy compiler combines them with ownership, service grants, ingress zones
and required protection. The result contains endpoint targets, not a blanket
allowlist of every listening port.

The reconciler revokes old exposure before preparing dependent resources,
admits only ready targets, then cleans up unused resources. Failed revocation
blocks dependent work. Kernel readback distinguishes confirmed state, cached
execution records and unknown state. Discovery failure retains the previous
policy instead of applying an empty observation.

A dedicated notification receiver coalesces process/relay hints while the
worker owns discovery and policy writes. Relay changes can request immediate
reconciliation; process bursts are debounced. Periodic full reconciliation
repairs missed notifications and drift. This does not eliminate the delay
between a service change and its enforcement update.

## XDP ingress path

1. Validate Ethernet, supported VLAN nesting and IP headers.
2. Handle non-IP traffic separately; reject malformed IP, fragments and invalid
   transport structure before service admission.
3. Apply configured source/bogon and protocol checks.
4. For TCP/UDP, check the exact confirmed Linux conntrack tuple. A REPLY-direction
   match may pass without exposing a local ephemeral listener.
5. Service requests still need endpoint address/interface scope and a current
   authorization policy, even if their connection is already tracked.
6. Apply protocol-specific trust/ACL exemptions, rate limits, optional cookie
   challenges and required/custom handler checks.
7. Account for the terminal verdict and emit eligible, bounded packet records.

See [Security and rate limits](Security-Policies-and-Rate-Limits) for differences
between TCP and UDP ordering. Trust/ACL exemptions do not create grants.

### Endpoint maps

Public TCP admission uses `tcp_whitelist`, an array of structured endpoint
policies containing allow, profile and generation fields. Public UDP/SCTP use
port-indexed allow values. TCP/UDP zone maps add interface-specific policies.
`endpoint_scopes` checks address family, destination address and ingress
interface. SYN/UDP rate-policy maps are separate from these admission maps.

### Other protocols

ICMP errors, Neighbor Discovery and echo requests have dedicated handling;
optional Echo Reply protection uses a kernel conntrack kfunc. IPv4 protocol 41
checks authorized tunnel endpoints. GRE/ESP/SCTP use protocol handlers; the
built-in SCTP handler is stateless and requires endpoint admission.

## Stateful return traffic

Linux conntrack is the TCP/UDP transport-state authority. XDP uses lookup/release
kfuncs and does not create or refresh conntrack entries. A confirmed REPLY tuple
can match the first UDP reply or TCP SYN-ACK before SEEN_REPLY/ESTABLISHED is set.
Service traffic in ORIGINAL direction still traverses endpoint authorization.

Startup activates namespace-local conntrack through the owned
`inet auto_xdp_conntrack` nftables table, which contains an output counter and
no packet verdict. The current lookup uses conntrack zone 0 in the ingress
network namespace. NOTRACK, other zones and separately tracked namespaces do
not receive this exception. Host SNAT reply tuples are supported; arbitrary
cross-namespace/container routing requires correct, verified hook placement.

`tc_egress_dispatch.o` routes server responses to optional service handlers.
Its bounded flow cache contains service-routing metadata, not independent
transport state or authorization. Minecraft uses that hook to observe server
progress; its proof records are tied to full policy/profile generations.
The old `tc_flow_track.o` and custom TCP/UDP conntrack-map design are obsolete.

## nftables backend

The fallback compiles endpoint scope and supported policy into one atomic nft
transaction. Failed validation leaves the prior table intact. It does not
supply XDP ring-buffer events, BPF map inventory or custom BPF handlers.
Endpoints requiring XDP-only profiles or SYN-cookie protection remain closed
when the fallback cannot supply them.

## Transactional update and recovery

XDP candidates and rollback generations are verified before replacement.
An unresolved attachment prevents unsafe fallback. Installed files use
immutable release generations and an atomic `current` symlink; the install
transaction records enough state for interrupted-switch recovery.

Compatible handler replacement reuses versioned private maps and verifies its
XDP/optional TC entries. Incompatible state contracts retain the old handler;
explicit unload discards private state. The two-hook switch is not atomic.
See [Architecture decisions](Architecture-Decisions), [Handler SDK](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/handlers/README.md)
and [Uninstall and recovery](Uninstall-and-Recovery).
