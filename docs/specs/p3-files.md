# Design note: p3-files (file service, P3-02)
Status: Draft design note for the owner's approval. Every value marked [PROPOSED] is configuration and needs a decision (§9).
Sources: MASTER-PLAN §0 P3-02, "Files" (private S3, presigned browser uploads, metadata and access checks in MySQL), §8.6 (KMS keys per environment and data class, PDPA), §8.9 (bucket name); `pdpa-data-inventory.md` D08 to D10; `customers-sites-contacts.md` 8.4 and 8.7; ADR 0011 (field encryption), ADR 0013 (outbox); ADR 0014 (ClamAV and SeaweedFS, accepted 23/12/2026).

## 1. Scope
Packages `internal/platform/storage` (thin S3 client, no business knowledge), `internal/files` (state, access, scan, jobs) and `internal/files/clamav` (the scanner). Table `files` (migration 0340). There are no HTTP routes yet: they need the contract first (lane A).
Not included: thumbnails, multipart upload, quotas per user, rescan of old files, folders and sharing.

## 2. Flow
1. **Start.** `StartUpload(purpose, name, type, size, sha256)`. The caller must be allowed by the purpose. The answer is a presigned `PUT` for one object in `quarantine/`, with length, type, SHA-256, encryption headers and `If-None-Match: *` signed. An `Idempotency-Key` is required: a repeated request gets the same file and a new link, which ends when the first one does.
2. **Upload.** The browser sends the bytes directly to S3 with exactly the returned headers. `412` means that an earlier try has arrived: go on with step 3.
3. **Complete.** `CompleteUpload(id)`, uploader only. A guarded update moves the row to `uploaded` and writes the event `file.uploaded`. Repeating it returns the current state and writes nothing.
4. **Scan.** The worker claims the row, reads the object **once into memory**, checks length, SHA-256 and real content type, and gives the same bytes to the scanner. If they are clean, it writes **those bytes** to `clean/` and then marks the row `clean`.
5. **Download.** `Download(id)` checks access and state, writes an audit entry and returns a presigned `GET` that lives for one minute.

**Why the bytes are written again and not copied.** The upload link stays valid for its lifetime, so the quarantine object can be replaced after it was scanned. No download ever points at quarantine, and what is released is the buffer that was scanned. This does not depend on ETags, versions or conditional requests of the S3 server. The cost is memory: one file per running scan, so `MaxBytes` has a hard ceiling of 64 MiB.

## 3. States
| Status | Meaning | Next |
| --- | --- | --- |
| `pending` | link issued | `uploaded`, `expired`, `deleted` |
| `uploaded` | waiting for the scan, or being scanned | `clean`, `rejected`, `scan_failed`, `deleted` |
| `clean` | the only readable state | `deleted` |
| `rejected` | `reject_reason`: `missing`, `size_mismatch`, `checksum_mismatch`, `type_mismatch`, `forbidden_content`, `malware` | final |
| `scan_failed` | the scanner never gave a verdict | final |
| `expired` | not completed in time | final |
| `deleted` | removed by its module or by retention | final |

These are technical states, not business statuses. Every change is `UPDATE ... WHERE id = ? AND status = ?`; zero rows changed means another process was faster, and the loser writes no audit entry and no event.
**Scan claim.** `scan_attempts` is raised by the claim and is the fencing token; `next_scan_at` is both the lease end and the retry time. A worker that lost its lease cannot release or reject. Its clean object has its own key (`clean/<id>/<attempt>`), and it deletes only that one.
**ClamAV.** `clamd` runs on the same host as the API and the worker, about 1 GiB of memory on each host [owner to confirm] (ADR 0014). It has no TLS, so files must not cross a network: outside dev only a Unix socket is accepted at startup; TCP, also on 127.0.0.1, is for dev. The adapter uses INSTREAM. Only the exact answer `stream: OK` with nothing behind it, after the whole file was sent and before the time ended, is clean.
**Self-test.** By default `clamd` answers OK for content it did not scan completely. So before the first scan, after every failed connection or command and every minute, `clamd` must (1) have signatures that are not older than the limit (F15), (2) find the EICAR test virus and (3) answer a deeply nested zip with a limit alert, which needs `AlertExceedsMax yes` and a `MaxRecursion` under 40. Until all three pass, every scan is an error, and a failure in another scan during the test makes the test fail too. **Known gap:** a `clamd` that is restarted with bad settings between two scans, so that no command fails, goes unnoticed until the next test, for up to one minute. The signature date is the metric `htm_medico_clamav_signatures_timestamp_seconds`; infrastructure adds the alert.
**Limit alerts.** A file that reaches a limit of `clamd` was not scanned completely and ends `scan_failed` when a limit alert comes on the second attempt or later. The time limit of `clamd` (`MaxScanTime`) is different: it says that the host was busy, so it is retried like any other failure. Password-protected files are refused, because no scanner can read them. A password-protected Word or Excel file is not a zip file any more, so our own check refuses it first, as `type_mismatch`. A password-protected PDF reaches `clamd` and is reported as `malware`, through `AlertEncrypted yes` (F14).
**Fail closed.** The scanner must obey its context, but the service does not rely on it: it stops waiting at the time limit, and at most 4 files per process are in memory for a scan, hung scans included. The service and every `ServerStore` share this limit. An attempt waits for its turn before it claims the row and reads the file, so waiting uses up no attempt. Error, timeout, panic or an unknown verdict of the scanner leave the file in `uploaded` and unreadable. Retries wait 1, 2, 4 ... 60 minutes; after `MaxScanAttempts` the file ends `scan_failed` and must be uploaded again. Without a configured scanner no upload starts and no scan attempt is used up.

