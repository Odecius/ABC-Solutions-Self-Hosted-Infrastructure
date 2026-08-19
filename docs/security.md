# Security Approach

Security is treated as an ongoing operational process based on defense-in-depth.

## Access

- SSH is key-based.
- Password-based SSH and direct root login are disabled.
- Administrative dashboards use a private overlay network.
- Access is revalidated after significant maintenance.

## Exposure

- Public applications use a managed tunnel and proxy layer.
- Administrative interfaces are not directly public.
- Host firewall rules and Docker-published ports are reviewed separately.
- Monitoring endpoints remain local or private where appropriate.

## Secrets and least privilege

- Operational environment files are excluded from source control.
- Filesystem permissions are restrictive.
- Credentials suspected of exposure are rotated and dependent services are revalidated.
- Containers run without unnecessary privileges.

## Recoverability

- Backups use integrity checks and retention.
- Copies are replicated off-host.
- Restoration is tested in an isolated temporary environment.

Exact infrastructure settings are deliberately excluded from this public repository.
