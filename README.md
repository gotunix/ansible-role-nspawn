# Ansible Role — systemd-nspawn Containers on Debian

A reusable Ansible role for provisioning and managing **systemd-nspawn** containers on Debian hosts.

## What It Does

1. **Installs prerequisites** — `systemd-container`, `debootstrap`, `bridge-utils`
2. **Sets up host-side NAT networking** — IP forwarding, networkd config with masquerade and DHCP (when using `veth` mode)
3. **Bootstraps a Debian rootfs** via `debootstrap` (idempotent — skips if it already exists)
4. **Configures the container** — hostname, DNS, root password, extra packages, networkd
5. **Templates a `.nspawn` unit** — networking, bind mounts, capabilities, environment
6. **Enables & starts** the `systemd-nspawn@<name>` service

## Quick Start

```bash
# 1. Edit inventory with your Debian host(s)
vim inventory.ini

# 2. Run the playbook
ansible-playbook -i inventory.ini site.yml

# 3. Override defaults on the fly
ansible-playbook -i inventory.ini site.yml \
  -e nspawn_name=webserver \
  -e nspawn_release=bookworm
```

## Multiple Containers

Use `multi-containers.yml` as a starting point — it loops `include_role` to create several containers in one run:

```bash
ansible-playbook -i inventory.ini multi-containers.yml
```

## Variables

| Variable | Default | Description |
|---|---|---|
| `nspawn_name` | `debian-container` | Container name |
| `nspawn_base_path` | `/var/lib/machines` | Root filesystem storage path |
| `nspawn_release` | `bookworm` | Debian release |
| `nspawn_mirror` | `http://deb.debian.org/debian` | APT mirror for debootstrap |
| `nspawn_packages` | `[systemd, dbus, openssh-server]` | Packages installed inside the container |
| `nspawn_root_password` | `changeme` | Initial root password |
| `nspawn_network` | `veth` | `veth` (NAT), `host`, or `bridge` |
| `nspawn_bridge` | `br0` | Bridge name (when network=bridge) |
| `nspawn_ip_forward` | `true` | Enable IP forwarding on the host |
| `nspawn_nat_subnet` | `192.168.163.0/24` | Subnet for container veth interfaces |
| `nspawn_nat_gateway` | `192.168.163.1` | Gateway address on the host side |
| `nspawn_nat_dns` | `[1.1.1.1, 8.8.8.8]` | DNS servers pushed to containers |
| `nspawn_nat_masquerade` | `true` | Enable IPMasquerade in networkd config |
| `nspawn_bind_mounts` | `[]` | List of `{src, dest, ro}` dicts |
| `nspawn_capabilities` | `[]` | Extra Linux capabilities |
| `nspawn_environment` | `{}` | Environment variables |
| `nspawn_boot` | `true` | Boot full init in the container |
| `nspawn_enable` | `true` | Enable on host boot |
| `nspawn_start` | `true` | Start immediately after provisioning |

## Networking

The role supports three network modes, set via `nspawn_network`:

### `veth` (default) — NAT

Creates a private veth pair for the container, NAT'd through the host. The role automatically:

- Enables IP forwarding (`net.ipv4.ip_forward = 1`)
- Deploys a `systemd-networkd` config matching `ve-*` interfaces
- Enables `IPMasquerade=both` for outbound NAT
- Runs a DHCP server so containers get IPs automatically

```yaml
nspawn_network: veth
nspawn_nat_subnet: "10.100.0.0/24"
nspawn_nat_gateway: "10.100.0.1"
```

### `host` — Shared

The container shares the host's network namespace. No isolation.

```yaml
nspawn_network: host
```

### `bridge` — Bridged

Attaches containers to an internal bridge with its own subnet. The host's physical NIC is **not touched** — the bridge acts as a gateway and the host does NAT/masquerade for outbound traffic. The role creates the bridge automatically.

```yaml
nspawn_network: bridge
nspawn_bridge: br0
nspawn_bridge_address: "192.168.100.1/24"

# Static IP inside the container
nspawn_static_ip: "192.168.100.10/24"
nspawn_static_gateway: "192.168.100.1"
nspawn_static_dns:
  - "1.1.1.1"
  - "8.8.8.8"
```

> [!NOTE]
> This is safe over SSH — the bridge is a purely virtual device with its own
> private subnet. The host's physical NIC and IP are completely untouched.

#### Adding Multiple Containers

Each container gets a unique IP on the same bridge subnet:

```yaml
# Container 1
nspawn_name: web
nspawn_static_ip: "192.168.100.10/24"

# Container 2
nspawn_name: db
nspawn_static_ip: "192.168.100.11/24"
```

All share `br0` with gateway `192.168.100.1`.

## Managing Containers

Once provisioned, containers are standard systemd machines:

```bash
# List running containers
machinectl list

# Shell into a container
machinectl shell webserver

# Stop / start / reboot
machinectl stop webserver
machinectl start webserver
machinectl reboot webserver

# View logs
journalctl -M webserver
```

### Deleting a Container

```bash
# 1. Stop the container
machinectl stop webserver

# 2. Disable the service so it doesn't start on boot
systemctl disable systemd-nspawn@webserver

# 3. Remove the rootfs
rm -rf /var/lib/machines/webserver

# 4. Remove the .nspawn config
rm -f /etc/systemd/nspawn/webserver.nspawn

# 5. Reload systemd
systemctl daemon-reload
```

## File Structure

```
nspawn/
├── README.md
├── inventory.ini
├── site.yml
├── multi-containers.yml
└── roles/
    └── nspawn/
        ├── defaults/main.yml
        ├── handlers/main.yml
        ├── tasks/
        │   ├── main.yml
        │   ├── install.yml
        │   ├── networking.yml     ← host-side NAT setup
        │   ├── bootstrap.yml
        │   ├── configure.yml
        │   └── service.yml
        └── templates/
            ├── nspawn.conf.j2
            └── nspawn-nat.network.j2  ← networkd NAT config
```

## Requirements

- Ansible ≥ 2.9
- `ansible.posix` collection (for `sysctl`)
- `ansible.utils` collection (for `ipaddr` filter)
- Target hosts running Debian/Ubuntu