**Word and Excel** (owner decision of 23/12/2026: documents on AEDs and cabinets may be PDF, JPEG, PNG, .docx and .xlsx). `.doc`, `.xls`, `.docm`, `.xlsm` and templates stay refused. The content is checked, not only the extension:
- one plain zip file, unencrypted, with unique and harmless part names. The directory and the header of each entry must agree, and there is nothing before, between or behind the entries;
- limits, counted while unpacking (F16): 2,000 entries, 100 MiB unpacked, and for the XML of all parts together 64 MiB, 4 million elements and 10 million attributes; one element has at most 256 attributes. XML is read once and not kept, so the check needs little memory. It ends with the time limit of the attempt, which is then retried;
- the main document has the content type of `.docx` or `.xlsx`, by an `Override` or by the `Default` of its extension; anything else is `type_mismatch`;
- `forbidden_content`: macros and macro sheets (by name, content type, relationship and file signature), OLE objects, embedded Office files, ActiveX, linked workbooks, connections, query tables, web extensions and task panes, and every other external target. Allowed are ordinary hyperlinks, and a template on a drive of the author (`C:\...`), which company letterheads have, or Word's own `Normal`; a template from the web or a network share is refused;
- `forbidden_content` too: Word fields that load something (`DDE`, `DDEAUTO`, `INCLUDEPICTURE`, `INCLUDETEXT`, and with the same effect `INCLUDE`, `IMPORT`, `LINK`, `DATABASE`, `RD`) and Excel formulas that do (`WEBSERVICE`, `IMAGE`, `RTD`, `IMPORTTEXT`, `IMPORTCSV`, DDE links). Only field instructions and formulas count; the same words in ordinary text are harmless. A field whose name comes from another field is refused, and so are mail merges with a database and VML pictures that give an address outside the file.
- **known limit:** a field code written as escaped text inside a custom XML part (`customXml/`, for example a whole document stored as text) is not searched. Word can bring such text into the document through a bound content control, and what it then does with the field was not tested;
- a bug in this check must not stop the worker: a panic refuses the file as `type_mismatch` and is logged as an error with the file id and the place in the code, never with content.

Consequences to know: a Word file with an Excel chart holds an embedded workbook and is refused (F17), and so is a document with a picture that is linked from a website instead of stored in the file (owner decision of 23/12/2026). The person who uploads must be told what to do. The text for `forbidden_content` is `domain.ContentMessage`: save the file as PDF, or remove the content (for a chart in Word: the chart data). An SVG picture with a document type declaration, and XML that is neither UTF-8 nor UTF-16, are refused as `type_mismatch`.

## 4. Access
- A module registers a `Purpose`: code, size limit, allowed types (required, so that no module gets a type it did not choose), optional keep time, `CanUpload` (required) and `CanRead` (absent = only the uploader reads). The files module knows no business object; it never guesses who may read.
- A file that does not exist and a file the caller may not read give the same answer, `not_found`.
- The uploader sees the state of the upload until it is released. After that `CanRead` decides for everyone, the uploader included: whoever loses the right loses the file. A refused uploader gets the same `not_found` as anybody else. A file whose purpose is no longer registered is readable by nobody.
- A refused download is audited. Asking too early for a file one may read later is not a refusal and is not audited.
- Only the uploader completes an upload. There is no delete for end users: the owning module calls `Delete(tx)` in its own transaction, after its own permission check.
- The download checks access before it signs, and locks the row to check the state again together with the audit entry. A link that was issued before a deletion works until its lifetime ends or the object is gone.

