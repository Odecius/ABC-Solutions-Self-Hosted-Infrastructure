# Security Policy

## Public documentation boundary

Security-sensitive infrastructure details are intentionally excluded from this public repository. Do not publish credentials, addresses, administrative ports, private paths, internal hostnames, tunnel identifiers, connection strings, private topology or recovery material.

## Security principles

- SSH uses public-key authentication; password authentication and direct root login are disabled.
- Management interfaces are removed from direct Internet exposure.
- Administration uses a private overlay network.
- Public applications are delivered through Cloudflare.
- Host firewall rules and Docker published ports are reviewed independently.
- Monitoring endpoints are local or private where appropriate.
- Sensitive environment files stay outside Git with restrictive permissions.
- Suspected credential exposure triggers rotation and connectivity validation.
- Backup recoverability is verified through isolated restore tests.

## Reporting

Do not open a public issue containing sensitive information. Use the repository owner's private security-reporting channel when available. Include only the minimum information required to reproduce a documentation or security concern.
