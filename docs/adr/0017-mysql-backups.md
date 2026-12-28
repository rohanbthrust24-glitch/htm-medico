# 0017 MySQL backups: tools, encryption and restore
Status: Proposed (project owner to accept) · Date: 24/12/2026 · Decider: project owner
## Context
RPO 5 minutes and RTO 1 hour (MASTER-PLAN §8.10) need a daily full backup plus continuous copies of the binary logs. Backups hold personal data, so they must be encrypted before they leave the server. The runbook left the tool open.
## Decision
- **Percona XtraBackup 8.4** (8.4.0-8, 23/11/2026) for the full backup, taken from the replica while it runs. **`mysqlbinlog --raw`** copies the binary logs of **both** servers every minute, each into a folder named after the server and the start of its log history, so a failover needs no switch-over of the backup and a server whose logs start again at `binlog.000001` overwrites nothing. A shipped file is only replaced by a longer copy that begins with the same bytes. On S3, versioning and a write-only role must guard the same rule.
- **`age` 1.4.0** encrypts the stream before it is written. The database host has only the public key: whoever takes over that host cannot read old backups. The private key is needed only for a restore and belongs in Secrets Manager under a separate role. S3 with KMS encryption comes on top.
- Restore goes to a separate server without a network. Binary logs are replayed on top; GTIDs skip what the full backup already has, and show what is missing: replay refuses a history with a gap, and a time later than the last shipment.
- Every complete shipment also stores what the server had executed at that time. Without it nobody can tell complete logs from logs that end too early.
## Consequences
One more tool (`age`, BSD licence, one binary). **Losing the private key means losing every backup:** it needs a second, offline copy held by a named person. Key rotation applies to new backups only.
The restore is tested by `infra/ha/ha.sh drill mysql-restore`, with a backup of 122 MB. The time for the real data size is not known.
Retention is not implemented: the number of days is an open owner decision, and S3 lifecycle rules will enforce it.
## Alternatives considered
- **XtraBackup's own encryption:** symmetric, so the database host would hold the key that opens every backup.
- **S3 encryption only:** protects against stolen disks, not against anybody who may read the bucket.
- **`mysqldump`:** restore of large data takes hours. **MySQL Enterprise Backup:** paid licence.
- **EBS snapshots:** fast, useful as an addition; tied to the same AWS account that they should protect against.
## Sources
<https://github.com/percona/percona-xtrabackup> · <https://hub.docker.com/r/percona/percona-xtrabackup/tags> · <https://github.com/FiloSottile/age/releases/tag/v1.4.0>
