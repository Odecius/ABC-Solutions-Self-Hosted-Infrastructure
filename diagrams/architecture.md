# Architecture Diagram

```text
Public users
   |
Cloudflare delivery layer
   |
Reverse proxy
   |
Containerized applications
   |
Internal databases and services

Authorized administrator
   |
Private overlay network
   |
Management dashboards

Host + containers + database
   |
Private metrics collectors
   |
Prometheus
   |
Grafana
```

The diagram is intentionally conceptual. Operational endpoints and network details are excluded.
