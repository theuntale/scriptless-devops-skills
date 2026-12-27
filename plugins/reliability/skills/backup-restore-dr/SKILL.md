---
name: backup-restore-dr
description: "Plan, review and test backups and disaster recovery: what to protect, RPO and RTO, 3-2-1 copies, immutable or offline copies, database backups, and restore drills. Use when setting up backups, auditing them, before risky migrations or deletions, or after data loss. Not for live incident handling (incident-response) or high-availability design."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Backup, restore and disaster recovery

Checked: 2026-12. Method is tool-independent. PostgreSQL point-in-time recovery steps match the current PostgreSQL manual chapter (version-specific details may differ; check the manual of your version) "Continuous Archiving and Point-in-Time Recovery" (recovery.signal, restore_command, recovery target). For other tools (restic, borg, snapshots, object-lock features) verify commands and flags in their official docs.

## Purpose and boundaries
A backup counts only if it has been restored. Out of scope: high-availability clustering, security incident forensics.

## Inputs to ask for
What data exists and where; which is irreplaceable; acceptable data loss (RPO) and downtime (RTO) per dataset; current backup tools, schedule, retention, destinations; who holds credentials.

## Steps
If a restore drill fails or exceeds RTO, treat that dataset as unprotected: stop and report to the human.

1. **Read-only: inventory.** List datasets, their location, size and owner, and the current backup of each. Mark any with none.
2. **Classify.** Irreplaceable (originals, databases, secrets, keys), rebuildable (code in git, images), disposable (caches). Protect in that order.
3. **Set RPO and RTO per dataset** with the human. They decide the schedule, not the other way round.
4. **Replication is not a backup**: it copies deletes and corruption. Keep snapshots outside the replica group, and plan recovery for a deliberate delete by an insider as well as for outages. Keep deleted data for a fixed window before purging (example: weeks). **3-2-1**: three copies, two media, one off-site. Add one copy the production credentials cannot delete or overwrite (immutable storage, offline or append-only target, separate account). A backup that the same compromised account can erase is not a defence against ransomware or a mistaken delete.
5. **Databases.** Use the database's own consistent method (logical dump, snapshot with the engine quiesced, or continuous archiving for point-in-time recovery). A copy of live data files is not consistent. For PostgreSQL PITR: base backup plus archived WAL; restore order: stop the server, then keep the old data directory and any WAL not yet archived (rename or copy it, do not delete), restore the base backup into an empty data directory, set `restore_command` (and optionally a recovery target that is after the base backup ended), create `recovery.signal`, start, then inspect the data before letting users in. Follow the manual chapter for exact steps.
6. **Encrypt and protect keys.** Encrypt backups; store the key separately from the backup, and test that you can still get it with production gone.
7. **Protect integrity.** Backups get the same integrity protection as live data; restore tooling verifies it, so a tampered backup cannot be forced back. Validators check only invariants whose failure would hurt users, daily. **Monitor.** Alert on a missed or failed backup, on size anomalies, and on age of the newest good copy.
8. **Restore drill** (mutating, on a scratch target only, never over production): restore into a separate empty environment, run integrity checks, compare record counts or checksums to a known value, measure the elapsed time against RTO and the data age against RPO. After a suspected compromise restore only from a backup taken before the intrusion began (find the start in logs first). Name each stateful component (config of runners and pipelines, history, databases, project data) and keep a tested backup of it; everything else must be rebuildable from the repository. Time one full rebuild from scratch: that number is the real recovery time. Test restores, not backups; alert when the restore drill stops running. Record the result and the exact steps.
9. **Write the recovery runbook** from the drill, in the order a stressed person needs it, with every command and where credentials live (location only, never the secret).
10. **Repeat** the drill on a schedule and after any change of tool, storage or schema.

## Verify
A dated restore drill record exists: what was restored, to where, how long, what was checked, what the data age was. Newest copy is within RPO; measured time is within RTO.

## Failure modes
- Backups never restored, or restored only at sample size.
- Backup credentials able to delete the backups; target in the same failure domain as the data.
- Lost encryption key; retention that expires the only good copy before the damage is noticed.

## Human gate
Changing retention or deleting backups, restoring over anything that exists, writing to production, and rotating or moving encryption keys. Never delete the old backup until the new one has passed a restore drill.

## Ask your AI
"Write a backup and restore plan for <datasets> with RPO <x> and RTO <y>: the method per dataset, the schedule, the retention, an immutable copy, monitoring, and a step-by-step restore drill into a scratch environment with pass/fail checks. Produce config and instructions as files I review. Dry-run by default, idempotent, no secrets in arguments, destructive options absent. Do not run it."
