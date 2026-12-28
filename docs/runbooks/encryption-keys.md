# Runbook: field encryption keys (AWS KMS)

Status: Draft v0 · Owner: [OPS OWNER] · Plan: KMS-PROVIDER, spec `docs/specs/identity.md` section 7, ADR 0008 and 0011.
Legend: **[VERIFIED]** = executed and observed. **[UNTESTED DESIGN]** = written from the code and vendor documentation. Nothing here has run against AWS. The program side is tested with a stand-in for KMS and with the real SDK client against a local stub server; every AWS step, role and policy below is [UNTESTED DESIGN].

## 1. What there is
| Secret | Setting | In uat and prod | If it is lost |
| --- | --- | --- | --- |
| Data keys (names, emails, phones, notes, TOTP secrets, client IP addresses, notification credentials, file names) | `HTM_IDENTITY_WRAPPED_DATA_KEYS` = `1=<base64>,2=<base64>` | wrapped by `alias/htm-medico-<env>-pii` | **everything encrypted with it is unreadable for ever** |
| Blind index keys (find a person by email or phone) | `HTM_IDENTITY_BLIND_INDEX_KEYS`, same form | wrapped by `alias/htm-medico-<env>-identity-hmac` | nobody can sign in by email until every index is computed again from the decrypted values; no tool for that exists |
| Pepper (recovery codes, lockout counters, list cursors, and the derived keys that hash requests in `idempotency_keys` and files in `customer_imports`) | `HTM_IDENTITY_PEPPER` | plain value from Secrets Manager | recovery codes stop working and must be made again |

- `HTM_IDENTITY_KEY_VER` and `HTM_IDENTITY_BIDX_VER` name the version for new values (default 1). `HTM_IDENTITY_DATA_KEY_ID` need not be set; any value other than the alias above is refused. `HTM_KMS_REGION` defaults to `ap-southeast-1`.
- The API, the worker (with consumers or the scheduler on) and `htm-medico-bootstrap` need the **same** values.
- When the pepper is changed, a request from before the change that is repeated with the same `Idempotency-Key` is refused as reuse of the key for up to 24 hours. That is safe: nothing runs twice.
- **Change the pepper only when no customer import is open** (no row of `customer_imports` with status `uploaded`, `dry_run_ok`, `dry_run_failed` or `committing`), and keep uploads of imports off until every process has the new pepper. An import checked before the change cannot be committed after it (it ends as `commit_failed`, a running one stops where it is), and for 24 hours the same file is not recognised as already imported: rows of contacts could then be created twice.
- KMS is called only at the start, once per wrapped key. A running process does not need KMS. So a KMS outage stops new starts and deployments, not the service; and disabling a key does not stop a running process until it is restarted.
- Every wrapped value is bound to environment, purpose and version (encryption context `project`, `env`, `purpose`, `version`). A uat value does not open in prod, a data key does not open as a blind index key, and version 1 does not open as version 2.
- **Never change the number of an existing entry, and never put another key under a number that is in use.**
  - Changed or swapped numbers, or a number that is there twice: the process does not start (uat and prod).
  - Another valid key under the same number: the process does not start either (section 8). In uat, prod and dev.
- The table `encryption_key_checks` makes that possible. It holds one check value per kind of key and version: a keyed hash of a fixed text, made with the key itself. It neither shows the key nor helps to guess it. The first process that starts with a version writes it; the API, the worker and `htm-medico-bootstrap` compare it at every start, and nothing is encrypted, read or looked up before that.
- The pepper has no check value. It has no version, and changing it is allowed (see above): a fixed check value would forbid that.
- Dev uses a local key (`scripts/dev-env.mjs`). `HTM_IDENTITY_MASTER_KEY` outside dev stops the start.

## 2. Permissions [UNTESTED DESIGN]
Credentials come only from the role of the EC2 instance (instance metadata). The code ignores access keys, profiles, AWS endpoints, another metadata address and proxies in the environment, and it uses IMDSv2 only. The same holds for the file storage and the audit checkpoints in uat and prod (`internal/platform/awsrole`). In a container the instance metadata must be reachable: that needs a hop limit of 2.

**What is still trusted in the environment of a process:** `SSL_CERT_FILE` and `SSL_CERT_DIR` name the certificates that Go accepts for AWS, and our own `HTM_*` settings name buckets and keys. So only the deployment may write that environment. Another S3 server (`HTM_FILES_S3_ENDPOINT`, `HTM_AUDIT_CHECKPOINT_S3_ENDPOINT`) is refused at the start outside dev.

| Role | Actions | On |
| --- | --- | --- |
| API, worker, host of the administrator command | `kms:Decrypt` | the `pii` and `identity-hmac` keys of its own environment |
| Operator who makes keys | `kms:GenerateDataKeyWithoutPlaintext` | the same two keys. Not `kms:Decrypt` |
| Key administrator (another person) | manage the key, no use of it | the same two keys |

