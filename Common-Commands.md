# Common commands

Migrated from the current working-source README on November 8, 2026. This guide may include changes not yet available in a published release.

```bash
# Show the active backend and its health
sudo axdp backend

# List ports allowed by the current policy
sudo axdp ports

# Inspect runtime ownership and grant decisions without changing the firewall
sudo xdp-port-sync --mode audit --explain

# Show packet counters
sudo axdp stats

# Open the live terminal interface
sudo axdp tui
```

All persistent policy changes go through `axdp`; BPF maps and the managed
nftables table are derived runtime state. Use `sudo axdp deny SERVICE PROTO/PORT`
to remove a grant and `sudo axdp disable` to detach the managed data plane while
continuing service discovery in audit mode.

A quick check of service-aware synchronization:

```bash
sudo axdp ports
python3 -m http.server 8080 &
sudo xdp-port-sync --mode observe --explain
kill %1
```

Port 8080 is reported as an unapproved endpoint unless its process is mapped by a matching subject grant. See `architecture.md` in the same working-source checkout for the policy format and the legacy compatibility boundary.

Use `axdp --help` from your installed version for its complete command list.
