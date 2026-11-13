# Installation, Upgrade, and Compatibility

Updated November 12, 2026 for [v26.11.12a](https://github.com/Kookiejarz/Auto_XDP/releases/tag/v26.11.12a).

## Requirements

| Item | Requirement |
|---|---|
| Operating system | Linux |
| Supported distributions | Debian/Ubuntu, Fedora/RHEL, openSUSE, Arch, or Alpine |
| Python | 3.10+ |
| XDP kernel capability | XDP conntrack lookup/release kfuncs, per-port map-in-map support, and successful loading of the project's BPF programs |
| nftables | Required for the fallback backend and namespace-local conntrack activation on XDP |
| Init system | systemd or OpenRC |
| Privileges | Root or `sudo` access; when started as a normal user, the installer invokes `sudo` when needed |

Supported package managers are `apt-get`, `dnf`/`yum`, `zypper`, `pacman`, and `apk`. The installer checks or installs clang/LLVM, libbpf headers, bpftool, iproute2 and `tc`, nftables, Python, psutil, curses, curl, tar, and build tools.

The installer and runtime verify actual kernel capabilities before XDP activation. A kernel version alone is not a compatibility guarantee: the older 5.8/5.10 baselines do not establish support for the current conntrack kfuncs. Optional protection can have additional requirements; see [Compatibility and Protection Details](Compatibility-and-Protection-Details), including the RHEL repository notes and SYN-cookie requirements.

## Install the latest release

Check [GitHub Releases](https://github.com/Kookiejarz/Auto_XDP/releases/latest) first. The latest published release checked on November 12, 2026 is `v26.11.12a`:

```bash
(
  set -e
  AUTO_XDP_VERSION=v26.11.12a
  auto_xdp_tmp=$(mktemp -d)
  trap 'rm -rf "$auto_xdp_tmp"' EXIT
  curl --proto '=https' --proto-redir '=https' --tlsv1.2 -sSfL \
    "https://github.com/Kookiejarz/Auto_XDP/archive/refs/tags/${AUTO_XDP_VERSION}.tar.gz" \
    | tar -xz -C "$auto_xdp_tmp" --strip-components=1
  cd "$auto_xdp_tmp"
  bash setup_xdp.sh
)
```

The project deliberately rejects an unqualified direct `curl | bash` path. Downloading a tagged archive lets the complete source tree be staged and validated before privilege escalation.

## Install from source

```bash
git clone https://github.com/Kookiejarz/Auto_XDP.git
cd Auto_XDP

# Preview the detected environment, packages, and planned actions
bash setup_xdp.sh --dry-run

# Automatically select active host ingress interfaces
bash setup_xdp.sh
```

The preview does not install packages, download files, or change the host. Final interface selection and kernel/BPF checks take place during installation and activation. To print only the detected distribution, package manager, and init system:

```bash
bash setup_xdp.sh --check-env
```

To select one or more interfaces explicitly:

```bash
# Protect explicit interfaces
bash setup_xdp.sh eth0
bash setup_xdp.sh eth0 eth1
```

To discover all eligible active host ingress interfaces:

```bash
bash setup_xdp.sh --all-interfaces
```

Automatic discovery, including `--all-interfaces`, still excludes loopback, veth, dummy, ifb, netkit, and unsupported non-Ethernet links, and respects `interfaces.exclude`. Bridges, including Docker/CNI bridges, remain candidates. See [interface selection](#interface-and-xdp-mode-selection) below for persistent settings.

To select a veth or other excluded virtual Ethernet interface explicitly, add `--allow-container-interfaces` or set `interfaces.allow_container = true`:

```bash
bash setup_xdp.sh --allow-container-interfaces veth0
```

Loopback is never attachable. TUN, WireGuard, and other unsupported non-Ethernet links are still rejected with this flag.

## Installer options

| Option | Meaning |
|---|---|
| `--check-update` | Compare installed/local files with GitHub by SHA-256 and offer an update. |
| `--force` | Skip replacement/update confirmations. |
| `--check-env` | Print detected distro, package manager, and init system, then exit. |
| `--dry-run` | Print planned actions without changing the host. |
| `--all-interfaces` / `-a` | Discover all eligible active host ingress interfaces, applying type and configured exclusions. |
| `--allow-container-interfaces` | Permit explicitly included veth and other excluded virtual Ethernet interfaces; does not bypass non-Ethernet or loopback restrictions. |

## What installation does

1. Acquires `/run/auto_xdp/install.lock` and repairs an interrupted transaction when possible.
2. Detects the distribution, package manager, init system, and target interfaces.
3. Preserves an existing `/etc/auto_xdp/config.toml`, or creates it on first install.
4. Compiles XDP, `tc`, socket-state tracepoint, and supported built-in handler objects in staging; optional objects depend on kernel capabilities.
5. Builds an immutable `/usr/local/lib/auto_xdp/releases/<generation>` and validates shell, Python, and BPF map ABI contracts.
6. For an enforcing configuration, creates a candidate BPF pin generation, pre-seeds approved listener policy and active TCP state, then switches XDP and `tc` attachments. Fresh installs default to audit mode and defer firewall activation until `axdp enable`.
7. If XDP is unavailable and fallback is allowed, builds and atomically validates an nftables policy before switching.
8. Installs and starts `xdp-port-sync` and `auto-xdp-relay` under systemd or OpenRC.
9. Commits the generation only after backend and policy checks pass; otherwise it preserves or restores the previous protection.

Discovery does not authorize a listener. Before enabling enforcement, approve the services you want to expose and inspect their audit decisions. On a remote host, approve the actual SSH service and port first. Follow [First run](Home#first-run) for the commands; approving a service does not install, configure, or start it.

## Interface and XDP mode selection

The `[interfaces]` table controls persistent selection:

- `mode = "auto"`: discover eligible UP host ingress interfaces using kernel link types.
- `include = ["eth0", "eth1"]`: use an explicit stable list.
- `exclude = ["eth1"]`: omit interfaces managed elsewhere.
- `allow_container = false`: reject explicit selection of veth, dummy, ifb, and netkit. Setting it to `true` permits explicit selection; these types remain excluded from automatic discovery.
- `xdp_mode = "auto"`: prefer generic XDP on explicitly selected veth; on other interfaces, retry the last verified mode or try native first. Try the alternate mode only for recognized mode/driver limitations or a verified conflict with the active mode.
- `xdp_mode = "native"` or `"generic"`: require that mode on every selected interface.

Loopback and unsupported non-Ethernet links cannot be selected. Bridges, bonds, VLANs, TAP, and unknown Ethernet types remain automatic candidates; interface names do not determine eligibility or trust. Add container bridges to `interfaces.exclude` if they should remain outside this installation. Interface inventory failures abort automatic selection.

The runtime reports newly discovered eligible interfaces as degraded coverage but does not attach XDP to them automatically. Rerun the installer to refresh selection. Reload keeps the active XDP mode; changing between native and generic requires a full `axdp disable` / `axdp enable` cycle, which temporarily disables filtering. See [Interface selection, XDP modes, and reloads](Compatibility-and-Protection-Details#interface-selection-xdp-modes-and-reloads) for details.

Per-interface mode, program ID, and `tc` egress state are stored in `machine-state.json`. The active backend, overall mode, generation, fallback reason, and health are stored in `runtime-state.json`.

## Backend selection

`[daemon].preferred_backend` accepts:

- `auto`: reuse the committed backend when available; otherwise try XDP and then nftables when fallback is allowed.
- `xdp`: require XDP; activation failures do not automatically fall back to nftables.
- `nftables`: use nftables directly.

XDP availability checks privileges, bpffs, required objects/maps, map-in-map support, conntrack support, and attachment health. Permission, resource, configuration, and unclassified attachment errors block automatic fallback. Endpoints requiring an XDP-only protection profile remain closed if that protection is unavailable; fallback does not silently remove their requirements.

During a change to nftables, the complete candidate table is installed and verified before XDP is detached. If cutover fails, the current protection is retained. Verify the active backend and health with `sudo axdp backend`.

## Verify installation

```bash
sudo axdp status
sudo axdp backend
sudo axdp ports
sudo axdp stats
```

systemd:

```bash
systemctl status xdp-port-sync auto-xdp-relay
journalctl -u xdp-port-sync -u auto-xdp-relay --since today
```

OpenRC:

```bash
rc-service xdp-port-sync status
rc-service auto-xdp-relay status
```

## Upgrade

Before moving from a legacy release, back up `/etc/auto_xdp` and review the
[configuration migration notes](Configuration-Reference#legacy-configuration).
Nonempty `permanent_ports` settings must become explicit service grants. Old
module namespaces must move to `[modules.icmp]` and `[modules.syncookie]`.
Do not copy only the Python files: BPF objects, map layouts, handlers and the
controller must be upgraded together through the installer.

A fresh installation defaults to audit mode. For an existing installation,
inspect its mode, discover the actual SSH service and approve required access
before enabling the new policy. See [First run](Home#first-run).

```bash
sudo axdp check-update
sudo axdp check-update --force
```

`check-update` compares with the repository source and is not a tagged-release
pin. To stay on a chosen release, download its tagged archive as above.
Reinstall from that archive or a reviewed checkout:

```bash
bash setup_xdp.sh --force
```

Updates use immutable generations and an atomic `current` symlink. The install transaction records the previous generation, candidate generation, and switch phase. If startup detects an interrupted switch, it attempts to restore the previous `current` target.

Existing `config.toml` is preserved. Missing supported keys use code defaults,
but rejected legacy settings still require migration; preserving a file does
not make its old policy compatible. Compare it with the
[current sample](https://github.com/Kookiejarz/Auto_XDP/blob/v26.11.12a/auto_xdp/default_config.toml) and review the
audit explanation before enabling enforcement.

## Inspect the installed generation

```bash
readlink -f /usr/local/lib/auto_xdp/current
sudo axdp backend
sudo cat /etc/auto_xdp/runtime-state.json
sudo cat /etc/auto_xdp/machine-state.json
```