## 5. Personal data
- The original name is stored in `files.name_enc` (AES-256-GCM, ADR 0011, bound to table, column and row). It is set to NULL together with the checksum when the file leaves `pending`, `uploaded` or `clean`. It never appears in logs, errors, events, audit entries, object keys or URLs.
- **Content-Disposition carries the id, not the name.** The header of a presigned download is part of the URL, and URLs end up in history and access logs. So the header is always `attachment; filename="<file id>.<extension of the verified type>"`. The API returns the original name in its JSON body for authorised callers, and the web app can save under that name.
- Names with control or invisible formatting characters are refused (they can hide an extension), a path is cut to its last part, and the extension must fit the type.
- Every file is a download (`attachment`), never shown inline, Word and Excel included.
- Presigned URLs are credentials. They have the Go type `storage.SecretURL`, which prints and marshals as `[redacted]`.
- Rejected files: a scanner's signature name is not stored.

## 6. Storage
- One private bucket per environment, `htm-medico-<env>-files-<account-id>`. Keys: `quarantine/<file id>`, `clean/<file id>/<attempt>`, `server/<module path>/<id>`.
- SSE-KMS with the configured key on every write, in all environments. A write whose answer does not confirm `aws:kms` is an error and the object is deleted. A server write that meets `412` succeeds only if the key already holds the same bytes, encrypted (the SDK repeats a request whose answer was lost). A plain-text (`http`) endpoint is refused outside dev.
- **Cleanup.** Each final state, and also `clean`, sets `cleanup_due_at`. The job deletes the quarantine object and every clean object that is not the released one. It runs once more after the upload deadline and one scan lease, because a late `PUT` or a scan that was still running could write an object again. Failed deletions are tried again after 15 minutes.
- No S3 or scanner call happens inside a database transaction.
- `ServerStore` is for files the server already holds in memory (customer imports and exports, spec customers 8.7). Each key prefix has its own size limit, and other prefixes are refused. It has the same rules: scanned before it is stored, encrypted, keys with ids only. The calling module owns the metadata and the deletion.
- **Parallel imports.** The limit of 4 files does not cover a caller of `ServerStore` that already holds its file and waits. So `createImport` in `internal/customers/http/handler.go` takes one of 4 places per process **before it reads the body** (F19) and answers 503 `server.overloaded` with `Retry-After` when all are taken. An import file that the malware scan refuses is a 422 `customer_import.invalid_file`, not a 503, because repeating it cannot help.
- **Switched off.** Without `HTM_FILES_BUCKET` the API and the worker start normally: the file operations and customer imports answer 503 `service.unavailable`, and the worker has no file jobs and no consumer. A bucket without a scanner address is refused by the configuration.
- **Both programs need the same `HTM_FILES_*` values.** Neither can see the settings of the other. Only the API has them: uploads are taken and never scanned, so they stay `uploaded` and nobody can read them; nothing is cleaned up, and interrupted customer imports are not resumed. Only the worker has them: uploads and imports answer 503. Different buckets: the worker does not find the upload and rejects it as `missing`. The metric `htm_medico_files_oldest_waiting_scan_seconds`, which the API reports too, and the alert `HtmMedicoFileScanWaiting` (15 minutes) show the first case; see `docs/runbooks/files.md`.
- **S3 does not answer.** The file operations answer 503 `service.unavailable` with `Retry-After`, the cause is only in the log, and the same request can be repeated.
- **Start-up checks** (`app.ConnectFiles`, the same in both programs). The bucket is missing or refuses access: the program does not start outside dev, like for a missing topic. S3 does not answer, or `clamd` is not ready: an error in the log, and the program starts, because the rest of the application must not depend on them. The check does not prove the rights on objects or the KMS keys.

Terraform (`modules/s3`) already blocks public access, denies non-TLS, turns versioning on and encrypts with the `data` key. Still needed from infrastructure (lane E): the `pii` key must allow use through S3 (`via_services` has only `secretsmanager`, so imports would be refused); bucket policy that denies other encryption keys; CORS for `PUT` and `GET` from the app host only; lifecycle rules that end `quarantine/` objects after 2 days [PROPOSED] (the last scan attempt is about one day after the upload) and noncurrent versions soon, because with versioning a delete only hides the object.

| Role | S3 permissions |
| --- | --- |
| API | `PutObject` on `quarantine/*` (signs uploads); `GetObject` on `quarantine/*` (the `HEAD` of Complete needs it) and `clean/*` (signs downloads); `PutObject`, `GetObject`, `DeleteObject` on `server/*` |
| Worker | `GetObject`, `DeleteObject` on `quarantine/*`; `PutObject`, `GetObject` (compare after `412`), `DeleteObject` on `clean/*`; `PutObject`, `GetObject`, `DeleteObject` on `server/*` (exports) |
| Both | `ListBucket` on the bucket: without it S3 answers `403` instead of `404` for a missing object, and "not uploaded yet" looks like an outage. `kms:GenerateDataKey` and `kms:Decrypt` on both keys, through S3 |