Nobody needs `kms:Encrypt` or `kms:GenerateDataKey` for this. Limit both use statements with the condition `kms:EncryptionContext:env` = `<env>` and `kms:EncryptionContext:purpose`. The `pii` key also encrypts Secrets Manager secrets and customer imports in S3; those go through their services with permissions of their own.

**Today's Terraform cannot build this table. Change it before uat** (`infra/terraform`, nothing of it is done):
1. `modules/kms`: the statement `NamedRolesUseKey` gives every role in `use_role_arns` `kms:Decrypt`, `kms:Encrypt`, `kms:ReEncrypt*` and `kms:GenerateDataKey*` together, without a condition on the encryption context. An operator in that list could get a data key in plain text (`kms:GenerateDataKey`) or open the existing ones (`kms:Decrypt`). It needs two lists: services with `kms:Decrypt` only, the operator with `kms:GenerateDataKeyWithoutPlaintext` only, both with the conditions above.
2. `modules/kms`: the statement `AccountAdministersKey` names the whole account. So anybody whose IAM rights allow it, every administrator included, may disable the key, schedule its deletion, change its policy or move the alias. These actions need a named key administrator role with MFA.
3. `modules/kms`: there is no `identity-hmac` key, and `use_role_arns` of `pii` is empty: no role can use the key directly.
4. No roles and instance profiles for the API, the worker, the operator and the key administrator; no instance metadata options (IMDSv2 required, hop limit 2).
5. `modules/secrets`: no entries for the wrapped data keys, the wrapped blind index keys and the pepper. The entry `jwt/signing` has no use: the tokens are opaque.
6. No CloudTrail alarms (section 6).

## 3. Set up a new environment [UNTESTED DESIGN]
Do this once, before the first start. No plaintext data key or blind index key exists outside KMS at any time: KMS makes it and returns it wrapped.
1. Create the two keys and aliases, with the protection of section 6, and the roles of section 2.
2. On a host with the operator role (the Docker images of the API and the worker do not contain `htm-medico-bootstrap`; how it gets to the host is not decided):
   ```
   HTM_ENV=uat htm-medico-bootstrap new-data-key -version 1
   HTM_ENV=uat htm-medico-bootstrap new-blind-index-key -version 1
   ```
   Each prints one line `1=<base64>` on standard output: the wrapped value, which opens only under that version. It is not usable without the KMS key, but store it as a secret anyway, so that it cannot be replaced unnoticed.
3. Put the lines into Secrets Manager as `HTM_IDENTITY_WRAPPED_DATA_KEYS` and `HTM_IDENTITY_BLIND_INDEX_KEYS`, and keep a second copy where the database backups are: a restored database is useless without them.
4. Make the pepper without showing it. The secret must exist first; Terraform does not create it yet. It goes from one program to the other through a pipe, not through the screen, a file or an argument:
   ```
   openssl rand -base64 32 | tr -d '\n' | aws secretsmanager put-secret-value --secret-id /htm-medico/uat/identity/pepper --secret-string file:///dev/stdin
   ```
5. Start the API. The log has `identity: field encryption keys unwrapped` with the number of keys. Then create the first administrator.

Never copy a value from one environment to another. Never run step 2 again for a version that is in use and replace the value: section 5.

## 4. The process does not start
The error names the setting and the reason, never a key.
| Error contains | Meaning and action |
| --- | --- |
| `no credentials from the instance role` | no role on the instance, or the metadata service is not reachable from the container (hop limit) |
| `AccessDeniedException` | the role or the key policy does not allow the action it names. The request id finds the call in CloudTrail |
| `NotFoundException` | the alias does not exist in this account and region |
| `the key is disabled or waits for its deletion` | **section 5, at once** |
| `was not made with this key` | value of another environment, purpose or version (numbers changed or swapped), a damaged copy, or an alias that now points to another key |
| `has version N more than once` | a number is there twice. Find out which value was in use before (earlier version of the secret) and give the new key a new number |
| `did not answer in time` | network or KMS outage; each key gets at most 4 tries and 20 seconds. Then the process ends, and the service manager starts it again |
| `ThrottlingException` | many processes started together; it is tried again by itself |
| `HTM_IDENTITY_DATA_KEY_ID must be` | remove the setting |
| `HTM_IDENTITY_PEPPER is the same value as in` | the pepper is also used as the secret it names. Make a new pepper (section 3, step 4) |
| `refused, see docs/runbooks/encryption-keys.md section 8` | the key is not the one this database was written with: **section 8** |

There is no fallback. Do not work around it with a local key: the program refuses, and it would write data that nobody can read later.

## 5. A key is disabled, waits for deletion, or a value is lost
Processes that run still have the keys in memory. **Do not restart, deploy or scale anything** until this is solved.

