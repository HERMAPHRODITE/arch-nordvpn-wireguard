# Minimal NordVPN WireGuard CLI (`vpn`)

Ein extrem schlankes CLI-Tool für Arch Linux, um NordVPN ohne den offiziellen Client und ohne zusätzliche `resolvconf`-Pakete über natives WireGuard (`wg-quick`) und `fzf` zu steuern.

## Features
- **Keine Zusatz-Daemons:** Nutzt ausschließlich Standard-CLI-Tools (`wireguard-tools`, `curl`, `jq`, `fzf`).
- **Kein `resolvconf` nötig:** Funktioniert ohne `openresolv` oder `systemd-resolvconf`.
- **IPv6-Leak-Schutz:** Deaktiviert IPv6 automatisch bei aktivem Tunnel (`PostUp`) und aktiviert es beim Trennen wieder (`PreDown`).
- **Interaktives 2-Schritt-Menü:** Wähle zuerst das Land und anschließend den Server mit der geringsten Auslastung (`ESC` springt einen Schritt zurück).

## Abhängigkeiten (Arch Linux)
```bash
sudo pacman -S wireguard-tools jq fzf curl
```

## Einrichtung
1. Im NordVPN-Web-Dashboard einen manuellen WireGuard-Schlüssel generieren und als Basis-Konfiguration `/etc/wireguard/nordvpn.conf` (`chmod 600`) anlegen:
   ```ini
   [Interface]
   PrivateKey = DEIN_PRIVATER_SCHLUESSEL
   Address = 10.5.0.2/16
   ```
2. Skript ausführbar installieren:
   ```bash
   install -Dm755 vpn ~/.local/bin/vpn
   ```
   *(Stelle sicher, dass `~/.local/bin` in deinem `$PATH` liegt.)*

## Nutzung
```text
vpn              Interaktives 2-Schritt-Menü (Land -> Server)
vpn <code >      Direktwahl eines Landes (z. B. vpn de, vpn jp, vpn at)
vpn fast         Sofortige Verbindung zum aktuell schnellsten Server
vpn status       Zeigt Verbindungsstatus, Endpoint und öffentliche IPv4 an
vpn off          Trennt das VPN und aktiviert IPv6 wieder
vpn --help       Zeigt die Hilfe an
```
