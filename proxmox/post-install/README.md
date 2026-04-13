# Proxmox Post-Install

Opinionated post-install automation for a single Proxmox host.

What it does: kernel and boot tweaks, service masking, zram, Proxmox config, unattended upgrades, log rotation, and SSH/sudo setup.

What it does not do: cluster management, fully generic hardening, or safe defaults for a random production environment.

Required manual input: your inventory, credentials, SSH keys, backup/storage details, and any environment-specific trust decisions.

Run it with:

```sh
ansible-playbook -i inventory.yml main-playbook.yml
```

Test this on a throwaway machine first. If your host is not basically the same as mine, expect to edit the tasks.