# Homelab

Self-hosted Linux infrastructure with a focus on network security, segmentation, and service isolation — Proxmox, OPNsense, Debian/Docker, on bare metal I run and maintain myself.

I run this primarily to learn security and the tooling around it hands-on — and to have a transparent, self-controlled system I actually trust, rather than a closed-source appliance.

---

## At a glance

- **Hypervisor:** Proxmox VE on a Lenovo M920q (bare metal)
- **Firewall/Router:** OPNsense (VM, with dedicated NICs passed through)
- **Services host:** Debian "phoenix" running a Docker stack
- **Edge/DNS:** Pi-hole + Unbound (filtering + recursive resolution)
- **IDS:** Suricata in detect mode on the LAN
- **Remote access:** Tailscale (subnet router on a Raspberry Pi 5)
- **Wi-Fi:** OpenWRT AP; EdgeCore EAP101-T (TIP OpenWiFi) under evaluation

---

## Architecture

> OPNsense and phoenix are both Proxmox guests on the M920q; the diagram shows their logical roles in the network. Internal addressing is generalized — no real IPs.

```mermaid
flowchart TB
    NET([Internet])
    REMOTE["Remote device<br/>on untrusted network"]

    FW["OPNsense — Firewall / Router<br/>i226-V NICs via PCI passthrough"]
    SW["Zyxel XMG-108HP Switch"]

    subgraph TRUSTED["Trusted LAN"]
        PHX["phoenix · Debian<br/>Docker service stack"]
        PI["Pi 5 · capybara<br/>Tailscale subnet router + Zigbee bridge"]
        AP["OpenWRT AP · LAN SSID"]
    end

    subgraph ISO["Isolated segment · planned"]
        IOT["IoT devices<br/>VLAN + dedicated SSID (planned)"]
    end

    NET --> FW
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

| Rolle | Gerät |
|-------|-------|
| Hypervisor-Host | Lenovo M920q |
| Router/Firewall | OPNsense VM (Intel i226-V NICs, passthrough) |
| Services | Debian "phoenix" (VM auf Proxmox) |
| Edge-Dienste / Zigbee | Raspberry Pi 5 "capybara" |
| Switch | Zyxel XMG-108HP |
| Access Point | OpenWRT AP · EdgeCore EAP101-T (Eval) |

---

## Network & Security

**Firewall & routing.** I replaced a closed-source Netgear all-in-one router with OPNsense because I wanted an open, transparent system I fully control. It runs as a Proxmox VM with both Intel i226-V NICs passed through via PCI passthrough. With the NICs emulated, throughput capped around 120 Mbit/s — the CPU was saturated handling emulated network I/O. With full passthrough the VM drives the NICs directly and reaches 620 Mbit/s. The trade-off: the passed-through ports belong exclusively to the VM, so the host needs a separate NIC for its own connectivity.

**Segmentation.** IoT devices are frequently from less-established vendors, ship with weaker security, and are a common target for compromise and botnet recruitment. The goal is to isolate them so a compromised device can't reach the rest of the network — the trust boundary is "the IoT segment knows nothing about the rest." *VLAN-based segmentation is planned, not yet implemented.*

**DNS.** Pi-hole filters network-wide; Unbound sits behind it and resolves recursively, straight from the root servers, instead of forwarding to a third-party upstream. Upstream resolvers ultimately query the roots too — Unbound just removes the middleman and keeps my full query stream private. Trade-off: a cold cache makes the first lookups slower.

**Host hardening.** All infrastructure uses SSH key-based authentication with passwords disabled. Firewall rules are written directly in nftables rather than through a GUI abstraction, so I control exactly what is allowed.

**Intrusion detection.** Suricata runs in detect (IDS) mode rather than inline IPS. Inline blocking needs significantly more tuning and inevitably produces false positives that can drop legitimate traffic; running in detect mode lets me observe first and learn normal vs. anomalous behaviour. I review alerts in the OPNsense UI.

**Remote access.** Access from outside goes through a Tailscale tailnet (WireGuard-based) instead of port-forwarding services to the public internet. My public IP exposes no inbound ports — devices authenticate into the mesh and connections are brokered by Tailscale — which keeps the public attack surface minimal. Beyond reaching internal services, this lets me carry my own trusted, encrypted network layer with me: on untrusted networks (café, train, public Wi-Fi) traffic routes through my own infrastructure via the subnet router, and I can still use my hardened DNS (Pi-hole + Unbound) remotely.

---

## Virtualization & Services

**Proxmox VE** on the M920q hosts two guests: the **OPNsense** firewall and **phoenix**, a Debian Docker host.

Docker stack on phoenix:

| Dienst | Zweck |
|--------|-------|
| Nginx Proxy Manager | Reverse proxy + TLS termination (Let's Encrypt) |
| Pi-hole + Unbound | DNS filtering + recursive resolution |
| Home Assistant | Automation / Zigbee (SONOFF ZBDongle-E via ser2net on capybara) |
| Jellyfin | Media |
| Komga | Comics/manga server |
| FreshRSS | Self-hosted RSS reader |

**TLS.** Nginx Proxy Manager terminates TLS for hosted services, issuing Let's Encrypt certificates so everything is served over verified HTTPS. Nothing is published to the public internet — services are reachable only on the LAN or over the tailnet — so a DuckDNS hostname exists to obtain certificates via DNS validation rather than to expose anything inbound.

---

## A note on documentation hygiene

This repository intentionally omits public IPs, keys, and exact internal topology; internal addressing is generalized. Documenting an environment without over-exposing its real attack surface is itself part of running it responsibly.

---

## Roadmap

- Implement VLAN-based segmentation to enforce the IoT trust boundary at the network layer
- Finish evaluating the EdgeCore EAP101-T on TIP OpenWiFi
- Roll out the dedicated IoT SSID for WPA3-incompatible devices
