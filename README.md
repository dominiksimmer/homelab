# Homelab

Self-hosted Linux infrastructure with a focus on network security and service isolation: Proxmox, OPNsense and Debian/Docker on bare metal I run and maintain myself.

I run this primarily to learn security and the tooling around it hands-on, and to have a transparent, self-controlled system I actually trust instead of a closed-source appliance.

---

## At a glance

- **Hypervisor:** Proxmox VE on a Lenovo M920q (bare metal)
- **Firewall/Router:** OPNsense (VM, with dedicated NICs passed through)
- **Services host:** Debian "phoenix" running a Docker stack, data on a LUKS-encrypted disk
- **DNS:** Pi-hole + Unbound on a Raspberry Pi 5 (filtering + recursive resolution)
- **Reverse proxy:** Nginx Proxy Manager on the Raspberry Pi 5 (TLS termination)
- **IDS:** Suricata in detect mode on the LAN
- **Remote access:** Tailscale (subnet router on the Raspberry Pi 5)
- **Backups:** Proxmox Backup Server (VM-level) + restic (file-level), on a LUKS-encrypted dedicated disk
- **Wi-Fi:** TekLager AX820, an open-source WiFi 6 (802.11ax) AP running OpenWRT
- **Power:** Eaton Ellipse PRO 650 UPS
- **Rack:** self-built 3D-printed 10-inch rack

---

## Architecture

> OPNsense and phoenix are both Proxmox guests on the M920q; the diagram shows their logical roles in the network. Internal addressing is generalized, no real IPs.

```mermaid
flowchart TB
    NET([Internet])
    MODEM["ISP modem<br/>passthrough mode"]
    REMOTE["Remote device<br/>on untrusted network"]

    FW["OPNsense · Firewall / Router<br/>i226-V NICs via PCI passthrough<br/>Suricata IDS"]
    SW["Zyxel XMG-108HP Switch"]

    subgraph TRUSTED["Trusted LAN"]
        PHX["phoenix · Debian<br/>Docker service stack<br/>LUKS-encrypted data disk"]
        PI["Pi 5 · capybara<br/>Pi-hole + Unbound · Nginx Proxy Manager<br/>Tailscale subnet router + Zigbee bridge"]
        AP["AX820 · OpenWRT AP · LAN SSID"]
    end

    subgraph ISO["Isolated segment · planned"]
        IOT["IoT devices<br/>VLAN + dedicated SSID (planned)"]
    end

    NET --> MODEM
    MODEM --> FW
    FW --> SW
    SW --> PHX
    SW --> PI
    SW --> AP
    AP -.-> IOT
    REMOTE -. "Tailscale · WireGuard<br/>no inbound ports exposed" .-> PI

    classDef fw stroke-width:3px;
    class FW fw;
    classDef planned stroke-dasharray:5 5;
    class ISO,IOT planned;
```

---

## Hardware

| Role | Device |
|------|--------|
| Hypervisor host | Lenovo M920q |
| Router/Firewall | OPNsense VM (Intel i226-V NICs, passthrough) |
| Services | Debian "phoenix" (VM on Proxmox) |
| DNS / Reverse proxy / Remote access / Zigbee | Raspberry Pi 5 "capybara" |
| Switch | Zyxel XMG-108HP |
| Access point | TekLager AX820 (WiFi 6, OpenWRT) |
| Backup storage | Dedicated external HDD (LUKS-encrypted) |
| UPS | Eaton Ellipse PRO 650 |
| Rack | 3D-printed 10-inch rack |

---

## Rack & Cooling

Everything lives in a 3D-printed 10-inch rack on a self-designed base that houses the UPS lying flat. All network cabling runs through a patch panel. The M920q shipped with a single NIC. I added a dual i226-V card and printed its rear bracket from a Printables model I adapted in FreeCAD.

The external backup/storage HDDs ran at 57–59 °C, uncomfortably hot for spinning disks, even after the move into the rack. With three rack fans they now sit at around 44 °C (one fan alone: about 48 °C).

---

## Network & Security

**Firewall & routing.** I replaced a closed-source Netgear all-in-one router with OPNsense because I wanted an open, transparent system I fully control. The ISP modem runs in passthrough mode, so OPNsense is the only device making routing and filtering decisions. It runs as a Proxmox VM with both Intel i226-V NICs passed through via PCI passthrough. With the NICs emulated, throughput capped around 120 Mbit/s because the CPU was saturated handling emulated network I/O. With full passthrough the VM drives the NICs directly and reaches 620 Mbit/s. The trade-off: the passed-through ports belong exclusively to the VM, so the host needs a separate NIC for its own connectivity.

**Segmentation.** IoT devices often come from less-established vendors, ship with weaker security and are a common target for compromise and botnet recruitment. The goal is to isolate them so a compromised device can't reach the rest of the network: the IoT segment should know nothing about the rest. *VLAN-based segmentation is planned, not yet implemented.*

