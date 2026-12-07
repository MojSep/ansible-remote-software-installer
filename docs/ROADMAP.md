# Roadmap

## v0.1 — Starter
- [x] Inventory and global variables example
- [x] Read-oriented host discovery
- [x] Initial Zabbix Agent 2 install/configure role
- [x] Zabbix audit and service management tasks
- [x] Starter audit tasks for Docker and kubelet
- [ ] Test on clean Debian/Ubuntu VM
- [ ] Test on clean Rocky/AlmaLinux VM

## v0.2 — Reporting
- [ ] Per-host JSON report saved on controller
- [ ] Report timestamp and schema version
- [ ] Secret redaction and configurable allowlists
- [ ] Package/service/config inventory for all catalog entries

## v0.3 — More roles
- [ ] Node Exporter
- [ ] Docker Engine and Compose plugin
- [ ] Filebeat / Fluent Bit
- [ ] Chrony
- [ ] OpenSSH audit and hardening
- [ ] Wazuh Agent

## v0.4 — Quality and safety
- [ ] ansible-lint and YAML lint CI
- [ ] Molecule tests
- [ ] Idempotency tests
- [ ] OS/version support matrix
- [ ] Rollback and backup strategy
- [ ] Signed/checksummed custom binary installer

## v1.0 — Operations
- [ ] Unified CLI wrapper (optional)
- [ ] HTML/JSON/CSV reporting
- [ ] Change approval mode
- [ ] Drift detection
- [ ] Role version pinning
