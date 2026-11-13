# Operations and Troubleshooting

Updated November 12, 2026 for [v26.11.12a](https://github.com/Kookiejarz/Auto_XDP/releases/tag/v26.11.12a).

## First-response checklist

Run these before changing anything:

```bash
sudo axdp status
sudo axdp backend
sudo axdp ports
sudo axdp stats
sudo cat /etc/auto_xdp/runtime-state.json
sudo cat /etc/auto_xdp/machine-state.json
```

Then collect service logs:

```bash
sudo journalctl -u xdp-port-sync -u auto-xdp-relay -n 200 --no-pager
```

For OpenRC, inspect `rc-service ... status` and the distribution's service logs.

## A service is listening but unreachable

Inspect observation, authorization and actual backend state separately:

```bash
sudo ss -lntup
sudo axdp discover
sudo axdp exposure
sudo axdp explain tcp/443
sudo axdp grants
sudo axdp backend
```

1. Use the real protocol and port in `explain`. Confirm the observed owner and
   bind address; a listening socket alone does not authorize access.
2. Confirm a matching subject/zone/port grant and that enforcement is enabled.
3. Check discovery exclusions and whether a named zone interface exists.
4. Inspect required profiles or SYN-cookie protection. An unavailable required
   XDP feature keeps its endpoints closed, including on fallback.
5. Check TUI event reasons and counters. Unknown/unreadable backend state is
   not evidence that a requested change has been applied.
6. Test a new connection from another host; also inspect cloud firewalls,
   other local rules, routing and the application.

To intentionally authorize a service, use its actual discovered unit and port,
for example `sudo axdp allow nginx.service tcp/443 --zone public` for an already
configured HTTPS listener. Remove that grant with the matching `axdp deny`
command when it is no longer intended. The old permanent-port commands do not
apply to this release. Trust and ACLs do not open ungranted endpoints.

## A private listener is being exposed

Inspect `axdp exposure`, `axdp grants` and the listener's bind address. Remove
any unintended public grant with `axdp deny` and verify the resulting backend
state. A broad wildcard listener still needs explicit authorization.

Discovery exclusions can additionally keep a local listener out of inventory:

```bash
sudo axdp exclude port add 3306
sudo axdp exclude src add 10.0.0.0/8
```

`exclude src` refers to the local bind address, not the remote client. It does
not classify `0.0.0.0` as a private-only bind. Use the correct service grant,
zone and bind address; an ACL match by itself does not deny other sources that
qualify for the normal public-service path.

## XDP fell back to nftables

```bash
sudo axdp backend
uname -r
sudo mount | grep ' /sys/fs/bpf '
command -v bpftool clang tc nft
```

For XDP unavailability or activation failures, inspect:

- missing XDP conntrack lookup/release kfuncs, conntrack activation, or required map-in-map support;
- BPF creation denied by privileges, lockdown, container policy, or LSM;
- missing BPF object or required pinned map;
- verifier rejection on the current kernel/toolchain;
- NIC/driver cannot attach native XDP and generic mode is disallowed;
- the required TC dispatcher or optional protection hook cannot be installed or verified.

A kernel version alone is not a compatibility guarantee. Permission, resource,
configuration and unclassified attachment failures block automatic fallback.
See [Compatibility and protection](Compatibility-and-Protection-Details).

Use `bash setup_xdp.sh --dry-run` and reinstall with logs. Do not manually detach a healthy fallback until the XDP cause is understood.

## XDP program disappeared after a link bounce

The launcher verifies every configured interface and reattaches the pinned program when possible:

```bash
sudo axdp restart
sudo axdp backend
ip -d link show dev eth0
tc filter show dev eth0 egress
```

If `tc` restoration fails while XDP remains attached, backend selection aborts rather than creating an unsafe mixed state.

## Configuration change did not apply

Direct file saves are not watched automatically:

```bash
sudo axdp restart
sudo journalctl -u xdp-port-sync -n 100 --no-pager
```

An invalid TOML reload retains the previous configuration. Validate syntax with Python 3.11+:

```bash
python3 -c 'import tomllib; tomllib.load(open("/etc/auto_xdp/config.toml", "rb"))'
```

On Python 3.10, use the installed `tomli` module instead.

## Unexpected rate-limit drops

Match the counter to its layer:

- `SYN_RATE_DROP`: per source.
- `SYN_AGG_RATE_DROP`: source prefix.
- `PORT_NOT_AUTHORIZED`: endpoint policy or scope is missing.
- `PROFILE_UNAVAILABLE_DROP`: required protection is unavailable.
- `SYN_COOKIE_PORT_BUDGET_DROP`, `SYN_COOKIE_ACK_BUDGET_DROP`: optional cookie budgets.
- `UDP_RATE_DROP`, `UDP_AGG_RATE_DROP`, `UDP_GLOBAL_RATE_DROP`: corresponding UDP layers.

Check the owning process and `/etc/services` name shown by `axdp ports`. Adjust the narrow process/service override instead of globally disabling protection. NAT gateways may require less aggressive prefix grouping. The historical
concurrent-connection counters are not current controls; use the
[reason catalogue](Monitoring-and-Telemetry#reason-and-counter-reference).

## TUI has no live events

```bash
sudo axdp under-attack
sudo systemctl status auto-xdp-relay
sudo ls -ld /var/run/auto_xdp
sudo ls -l /var/run/auto_xdp/pkt_events.sock
sudo journalctl -u auto-xdp-relay -n 100 --no-pager
```

Under-attack mode intentionally suppresses packet records. The nftables
fallback has no XDP packet stream; restarting the relay cannot create one. If the relay is missing after an upgrade, rerun `bash setup_xdp.sh --force` to install its service.

## AbuseIPDB is not blocking

- Confirm XDP is active; the integration is XDP-only.
- Confirm `[abuseipdb].enabled = true`.
- Wait for the first fetch or inspect debug logs.
- Confirm outbound HTTPS/DNS access to the configured base URL.
- Remember that trusted CIDRs bypass the blocklist.
- Only IPv4 entries are supplied.

An empty or failed refresh intentionally leaves the previous map and never activates an empty new policy.

## Inspect pins and rules safely

```bash
sudo find /sys/fs/bpf/xdp_fw -maxdepth 1 -type f -print
sudo bpftool prog show pinned /sys/fs/bpf/xdp_fw/prog
sudo bpftool map show
sudo nft list table inet auto_xdp
```

Do not delete pins, detach XDP, or flush the nft table during ordinary diagnosis. Those actions can remove protection and complicate rollback.

## Collect a useful bug report

Include:

- Auto XDP release/commit and `readlink -f /usr/local/lib/auto_xdp/current`;
- distribution, kernel, architecture, init system, and NIC/driver;
- `axdp backend`, redacted config, and relevant service logs;
- exact source/destination/protocol and expected versus actual verdict;
- verifier log or packet capture when applicable;
- whether nftables reproduces the behavior.

Never post secrets or private infrastructure details. Report firewall bypasses and privilege/security issues through GitHub Private Vulnerability Reporting, not a public issue.

