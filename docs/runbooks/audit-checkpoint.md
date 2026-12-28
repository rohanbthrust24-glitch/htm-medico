# Runbook: audit checkpoints

Status: Draft v0 · Owner: [OPS OWNER] · Plan: AUDIT-CHECKPOINT, design `docs/specs/p3-audit-log.md` section 4.
Legend: **[VERIFIED]** = executed and observed. **[UNTESTED DESIGN]** = written from the code and the plan, never run on our infrastructure. **[VERIFIED] locally on 24/12/2026** with the built worker in the dev environment against MySQL 8.4.11 and SeaweedFS 4.59 in containers: the commands of section 3 (also interrupted and repeated), the list command of 4.2, the store and database refusing access (4.3), the query of 4.4, and the sequences 5.1 to 5.4 up to a clean worker after each; for the restore in 5.3 a `mysqldump`, not the backup of `mysql.md`. The alert rules are tested with promtool. **[UNTESTED DESIGN]**: everything on AWS (roles, CloudTrail, KMS, Secrets Manager, S3 itself), the evidence steps of 4.1, the deployed environments, alert delivery.

## 1. What it does
Two worker jobs run at every start of the worker that holds the lease `module-jobs`, and then every hour:
- `audit_checkpoint` checks the signed checkpoints in the store and verifies the audit log from the newest one to its end. Once a day it writes the next one.
- `audit_full_walk` verifies the log from its first row once a week, with short pauses, and records that in a checkpoint. Time: section 3.

They never change or delete a checkpoint, and never write the first one: an operator does that (section 3).

A checkpoint is the object `audit-checkpoints/<number>.json`: number, position and row hash of the log, times, key id, signature. No personal data.

## 2. Settings (worker with `HTM_WORKER_SCHEDULER_ENABLED=true`)
Outside dev it does not start without the first two; in dev the job is left out with a warning.

| Setting | Meaning |
| --- | --- |
| `HTM_AUDIT_CHECKPOINT_BUCKET` | a bucket of its own, made with object lock |
| `HTM_AUDIT_CHECKPOINT_SIGNING_KEY` | **secret** (Secrets Manager): 32 random bytes in base64, an Ed25519 seed. Make it with `openssl rand -base64 32`. Nobody who can write the database may have it, and it must not be in a database backup |
| `HTM_AUDIT_CHECKPOINT_OLD_PUBLIC_KEYS` | public keys (base64, comma-separated) of earlier signing keys, see section 5.1 |
| `HTM_AUDIT_CHECKPOINT_LOCK_DAYS` | write-once time of each object, default 365, at least 2 outside dev. 0 = no lock, only in dev. **A compliance lock cannot be shortened by anybody** |
| `HTM_AUDIT_CHECKPOINT_KMS_KEY_ID` | encryption at rest, default `alias/htm-medico-<env>-data` |
| `HTM_AUDIT_CHECKPOINT_REGION`, `HTM_AUDIT_CHECKPOINT_S3_ENDPOINT` | default `ap-southeast-1`; the endpoint is only for a local S3 server in dev, elsewhere the worker does not start with it |

The checkpoint client writes the same two log lines about the instance role as the file storage: see `files.md` section 2.

The worker role needs on this bucket `s3:ListBucket` and `s3:ListBucketVersions`, and on `audit-checkpoints/*` `s3:PutObject`, `s3:PutObjectRetention`, `s3:GetObject`, `s3:GetObjectVersion`, `s3:GetObjectRetention`; and `kms:GenerateDataKey`, `kms:Decrypt`. It must **not** have `s3:DeleteObject*`. The API and the database administrators need nothing here.

Do not put a lifecycle rule on this prefix: its delete markers would page.

**What protects what.** The object lock keeps every version as evidence, but it does not stop a delete marker or a second version over it. The job finds both, because it lists all versions on every run, and it goes on with the locked first version. That nobody places them at all depends on the missing delete right.

**Only AWS settings guarantee, and not tested:** the role rights above, that compliance mode holds against the account's own administrators, versioning, the KMS key, and that nobody can delete the bucket or the key. The program asks S3 whether the newest checkpoint is locked and fails when it is not.

## 3. First checkpoint (once per environment) {#start}
Until this is done `HtmMedicoAuditCheckpointInvalid` pages. The first checkpoint declares the log as it is now to be right; nothing can prove what happened before.
```
htm-medico-worker audit-checkpoint-start                                                    # dry run
htm-medico-worker audit-checkpoint-start -execute -actor-id <your user uuid> -ticket <reference>
```
It runs with the settings of the worker, verifies the whole log and is recorded in the audit log. It may run for 2 hours; run it where the session stays open. After an interruption run it again: without `-restart` it either starts, or says `there have been checkpoints before`, and then the first run was complete.

