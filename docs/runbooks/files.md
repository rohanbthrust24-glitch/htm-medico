# Runbook: uploaded files (S3, clamd, scans)

Status: Draft v0 · Owner: [OPS OWNER] · Plan: P3-02, spec `docs/specs/p3-files.md`, ADR 0014.
Legend: **[VERIFIED]** = executed and observed. **[UNTESTED DESIGN]** = written from the code and the plan, never run on our infrastructure. Everything below is [UNTESTED DESIGN]; the alert rule is tested with promtool only.

## 1. Settings
The API takes uploads and signs links. The worker scans, releases and cleans up. **Both need the same `HTM_FILES_*` values**, and each needs its own `clamd` behind `HTM_FILES_CLAMAV_ADDR`. Neither program can see the settings of the other:

| Settings | What happens |
| --- | --- |
| in neither | uploads, customer imports and customer exports answer 503; everything else works |
| only in the API | uploads are taken and never scanned: they stay `uploaded`, and nobody can read them. Nothing is cleaned up, interrupted customer imports are not resumed, and customer exports stay `queued`; after 24 hours they fail and the administrator gets an email |
| only in the worker | uploads, customer imports and customer exports answer 503 |
| different buckets | the worker does not find the upload and rejects it with the reason `missing`: the user must upload again |

At the start each program without `HTM_FILES_BUCKET` logs `files are switched off`. Look for that line in the log of **both** after a deployment.

## 2. Health signals
- The API answers 503 "The file storage does not answer" also when it cannot sign a link, for example without AWS credentials: S3 itself may be fine. The logged cause decides. `no credentials from the instance role`: no role on the instance, or the container cannot reach the instance metadata (hop limit 2). Outside dev only this role counts; access keys, profiles and proxies in the environment have no effect, and `HTM_FILES_S3_ENDPOINT` stops the start.
- `aws: the instance role gives no new credentials`: the metadata service fails or the role was removed. Everything still works with the old credentials if there are any, for some hours at most: repair it before they end. Right after a start there are none, and nothing works yet. One case writes no line: the metadata service keeps answering with credentials that have already ended; then S3 refuses every call. `aws: the instance role gives credentials again` ends it. One pair of lines per storage client, so one process can write several.
- `htm_medico_files_oldest_waiting_scan_seconds`: age of the oldest completed upload whose scan has not ended, 0 = none. The API and the worker report it from the same table. NaN: the database did not answer.
- `htm_medico_clamav_signatures_timestamp_seconds`: date of the signatures. After 7 days (`HTM_FILES_CLAMAV_MAX_SIGNATURE_AGE`) nothing is scanned.
- `htm_medico_job_last_success_timestamp_seconds{job="files_scan_retry"}`, also for `files_upload_expire` and `files_cleanup`: only on the worker that holds the lease.
- Log lines `files: scan attempt failed` (`file_id`, `attempt`), `files: the bucket is not usable yet`, `files: the malware scanner is not ready`.

## 3. HtmMedicoFileScanWaiting (ticket) {#scan-waiting}
A file has waited for more than 15 minutes. Nothing unscanned is readable meanwhile, so this is an outage of uploads and not a leak.
1. Is a worker running, with consumers and the scheduler on, and does its start log list the job `files_scan_retry`? If not, it has no `HTM_FILES_*` values: give it those of the API and restart it. The waiting files are scanned within a minute or two; nobody has to upload again.
2. Does the worker log `files: scan attempt failed`? The cause is in `err`: `clamd` does not answer or fails its self-test (signatures too old, wrong limits), or S3 refuses. Repair that. After the repair a file can wait up to 60 more minutes for its next attempt, so the alert may stay open that long. Retries wait 1, 2, 4 ... 60 minutes, and after 30 attempts (about one day) a file ends `scan_failed` and must be uploaded again.
3. One file only, and others are released: that file fails by itself, for example by the time limit. It ends `scan_failed` on its own.

How many wait (read-only, approved access; do not select `name_enc`):
```sql
SELECT scan_attempts, COUNT(*) AS n, MIN(uploaded_at) AS oldest FROM files WHERE status = 'uploaded' GROUP BY scan_attempts ORDER BY scan_attempts;
```
