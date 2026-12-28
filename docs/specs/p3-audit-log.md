# P3 Audit log: hash chain, verification and its limits

Status: design note. Code: `apps/api/internal/platform/audit`. Tables: `audit_log` (0004), `audit_chain_head` (0113).

## 1. What it protects

Each row carries `chain_seq`, the hash of the previous row and its own hash. `audit_chain_head` holds the last `chain_seq` and hash.

| Change made directly in the database | Found by `Verify` |
|---|---|
| A row edited, deleted, inserted, duplicated or moved, later hashes not recomputed | Yes |
| Rows cut from the end, head left alone | Yes |
| Rows added above the head, or with `chain_seq` 0 | Yes, when the range ends at the head |
| A row edited and every later hash **and the head** recomputed | **No**; the signed checkpoint shows it for rows up to the checkpoint (section 4) |
| Rows cut from the end and the head moved back to the last remaining row | **No**; the signed checkpoint shows it when it lies in the part that was cut |
| A forged row appended with the application's own rights (INSERT on `audit_log`, UPDATE on the head) | **No**, and no checkpoint shows it: it is a valid row with false content |

The hash has no key, so anyone who can write both tables can recompute it. The chain is therefore not proof against a database
administrator or a stolen migration account. The first barrier is the grants: the application account has SELECT and INSERT on
`audit_log`, and SELECT and UPDATE on `audit_chain_head` (no INSERT: migration 0113 creates the only row).

## 2. Writing

- `Append` runs in the caller's transaction and holds the head row lock until it ends. Audited transactions are therefore serial:
  call `Append` last. `*sql.DB` and `*sql.Conn` are refused, because autocommit would release the lock between the steps.
- Numbers in `before` and `after` must be integers that fit int64 or uint64. MySQL prints other numbers its own way, and the way can
  change with a version, so their hash could not be reproduced. Money and other decimals are passed as strings.
- Validation errors name the field or JSON path, never the value. A key that does not match `[A-Za-z0-9_]{1,64}` is printed as `(key)`
  and a long path is shortened, but keys must still be field names, not data.
- `before` and `after` may each have 64 KiB as canonical JSON. By their field limits the present API callers
  (customer, site, approval policy with 50 rules) stay below 16 KiB.
- Every error from `Append` means that the caller rolls back, so **a refused entry also refuses the business action**. A bulk change must
  not list its rows or old values: it audits counts and ids, in several entries when needed.
- A deadlock (error 1213) rolls back the whole transaction: run all of it again, not only `Append`.

## 3. Verifying

One call reads at most `MaxVerifyRows` (10,000) rows in one read-only REPEATABLE READ snapshot. A longer range returns `ErrMoreRows` with
the position reached. A job continues from there until it gets nil, so no snapshot stays open for the whole log:

```go
res, err := audit.VerifyFrom(ctx, db, start, 0) // zero value, or a trusted checkpoint
for errors.Is(err, audit.ErrMoreRows) {
	res, err = audit.VerifyFrom(ctx, db, res.Last, 0)
}
```

| Result | Meaning for the job |
|---|---|
| nil | Correct up to the head |
| `ErrChainBroken`, `ErrHead` | Alert. Keep the database as it is for the investigation |
| `ErrBeyondHead` alone, `ErrInvalidRange` | Wrong arguments |
| anything else | Operational (timeout, connection, grants): call `VerifyFrom` with `res.Last` again, after a pause |

`VerifyFrom` keeps the position on every error except `ErrInvalidRange`, so the retry also works after a partition was dropped. `Verify` with
`from` above 1 does not know its position until it has read the row before `from`; while `Last.Seq` is 0, repeat the same call.

A new monthly partition can appear during a walk (`Partitioner`, runbook `docs/runbooks/mysql.md` §5.6). InnoDB shows a snapshot from before
the split no rows in the partitions that were rebuilt, and no error. `Verify` therefore opens `audit_log` before it takes its snapshot: the split
then waits, or is over. Any other reader that compares the log inside one REPEATABLE READ transaction must do the same.

A walk sees later appends in later snapshots. A row that is changed behind the walk is found by the next full walk.

## 4. Signed checkpoints outside the database

Built with `AUDIT-CHECKPOINT` (`apps/api/internal/platform/audit/checkpoint`, worker job `audit_checkpoint`, `docs/runbooks/audit-checkpoint.md`).
It closes the first two "No" rows of the table in section 1 for rows up to the newest checkpoint. The forged row stays open; only grants,
credentials and review of the entries limit it.

1. **Record.** `audit-checkpoints/<number>.json` holds number, series and the position where that series began, environment, `last_seq`, `row_hash`, time, time of the last full walk, key id
   and format version, and an Ed25519 signature over exactly these bytes (Go standard library). No personal data. The key id is derived from the
   public key. Because every record carries the start of its series, a run reads only the newest one, and an old signing key can go as soon as a
   record is signed with the new one.
