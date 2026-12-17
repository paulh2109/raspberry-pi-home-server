# Setup Guide – Raspberry Pi Home Server

Dieser Guide beschreibt den im Projekt aufgebauten Raspberry-Pi-Server und zeigt, wie die Komponenten nachvollzogen, geprüft und bei einer Neuinstallation wieder eingerichtet werden können.

**Kennzeichnung in diesem Dokument**

- **Im Chat bestätigt:** wurde eingerichtet oder getestet.
- **Prüfen:** wurde begonnen oder ist nicht abschließend verifiziert.
- **Beispiel:** ein allgemeiner Installationsweg, nicht zwingend der exakt damals ausgeführte Befehl.

Nicht alle ursprünglichen Installationsbefehle und Detailwerte wurden im Chat festgehalten. Wo das der Fall ist, wird keine scheinbar exakte Historie erfunden.

---

## 1. Ziel und Architektur

Der Raspberry Pi stellt mehrere Dienste für das Heimnetz und für den sicheren Fernzugriff bereit:

```mermaid
flowchart TD
    Internet((Internet))
    Router[Heimrouter]
    Clients[PCs, Smartphones und andere LAN-Clients]
    Pi[Raspberry Pi 5\nUbuntu Server]
    DNS[Pi-hole\nDNS-Filter und DHCP]
    Cloud[Nextcloud\nlokaler Webdienst]
    TS[Tailscale\nprivates VPN / Tailnet]
    Serve[Tailscale Serve\nHTTPS im Tailnet]
    Internet --> Router
    Router --> Clients
    Router --> Pi
    Clients -->|DNS 53 / DHCP 67| DNS
    Clients -->|HTTP im LAN| Cloud
    Pi --> DNS
    Pi --> Cloud
    TS --> Serve
    Serve -->|lokaler Port 80| Cloud
```

### Hardware und Software

| Einstellung | Wert |
|---|---|
| Gerät | Raspberry Pi 5 |
| Arbeitsspeicher | 8 GB |
| Betriebssystem | Ubuntu 26.10 (64-bit) |
| Container | Nextcloud wurde ohne Docker installiert |
| Pi-Hostname | im Chat `paul`; in öffentlichen Beispielen Platzhalter verwenden |
| LAN-Adresse | feste/reservierte Adresse erforderlich; tatsächliche Adresse nicht veröffentlichen |
| Beispiel-Webports | Nextcloud lokal auf Port 80; Pi-hole-Weboberfläche auf Port 8081 |

### Hinweis zur Betriebssystemversion

Ubuntu 26.10 wurde am 15. Oktober 2026 veröffentlicht und erhält regulären Support bis Juli 2027. Es ist keine LTS-Version. Die derzeitige Nextcloud-35-Systemanforderungsseite nennt Ubuntu 26.04 LTS und 24.04 LTS, aber nicht Ubuntu 26.10. Prüfe deshalb die Kompatibilität der installierten Nextcloud-Version und plane für einen langfristig betriebenen Server eine unterstützte LTS-Basis ein. Nicht blind ein Distributions-Upgrade durchführen.

