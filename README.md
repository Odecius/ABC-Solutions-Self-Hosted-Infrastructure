# ABC Solutions Self-Hosted Infrastructure

Self-hosted Linux infrastructure, Docker, observability, backup and security lab.

## Project Overview

This repository documents a small self-hosted environment built to run personal software projects and to apply practical infrastructure operations. It covers Linux administration, containerized workloads, secure remote access, monitoring, backups, recovery and ongoing security hardening.

It is a learning and portfolio environment, not a claim of enterprise-scale infrastructure.

## Why This Project Exists

Running an application is only the first operational step. The project exists to document the work required to operate services responsibly: network exposure, access control, secrets, observability, recoverability, maintenance and rollback planning.

## Infrastructure Evolution

```text
Linux server
  -> Docker
  -> Containerized applications
  -> PostgreSQL
  -> Reverse proxy
  -> Cloudflare-based public delivery
  -> Private administrative network
  -> Monitoring
  -> Automated backups
  -> Off-host replication
  -> Restore validation
  -> Ongoing security hardening
```

See [Project History](docs/history.md) for the narrative.

## Architecture Overview

Public applications are delivered through a managed tunnel and proxy layer. Administrative interfaces are reachable only through a private overlay network. Monitoring collectors remain local or private where appropriate, and persistent services are protected by scheduled, verified backups.

See [Architecture](docs/architecture.md) and the [sanitized diagram](diagrams/architecture.md).

## Core Technologies

- Linux Administration and Ubuntu Server
- Docker and Docker Compose
- PostgreSQL
- Networking and reverse proxying
- Cloudflare and Tailscale
- Grafana, Prometheus, Node Exporter, cAdvisor and PostgreSQL Exporter
- Backup, restore and disaster recovery
- SSH and firewall hardening
- DevOps and infrastructure operations

## Security Approach

The environment uses defense-in-depth: key-based SSH, no direct root login, reduced origin exposure, private administrative access, independently reviewed Docker port publishing, least privilege and credentials kept outside source control. Suspected credential exposure is handled by rotation and service revalidation.

See [Security Policy](SECURITY.md), [Security Principles](docs/security.md) and the [sanitized August 2026 review](docs/audits/2026-08-security-review.md).

## Monitoring

Host, container and database metrics are collected for Prometheus and presented through Grafana. Administrative dashboards and collectors are not intended for direct public access. See [Monitoring](docs/monitoring.md).

## Backup & Recovery

The strategy combines scheduled database backups, integrity checks, retention, off-host replication and isolated restore testing. A backup is not considered reliable until restoration has been tested. See [Backups](docs/backups.md) and [Disaster Recovery](docs/disaster-recovery.md).

## Key Lessons Learned

- Applications are not production-ready simply because they run.
- Docker exposure must be reviewed separately from host firewall rules.
- Administrative services should not be unnecessarily public.
- Exposed credentials must be rotated, not merely hidden.
- Least privilege matters for both services and backup processes.
- Backups require integrity checks and real restore tests.
- Monitoring services also require security hardening.
- Infrastructure changes need validation and rollback plans.
- Documentation is part of operations.

## Current Status

The environment is operational and the latest sanitized security review concluded **PASS WITH FOLLOW-UP ITEMS**. This means the identified major issues were remediated while ongoing improvements remain tracked.

## Roadmap

Planned work includes improved alerting, vulnerability scanning, image version pinning, additional backup resilience, periodic restore exercises and sanitized configuration-as-code examples. See [Roadmap](ROADMAP.md).

## Repository Structure

```text
docs/       Architecture, history, security, monitoring and recovery documentation
diagrams/   Sanitized architecture diagrams
examples/   Guidance for future sanitized examples
```

## Security Disclosure Note

This is a public, sanitized repository. Credentials, internal addresses, administrative ports, hostnames, private paths, backup destinations and detailed operational topology are intentionally excluded. Internal audit commands, outputs, logs and operational transcripts are never copied here; public history describes what changed, why it changed and the validated result. Do not submit sensitive infrastructure information in issues or pull requests; follow [SECURITY.md](SECURITY.md).