Measured on 24/12/2026 with 1,000,004 rows (502 MB) in a local MySQL 8.4.11 container on a developer machine, data in memory: 6 s for one pass over the whole log, 18 s for the weekly walk with its pauses (100 ms after every 10,000 rows). The command makes two passes. A server that reads from disk is slower; not measured.

## 4. Alerts
In all cases read the log line `job failed` with `"job":"audit_checkpoint"` or `"audit_full_walk"`. It names numbers and positions, never row contents. The jobs repeat every hour. The alerts Mismatch, Invalid and Failing end when the same check succeeds, not after some time.

### 4.1 HtmMedicoAuditLogMismatch (page) {#mismatch}
The log does not lead to the signed checkpoint: rows were changed, cut or rewritten. Treat it as a security incident until it is explained.
1. **Do not repair, delete or restart anything.** Was the database restored from a backup in the last hours (mysql.md section 6)? Then rows after the backup are missing and the alert is expected: go to section 5. The error `range starts beyond the chain head` without a restore can also mean that `HTM_DB_DSN` was answered by a replica that lags, or that a failover lost rows (mysql.md §5.1 steps 5 to 7: the lost rows are in the binary logs of the old primary, and `chain_seq` can exist twice): check first which server answers.
2. Keep the evidence: snapshot of the database volume, binlogs, the checkpoints and the S3 access log. Note the position in the error.
3. Tell the owner and the DPO; follow `breach-response.md`. Who had write access to the database since the last good checkpoint?
4. `full walk to checkpoint` in the error: the change is somewhere before that checkpoint, and may be older than a day (up to a week, when the weekly walk last passed).

### 4.2 HtmMedicoAuditCheckpointInvalid (page) {#invalid}
| Text in the error | Meaning |
| --- | --- |
| `there is no checkpoint` | never started in this environment: section 3 |
| `was deleted or written over` | somebody placed a delete marker or a second version over a checkpoint. The first version is still there and was used. List the object versions; CloudTrail (data events) shows who and when |
| `the log knows checkpoint N` | the store has fewer checkpoints than the log noted: removed for good, or the setting names another bucket. Compare the bucket first. If not, the note in the log is forged |
| `have no possible number`, `higher than possible` | a forged note in the audit log, or a forged object |
| `holds what no checkpoint job writes` | more than 100,000 versions, or a list that cannot be read: section 5.4. The log was **not** compared with anything |
| `no checkpoint can be trusted` | see the other lines of the error; the log was **not** compared with anything |
| `number N is gone` | one was removed for good |
| `wrong signature`, `not a checkpoint`, `another checkpoint`, `object is larger` | the object was altered. The locked earlier version of the same object is still there: compare them |
| `a key that is not trusted` | the signing key was changed without its old public key, or a worker still runs with the old key (section 5.1), or somebody signed with another key |
| `another environment` | the bucket of another environment |

Unless a setting explains it, treat it like 4.1: somebody who changes checkpoints wants to hide a change in the log. The page stays, because markers and notes cannot be taken back quietly: after the investigation start again (section 5.3).

List the checkpoints with all versions and delete markers (needs `s3:ListBucketVersions`). Healthy is one version per number, `True` in the last column, and `None` in place of the markers:
```
aws s3api list-object-versions --bucket <bucket> --prefix audit-checkpoints/ --output text \
  --query '[Versions[].[Key,VersionId,LastModified,IsLatest],DeleteMarkers[].[Key,VersionId,LastModified,IsLatest]]'
```

### 4.3 HtmMedicoAuditCheckpointFailing, FullWalkStale (tickets), Stale, MetricAbsent (pages) {#failing}
These do not say that the log was changed. They say that nobody would see it: whoever takes away the job's access can do that on purpose. So they become a page after about a day; find out then who changed the grant, role or setting.
- `kind="store"`: S3 does not answer, refuses access, `no credentials from the instance role` (no role on the instance, or its metadata cannot be reached; keys in the environment do not count outside dev), or `is not write-once` (the bucket has no object lock). Check the role, the bucket and the endpoint.
- `kind="other"`: the database (also a revoked grant) or the signing key; see the error.
- Stale (page): no new checkpoint for 26 hours. With another audit alert: solve that one. Alone: is a worker with the scheduler running? A worker that cannot unwrap the field encryption keys does not start: [encryption-keys.md](encryption-keys.md) section 5, also for a comparison by hand until then.
- MetricAbsent (page): for a day no running worker has read a trusted checkpoint.
- FullWalkStale (ticket): no complete walk from the first row for 9 days. Is the worker restarted before a walk ends (time: section 3)?

