# Sanitized Architecture

The environment separates public application delivery, private administration and internal observability.

```text
Internet
   |
Cloudflare
   |
Secure Tunnel / Proxy Layer
   |
Containerized Applications
   |
Internal Services / Databases

Administrative access
   |
Authorized Workstation
   |
Private Overlay Network
   |
Management Interfaces

Observability
   |
Host + Containers + Database
   |
Metrics Collectors
   |
Prometheus
   |
Grafana
```

## Design principles

- The origin does not require unnecessary direct public web exposure.
- Administrative interfaces are isolated from the public Internet.
- Application delivery and administrative access use separate trust paths.
- Persistent application data is separated from disposable containers.
- Monitoring endpoints remain local or private where appropriate.
- Operational details are omitted from this public model.
