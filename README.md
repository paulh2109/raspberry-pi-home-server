# Raspberry Pi Home Server

Dokumentation eines Raspberry Pi 5 Home-Servers mit Ubuntu 26.10. Das Repository beschreibt die eingerichteten Dienste und die bisher umgesetzten Sicherheitsmaßnahmen.

> **Wichtig:** Dieses Repository enthält absichtlich keine Passwörter, privaten SSH-Schlüssel, Tailscale-Keys, Nextcloud-Secrets oder persönlichen Zugangsdaten. Netzwerkadressen und Hostnamen sind als Platzhalter angegeben.

## Hardware und Betriebssystem

- Gerät: Raspberry Pi 5 (8 GB RAM)
- Betriebssystem: Ubuntu 26.10
- Hostname: `raspberry-pi` (Platzhalter)
- LAN-Adresse: `<PI_LAN_IP>` (im bisherigen Setup z. B. `192.168.2.50`)

## Dienste

| Dienst | Zweck | Status |
|---|---|---|
| Pi-hole | DNS-Filterung für das lokale Netzwerk | Eingerichtet |
| Pi-hole DHCP | DHCP-Server für das lokale Netzwerk | Eingerichtet; Router-Konfiguration muss DHCP an den Pi delegieren |
| Nextcloud | Private Cloud im Heimnetz | Eingerichtet, ohne Docker |
| Tailscale | Verschlüsselter Fernzugriff auf den Pi | Eingerichtet und getestet |
| Tailscale Serve | HTTPS-Zugriff auf Nextcloud über Tailscale | Eingerichtet und getestet |

## Netzwerkzugriff

Die bisher verwendeten lokalen Endpunkte waren:

- Pi-hole-Administration: `http://<PI_LAN_IP>:8081/admin`
- Nextcloud im LAN: `http://<PI_LAN_IP>/`
- Nextcloud über Tailscale: `https://<TAILSCALE_MAGICDNS_NAME>/`

Die echten LAN-Adressen, Tailscale-IP-Adressen und MagicDNS-Namen sollten nur in einer privaten lokalen Notiz stehen, nicht in einem öffentlichen Repository.

## Sicherheitsmaßnahmen

### UFW Firewall

- Eingehende Verbindungen standardmäßig blockiert.
- Ausgehende Verbindungen standardmäßig erlaubt.
- SSH (TCP 22) über `tailscale0` erlaubt.
- DNS (TCP/UDP 53) über Tailscale und aus dem lokalen Netz erlaubt.
- Pi-hole-Weboberfläche (TCP 8081) über Tailscale und aus dem lokalen Netz erlaubt.
- DHCP (UDP 67) auf den Netzwerkinterfaces erlaubt.

Die Firewall-Regeln wurden auf die verwendeten Interfaces und das private LAN zugeschnitten. Vor einer Übernahme auf einem anderen Gerät müssen Interface-Namen und Netzbereich angepasst werden.

### Fail2ban

- Fail2ban installiert.
- SSH-Jail aktiviert.
- Dienststatus wurde als aktiv geprüft.

### SSH

- Ed25519-Schlüsselauthentifizierung eingerichtet und erfolgreich getestet.
- `PermitRootLogin no` gesetzt.
- `MaxAuthTries 3` gesetzt.
- `PubkeyAuthentication yes` gesetzt.
- **Noch offen:** Die effektive SSH-Konfiguration wurde nicht abschließend verifiziert. In `/etc/ssh/sshd_config.d/50-cloud-init.conf` steht `PasswordAuthentication yes`; deshalb darf nicht davon ausgegangen werden, dass Passwort-Login bereits deaktiviert ist. Ebenso muss geprüft werden, ob `X11Forwarding` und Forwarding-Optionen effektiv deaktiviert sind.

Vor Änderungen an SSH immer eine zweite aktive Sitzung oder einen alternativen Zugriff bereithalten und die effektive Konfiguration mit `sudo sshd -T` kontrollieren.

## Automatische Updates

- `unattended-upgrades` installiert und für automatische Updates aktiviert.
- Für `apt-daily-upgrade.timer` wurde ein systemd-Drop-in mit täglicher Ausführung um **03:00 Uhr** konfiguriert.
- **Noch offen:** Timer-Status und nächste Ausführungszeit nach `daemon-reload` müssen mit `systemctl list-timers apt-daily-upgrade.timer` überprüft werden.

## Noch zu prüfen

1. Effektive SSH-Konfiguration kontrollieren und Passwort-Login eindeutig deaktivieren.
2. Prüfen, ob `apt-daily-upgrade.timer` aktiv ist und die nächste Ausführung 03:00 Uhr anzeigt.
3. Die Erreichbarkeit und benötigten Ports nach Änderungen erneut testen.

## Hinweise zur Sicherheit

- Niemals private Schlüssel (z. B. `id_ed25519` oder `id_ed25519` ohne Dateiendung), Passwörter, `.env`-Dateien, Nextcloud-Konfigurationsgeheimnisse oder Tailscale-Auth-Keys committen.
- Ein GitHub-Repository sollte zunächst **privat** angelegt werden.
- Vor jedem Push `git status` und `git diff --cached` prüfen.
- Dieses Repository ist eine Dokumentation, kein vollständiges automatisiertes Installationsskript.
