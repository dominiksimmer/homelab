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
- **Wi-Fi:** TekLager AX820, an open-source WiFi 6 (802.11ax) AP running OpenWRT
- **Power:** Eaton Ellipse PRO 650 UPS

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
| UPS | Eaton Ellipse PRO 650 |

---

## Network & Security

**Firewall & routing.** I replaced a closed-source Netgear all-in-one router with OPNsense because I wanted an open, transparent system I fully control. The ISP modem runs in passthrough mode, so OPNsense is the only device making routing and filtering decisions. It runs as a Proxmox VM with both Intel i226-V NICs passed through via PCI passthrough. With the NICs emulated, throughput capped around 120 Mbit/s because the CPU was saturated handling emulated network I/O. With full passthrough the VM drives the NICs directly and reaches 620 Mbit/s. The trade-off: the passed-through ports belong exclusively to the VM, so the host needs a separate NIC for its own connectivity.

**Segmentation.** IoT devices often come from less-established vendors, ship with weaker security and are a common target for compromise and botnet recruitment. The goal is to isolate them so a compromised device can't reach the rest of the network: the IoT segment should know nothing about the rest. *VLAN-based segmentation is planned, not yet implemented.*

**DNS.** Pi-hole on the Raspberry Pi filters network-wide. Unbound sits behind it and resolves recursively, straight from the root servers, instead of forwarding to a third-party upstream. Upstream resolvers ultimately query the roots too; Unbound just removes the middleman and keeps my full query stream private. Trade-off: a cold cache makes the first lookups slower.

**Host hardening.** All infrastructure uses SSH key-based authentication with passwords disabled.

**Intrusion detection.** Suricata runs in detect (IDS) mode rather than inline IPS. Inline blocking needs significantly more tuning and inevitably produces false positives that can drop legitimate traffic. Running in detect mode lets me observe first and learn normal vs. anomalous behaviour. I review alerts in the OPNsense UI.

**Remote access.** Access from outside goes through a Tailscale tailnet (WireGuard-based) instead of port-forwarding services to the public internet. My public IP exposes no inbound ports: devices authenticate into the mesh and connections are brokered by Tailscale, which keeps the public attack surface minimal. Beyond reaching internal services, this lets me carry my own trusted, encrypted network layer with me. On untrusted networks (café, train, public Wi-Fi) traffic routes through my own infrastructure via the subnet router, and I can still use my own DNS filtering (Pi-hole + Unbound) remotely.

**Encryption at rest.** The data disk on phoenix is LUKS-encrypted, and all Docker data and volumes live on it. It unlocks at boot with a keyfile through a custom systemd unit (`crypt-server.service`), so services come back up after a reboot or power loss without manual input. The trade-off is deliberate: because the key is stored on the system, this protects the data disk on its own (for example a removed or disposed disk), not a stolen machine as a whole.

**Power.** Everything runs behind a UPS, so short power cuts don't take the network down or corrupt running VMs.

---

## Virtualization & Services

**Proxmox VE** on the M920q hosts two guests: the **OPNsense** firewall and **phoenix**, a Debian Docker host.

Docker stack on phoenix:

| Service | Purpose |
|---------|---------|
| Home Assistant | Automation / Zigbee (SONOFF ZBDongle-E via ser2net on capybara) |
| Jellyfin | Media |
| Komga | Comics/manga server |
| FreshRSS | Self-hosted RSS reader |

**TLS.** Nginx Proxy Manager runs on the Raspberry Pi, next to DNS, and terminates TLS for the services on phoenix, issuing Let's Encrypt certificates so everything is served over verified HTTPS. Nothing is published to the public internet; services are reachable only on the LAN or over the tailnet. A DuckDNS hostname exists only to obtain certificates via DNS validation, not to expose anything inbound.

---

## A note on documentation hygiene

This repository intentionally omits public IPs, keys and exact internal topology; internal addressing is generalized. Documenting an environment without over-exposing its real attack surface is itself part of running it responsibly.

---

## Roadmap

- Implement VLAN-based segmentation to enforce the IoT trust boundary at the network layer
- Roll out the dedicated IoT SSID for WPA3-incompatible devices
- Add a backup strategy for the data disk
- Move everything into a 3D-printed 10-inch rack with a patch panel for clean cabling
