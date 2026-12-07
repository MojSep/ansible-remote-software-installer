# Discovery and audit model

The project should answer four separate questions:

1. **Is the software installed?** Package database and executable checks.
2. **Which version is installed?** Package manager metadata and application version command.
3. **Is it running and enabled?** systemd state and process/port checks where appropriate.
4. **How is it configured?** Configuration file locations, existence, owner/group/mode, checksum, and a curated allowlist of non-sensitive directives.

## Important distinction

A file existing does not prove that the application uses it. Some services load multiple files, environment files, command-line flags, drop-ins, or generated configuration. A mature role should discover:
- main config path,
- included config directories,
- systemd unit and drop-ins,
- environment files,
- effective command-line arguments (with secret redaction),
- package-owned files where practical.

## Safe reporting policy

Default reports must not export full configuration contents. They should:
- redact password/token/secret/private-key/PSK/community values,
- allowlist known non-sensitive directives,
- record metadata and hashes,
- avoid collecting `/etc/shadow`, private keys, credentials, and Vault files,
- save reports with restrictive permissions,
- use Ansible Vault or an approved secret manager for sensitive backups.

## Change workflow

Recommended operator workflow:

1. Run discovery.
2. Run audit and review report.
3. Back up the specific configuration file securely.
4. Run a proposed change with `--check --diff` where supported.
5. Apply to one canary host.
6. Validate service health.
7. Roll out to remaining hosts.
8. Keep rollback instructions.

## Future report format

A later version should create one JSON file per host, containing timestamp, host identity, OS details, software name, installed/version state, service state, config metadata, selected sanitized settings, and audit warnings. Avoid embedding secrets.