Quellen: [Ubuntu 26.10 Release Notes](https://documentation.ubuntu.com/release-notes/26.10/) · [Ubuntu Release-Liste](https://ubuntu.com/project/docs/release-team/list-of-releases/) · [Nextcloud System Requirements](https://docs.nextcloud.com/server/stable/admin_manual/installation/system_requirements.html)

---

## 2. Vorbereitungen

### 2.1 System aktualisieren und Werkzeuge installieren

Auf dem Pi:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo apt install -y curl wget git nano ufw fail2ban
```

Danach Versionen und Hardware kontrollieren:

```bash
lsb_release -a
uname -m
hostnamectl
free -h
df -h
ip -br address
ip route
```

Für den Raspberry Pi 5 sollte ein geeignetes Netzteil verwendet werden. Die Ubuntu-26.10-Release-Notes weisen beim Pi 5 auf mögliche höhere Leistungsaufnahme beim Start hin.

### 2.2 Feste IP-Adresse

Pi-hole benötigt eine stabile IP-Adresse. Das kann eine am Betriebssystem konfigurierte statische Adresse oder eine DHCP-Reservierung im Router sein. Vor dem Aktivieren des DHCP-Servers von Pi-hole muss sichergestellt sein, dass der Pi seine Adresse nicht verliert.

Platzhalter für die eigene private Konfiguration:

| Variable | Beispiel / Platzhalter |
|---|---|
| `PI_LAN_IP` | `<PI_LAN_IP>` |
| `LAN_SUBNET` | `<LAN_SUBNET_CIDR>` |
| `ROUTER_IP` | `<ROUTER_IP>` |
| `LAN_INTERFACE` | z. B. `eth0` |
| `WLAN_INTERFACE` | z. B. `wlan0` |

Die Werte findest du mit `ip -br address` und `ip route`. Im bisherigen Setup wurde das Interface `eth0` und zusätzlich `wlan0` in UFW-Regeln berücksichtigt. Prüfe die tatsächlichen Namen auf deinem System.

---

## 3. Pi-hole installieren und konfigurieren

**Im Chat bestätigt:** Pi-hole läuft, die Weboberfläche ist lokal über Port `8081` erreichbar und Pi-hole wurde als DNS-/DHCP-Komponente für das Heimnetz eingerichtet.

### 3.1 Installation

Offizieller Installationsweg:

```bash
curl -sSL https://install.pi-hole.net | bash
```

Wer das Installationsskript vorher prüfen möchte, kann das offizielle Repository klonen und das Installationsskript lokal starten:

```bash
git clone --depth 1 https://github.com/pi-hole/pi-hole.git Pi-hole
cd "Pi-hole/automated install/"
sudo bash basic-install.sh
```

Folge dem Installationsassistenten. Wähle die korrekte Netzwerkschnittstelle und stelle sicher, dass der Pi eine feste IP-Adresse besitzt.

Offizielle Dokumentation: [Pi-hole Installation](https://docs.pi-hole.net/main/basic-install/) · [Voraussetzungen](https://docs.pi-hole.net/main/prerequisites/)

### 3.2 Weboberfläche

Der dokumentierte lokale Aufruf dieses Systems lautet:

```text
http://<PI_LAN_IP>:8081/admin
```

Port `8081` ist die in diesem Projekt verwendete Weboberflächen-Konfiguration. Der Standard-Installationsablauf kann andere Webserver-Portwerte verwenden. Falls die Oberfläche nicht erreichbar ist, prüfe die Pi-hole-Konfiguration sowie den Portstatus:

```bash
sudo pihole status
sudo pihole -v
sudo ss -tulpn | grep -E ':53|:67|:8081'
```

### 3.3 DNS für das Heimnetz

Clients müssen Pi-hole als DNS-Server verwenden. Je nach Router kann Pi-hole als DNS-Server über die DHCP-Einstellungen des Routers verteilt werden. Falls der Router keinen passenden DNS-Eintrag unterstützt, kann Pi-hole selbst DHCP übernehmen.

Prüfe nach der Umstellung auf einem Client, ob als DNS-Server die LAN-Adresse des Pi eingetragen ist. Beispiel unter Windows:

```powershell
ipconfig /all
nslookup example.com <PI_LAN_IP>
```

### 3.4 Pi-hole als DHCP-Server

Im bisherigen Projekt wurde der DHCP-Server in Pi-hole eingerichtet. **Prüfen:** Die Router-Konfiguration und die tatsächliche DHCP-Verteilung müssen noch kontrolliert werden.

Wichtig:

1. Der Pi braucht eine feste IP-Adresse außerhalb des dynamischen DHCP-Adresspools.
2. Es darf im gleichen Netzsegment nicht gleichzeitig ein konkurrierender DHCP-Server im Router und in Pi-hole aktiv sein.
3. Wenn Pi-hole DHCP übernehmen soll, muss DHCP im Router deaktiviert werden, bevor bzw. während Pi-hole aktiviert wird. Achte darauf, dass der Pi danach weiterhin erreichbar bleibt.
4. DHCP-Adressbereich, Gateway/Router-Adresse und DNS-Adresse müssen zum eigenen Heimnetz passen.
5. Clients müssen ihren DHCP-Lease erneuern, damit sie die neuen DNS-/IP-Einstellungen übernehmen.

Offizielle Hinweise: [Pi-hole Post-Install](https://docs.pi-hole.net/main/post-install/) · [Pi-hole DHCP / Router-Grundlagen](https://docs.pi-hole.net/routers/)

---

## 4. Nextcloud ohne Docker

**Im Chat bestätigt:** Nextcloud ist installiert, funktioniert lokal über `http://<PI_LAN_IP>/` und wurde ohne Docker eingerichtet. Über Tailscale ist der HTTPS-Zugriff ebenfalls getestet.

Die genaue ursprüngliche Kombination aus Webserver, PHP-Version, Datenbank und Installationsbefehlen wurde im Chat nicht vollständig protokolliert. Daher werden diese Werte hier bewusst nicht als Tatsachen behauptet.

### 4.1 Bestehende Installation prüfen

```bash
sudo ss -tulpn | grep -E ':(80|443)\b'
systemctl --type=service --state=running | grep -E 'apache|nginx|php|mariadb|mysql'
```

Die Befehle zeigen, welcher Webserver auf Port 80/443 lauscht und welche Web-/Datenbankdienste laufen.

### 4.2 Manuelle Installation nachvollziehen

Für eine Neuinstallation ohne Docker ist die offizielle Nextcloud-Anleitung für die manuelle Linux-Installation die maßgebliche Referenz. Sie beschreibt Webserver, PHP, Datenbank, Nextcloud-Dateien und die Einrichtung per Web-Assistent oder `occ`.

- [Nextcloud Installation on Linux](https://docs.nextcloud.com/server/stable/admin_manual/installation/source_installation.html)
- [Beispielinstallation mit Apache und MariaDB](https://docs.nextcloud.com/server/stable/admin_manual/installation/example_ubuntu.html)
- [PHP-Konfiguration](https://docs.nextcloud.com/server/stable/admin_manual/installation/php_configuration.html)

Die Beispielinstallation von Nextcloud ist auf eine unterstützte Ubuntu-LTS-Version auszurichten. Übernimm nicht unbesehen Pakete oder PHP-Versionen aus einer Anleitung für eine andere Ubuntu-Version.

### 4.3 Trusted Domains

Nextcloud akzeptiert nur Hostnamen und IP-Adressen, die in `trusted_domains` eingetragen sind. In diesem Projekt wurden die lokale LAN-Adresse sowie die Tailscale-Adresse bzw. der MagicDNS-Name als vertrauenswürdige Ziele ergänzt.

Die Datei heißt normalerweise `config/config.php` innerhalb des Nextcloud-Verzeichnisses. Veröffentliche sie niemals in GitHub: Sie enthält sensible Konfigurationswerte.

Prüfe den Eintrag mit `occ` (den Pfad zum Nextcloud-Verzeichnis an die tatsächliche Installation anpassen):

```bash
sudo -u www-data php /PFAD/ZU/NEXTCLOUD/occ config:system:get trusted_domains
```

Offizielle Referenz: [Nextcloud Trusted Domains / Konfigurationsparameter](https://docs.nextcloud.com/server/stable/admin_manual/configuration_server/config_sample_php_parameters.html)

---

## 5. Tailscale und sicherer Fernzugriff

**Im Chat bestätigt:** Tailscale wurde auf dem Pi eingerichtet, der Pi ist im Tailnet erreichbar und Nextcloud funktioniert über Tailscale Serve mit HTTPS.

### 5.1 Installation und Anmeldung

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Öffne den angezeigten Anmeldelink und füge den Pi dem eigenen Tailnet hinzu.

Status prüfen:

```bash
tailscale status
tailscale ip -4
```

Offizielle Anleitung: [Tailscale auf Linux installieren](https://tailscale.com/docs/install/linux)

### 5.2 Nextcloud über Tailscale Serve bereitstellen

Im bisherigen Setup wurde der lokale Webdienst auf Port `80` über Tailscale Serve mit HTTPS erreichbar gemacht:

```bash
sudo tailscale serve --bg 80
```

Konfiguration prüfen:

```bash
sudo tailscale serve status
```

Der Zugriff erfolgt über den von Tailscale angezeigten MagicDNS-HTTPS-Namen, zum Beispiel:

```text
https://<TAILSCALE_MAGICDNS_NAME>/
```

Tailscale Serve stellt den Dienst innerhalb des eigenen Tailnets bereit. Das ist nicht dasselbe wie Tailscale Funnel; Funnel würde einen Dienst öffentlich aus dem Internet erreichbar machen. In diesem Projekt ist Serve vorgesehen.

Offizielle Dokumentation: [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve) · [Serve CLI](https://tailscale.com/docs/reference/tailscale-cli/serve)

---

## 6. SSH absichern

**Im Chat bestätigt:** Ein Ed25519-Schlüsselpaar wurde auf Windows erstellt, der öffentliche Schlüssel wurde auf dem Pi hinterlegt und die Anmeldung per Schlüssel wurde erfolgreich getestet. `PermitRootLogin no`, `PubkeyAuthentication yes` und `MaxAuthTries 3` sind in der Konfiguration vorhanden.

### 6.1 Schlüssel-Login testen

Auf Windows PowerShell (Benutzer- und IP-Werte anpassen):

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" paul@<PI_LAN_IP>
```

Der private Schlüssel bleibt ausschließlich auf dem eigenen Windows-Gerät. Nur der Inhalt der Datei `id_ed25519.pub` gehört in die `authorized_keys`-Datei auf dem Pi.

### 6.2 Achtung: Passwort-Login ist noch nicht sicher deaktiviert

Bei der Prüfung der Konfigurationsdateien wurde Folgendes gefunden:

- `/etc/ssh/sshd_config` enthält `PasswordAuthentication no`.
- `/etc/ssh/sshd_config.d/99-hardening.conf` enthält ebenfalls `PasswordAuthentication no`.
- `/etc/ssh/sshd_config.d/50-cloud-init.conf` enthält jedoch `PasswordAuthentication yes`.
- Die Include-Anweisung lädt die Drop-in-Dateien bereits am Anfang der Hauptkonfiguration.
- Bei der vorherigen effektiven Prüfung wurde `passwordauthentication yes` ausgegeben.

Deshalb darf Passwort-Login derzeit **nicht als deaktiviert** dokumentiert werden. Die tatsächliche SSH-Konfiguration ist ein offener Sicherheits-Punkt.

### 6.3 Geplante Korrektur – erst mit bestehender Sitzung und Schlüsseltest

Vor Änderungen an SSH eine bestehende SSH-Sitzung geöffnet lassen und sicherstellen, dass der Schlüssel-Login in einer zweiten Sitzung funktioniert.

Eine früh geladene Datei kann verwendet werden, um Einstellungen vor `50-cloud-init.conf` zu setzen:

```bash
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
```

Inhalt:

```text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 3
X11Forwarding no
AllowTcpForwarding no
AllowAgentForwarding no
```

Danach Konfiguration testen und SSH neu laden:

```bash
sudo sshd -t && sudo systemctl reload ssh
sudo sshd -T | grep -E 'permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|maxauthtries|x11forwarding|allowtcpforwarding|allowagentforwarding'
```

Erwartete Werte:

```text
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
maxauthtries 3
x11forwarding no
allowtcpforwarding no
allowagentforwarding no
```

Anschließend unbedingt eine neue SSH-Verbindung per Schlüssel testen, bevor die alte Sitzung geschlossen wird. Wenn `sshd -T` nicht die erwarteten Werte ausgibt, nicht weiter an der Firewall drehen, sondern erst die SSH-Konfiguration korrigieren.

---

## 7. Fail2ban

**Im Chat bestätigt:** Fail2ban ist installiert, der Dienst lief und die SSH-Jail war aktiviert.

Installieren und aktivieren (falls auf einer Neuinstallation noch nicht vorhanden):

```bash
sudo apt update
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
```

Prüfen:

```bash
sudo systemctl status fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

Die SSH-Jail muss als aktiviert angezeigt werden. Die tatsächlichen `maxretry`-, `findtime`- und `bantime`-Werte sollten vor Änderungen geprüft werden; sie wurden im Chat nicht vollständig festgehalten.

---

## 8. UFW Firewall

**Im Chat bestätigt:** UFW wurde aktiviert, eingehende Verbindungen sind standardmäßig gesperrt und ausgehende standardmäßig erlaubt. Regeln wurden für Tailscale, DNS, Pi-hole-Weboberfläche und DHCP angelegt.

### 8.1 Aktuell dokumentierte Regelstruktur

| Interface / Quelle | Port | Protokoll | Zweck |
|---|---:|---|---|
| `tailscale0` | 22 | TCP | SSH über Tailscale |
| `tailscale0` | 53 | TCP und UDP | DNS über Tailscale |
| `tailscale0` | 8081 | TCP | Pi-hole-Weboberfläche über Tailscale |
| `<LAN_SUBNET_CIDR>` | 53 | TCP und UDP | DNS aus dem Heimnetz |
| `<LAN_SUBNET_CIDR>` | 8081 | TCP | Pi-hole-Weboberfläche aus dem Heimnetz |
| `eth0` | 67 | UDP | DHCP |
| `wlan0` | 67 | UDP | DHCP |

UFW hat zusätzlich passende IPv6-Regeln angezeigt. Der Nextcloud-Zugriff über Tailscale Serve läuft über den lokalen Webdienst. Die vorherige UFW-Ausgabe enthielt keine eindeutig dokumentierte eingehende Freigabe für Port 80; deshalb muss der LAN-Zugriff auf Nextcloud nach der Firewall-Konfiguration erneut getestet werden.

### 8.2 Regeln (Beispiel passend zum dokumentierten Netzaufbau)

> **Achtung:** Vor dem Anwenden das Subnetz und die Interface-Namen ersetzen. Diese Regeln sind auf die bisherige Konfiguration zugeschnitten und keine universelle Firewall-Vorlage. SSH-Zugriff per Tailscale muss funktionieren, bevor die lokale Sitzung geschlossen wird.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

# SSH, DNS und Pi-hole-Weboberfläche über Tailscale
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw allow in on tailscale0 to any port 53 proto tcp
sudo ufw allow in on tailscale0 to any port 53 proto udp
sudo ufw allow in on tailscale0 to any port 8081 proto tcp

# DNS und Pi-hole-Weboberfläche aus dem lokalen Netz
sudo ufw allow from <LAN_SUBNET_CIDR> to any port 53 proto tcp
sudo ufw allow from <LAN_SUBNET_CIDR> to any port 53 proto udp
sudo ufw allow from <LAN_SUBNET_CIDR> to any port 8081 proto tcp

# DHCP auf den vorhandenen lokalen Interfaces
sudo ufw allow in on <LAN_INTERFACE> to any port 67 proto udp
# Nur hinzufügen, wenn WLAN tatsächlich verwendet wird:
sudo ufw allow in on <WLAN_INTERFACE> to any port 67 proto udp

sudo ufw enable
sudo ufw status numbered
```

Verwende für `<LAN_SUBNET_CIDR>` den tatsächlichen Bereich, z. B. `192.168.x.0/24`, nicht blind den Beispielwert. Aktuelle Interface-Namen mit `ip -br link` anzeigen.

### 8.3 Kontrolle offener Ports

```bash
sudo ufw status verbose
sudo ss -tulpn
```

Für dieses Projekt wurden insbesondere folgende Dienste beobachtet: SSH auf `22`, Pi-hole DNS auf `53`, DHCP auf `67` und Pi-hole-Weboberfläche auf `8081`. Prüfe, welche Prozesse tatsächlich lauschen und ob sie aus den gewünschten Netzen erreichbar sind.

---

## 9. Automatische Updates um 03:00 Uhr

**Im Chat bestätigt:** `unattended-upgrades` sollte installiert und über `dpkg-reconfigure` aktiviert werden. Die Bearbeitung des systemd-Timer-Drop-ins wurde begonnen. Ob Datei gespeichert, Timer neu geladen und aktiviert wurden, ist nicht abschließend bestätigt.

### 9.1 Paket installieren und automatische Updates aktivieren

```bash
sudo apt update
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

Die Abfrage mit **Yes** bestätigen.

### 9.2 Timer auf täglich 03:00 Uhr setzen

```bash
sudo systemctl edit apt-daily-upgrade.timer
```

In den Editor einfügen:

```ini
[Timer]
OnCalendar=
OnCalendar=*-*-* 03:00
RandomizedDelaySec=0
Persistent=true
```

Speichern mit `Strg + O`, `Enter`; schließen mit `Strg + X`.

Danach:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now apt-daily-upgrade.timer
systemctl list-timers apt-daily-upgrade.timer
```

Die Ausgabe muss den Timer als geplant anzeigen und als nächsten Lauf 03:00 Uhr nennen. Durch `Persistent=true` kann ein verpasster Timerlauf nachgeholt werden, wenn der Pi zur geplanten Zeit ausgeschaltet war.

Prüfe außerdem den Dienst und die Logs:

```bash
systemctl status apt-daily-upgrade.timer
systemctl status unattended-upgrades
sudo tail -n 50 /var/log/unattended-upgrades/unattended-upgrades.log
```

Ubuntu dokumentiert `unattended-upgrades` als Mechanismus für automatische Updates. Die automatische Installation für zusätzliche Fremd-Repositories ist nicht automatisch garantiert; diese muss separat konfiguriert werden, falls sie benötigt wird.

Quelle: [Ubuntu – Automatic security updates](https://documentation.ubuntu.com/security/security-updates/)

---

## 10. Funktionstest nach dem Setup

Diese Tests nach Konfigurationsänderungen durchführen:

### Dienste

```bash
sudo systemctl --failed
sudo systemctl status pihole-FTL
sudo systemctl status tailscaled
sudo systemctl status fail2ban
sudo systemctl status ssh
```

Falls ein Dienst einen anderen Namen hat oder nicht installiert ist, zuerst den tatsächlichen Servicenamen ermitteln.

### Netzwerk und Dienste

```bash
ip -br address
ip route
sudo ufw status verbose
sudo ss -tulpn
```

### Pi-hole

```bash
pihole status
pihole -v
```

Auf einem Client:

```powershell
nslookup example.com <PI_LAN_IP>
ipconfig /all
```

### Tailscale

```bash
tailscale status
sudo tailscale serve status
```

Von einem anderen Gerät im gleichen Tailnet die HTTPS-Adresse aufrufen.

### Nextcloud

- Im LAN `http://<PI_LAN_IP>/` aufrufen.
- Im Tailnet `https://<TAILSCALE_MAGICDNS_NAME>/` aufrufen.
- Als Administrator in Nextcloud den Bereich **Übersicht** unter **Verwaltungseinstellungen** auf Warnungen prüfen.

### SSH

```bash
sudo sshd -t
sudo sshd -T | grep -E 'permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|maxauthtries'
```

Ein erfolgreicher `sshd -t`-Lauf bestätigt nur die Syntax, nicht die gewünschte effektive Sicherheitskonfiguration. Dafür die Werte aus `sshd -T` kontrollieren.

---

## 11. Laufende Verwaltung

### Systemstatus

```bash
sudo apt update
sudo apt list --upgradable
sudo systemctl --failed
```

### Pi-hole

```bash
pihole status
pihole -v
```

### Firewall

```bash
sudo ufw status numbered
```

### Fail2ban

```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

### Tailscale

```bash
tailscale status
sudo tailscale serve status
```

### SSH-Konfiguration

```bash
sudo sshd -t
sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin|pubkeyauthentication|maxauthtries'
```

---

## 12. Offene Punkte dieses konkreten Servers

1. **SSH:** `50-cloud-init.conf` enthält `PasswordAuthentication yes`. Passwort-Login ist nicht als deaktiviert bestätigt. Effektive Werte mit `sshd -T` prüfen und korrigieren.
2. **Automatische Updates:** Bestätigen, dass `apt-daily-upgrade.timer` gespeichert, neu geladen und aktiv ist und die nächste Ausführung 03:00 Uhr anzeigt.
3. **DHCP:** Sicherstellen, dass nur ein DHCP-Server im Heimnetz aktiv ist und Clients tatsächlich Pi-hole als DNS-Server erhalten.
4. **Nextcloud-Firewall:** LAN-Zugriff auf Port 80 nach Aktivierung von UFW testen. Die dokumentierte frühere Regelübersicht enthielt keine eindeutige Port-80-Freigabe.
5. **Nextcloud-Plattform:** Installierte Nextcloud-, PHP- und Datenbankversion erfassen und Kompatibilität mit Ubuntu 26.10 prüfen. Nextclouds aktuelle Systemanforderungen führen Ubuntu 26.04 LTS und 24.04 LTS auf.
6. **Dokumentation vervollständigen:** Tatsächlich genutzten Webserver, Datenbank, PHP-Version und Nextcloud-Installationspfad ergänzen, sobald sie auf dem Pi ermittelt wurden.

---

## 13. Sicherheitshinweise für GitHub

Dieses Repository soll öffentlich lesbar sein können, ohne Zugangsdaten offenzulegen.

Niemals committen:

- private SSH-Schlüssel wie `id_ed25519` (ohne `.pub`)
- Tailscale-Auth-Keys oder persönliche Tailscale-Details
- Nextcloud `config.php`, Datenbankpasswörter oder `secret`
- `.env`-Dateien, Passwörter, API-Tokens oder WLAN-Zugangsdaten
- persönliche IP-/MagicDNS-Informationen, falls das Repository öffentlich ist

Vor jedem Push:

```powershell
git status
git diff --cached
```

Dokumentation aktualisieren und hochladen:

```powershell
git add README.md SETUP.md SECURITY.md docs/status.md .gitignore
git commit -m "Add complete Raspberry Pi setup guide"
git push
```

Wenn ein echter Zugangsschlüssel versehentlich hochgeladen wurde, reicht das Löschen in einem neuen Commit nicht aus. Den betroffenen Schlüssel zuerst widerrufen/rotieren und danach die Repository-Historie bereinigen.