**The audit log is affected too.** Workers that run go on. But a worker that starts now cannot unwrap the keys and ends, and with it its audit jobs: while no worker runs, nobody compares the audit log with its checkpoints, and no partitions are added. If only the `pii` or the `identity-hmac` key is affected, compare by hand: `htm-medico-worker audit-checkpoint-start -restart` **without `-execute`** needs neither of them, compares the whole log with the newest trusted checkpoint and changes nothing. Look for `the log matches checkpoint` in its output. (The checkpoints themselves are encrypted with the `data` key.)

1. Disabled: the key administrator enables it (`kms:EnableKey`).
2. Waiting for deletion: cancel it (`kms:CancelKeyDeletion`), then enable the key. After the waiting time the key is gone, AWS cannot bring it back, and **all personal data of that environment is unreadable, in the database and in every backup**.
3. The setting was overwritten, or a key was replaced under the same number: restore the earlier version of the secret from Secrets Manager or from the second copy. The check at the start (section 8) stops a process with the wrong key before it writes. Only if a process ran with another key under that number all the same (a version from before the check), rows written since then need that other key: keep both values and ask the developers before anybody writes more.
4. The alias points to another key: point it back.
5. If data is lost: this is a data incident, see [breach-response.md](breach-response.md).

## 6. Protection against deletion [UNTESTED DESIGN]
- Waiting time of 30 days and `prevent_destroy` in Terraform (both are in `infra/terraform/modules/kms`).
- Not possible with today's Terraform (section 2, point 2): `kms:ScheduleKeyDeletion`, `kms:DisableKey`, `kms:PutKeyPolicy` and `kms:UpdateAlias` only for the key administrator, with MFA, never for a running service or a pipeline.
- Alarm on these CloudTrail events: `ScheduleKeyDeletion`, `DisableKey`, `PutKeyPolicy`, `UpdateAlias`, `DeleteAlias`, and on `Decrypt` by any other role.
- Once per quarter restore a backup in uat and read one encrypted field.

## 7. Rotation
- The yearly automatic rotation of the KMS key changes nothing here: old wrapped values still open.
- New data key: make version n+1 (section 3), **add** it to the setting in every process, restart all, and only then set `HTM_IDENTITY_KEY_VER`, and restart again. The two steps are needed because an old process cannot read values of a version it does not have. Old versions stay in the setting as long as any row or backup uses them: without a version that a user still needs, no process starts (section 8). The worker job `customers_rekey` re-encrypts the customer tables every hour. For the tables of identity, notification settings and file names no such job exists.
- New blind index key: do not do this yet. Nothing computes the existing index values again.

## 8. A key is refused at the start
The error names the setting and the version, never a value. The API, the worker and `htm-medico-bootstrap` behave the same, and starting again does not help. **Never delete a row of `encryption_key_checks` to get past it, and do not make a new key.** Processes that still run have the right keys: do not restart them.
| Error contains | Meaning | Action |
| --- | --- | --- |
| `is not the key this database was written with` | the setting holds another key under this number, or the process is connected to the database of another environment or to a restored backup that belongs to other keys | compare `HTM_DB_DSN` with the environment first. Then restore the earlier version of the secret (section 5, point 3). For a restored database use the keys kept with that backup |
| `does not open the email of user <id>`, `does not give the stored index of user <id>` | first start with this check on a database that has users: the oldest or the newest user of this version does not fit the key | the same. If the error stays with every key you have, two keys were used under one number: change nothing and ask the developers |
| `cannot be proven: no data key opens the email of user <id>` | the blind index key can only be tested with a readable email, and no configured data key opens it | restore the data key first |
| `is missing, but stored users need it` | a version was taken out of the setting, but users still use it | put it back |

A new key that is really wanted gets a **new number** (section 7).

- **First start on a database with data.** The key is not trusted: it must open the email of the oldest and the newest user of its version, and give their stored index. Anonymised users prove nothing and are skipped. If a version has no such user, there is nothing to test it with, and its key is taken as new. Only the users are tested: a database with other personal data and no user at all does not occur in normal use, because every record is made by a user.
- **Warning `a key version that was in use before is not configured`.** No user needs that version, but its check value exists. Data of other modules or a backup may still need it. Put the version back unless it was retired on purpose.
- **The database cannot be asked** (unreachable, read-only during a failover, or the migration is missing). The API starts, and so does a worker without consumers, but the keys stay locked: `/health/ready` fails (`encryption_keys` in the log), requests that need personal data fail, and so does every run of the jobs of the modules (the audit jobs run). The check is repeated every 2 seconds and the process goes on by itself. If the key is then refused, the process stops with exit code 1. A worker with consumers and `htm-medico-bootstrap` end at once; the service manager starts the worker again. Known keys need no write, so a read-only database is a problem only for a new version.
- **Dev.** Without keys in the settings a process invents its own; they are not checked and leave nothing in the table. If the start is refused in dev, the terminal has other settings than those the database was filled with: load the old `~/.htm-medico-dev.sh` again. If that file is gone, the personal data in the local database cannot be read any more, and only a new local database helps.