## 7. Audit and events
| Audit action | Event (v1, aggregate `file`) | Payload |
| --- | --- | --- |
| `file.upload.started` | | |
| `file.upload.completed` | `file.uploaded` | `file_id`, `purpose` |
| `file.scan.released` | `file.released` | `file_id`, `purpose` |
| `file.scan.rejected` | `file.rejected` | `file_id`, `purpose`, `reason` |
| `file.scan.failed` | `file.rejected` | same, `reason` = `scan_failed` |
| `file.download.issued` | | |
| `file.access.denied` (refused download) | | |
| `file.upload.expired` | | |
| `file.deleted` | `file.deleted` | `file_id`, `purpose` |

Audit and outbox rows are written in the transaction of the change. Modules react to `file.released`; the event is at-least-once.

## 8. Jobs and retention
`RetryScans`, `ExpireUploads` and `Cleanup` are module jobs of the worker (`files_scan_retry`, `files_upload_expire`, `files_cleanup`) and run every minute under the lease of all module jobs, each in its own loop so that slow scans do not hold up the others, and are safe to run twice. A panic in one job is logged, and the job runs again a minute later. The event `file.uploaded` starts the first scan; `RetryScans` is the safety net when it is lost.
Retention: a file with `expires_at` is deleted by the retention policy `files_expired`. `expires_at` comes from the purpose's keep time at release, or from the owning module through `SetExpiry(tx)`. Without either, the file stays until its module deletes it. The framework's legal hold applies to the policy.
The rows of ended files stay as tombstones with ids, type, size and times only.

## 9. Decisions for the owner
| # | [PROPOSED] value | Default |
| --- | --- | --- |
| F1 | Largest file | 10 MiB for the service. One AED or cabinet file: at most 10 MB, photos and documents alike (decided by the owner 23/12/2026, DEC-27 in `aed-register.md`); the AED module sets it in its purposes |
| F2 | Allowed types | PDF, JPEG, PNG, CSV (UTF-8); .docx and .xlsx (decided 23/12/2026). Each purpose chooses from these. No old or macro-enabled Office files, SVG, HTML or archives |
| F3 | Upload link lifetime, then time to call Complete | 10 minutes, plus 5 minutes |
| F4 | Download link lifetime | 1 minute |
| F5 | One scan at most; scan attempts before giving up | 25 seconds; 30 attempts, about one day |
| F6 | Keep time per purpose | none; each module spec decides |
| F7 | Download name is the id, the real name comes in the API answer | as §5 |
| F8 | Every issued download link is audited | yes |
| F9 | Rejected files are deleted at once, no quarantine archive for analysis | yes |
| F10 | KMS key: the `data` key that Terraform sets for the files bucket (`alias/htm-medico-<env>-data`); imports use the PII key (customers 8.7) | yes |
| F11 | Lifecycle of `quarantine/` | 2 days |
| F12 | Largest customer export | 32 MiB |
| F13 | Scans at the same time in one process | 4 |
| F14 | Password-protected files | refused; Word and Excel shown as `type_mismatch`, PDF as `malware` |
| F15 | Oldest malware signatures accepted | 7 days, then nothing is scanned |
| F16 | Word and Excel: parts, unpacked size, XML and its elements | 2,000; 100 MiB; 64 MiB; 4 million |
| F17 | Word files with embedded Excel data (charts) | refused, with the advice to save as PDF or remove the chart data |
| F18 | Memory for `clamd` on each API and worker host [owner to confirm] | about 1 GiB |
| F19 | Customer import uploads at the same time in one API process; one more gets 503 | 4, like F13 |

**Open point, must close before AED photos are switched on: photo metadata.** `aed-register.md` says that image metadata, including the GPS position of the phone, is removed on upload. The file service does not do that: it stores the scanned bytes unchanged. Until it does, no purpose for AED or cabinet photos may be registered. Proposal: the scan step removes the metadata after the checks and the clean verdict and before it writes to `clean/`; the row then gets the size and SHA-256 of the bytes that were written, in the same update that releases the file. The upload checksum is compared before that, against what the browser sent. Not built and not decided.

## 10. Tests
Unit tests for name, type, limit, verdict and server-store rules. Integration tests with MySQL 8.4 and SeaweedFS with SSE-KMS: wrong owner, download before the scan, scanner error, panic, timeout and unknown verdict, malware, size, checksum and type mismatch, replaced and reused upload, expired links, concurrent complete, concurrent scan, a late worker (clean, infected, error) while the next one scans, an uploader who lost the right to read, deletion between access check and link, overlapping cleanups, repeated start, deletion during a scan, cleanup, and no name in logs, events, audit or URLs. The adapter is tested against the official ClamAV image with `AlertExceedsMax` on and off; the EICAR test string and the nested zip are built at run time. The check of Word and Excel files is tested with files built in the test, among them a file of about 100 KiB that once needed gigabytes of memory; the test measures the heap.
