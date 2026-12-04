# Pi-hole on Proxmox LXC + Tailscale

Network-wide ad and tracker blocking for my home network, running in a lightweight Proxmox LXC container and extended to all my devices anywhere through Tailscale.

> Part of my homelab, where I practice infrastructure, networking and DevOps skills on a Proxmox mini PC.
> <img width="1556" height="862" alt="image" src="https://github.com/user-attachments/assets/4d0cc9a4-714c-4240-b0cc-85056a130f25" />


## Architecture

```
                    ┌──────────────────────── Proxmox VE (pve) ────────────────────────┐
                    │                                                                   │
  Home devices ───► │  CT 101 "pi-hole" (Debian 13, unprivileged LXC)                   │
  (via router DHCP) │   ├── Pi-hole v6  ─── upstream DNS (Cloudflare / Google)          │
  192.168.1.53      │   └── Tailscale   ─── tailscale0 (100.x.x.x)                      │
                    │         ▲                                                         │
                    └─────────┼─────────────────────────────────────────────────────────┘
                              │
  Remote devices ─────────────┘  Tailscale split DNS (Override DNS → Pi-hole's 100.x IP)
  (phone on mobile data, laptop away from home)
```

Two paths reach the same Pi-hole:

| Path | When | DNS server |
|---|---|---|
| Home LAN | Any device on home Wi-Fi | `192.168.1.53` (handed out by the router's DHCP) |
| Tailscale | Any device with Tailscale on, anywhere | Pi-hole's `100.x` tailnet IP |

## Why an LXC and not a VM

| | VM | LXC |
|---|---|---|
| RAM | ~1 GB minimum (own kernel) | ~100–200 MB in practice |
| Disk | 8–10 GB | 4 GB |
| Boot | ~30 s | ~2 s |
| Isolation | Full | Shares the host kernel |

Pi-hole is a small DNS server plus a web UI, so it doesn't need its own kernel. Observed after setup: load ~0.02 and 6.5% memory use.

## Setup

### 1. Container

| Setting | Value |
|---|---|
| Template | `debian-13-standard` |
| Type | Unprivileged |
| Disk / CPU / RAM | 4 GB / 1 core / 512 MB |
| Network | Static IP `192.168.1.53/24`, gateway `192.168.1.254` |
| Features | `nesting=1` |
| Devices | `dev0: /dev/net/tun` (for Tailscale) |
| Options | Start at boot, boot order 1 |

```bash
# on the Proxmox host
pct set 101 --nameserver "1.1.1.1 8.8.8.8" --searchdomain local --features nesting=1
pct set 101 --dev0 /dev/net/tun
pct reboot 101
```

### 2. Pi-hole

```bash
# inside the container
apt update && apt upgrade -y
apt install -y curl
curl -sSL https://install.pi-hole.net -o pihole-install.sh
bash pihole-install.sh
```

Blocklists:
- StevenBlack hosts (default)
- [HaGeZi Pro](https://github.com/hagezi/dns-blocklists): `https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/pro.txt`

Settings changed:
- **Settings → DNS → Interface settings → Permit all origins**, so it answers queries from the tailnet (`100.x`), not only the LAN.

### 3. Tailscale in the container

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up --auth-key=<key> --accept-dns=false
```

`--accept-dns=false` is required. Without it, the Pi-hole would use MagicDNS, which points back at itself, and you get a DNS loop.

In the Tailscale admin console:
- **DNS → Nameservers → Custom →** Pi-hole's `100.x` IP, with **Override DNS servers** on
- **MagicDNS** left on, so `*.ts.net` names keep resolving
- **Key expiry disabled** for the Pi-hole machine

### 4. Router (Telmex Zyxel PMG5617)

**Red Doméstica → Configuración de LAN → Valores DNS → Estático**
- DNS 1: `192.168.1.53`
- DNS 2: empty. A public DNS here would let devices skip Pi-hole on about half of their queries.

## Troubleshooting log

Real issues I hit during setup, and how I diagnosed each one.

### Container had network but no DNS

**Symptom:** `apt update` failed with `Temporary failure resolving 'deb.debian.org'`.

**Diagnosis (layer by layer):**
```bash
ip a              # IP assigned        ✅
ip route          # default gateway    ✅
ping 1.1.1.1      # internet by IP     ✅
cat /etc/resolv.conf
# nameserver 100.100.100.100   ← Tailscale MagicDNS
```

**Root cause:** a chain of three reasonable defaults.
1. Tailscale on the Proxmox host overwrote the host's `/etc/resolv.conf` with MagicDNS (`100.100.100.100`). Proxmox doesn't use `systemd-resolved`, so Tailscale replaces the file instead of adding to it.
2. The CT's DNS was set to "use host settings", so it copied the host's `resolv.conf`.
3. The CT wasn't on the tailnet, so `100.100.100.100` was unreachable from inside it.

**Fix:** give the CT explicit DNS servers with `pct set 101 --nameserver ...`. Editing `/etc/resolv.conf` inside the CT doesn't stick, because Proxmox manages the `# --- BEGIN PVE ---` block.

**Lesson:** every new CT inherits the host's DNS unless you set it explicitly.

### `WARN: Systemd 257 detected. You may need to enable nesting.`

Debian 13's systemd uses namespaces to sandbox services, and an unprivileged LXC doesn't allow that by default. Fix: `--features nesting=1`. This doesn't give the container any extra access to the host.

### `tailscaled` failed to start: `Start request repeated too quickly`

**Root cause:** `/dev/net/tun` didn't exist inside the container. Tailscale needs a TUN device to create the `tailscale0` interface. LXCs share the host kernel, so unprivileged containers only get a minimal allow-list of devices.

**Fix:** pass the device through with `pct set 101 --dev0 /dev/net/tun`, then reboot the CT and run `systemctl reset-failed tailscaled`.

**Lesson:** a VM has its own kernel and creates its own devices. An LXC needs special devices (TUN, GPU, USB) passed through explicitly.

### Ads still visible on phone

Worked through it in this order:
1. Confirmed the phone's queries reached Pi-hole (Query Log filtered by client IP) ✅
2. Turned off Chrome Secure DNS and Android Private DNS ✅
3. Suspected the router's IPv6 DNS (RDNSS), but ruled it out: ads persisted even with Tailscale + Override DNS, which sends all DNS to Pi-hole.
4. **Real cause:** the ad domains weren't on the default blocklist.

**Fix:** added the HaGeZi Pro list, and denied a rotating-subdomain ad network with a wildcard rule (`(\.|^)bxcdn\.net$`).

**Lesson:** DNS blocking can't remove ads served from the same domain as the content (YouTube, Instagram). Those need a blocker inside the browser.

### `Failed to adjust time during NTP sync: Insufficient permissions`

Pi-hole v6's built-in NTP client tries to set the system clock, and an unprivileged LXC can't, because the kernel clock is shared with the host. This is harmless, since the CT uses the host's synced clock. You can turn it off with:
```bash
pihole-FTL --config ntp.sync.active false
```

## Operations

**Monthly maintenance**
```bash
apt update && apt upgrade -y
pihole -up
```

**Backups**
- Pi-hole: Settings → Teleporter → Export
- Proxmox: snapshots before every change, plus a weekly `vzdump` backup of CT 101

**Emergency rollback**
- Home internet down → router LAN → DNS → **De ISP**
- Tailnet DNS broken → Tailscale admin → DNS → turn off **Override**

## Skills practiced

- Proxmox LXC creation, features (`nesting`) and device passthrough
- Linux networking: static IPs, routing, `resolv.conf`, IPv4 vs IPv6 DNS
- DNS filtering with Pi-hole: blocklists, wildcard/regex rules, query log analysis
- Tailscale: auth keys, split DNS, MagicDNS, key expiry
- Layered troubleshooting: network → DNS → application
