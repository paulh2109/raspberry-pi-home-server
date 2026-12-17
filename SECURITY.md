# Security Policy

This repository documents a personal Raspberry Pi home-server setup. It must not contain credentials or private network identifiers.

## Never commit

- Private SSH keys (`id_ed25519`, `id_rsa`, and similar files)
- Tailscale authentication keys, API keys, or personal device details
- Nextcloud `config.php`, database credentials, salts, or secrets
- `.env` files, passwords, tokens, Wi-Fi credentials, or personal access links
- Publicly identifying LAN or MagicDNS details unless intentionally disclosed

## Before publishing

Review staged changes:

```bash
git status
git diff --cached
```

Keep `.gitignore` enabled, but do not rely on it as the only protection. A file already tracked by Git can still be committed after adding it to `.gitignore`.

If a secret is committed accidentally, deleting it in a later commit is not enough. Revoke or rotate the exposed credential first, then clean the repository history where appropriate.

Review all network ranges, interface names, firewall rules, and service ports before reusing this configuration on another device.
