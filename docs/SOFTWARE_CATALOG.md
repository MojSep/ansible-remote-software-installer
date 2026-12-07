# Infrastructure software catalog

The catalog is a roadmap, not a claim that every role is already implemented. Prioritize tools commonly used by Linux, infrastructure, and DevOps engineers.

## Monitoring and observability
- Zabbix Agent 2 — host monitoring agent.
- Prometheus Node Exporter — Linux host metrics.
- Prometheus — metrics collection and alerting.
- Grafana — dashboards and visualization.
- Alertmanager — Prometheus alert routing.
- Telegraf — metrics collection agent.
- OpenTelemetry Collector — telemetry pipeline.
- Netdata — host and application monitoring.

## Logging
- Filebeat — log shipping to Elasticsearch/Logstash.
- Fluent Bit — lightweight log processor/forwarder.
- Vector — observability data pipeline.
- Promtail — legacy Loki log shipping; consider Grafana Alloy for new deployments.
- Elasticsearch, Logstash, Kibana — centralized log platform components.

## Containers and orchestration
- Docker Engine and Compose plugin.
- containerd.
- Kubernetes components: kubelet, kubeadm, kubectl (version compatibility must be managed).
- Helm.
- CRI-O.
- CNI plugins (cluster-specific and potentially disruptive; separate role only).

## Linux and infrastructure services
- NTP/Chrony.
- OpenSSH server/client configuration.
- NFS utilities and mount configuration.
- Samba client/server.
- LVM tools.
- smartmontools.
- mdadm.
- rsyslog.
- auditd.
- firewalld / UFW.
- Fail2ban.
- unattended-upgrades / dnf-automatic.

## Automation, CI/CD, and source control
- Ansible (normally installed on the control node; managed nodes usually need Python and SSH).
- Jenkins agent (controller/agent architecture and credentials require care).
- GitLab Runner.
- Git.
- Terraform (typically control/automation node).
- Packer.

## Security and identity
- Wazuh agent.
- osquery.
- AIDE.
- ClamAV.
- SSSD / realmd (domain integration requires environment-specific configuration).
- Vault agent (requires secure bootstrap and token handling).

## Databases and caches
- PostgreSQL client/server.
- MariaDB client/server.
- Redis.
- MongoDB tools.
- Backup agents and exporters.

## Network utilities
- bind-utils/dnsutils.
- tcpdump.
- traceroute.
- mtr.
- ethtool.
- iperf3.
- nmap (only where authorized).

## Custom software
- Download a binary or archive from an approved URL.
- Verify SHA256 checksum/signature.
- Install to a defined path.
- Create a dedicated system user/group if required.
- Create systemd unit and configuration from templates.
- Enable/start service and validate health.

## Implementation priority
1. Zabbix Agent 2
2. Node Exporter
3. Docker Engine
4. Filebeat or Fluent Bit
5. Chrony, SSH hardening, auditd
6. Wazuh Agent
7. Kubernetes node prerequisites and kubelet
8. Custom binary installer
9. Jenkins/GitLab Runner
10. OpenTelemetry Collector

Do not combine all Kubernetes bootstrap operations into a generic "install kubelet" role. Kubernetes versions, package repositories, CRI runtime, cgroup driver, swap, kernel modules, sysctl settings, CNI, certificates, and cluster join are related but distinct concerns.
