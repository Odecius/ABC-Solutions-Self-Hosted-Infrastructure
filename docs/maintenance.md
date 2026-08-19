# Maintenance Routine

## Weekly

- Review service and container health.
- Check disk, memory and monitoring health.
- Confirm recent backup completion and integrity signals.
- Review unexpected authentication or service events.

## Monthly

- Review operating-system and container updates.
- Review published services and firewall intent.
- Review Docker port exposure separately.
- Inspect backup retention and off-host replication.
- Review dependency and image advisories.

## Quarterly

- Perform an isolated restore exercise.
- Review private-network access policy.
- Review Cloudflare-published application routes.
- Reassess container privileges and image pinning.
- Update architecture, security and recovery documentation.

Every material change should include pre-change validation, a rollback plan and post-change verification.