### 4.4 HtmMedicoAuditCheckpointRestarted (page) {#restarted}
Somebody ran `audit-checkpoint-start -restart`, or the numbers began again in another bucket. The page lasts a day, and up to three days when the numbers fell. It compares with the values of one to three days ago, so **after an outage of the worker or of Prometheus of more than three days it does not fire**: then look for `start_requested` by hand with this query. Find out who, which ticket, and `log_check`:
```
SELECT created_at, LOWER(HEX(actor_id)) AS actor, after_json FROM audit_log
WHERE action = 'platform.audit_checkpoint.start_requested' ORDER BY chain_seq DESC LIMIT 5;
```
`log_check` is `matches`, `mismatch`, or `no_trusted_checkpoint` (nothing was compared: expected only in 5.2, 5.4 and for a lost key). Without the owner's approval, or with `log_check` = `mismatch` that nobody expected, treat it like 4.1. No such entry: the signing key was used elsewhere, or the log was rewritten: treat it like 4.1, and 5.2.

## 5. Change of key, restored database, lost checkpoints {#restart}
`-restart` starts a new series: the numbers go on, the old objects stay, and the proof for everything before it is given up. So it needs the owner's approval, and only after 4.1 or 4.2 is explained. It refuses a log that is broken in itself. Everybody on call gets the page of 4.4.

Run it first without `-execute` and give the output to the owner: it compares the whole log with the newest trusted checkpoint and changes nothing. If it ends with `a worker wrote number N just now`, run it again.

### 5.1 New signing key, and nobody else knows the old one
No restart is needed; the proof goes on.
1. With the present settings, `htm-medico-worker audit-checkpoint-start` prints `public key=...`. Note it. The error `there have been checkpoints before` after it is expected; nothing was changed.
2. Make the new key (section 2). **Stop every worker with the scheduler**, set the new signing key and put the public key of step 1 into `HTM_AUDIT_CHECKPOINT_OLD_PUBLIC_KEYS`, then start them. A worker that still has the old settings does not trust the new checkpoints and pages (4.2).
3. Wait for the next checkpoint, at most a day: log line `job done`, or `htm_medico_audit_checkpoint_number` rises.
4. Before you remove the old public key, run `htm-medico-worker audit-checkpoint-start -restart` (no `-execute`) with the new key alone. `the log matches checkpoint N` and no warning: remove it and restart the workers. `none of them can be trusted`: too early.

Later runs need only the newest checkpoint. If that one is ever altered, put the old public key back to compare the log with older ones.

### 5.2 The old key was stolen, or may be known to somebody else
From the time of the theft its signature proves nothing: whoever has it, with write access to the bucket, can sign false checkpoints, and with write access to the database rewrite the log to match. So **do not** list its public key.
1. Security incident: `breach-response.md`, owner, DPO. If it was taken from the worker host, the database password and the AWS role of that host are known too: change them as well.
2. Stop every worker with the scheduler. Keep the evidence (4.1 step 2) and list the checkpoints (4.2). Compare their times with CloudTrail: each must have been written by the worker role, about one a day and one more a week. One that was not is false.
3. With the old settings, run `htm-medico-worker audit-checkpoint-start -restart` without `-execute`. The checkpoint that it names must be one that you trust after step 2, best one from before the theft. Only then does `the log matches` prove something, and only up to that checkpoint. If a false one is the newest, the command cannot skip it: tell the owner that the log is unproven until a developer has compared it with the last good one.
4. Set the new signing key, leave `HTM_AUDIT_CHECKPOINT_OLD_PUBLIC_KEYS` empty, and delete the old secret.
5. `htm-medico-worker audit-checkpoint-start -restart -execute -actor-id <your user uuid> -ticket <reference>`. The warning `none of them can be trusted` and `log_check` = `no_trusted_checkpoint` are expected here, so put the output of step 3 into the ticket.
6. Start the workers. False checkpoints with the old key are now `a key that is not trusted` and page.

### 5.3 Database restored, checkpoints deleted or written over, or signing key lost
1. `htm-medico-worker audit-checkpoint-start -restart`. `DOES NOT MATCH` is expected only after a restore. With a lost key set a new one first; then `none of them can be trusted` is expected, unless you still have its public key: list that, and use 5.1 without a restart.
2. After the approval the same with `-execute -actor-id <your user uuid> -ticket <reference>`.
3. The alert ends with the next run: restart the worker, or wait an hour.

### 5.4 The bucket cannot take a new series, or is lost
`no new series can start in this bucket`: it holds a forged highest number, or far too many objects. Nothing was changed.
1. Make a new bucket with object lock and the same rights; keep the old one as evidence.
2. Stop the workers, change `HTM_AUDIT_CHECKPOINT_BUCKET`, then 5.3. Until the start the job reports `the log knows of number N`. With an empty bucket there is nothing to compare: `none of them can be trusted`. Compare in the old bucket first if it can still be listed.
3. Start the workers. The numbers go on from the notes in the log.
