# Security policy

Do not publish credentials, private SSH keys, Tailscale authentication keys, Nextcloud secrets, database credentials, or personal network identifiers.

If a secret is committed accidentally, deleting it in a later commit is not sufficient. Revoke or rotate the exposed credential, then remove it from repository history where appropriate.

This repository documents one home-server setup. Review all network ranges, interface names, firewall rules, and service ports before reusing them.
