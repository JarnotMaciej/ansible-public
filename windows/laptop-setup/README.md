# Windows Laptop Setup

An opinionated Windows automation baseline for home use.

Goal: improve security, keep long-term maintenance simple, and avoid hardening that breaks everyday usage.

Reality check: this is not an enterprise benchmark and some settings are deliberately pragmatic.

Test status: validated on a VM before deployment on a real laptop.

Portfolio highlights:

- Security-minded artifact handling: language pack and printer driver binaries are expected from private Azure Blob links (tokenized/SAS-style access), not committed into this repository.
- Legal and operational hygiene: external vendor binaries stay out of git history to reduce redistribution/legal risk.
- Practical least-privilege approach: printer installation uses extracted INF driver files instead of installing a full vendor suite.
- Engineering process: tested first on VM, then deployed to a live machine.

Before running:

- Replace placeholders in `inventory.yml`, `main-playbook.yml`, and `group_vars/all.yml`.
- Store real passwords in Ansible Vault, not in plain text.
- Verify printer driver URL and device-specific settings.

Install collection:

```bash
ansible-galaxy collection install chocolatey.chocolatey
```