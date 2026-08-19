# Project History

The project began as a Linux server for hosting personal software projects and learning remote administration. Ubuntu Server provided a stable base for command-line operations, SSH access and repeatable maintenance.

Docker was adopted to isolate workloads and make application deployment more consistent. Docker Compose then made multi-service configurations easier to understand and reproduce. PostgreSQL was introduced for applications requiring relational persistence, while persistent data remained separate from disposable containers.

A reverse proxy and Cloudflare-based delivery layer reduced the need for direct public origin exposure. Administrative interfaces were later moved behind a Tailscale private overlay network, separating application users from infrastructure operators.

The observability stack evolved to include Prometheus, Grafana and collectors for host, container and database metrics. Monitoring itself was reviewed as part of the attack surface, leading to private access and reduced container privileges.

Backup automation grew from local database dumps into integrity-checked retention and off-host replication. A permissions defect discovered during review demonstrated that scheduled execution alone does not prove backup completeness. The process was corrected using least privilege and verified with an isolated restore test.

A broader security review covered SSH, firewall rules, Docker exposure, administrative access, secrets, backups and recovery. Credentials suspected of exposure were rotated. System components were updated, followed by a controlled reboot and recovery validation.

The main lesson is that infrastructure maturity comes from repeated review: deploy, observe, back up, restore, harden, document and improve.
