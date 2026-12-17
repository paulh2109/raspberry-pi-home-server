# Projektstatus

Stand: 17.12.2026

## Erledigt oder im Betrieb

- [x] Raspberry Pi 5 mit 8 GB RAM
- [x] Ubuntu 26.10 installiert
- [x] Pi-hole installiert und Weboberfläche konfiguriert (Port 8081)
- [x] Pi-hole DNS-Dienst eingerichtet
- [x] Pi-hole DHCP-Funktion eingerichtet; Verteilung im Router-/Clientnetz prüfen
- [x] Nextcloud ohne Docker installiert
- [x] Nextcloud im LAN erreichbar
- [x] Tailscale installiert und angemeldet
- [x] Tailscale Serve für lokalen Webdienst auf Port 80 mit HTTPS eingerichtet und getestet
- [x] UFW aktiviert; Standard: eingehend deny, ausgehend allow
- [x] UFW-Regeln für Tailscale, DNS, Pi-hole-Weboberfläche und DHCP erstellt
- [x] Fail2ban installiert und SSH-Jail aktiviert
- [x] Ed25519-Schlüssel-Login für SSH getestet
- [x] `PermitRootLogin no`, `PubkeyAuthentication yes` und `MaxAuthTries 3` in Konfigurationsdateien gesetzt
- [x] GitHub-Repository initialisiert und erster Push erfolgreich

## Noch offen / nicht abschließend verifiziert

- [ ] SSH: `50-cloud-init.conf` setzt `PasswordAuthentication yes`; effektive Einstellung war zuvor `yes`. Passwort-Login daher noch nicht als deaktiviert betrachten.
- [ ] SSH: alle gewünschten Optionen mit `sudo sshd -T` prüfen; `sshd -t` prüft nur die Syntax.
- [ ] Automatische Updates: `unattended-upgrades`-Installation/Aktivierung und `apt-daily-upgrade.timer`-Override speichern, neu laden und Status verifizieren.
- [ ] DHCP: Router-DHCP und Pi-hole-DHCP dürfen sich nicht gegenseitig Konkurrenz machen; Clients müssen Pi-hole als DNS-Server erhalten.
- [ ] UFW: Nextcloud-LAN-Zugriff auf Port 80 nach Firewall-Konfiguration erneut testen.
- [ ] Nextcloud: Webservertyp, PHP-Version, Datenbankversion und Installationspfad erfassen.
- [ ] Nextcloud: Kompatibilität der konkreten Nextcloud-Version mit Ubuntu 26.10 prüfen.

## Bekannte Netzwerkstruktur

Öffentliche Dokumentation verwendet Platzhalter. Die lokale Konfiguration hatte ein privates IPv4-Netz, Pi-hole DNS auf TCP/UDP 53, DHCP auf UDP 67 und die Pi-hole-Weboberfläche auf TCP 8081.

| Dienst | Zugang |
|---|---|
| Pi-hole | `http://<PI_LAN_IP>:8081/admin` |
| Nextcloud im LAN | `http://<PI_LAN_IP>/` |
| Nextcloud im Tailnet | `https://<TAILSCALE_MAGICDNS_NAME>/` |
| SSH | TCP 22, per Tailscale vorgesehen |
