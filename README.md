# Raspberry Pi Home Server

Dokumentation eines Raspberry Pi 5 Home-Servers mit Ubuntu Server. Das Projekt bündelt DNS-Filterung, private Cloud, sicheren Fernzugriff und grundlegende Server-Härtung.

> **Wichtig:** Das Repository dokumentiert den aktuellen Aufbau und seine offenen Punkte. Es ist kein automatisiertes Installationsskript. Vor einer Neuinstallation müssen Betriebssystemversion, Netzwerk, Interface-Namen und Paketversionen geprüft werden.

## Projektübersicht

| Komponente | Aufgabe | Dokumentierter Stand |
|---|---|---|
| Raspberry Pi 5 (8 GB) | Server-Hardware | In Betrieb |
| Ubuntu 26.10 | Betriebssystem | Installiert; Support endet im Juli 2027 |
| Pi-hole | DNS-Filterung und DHCP im Heimnetz | Eingerichtet; Router-/DHCP-Verteilung prüfen |
| Nextcloud | Private Cloud, ohne Docker installiert | In Betrieb; Installationsdetails teilweise nicht dokumentiert |
| Tailscale | Verschlüsselter Fernzugriff | Eingerichtet und getestet |
| Tailscale Serve | HTTPS-Zugriff auf Nextcloud im Tailnet | Eingerichtet und getestet |
| UFW | Eingehende Netzwerkverbindungen begrenzen | Aktiviert und mit LAN-/Tailscale-Regeln eingerichtet |
| Fail2ban | Schutz vor wiederholten SSH-Loginversuchen | Installiert; SSH-Jail aktiviert |
| SSH-Schlüssel | Schlüsselbasierte Anmeldung | Ed25519-Schlüssel erstellt und getestet |
| unattended-upgrades | Automatische Paket-/Sicherheitsupdates | Installations- und Timer-Konfiguration begonnen; Aktivierung prüfen |

## Dokumentation

- **[SETUP.md](SETUP.md)** – ausführlicher Aufbau-, Installations-, Konfigurations- und Prüfguide
- **[docs/status.md](docs/status.md)** – aktueller Umsetzungsstand und offene Prüfpunkte
- **[SECURITY.md](SECURITY.md)** – Umgang mit Zugangsdaten und Sicherheitsinformationen

## Netzwerkübersicht

Die bisher dokumentierte Beispielkonfiguration nutzt ein privates IPv4-Heimnetz. Adressen und Hostnamen sind in dieser öffentlichen Dokumentation als Platzhalter dargestellt.

| Dienst | Lokaler Zugriff | Fernzugriff |
|---|---|---|
| Pi-hole Weboberfläche | `http://<PI_LAN_IP>:8081/admin` | über Tailscale auf Port `8081` |
| Nextcloud | `http://<PI_LAN_IP>/` | über Tailscale Serve mit HTTPS |
| SSH | Port `22` | über `tailscale0` vorgesehen |
| DNS | TCP/UDP `53` | LAN und Tailscale |
| DHCP | UDP `67` | lokale Netzwerkschnittstellen |

## Schnellstart für die Dokumentation

```bash
git clone https://github.com/<GITHUB_USER>/raspberry-pi-home-server.git
cd raspberry-pi-home-server
```

Lies zuerst [SETUP.md](SETUP.md). Die Firewall- und DHCP-Beispiele dürfen nicht blind auf ein anderes Netzwerk kopiert werden.

## Lizenz

Noch keine Lizenz festgelegt. Solange keine Lizenzdatei vorhanden ist, sollte nicht davon ausgegangen werden, dass Dritte den Inhalt beliebig weiterverwenden dürfen.
