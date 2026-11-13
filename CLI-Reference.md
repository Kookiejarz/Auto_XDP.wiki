# CLI Reference

Updated November 12, 2026 for [v26.11.12a](https://github.com/Kookiejarz/Auto_XDP/releases/tag/v26.11.12a).

`axdp` is the installed administration entry point. With no subcommand it runs
`axdp stats`. Changes to policy, services, kernel programs and firewall state
require root. Use `axdp --help` for the installed wrapper's command list.

## First-run authorization

```bash
sudo axdp discover
sudo axdp allow ssh.service tcp/22 --zone public
sudo axdp allow nginx.service tcp/443 --zone public
sudo xdp-port-sync --mode audit --explain
sudo axdp enable
```

Use real service names and ports from discovery. Grants do not install, start
or configure applications. Fresh installs remain in audit mode until enabled.

```bash
sudo axdp grants
sudo axdp exposure
sudo axdp explain tcp/443
sudo axdp deny nginx.service tcp/443 --zone public
```

`allow`/`deny` also accept a discovered Docker target as `docker:CONTAINER_ID`.
`--profile minecraft` attaches optional Minecraft Java protection to an approved
TCP service. The profile needs XDP; its endpoints stay closed if unavailable.

## Status and monitoring

| Command | Purpose |
|---|---|
| `axdp status` | Service status. |
| `axdp backend` | Active backend, interface coverage, attachments and health. |
| `axdp ports [--watch] [--interval 2]` | Current TCP/UDP port inventory. |
| `axdp discover` / `axdp exposure` | Runtime endpoints and authorization decisions. |
| `axdp explain tcp/443` | Explain a specific endpoint. |
| `axdp stats --watch --rates --interval 2` | Repeated counters and traffic rates. |
| `axdp watch` | Shorthand for `stats --watch`. |
| `axdp tui` | Live terminal interface. See [screenshots](Monitoring-and-Telemetry#screenshots). |

The historical `axdp conntrack` command is not part of this release. TCP/UDP
transport state belongs to Linux conntrack; use [the packet-flow guide](Architecture-and-Packet-Flow#stateful-return-traffic)
for its scope and limits.

## Activation and service control

| Command | Effect |
|---|---|
| `axdp mode` | Show the configured mode. |
| `axdp enable` / `axdp mode enforce` | Validate and activate enforcement. |
| `axdp disable [audit|observe]` | Detach the managed data plane and continue discovery. |
| `axdp start`, `restart`, `status` | Manage the installed controller/relay services. |
| `axdp stop` | Stop the controller; active filtering remains installed. |
| `axdp sync` | Run one synchronization pass using the configured policy. |

Stopping the controller is different from disabling protection. A direct
`policy mode` configuration change alone is not a substitute for the wrapper's
activation/detachment workflow. Prefer `enable`, `disable`, or `mode` above.

## Approval requests

```bash
sudo axdp approval list --status pending
sudo axdp approval history
sudo axdp approval request web public tcp 443 \
  --systemd-unit nginx.service --reason 'HTTPS service'
```

The returned request ID is used with `axdp approval approve ID`,
`axdp approval reject ID --reason TEXT`, or `axdp approval revoke ID`.
A pending request does not authorize traffic. `axdp policy grants` lists grants;
`axdp grants` is the wrapper shorthand. `axdp approval-api` exposes the local,
root-only Unix-socket management API.

## Configuration, trust and ACLs

```bash
sudo axdp config show
sudo axdp config init
sudo axdp log-level info
sudo axdp under-attack on
sudo axdp trust list
sudo axdp acl list
sudo axdp exclude list
```

Additional forms:

| Command | Meaning |
|---|---|
| `axdp trust add CIDR [LABEL]` / `trust del CIDR` | Change trusted source ranges. |
| `axdp acl add tcp CIDR PORT...` / `acl del tcp CIDR` | Change a protocol/CIDR rule; `udp` is also supported. |
| `axdp exclude port add PORT...` / `exclude port del PORT...` | Change discovery port exclusions. |
| `axdp exclude src add CIDR...` / `exclude src del CIDR...` | Change local bind-address exclusions. |
| `axdp under-attack off` | Resume eligible XDP packet records. |

Trust and ACLs do not open ungranted endpoints. ACL matches bypass selected
mitigation checks; they do not by themselves deny every nonmatching source.
The removed `axdp permanent` commands must be replaced with service grants.

## Handlers and modules

```bash
sudo axdp handler list --json
sudo axdp handler config icmp
sudo axdp handler apply icmp --set enabled=true
sudo axdp slot list
sudo axdp port-handler list
```

Use `handler install PATH`, `handler config NAME --set KEY=VALUE`, and
`handler apply NAME` for local modules. Protocol slots support `slot load gre`,
`slot load PROTO PATH`, and `slot unload PROTO`. Custom port handlers use
`port-handler load tcp|udp PORT PATH` and `port-handler unload tcp|udp PORT`.
Loading a handler does not create an exposure grant. See [Custom BPF handlers](Custom-BPF-Handlers).

## Updates and uninstall

```bash
sudo axdp check-update
sudo axdp uninstall
```

`check-update --force` skips update confirmation. It follows repository source;
use a tagged archive when a fixed release is required. `uninstall` removes the
installation and its configuration. See [Installation and upgrades](Installation-and-Upgrade)
and [Uninstall and recovery](Uninstall-and-Recovery) before changing a remote host.
