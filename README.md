# Ansible Remote Software Installer & Infrastructure Auditor

A modular Ansible project for Linux infrastructure discovery, auditing, installation, configuration, and service management.

**Supported OS families:** Debian/Ubuntu and RHEL-compatible (RHEL, Rocky Linux, AlmaLinux), subject to package/repository availability for each role.

## Design principles

- **Discover before changing:** use `playbooks/discover.yml` to inspect remote hosts.
- **Audit without installing:** use `playbooks/audit.yml` to collect package, service, and configuration metadata.
- **Explicit changes:** install/configure/manage actions are separate playbooks.
- **Secrets stay secret:** reports collect configuration paths, permissions, ownership, selected non-sensitive directives, and versions. They do not export complete configuration files by default.
- **Idempotency:** roles use Ansible modules wherever possible.
- **No silent upgrades:** package versions and upgrade behavior must be explicitly configured.

## Quick start

Requirements on the control node:

- Ansible Core (recommended current supported release)
- SSH access to target Linux hosts
- Python 3 on managed hosts (most modules require it)
- Privilege escalation (`become`) for package/service/configuration tasks

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install ansible-core
ansible --version
```

1. Edit `inventory/hosts.ini`.
2. Copy `inventory/group_vars/all.yml.example` to `inventory/group_vars/all.yml`.
3. Review every variable, especially Zabbix server/proxy address and repository settings.
4. Test connectivity:

```bash
ansible -i inventory/hosts.ini linux -m ping
```

## Discovery and audit (read-only intent)

```bash
ansible-playbook -i inventory/hosts.ini playbooks/discover.yml
ansible-playbook -i inventory/hosts.ini playbooks/audit.yml
```

These playbooks gather OS facts, installed package versions for selected software, service states, and configuration-file metadata. They do not intentionally install or modify packages/services. Note: discovery commands may require elevated permissions to inspect some service metadata; review the playbook before use.

## Install Zabbix Agent 2

The initial role installs `zabbix-agent2` from repositories already configured on the target. It does **not** silently add a vendor repository because repository URLs and supported package versions vary by OS release and Zabbix major version.

```bash
ansible-playbook -i inventory/hosts.ini playbooks/install.yml \
  --tags zabbix_agent2
```

Set `zabbix_agent2_enabled: true` and configure `zabbix_server` or `zabbix_server_active` in `inventory/group_vars/all.yml`.

For a controlled rollout, start with one test host:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/install.yml \
  --limit node01 --tags zabbix_agent2 --check --diff
```

`--check` is a preview, not a guarantee: some package/repository/service operations cannot be fully simulated. Validate on a disposable VM first.

## Manage an existing Zabbix Agent 2

```bash
# Check status (read-only audit)
ansible-playbook -i inventory/hosts.ini playbooks/audit.yml --tags zabbix

# Restart only when explicitly requested
ansible-playbook -i inventory/hosts.ini playbooks/manage.yml \
  --tags zabbix_restart -e zabbix_agent2_action=restart
```

Allowed actions in the starter role: `started`, `stopped`, `restarted`, `reloaded`. Use `restarted` only when you intend an immediate restart.

## Configuration reporting and sensitive data

The audit role reports:
- package presence/version,
- service active/enabled state,
- expected configuration path,
- file existence, owner, group, mode, and checksum where available,
- selected non-sensitive directives (for example `Server`, `ServerActive`, `Hostname`).

It deliberately does not copy complete configuration files to the controller. Configuration files may contain passwords, tokens, PSKs, private keys, SNMP communities, or other secrets. If full backups are added later, encrypt them (for example with Ansible Vault), restrict access, and define retention.

## Project structure

```text
inventory/       inventories and host/group variables
playbooks/       discover, audit, install, manage entry points
roles/           reusable software roles
reports/         generated local reports (gitignored)
docs/             design, supported software, security notes
```

## Roadmap

See `docs/SOFTWARE_CATALOG.md` and `docs/ROADMAP.md`. This repository is a starter framework; not every listed product has an implemented role yet.

## Validation

```bash
ansible-playbook -i inventory/hosts.ini playbooks/discover.yml --syntax-check
ansible-playbook -i inventory/hosts.ini playbooks/audit.yml --syntax-check
ansible-playbook -i inventory/hosts.ini playbooks/install.yml --syntax-check
```

Recommended quality checks to add in CI: `ansible-lint`, YAML linting, Molecule tests for roles, and integration tests on disposable Debian/Ubuntu and Rocky/AlmaLinux VMs.

## License

MIT (add your preferred copyright attribution before publishing).
