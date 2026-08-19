# Backup Strategy

The backup strategy combines:

- scheduled PostgreSQL backups;
- integrity checks;
- a defined retention policy;
- an explicit completion marker;
- off-host replication;
- isolated restore testing.

During a security review, a least-privilege permissions issue was found to prevent one backup from completing fully. Filesystem access was corrected without broadly weakening permissions, and the backup was re-run and validated.

The core operational lesson is simple: **a backup is not considered reliable until restoration has been tested**. Scheduling and file presence alone do not prove recoverability.

Operational schedules, storage paths, account names and destinations are deliberately omitted.
