# Configuration files

| File | Install path on the Raspberry Pi |
|---|---|
| `wlan.network` | `/etc/systemd/network/wlan.network` |
| `hostapd.conf` | `/etc/hostapd/hostapd.conf` |
| `99-my-hotspot.conf` | `/etc/dnsmasq.d/99-my-hotspot.conf` |
| `sysctl-forwarding.conf` | append to `/etc/sysctl.conf` |
| `nftables.conf` | `/etc/nftables.conf` |
| `suricata.service` | `/etc/systemd/system/suricata.service` |
| `drop.conf` | `/etc/suricata/drop.conf` |
| `threshold.config` | `/etc/suricata/threshold.config` |
| `evebox.yaml` | `/etc/evebox/evebox.yaml` |

Placeholders (e.g. `CHANGE_ME`) must be replaced before use.
