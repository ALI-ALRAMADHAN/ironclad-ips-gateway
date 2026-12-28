# Ironclad - Transparent IPS Gateway on Raspberry Pi 5

> An inline Intrusion Prevention System (IPS) and secure Wi-Fi router that **blocks** attacks in real time, built with Suricata, nftables and a Raspberry Pi 5.

![Dashboard](screenshots/evebox-dashboard.png)

## Overview
IoT and SOHO devices (cameras, sensors, phones) usually can't run antivirus or endpoint security. Ironclad moves protection to the **network edge**: every packet between Wi-Fi clients and the internet passes through an inspection engine, and malicious traffic is dropped before it reaches its target.

Most low-cost Raspberry Pi security projects only *detect* (IDS). Ironclad *prevents* (IPS) and shows what it blocked on a local dashboard.

## Features
- **Inline prevention:** Suricata in NFQ mode holds a verdict on every packet and drops malicious ones.
- **Multi-core inspection:** nftables `queue ... fanout` spreads traffic over 4 queues so all 4 Cortex-A76 cores work in parallel.
- **Secure Wi-Fi access point:** hostapd (WPA2-CCMP), dnsmasq for DHCP/DNS, NAT through Ethernet.
- **IPv4 + IPv6 coverage:** inspection rules mirrored for both protocols (no IPv6 bypass).
- **Live dashboard:** EveBox (SQLite mode) to review alerts and blocked connections, much lighter than an ELK stack.
- **Custom drop policy:** selected Emerging Threats groups (malware, mobile malware, trojan) converted from alert to drop.

## Architecture
```
Wi-Fi clients --> wlan0 (hostapd) --> nftables forward chain
                                         |
                                  NFQUEUE 0-3 (fanout)
                                         |
                               Suricata (IPS, verdict per packet)
                                  |                  |
                               DROP             ACCEPT --> NAT --> eth0 --> Internet
                                  |
                          eve.json --> EveBox dashboard (:5636)
```

## Tech Stack
| Component | Choice |
|---|---|
| Hardware | Raspberry Pi 5 (8 GB), Class A2 SD card |
| OS | Raspberry Pi OS (Debian 12 "Bookworm", 64-bit) |
| IPS engine | Suricata 7.x (NFQ mode) |
| Firewall / NAT | nftables |
| Access point | hostapd, systemd-networkd, dnsmasq |
| Rules | Emerging Threats Open (ET Open) |
| Dashboard | EveBox (SQLite) |

## Repository Structure
```
configs/       Configuration files used on the device
docs/          Full technical report (PDF)
screenshots/   Dashboard and configuration screenshots
```

## Setup Summary
1. Flash Raspberry Pi OS (64-bit) and update: `sudo apt update && sudo apt full-upgrade`
2. Install packages: `sudo apt install hostapd dnsmasq nftables suricata`
3. Disable client Wi-Fi services that conflict with hostapd (`wpa_supplicant`) and use `systemd-networkd`.
4. Copy the files from `configs/` to the paths listed in [configs/README.md](configs/README.md).
5. Enable IP forwarding: `net.ipv4.ip_forward=1` (and IPv6 forwarding if used).
6. Update rules: `sudo suricata-update`
7. Enable and start: `hostapd`, `dnsmasq`, `nftables`, `suricata`, `evebox`.
8. Open the dashboard at `http://192.168.42.1:5636`.

> **Security note:** change the Wi-Fi passphrase (`CHANGE_ME`) and enable TLS on the dashboard before real use.

## Results
During testing, the simulated attack signature `GPL ATTACK_RESPONSE id check returned root` was **blocked**, while normal browsing and connectivity checks passed. Other events (suspicious user agent, TCP retransmissions) were logged as alerts. Full details are in the report.

### Dashboard
![EveBox dashboard](screenshots/evebox-dashboard.png)

### Blocked attack
![Blocked alert](screenshots/blocked-alert.png)

### Firewall ruleset
![nftables ruleset](screenshots/nftables-ruleset.png)

### Suricata service
![Suricata service](screenshots/suricata-service.png)

## Challenges Solved
- **RaspAP vs custom firewall:** automated tools overwrote nftables rules, so the AP was configured manually.
- **wpa_supplicant vs hostapd:** both fought for `wlan0`; solved by disabling the client service and using systemd-networkd.
- **Fail-open behavior:** the queue `bypass` flag let malicious packets through; removed it and applied a drop-first policy.
- **IPv6 leakage:** browsers bypassed the IPv4 queue via IPv6; mirrored the rules into an `ip6` table.
- **Checksum-offloading false positives:** suppressed signature IDs 2210045 and 2210046 via threshold config.

## Limitations
- Signature-based: unknown (zero-day) attacks are not detected; encrypted (TLS) payloads can't be inspected in depth.
- No formal throughput/latency benchmarks yet.

## Future Work
- Behavioral / machine-learning anomaly detection
- WireGuard VPN to protect mobile devices off-network
- TLS on the dashboard and systematic performance benchmarks

## Skills Demonstrated
Linux administration - network engineering (routing, NAT, DHCP, DNS, Wi-Fi AP) - firewalling with nftables - IDS/IPS rule tuning with Suricata - systemd services - troubleshooting and hardening - technical documentation.

## Documentation
Full report: [docs/Ironclad_Project_Report.pdf](docs/Ironclad_Project_Report.pdf)

## License
MIT