2. **Every hour** the job `audit_checkpoint` looks at the store (point 4) and passes the newest trusted record to `VerifyFrom`, up to the head. **Once a
   day**, and only when all of this is clean, it writes the next record. A log rewritten before the checkpoint fails, because the first row
   after it no longer links to the signed hash. A fault in the store does not stop the verification of the log.
3. **Once a week** a second job, `audit_full_walk`, walks from row 1 to the checkpoint and must arrive at the signed hash. This finds edits to rows behind
   the checkpoint. It pauses between parts, and the daily record never waits for it. An interrupted walk begins again.
   A job that drops partitions must change this start (see below).
4. **What keeps a record, and what finds an attack on it.** These are three different things:
   - *The object lock keeps evidence, nothing more.* In compliance mode a locked **version** cannot be changed or deleted before its time. But S3 still accepts
     a delete marker or a second version **over** it, and a plain read or list then shows an older record as the newest, or a false one. The lock does
     not prevent that.
   - *The version check finds it.* Every run lists all versions below the prefix. Every delete marker and every second version in the present series is
     `ErrInvalid` and pages. The record that counts is the first version of the highest number, which the lock keeps, so the log is
     still compared with the right one, also when somebody forged the entries of point 5 to match.
   - *The missing delete right prevents it.* The worker role must not have `s3:DeleteObject*`, and nobody with write access to the database should have rights on the
     bucket. These are AWS settings; no test here proves them.
   The program itself writes each number once (`If-None-Match`), so two workers cannot write over each other.
5. **The log remembers the numbers.** After each record the job appends `platform.audit_checkpoint.written` to the audit log. When the highest number there is
   higher than the store has, the store was emptied or exchanged. This is a second line only: whoever can write the database can forge the entries. An entry
   without a possible number (1 to 100,000) is `ErrInvalid` too. Entries from before the present series do not count.
6. **The first record is a decision** of an operator (`audit-checkpoint-start`). The job only reports that there is none. A restart gives up the proof of the
   earlier records, so the command first compares the whole log with the newest trusted one, shows the result and writes it into its audit entry. The
   number of the series and the newest number are metrics: a higher series, or a lower number (another store after the entries of point 5 were erased), pages.
7. **Three kinds of failure** with alerts of their own: the log does not match, a checkpoint is missing or not genuine, the store cannot be used.

Limits:
- Rows written after the newest checkpoint are unprotected against a full rewrite, so a day is the exposure window.
- To hide a rewrite of older rows, somebody needs write access to the database **and** must remove a record for good. A delete marker is not enough
  (point 4). For good is possible only in a bucket without a working lock, after the lock time, or by pointing the worker to another bucket.
- An older checkpoint whose lock time has passed can be deleted for good and replaced by a false one without anybody noticing, because a run reads only
  the newest record. That loses old evidence only: the newest checkpoint still proves the whole log before it.
- Somebody with the signing key and write access to both can go on in the present series with false records, and **nothing pages**: they are genuine for
  every check. A new series does page, also in another store. The worker host has all three, except the right to change old rows and to delete objects.
  After a theft of the key: runbook section 5.2.
- The signing key comes from the configuration until CHECKPOINT-SIGNER is done; then it should never leave KMS (`Signer` is the place for it). KMS-PROVIDER
  brought the field encryption keys only.

**Dropping a partition** removes the predecessor of the first remaining row, so `Verify` from there fails. Before the drop, verify up to
the last row that goes and store its checkpoint outside the database. Partitions follow `created_at` and the chain follows `chain_seq`; they can disagree by a
few rows around midnight when clocks differ. The drop job must check that the partition holds exactly the rows up to the checkpoint.

Open for the owner (PROGRESS.md, owner actions 63 to 66): bucket and lock time, who may read, the intervals, who holds the key and approves a restart.

## 5. Reading

`GET /v1/audit-events` (permission `audit.read`, staff with scope `all`) uses `audit.List`: one query, newest first by `(created_at, id)`, with
the indexes of 0004 (actor) and 0009 (time, target, action). A time range or a cursor limits the partitions that are read. `audit.List` masks on
the way out: accounts of operators, the id of the checkpoint key, the HMAC of an unknown sign-in address, device data, and mail addresses, NRIC and (in reasons) phone numbers
that somebody typed, and IP addresses. **Names in reason texts cannot be recognised and are shown**, and so is a phone number written in an
unusual way; staff must not type them. A bare eight-digit number in a reason can be hidden by mistake. This is a second barrier; writers must still store ids and codes only. The stored row and its hash do not change.
