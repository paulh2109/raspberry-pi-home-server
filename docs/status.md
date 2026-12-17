# Setup status

## Completed / tested
- Raspberry Pi 5 with Ubuntu 26.10.
- Pi-hole installed; web administration configured on TCP port 8081.
- Nextcloud installed directly on the host (without Docker).
- Tailscale installed and remote access to Nextcloud tested.
- UFW enabled with default deny for incoming and allow for outgoing traffic.
- LAN and Tailscale firewall allowances added for the services listed in the README.
- Fail2ban installed and SSH jail enabled.
- Ed25519 SSH key login tested successfully.

## Configured, final verification still needed
- `unattended-upgrades` installed and enabled; daily systemd timer configured for 03:00. Confirm active state and next run with `systemctl list-timers apt-daily-upgrade.timer`.

## Not yet confirmed / open
- Effective SSH password-authentication setting. The cloud-init drop-in contains `PasswordAuthentication yes`, so verify using `sudo sshd -T` before claiming password login is disabled.
- Effective X11 and forwarding settings.
