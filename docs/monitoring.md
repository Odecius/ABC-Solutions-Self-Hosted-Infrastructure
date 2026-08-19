# Monitoring

The observability stack provides complementary views of the environment:

- **Prometheus** stores and queries time-series metrics.
- **Grafana** presents dashboards for operational analysis.
- **Node Exporter** exposes host-level resource metrics.
- **cAdvisor** provides container resource and lifecycle metrics.
- **PostgreSQL Exporter** provides database health and activity metrics.

Monitoring endpoints are kept local or private where appropriate, and Grafana is treated as an administrative service. Collector permissions are minimized; cAdvisor operates without unnecessary privileged execution. Components and images are reviewed and updated periodically.

Future work includes actionable alerting, dashboard review and documented response guidance.