**DNS.** Pi-hole on the Raspberry Pi filters network-wide. Unbound sits behind it and resolves recursively, straight from the root servers, instead of forwarding to a third-party upstream. Upstream resolvers ultimately query the roots too; Unbound just removes the middleman and keeps my full query stream private. Downside: with a cold cache, the first lookups are slower.

**Host hardening.** All infrastructure uses SSH key-based authentication with passwords disabled.

**Intrusion detection.** Suricata runs in detect (IDS) mode rather than inline IPS. Inline blocking needs significantly more tuning and inevitably produces false positives that can drop legitimate traffic. Running in detect mode lets me observe first and learn normal vs. anomalous behaviour. I review alerts in the OPNsense UI.

**Remote access.** Access from outside goes through a Tailscale tailnet (WireGuard-based) instead of port-forwarding services to the public internet. My public IP exposes no inbound ports: devices authenticate into the mesh and connections are brokered by Tailscale, which keeps the public attack surface minimal. Beyond reaching internal services, this lets me carry my own trusted, encrypted network layer with me. On untrusted networks (café, train, public Wi-Fi) traffic routes through my own infrastructure via the subnet router, and I can still use my own DNS filtering (Pi-hole + Unbound) remotely.

**Encryption at rest.** The data disk on phoenix is LUKS-encrypted, and all Docker data and volumes live on it. It unlocks at boot with a keyfile through a custom systemd unit (`crypt-server.service`), so services come back up after a reboot or power loss without manual input. Because the key is stored on the system, this protects the data disk on its own (for example a removed or disposed disk), not a stolen machine as a whole.

**Power.** Everything runs behind a UPS, so short power cuts don't take the network down or corrupt running VMs.

---

## Backups

Two separate tools, both writing to a dedicated LUKS-encrypted disk attached to the Proxmox host.

**VMs: Proxmox Backup Server.** Both VMs (OPNsense and phoenix) are backed up every night at 02:00 and kept as 7 daily, 4 weekly and 6 monthly snapshots. Proxmox VE writes to PBS with an API token that can create backups but not delete them; pruning and garbage collection only run on the PBS side. Every Sunday a verify job reads new snapshots back and checks each chunk against its hash, and re-checks older ones after 30 days, so corruption on the disk shows up before I actually need a restore.

**Service data: restic.** At 03:00 a systemd timer backs up the data directory on phoenix (configs and databases, without media and caches). Jellyfin, Komga and FreshRSS keep SQLite databases there, so the script stops those containers during the run, and a `trap` starts them again even if restic fails. restic sends the data to a rest-server on the Proxmox host over TLS. It runs as an unprivileged user in `--append-only` mode: a compromised phoenix could add new backups, but not delete or overwrite existing ones.

**Wrong-disk protection.** The empty mount point is marked immutable (`chattr +i`), so if the backup disk isn't mounted, jobs fail instead of quietly filling the system SSD.

**Restore tested.** I restored a restic snapshot into a temporary directory and diffed it against the live data: identical.

**Limits.** All of this sits on one disk in the same machine it protects. It covers mistakes, broken upgrades and a compromised service, not losing the M920q itself. There are no failure notifications yet, so for now I check the job logs by hand.

---

## Virtualization & Services

**Proxmox VE** on the M920q hosts two guests: the **OPNsense** firewall and **phoenix**, a Debian Docker host.

Docker stack on phoenix:

| Service | Purpose |
|---------|---------|
| Home Assistant | Automation / Zigbee (SONOFF ZBDongle-E via ser2net on capybara) |
| ESPHome | Firmware/management for DIY ESP32 sensor nodes (e.g. a self-soldered CO₂/temperature/humidity sensor feeding Home Assistant) |
| Jellyfin | Media |
| Komga | Comics/manga server |
| FreshRSS | Self-hosted RSS reader |

**TLS.** Nginx Proxy Manager runs on the Raspberry Pi, next to DNS, and terminates TLS for the services on phoenix, issuing Let's Encrypt certificates so everything is served over verified HTTPS. Nothing is published to the public internet; services are reachable only on the LAN or over the tailnet. A DuckDNS hostname exists only to obtain certificates via DNS validation, not to expose anything inbound.

---

## A note on documentation hygiene

This repository intentionally omits public IPs, keys and exact internal topology; internal addressing is generalized. Documenting an environment without over-exposing its real attack surface is itself part of running it responsibly.

---

## Roadmap

- Add a second node (Ryzen 7 5800H NAS board) for storage and services; the M920q stays dedicated to routing/firewalling
- Deploy Wazuh as a SIEM on the new node to centralize logs and alerts, alongside Suricata
- Run regular vulnerability scans with OpenVAS (Greenbone)
- Move the backup datastore to the second node
- Set up notifications for failed backup jobs
- Add server-side retention (`forget --prune`) for the restic repository
- Establish a patch-management routine for the Docker stack (backup → update → verify)
- Implement VLAN-based segmentation to enforce the IoT trust boundary at the network layer
- Roll out the dedicated IoT SSID for WPA3-incompatible devices
