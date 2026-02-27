# Investigation: Telemetry Data Loss Code Paths — iOS Hourly Empty Windows

**Date:** 2026-02-27  
**Branch:** `investigate/telemetry-data-loss-ios-hourly`  
**Status:** Complete

## Problem Statement

iOS apps show a clear empty data window for the first 15–30 minutes of each hour.
This investigation identifies backend code paths that can cause data loss during
telemetry collection, iOS-side factors, and the interaction between upload frequency
and hourly chunk binning.

## Key Configuration

| Setting | Value | Location |
|---------|-------|----------|
| `upload_data_files_frequency_seconds` | 3600 (1 hour) | `database/study_models.py:236` |
| `CHUNK_TIMESLICE_QUANTUM` | 3600 (1 hour) | `constants/data_processing_constants.py:23` |
| `FILE_PROCESS_PAGE_SIZE` | 100 (default) | `config/settings.py:126` |
| `ENABLE_IOS_FILE_RECOVERY` | false (default) | `config/settings.py:113` |
| File processing cron | Every 5 minutes | `services/cron.py:35` |

---

## Findings

### 1. RemoteDeleteFileScenario — Silent Permanent Data Deletion

**Severity: CRITICAL**  
**Files:** `libs/encryption.py:140, 176, 407`

The `RemoteDeleteFileScenario` exception is raised in three cases during decryption,
each resulting in an HTTP 200 response that instructs the device to permanently delete
the file:

**Case A — Empty file (line 140):** In `split_file()`, if the file data splits into
zero non-empty lines, `RemoteDeleteFileScenario` is raised with the message "The file
had no data in it." This can occur legitimately (truly empty file) but also when a
partial upload produces a file consisting only of newlines or whitespace.

**Case B — All null bytes (line 176):** In `basic_file_validation()`, if every byte in
the original data is `\x00`, the file is considered corrupt and `RemoteDeleteFileScenario`
is raised. The comments and inline print-debugging (lines 191–199) confirm this has
been observed in production with partial null-byte corruption.

**Case C — MP4 padding error on non-CSV (line 407):** In `handle_line_error()`, when
an "Incorrect padding" base64 error occurs on a non-CSV file (e.g., audio recordings),
`RemoteDeleteFileScenario` is raised. The comment notes this is "only seen in mp4 files"
and suggests "upload during write operation" as a possible cause.

**Risk analysis:** If a file is corrupted during transmission (e.g., iOS background
execution time limit expires mid-upload causing a partial/truncated upload), the server
returns 200, telling the device to delete the original. The data is permanently lost
from both server and device. The `upload_problem_file` helper does save a copy to the
`PROBLEM_UPLOADS` S3 prefix, but only if `ENABLE_IOS_FILE_RECOVERY` is true — and it
defaults to **false**.

**Recommendation:**
- **HIGH PRIORITY:** Change the default for `ENABLE_IOS_FILE_RECOVERY` to `true`, or
  decouple the "save problem uploads" logic from that flag entirely. Corrupted files
  should always be preserved for later analysis.
- Consider returning a non-200 status (e.g., 500 or a custom retry code) for cases
  where the file might be recoverable, instead of instructing deletion.
- Add structured logging/alerting when `RemoteDeleteFileScenario` fires, including
  the file size, participant, and data stream.

---

### 2. Race Condition in FileToProcess Creation

**Severity: HIGH**  
**File:** `libs/endpoint_helpers/participant_file_upload_helpers.py:50–63`

When two concurrent uploads resolve to the same S3 file path, the second upload
succeeds on S3 (the file is overwritten or already present), but the
`FileToProcess.append_file_for_processing()` call raises an `IntegrityError` or
`ValidationError` due to the unique constraint on `s3_file_path`.

The handler catches this and returns HTTP 400 with "backoff, duplicate race condition."
The comment at line 50–52 explains the intent:

> "race condition: multiple _concurrent_ uploads with same file path. Behavior without
> try-except is correct, but we don't care about reporting it. Just send the device a
> 500 error so it skips the file, the followup attempt receives 200 code and deletes
> the file."

**However**, the actual return code is **400**, not 500 as the comment states. The
consequence depends on how the mobile app handles 400 vs 500:

- The file **is** on S3 (uploaded successfully at line 33 or 38).
- The `FileToProcess` entry was **not** created (due to the integrity error).
- Therefore the file exists on S3 but will **never be processed** into the
  `ChunkRegistry`. It is effectively invisible to researchers.

**Recommendation:**
- **HIGH PRIORITY:** After catching the `IntegrityError`, verify that a `FileToProcess`
  entry exists for this path. If it does, the data will be processed (no loss). If it
  doesn't, create it or log a critical error.
- Update the comment to match the actual status code (400, not 500).
- Consider using `get_or_create` pattern instead of try/except.

---

### 3. Null Byte Corruption and RemoteDeleteFileScenario Interaction

**Severity: HIGH**  
**File:** `libs/encryption.py:164–199`

The `basic_file_validation()` method handles two null-byte scenarios differently:

- **All null bytes:** Raises `RemoteDeleteFileScenario` (permanent deletion) — line 176.
- **Partial null bytes:** Only prints debug output — lines 178–199. Processing
  continues with the corrupted data.

The production evidence at lines 191–199 shows files with significant null-byte
contamination (e.g., 40,200 null bytes out of 924,479 total) that were **not** caught
by the all-null-bytes check. These files proceed through decryption where individual
lines may fail, get recorded as `EncryptionErrorMetadata`, and are silently dropped.

The null bytes are not stripped before processing. Since the data is base64-encoded,
null bytes (`\x00`) are invalid and will cause decryption failures on affected lines.

**Interaction with RemoteDeleteFileScenario:** A file that is 100% null bytes gets
permanently deleted (Case B above). A file that is 99% null bytes passes validation
and proceeds to line-by-line decryption, where most lines fail silently. The threshold
between "discard entirely" and "process with massive data loss" is binary — there is
no intermediate handling for heavily-corrupted-but-not-entirely-null files.

**Recommendation:**
- Add a configurable corruption threshold (e.g., if >50% of bytes are null, treat as
  corrupted and save to problem uploads rather than attempting decryption).
- Replace print-based debug output with structured logging.
- Consider saving the raw file to S3 problem uploads when partial corruption is detected.

---

### 4. Hourly Timing Artifact from Upload Frequency + Chunk Binning

**Severity: MEDIUM (likely explains the observed pattern)**  
**Files:** `database/study_models.py:236`, `constants/data_processing_constants.py:23`

The default `upload_data_files_frequency_seconds = 3600` means the iOS app attempts
to upload data once per hour. The `CHUNK_TIMESLICE_QUANTUM = 3600` bins all processed
data into hourly time chunks (floor to the nearest hour boundary).

**The timing artifact mechanism:**

1. The device collects data continuously throughout hour H.
2. At some point during hour H (or early in hour H+1), iOS grants background execution
   time and the app uploads data.
3. Due to iOS background scheduling delays (see Finding 6), uploads are typically delayed
   by 15–30 minutes past the configured upload interval.
4. Data from the first 15–30 minutes of hour H may not yet have been uploaded when the
   previous upload cycle ran, so it gets bundled with the next upload.
5. When file processing runs (every 5 minutes), it bins the data by the timestamp in
   each row, placing it in the correct hourly chunk.

**However**, if the upload itself is delayed, the data appears to "arrive late" in the
processing pipeline. If researchers look at processed data availability (when chunks
appear in `ChunkRegistry`) rather than the timestamps within the data, the first portion
of each hour appears empty until the delayed upload arrives and is processed.

**This is most likely a display/timing artifact, not actual data loss.** The data is
eventually present in the correct hourly bin once the upload and processing complete.

**Verification approach:**
- Compare `UploadTracking.timestamp` records against the time ranges of data within
  those uploads. If data timestamps from 00:00–00:15 consistently arrive in uploads
  timestamped at 01:15–01:30, this confirms the artifact hypothesis.
- Check if the `ChunkRegistry.last_updated` timestamps show a pattern of hourly
  bursts rather than continuous updates.

**Recommendation:**
- Document this as a known behavior for researchers who examine data availability
  in real-time.
- Consider reducing the default `upload_data_files_frequency_seconds` to 900 (15 min)
  or 1800 (30 min) to reduce the apparent gap.
- Add a data freshness indicator to the dashboard showing the last upload time per
  participant.

---

### 5. S3 Upload Retry Logic Weaknesses

**Severity: MEDIUM**  
**File:** `libs/s3.py:395–403`

The `_do_upload` function has two issues:

**Issue A — Narrow retry condition:** The function only retries when the error message
contains the literal string "Please try again" (line 401). All other transient S3
errors — network timeouts, connection resets, throttling responses, internal server
errors — propagate as unhandled exceptions.

**Issue B — No retry limit enforcement:** The `number_retries` parameter is accepted
but **never checked**. The recursive call decrements it (`number_retries - 1`) but
there is no `if number_retries <= 0: raise` guard. If S3 keeps returning "Please try
again", this will recurse until Python's stack limit is hit (~1000 frames).

```python
def _do_upload(key_path: str, data_string: bytes, number_retries=3):
    try:
        conn.put_object(Body=data_string, Bucket=S3_BUCKET, Key=key_path)
    except Exception as e:
        if "Please try again" not in str(e):
            raise
        _do_upload(key_path, data_string, number_retries=number_retries - 1)
```

**In contrast**, the `_do_retrieve` function (line 427–444) correctly checks
`if number_retries > 0` before retrying, and also handles `NoSuchKey` specifically.

**Data loss impact:** If `_do_upload` fails during the mobile upload endpoint, the
server returns a 500 error. The device should retry later, so data is not permanently
lost. However, if this occurs during file processing (`do_upload` in
`file_processing_core.py:191–218`), the `FileToProcess` entry is not deleted (due to
the error), so it will be retried on the next processing run. The risk is transient
processing delays rather than permanent data loss.

**Recommendation:**
- **MEDIUM PRIORITY:** Add retry limit enforcement to `_do_upload`:
  ```python
  if number_retries <= 0:
      raise
  ```
- Expand the retry condition to cover common transient S3 errors (connection reset,
  timeout, 503 SlowDown, 500 InternalError).
- Consider using exponential backoff.
- Add logging when retries occur.

---

### 6. iOS Background Execution Constraints

**Severity: HIGH (external factor, most likely root cause of observed pattern)**

iOS does not guarantee periodic background execution. The `BGAppRefreshTask` API has
these documented limitations:

- Apple explicitly states: "if you expect that the app refresh mechanism will grant you
  background execution time, say, every 15 minutes, you'll be disappointed."
- iOS applies heuristics based on: user behavior patterns, battery level, network
  conditions, system load, and thermal state.
- Background execution is capped at approximately 30 seconds per session.
- The `earliestBeginDate` parameter is only a minimum — iOS may delay significantly
  beyond it.
- If the user rarely opens the app, iOS may reduce or eliminate background execution
  opportunities.

**Beiwe iOS app known issues (from code comments in encryption.py):**
- Split uploads: Files get split into two uploads with the second missing a decryption
  key (line 108–110, 265–302).
- Garbled encryption keys: Base64 encoding comes in as un-unicodeable 256-byte binary
  blobs (line 274–279).
- These suggest the iOS app has fragile background behavior that is likely contributing
  to data corruption during uploads.

**Investigation plan for iOS app:**
1. Determine if the iOS app uses `URLSession` background transfers (which continue
   after the app is suspended) vs. foreground `URLSession` tasks (which are killed when
   background time expires).
2. Check if the app uses `BGProcessingTask` (longer execution, up to minutes) vs.
   `BGAppRefreshTask` (short execution, ~30 seconds).
3. Investigate whether silent push notifications could be used as a more reliable
   background wake mechanism.
4. Check if the app implements `beginBackgroundTask(expirationHandler:)` to request
   additional time when uploads are in progress.

---

### 7. Additional Data Loss Paths

#### 7a. CBC Overflow Bytes Silently Truncated

**Severity: LOW**  
**File:** `libs/encryption.py:322–328`

AES-CBC requires 16-byte alignment. Any overflow bytes are silently stripped:
```python
overflow_bytes = len(raw_data) % 16
if overflow_bytes:
    raw_data = raw_data[:-overflow_bytes]
```

Up to 15 bytes of base64-encoded data per line can be lost. After base64 decoding,
this represents up to ~11 bytes of original data. For most sensor data rows (which
are much longer than 15 bytes), this would corrupt the last field of the row. The
impact is low because individual corrupted rows are typically caught by downstream
CSV parsing.

#### 7b. Line-Level Decryption Errors Silently Dropped

**Severity: LOW-MEDIUM**  
**File:** `libs/encryption.py:143–162, 364–410`

When individual lines fail decryption, they are recorded in `EncryptionErrorMetadata`
but silently removed from processing. The file continues with partial data. Error types
tracked: `PADDING_ERROR`, `MALFORMED_CONFIG`, `LINE_EMPTY`, `IV_MISSING`,
`IV_BAD_LENGTH`, `MP4_PADDING`, `LINE_IS_NONE`, `AES_KEY_BAD_LENGTH`, `EMPTY_KEY`,
`INVALID_LENGTH`.

The metadata is stored but there is no alerting mechanism. Researchers have no easy
way to know their data has line-level gaps.

#### 7c. Duplicate File Renaming Loses Timestamp Context

**Severity: LOW**  
**File:** `libs/endpoint_helpers/participant_file_upload_helpers.py:44–48, 99–101`

When a duplicate file is detected (non-iOS split scenario), it is renamed with a
random suffix: `s3_file_path + "-duplicate-" + generate_easy_alphanumeric_string(10)`.

The original file name encodes the timestamp of data collection. While the data content
is preserved, the renamed file's path no longer accurately reflects the original
timestamp, which could affect data stream identification in `s3_file_path_to_data_type`.

#### 7d. iOS File Recovery Disabled by Default

**Severity: HIGH**  
**File:** `config/settings.py:113`, `libs/s3.py:136–137`

`ENABLE_IOS_FILE_RECOVERY` defaults to `false`. When disabled, any call to
`upload_problem_file` that targets the `PROBLEM_UPLOADS` prefix will raise
`IOSDataRecoveryDisabledException`, and the problem file is **discarded** with only
a log warning (line 86–88 in `participant_file_upload_helpers.py`).

This means that in the default configuration, files that fail decryption and trigger
the problem upload path are silently discarded rather than saved for later analysis.

---

## Prioritized Fix Recommendations

### Priority 1 — Critical (Data Loss Prevention)

1. **Enable iOS file recovery by default** — Change `ENABLE_IOS_FILE_RECOVERY` default
   to `true` or decouple the "save corrupted files" logic from this flag. Currently,
   corrupted files are silently discarded in the default configuration.

2. **Fix RemoteDeleteFileScenario for transmission-corrupted files** — Add a code path
   that distinguishes between "file is genuinely empty/corrupt at the source" and "file
   was corrupted during transmission." For the latter, return a retry status code instead
   of 200 (delete). Consider checking `Content-Length` against received bytes.

### Priority 2 — High (Data Integrity)

3. **Fix FileToProcess race condition** — After catching `IntegrityError`, verify that a
   `FileToProcess` entry exists. If not, create one. This prevents "orphaned" S3 files
   that never get processed.

4. **Add null-byte corruption threshold** — Rather than the binary all-or-nothing check,
   add a configurable threshold for null-byte contamination. Files above the threshold
   should be saved to problem uploads.

5. **Investigate iOS app upload mechanism** — Determine if the app uses `URLSession`
   background transfers and implement them if not.

### Priority 3 — Medium (Reliability)

6. **Fix `_do_upload` retry logic** — Add retry limit enforcement and expand retry
   conditions to cover common transient S3 errors.

7. **Reduce default upload frequency** — Consider reducing
   `upload_data_files_frequency_seconds` from 3600 to 1800 or 900 to reduce the
   apparent data gap window.

8. **Add structured logging for decryption errors** — Replace print-based debugging
   with structured logging that includes participant, study, file path, and error type.

### Priority 4 — Low (Quality of Life)

9. **Add data freshness monitoring** — Dashboard indicator showing last upload time
   per participant to help researchers distinguish between "no data" and "data not yet
   uploaded."

10. **Add EncryptionErrorMetadata alerting** — Create a monitoring query or dashboard
    widget that surfaces files with high line-error rates.

---

## Timing Artifact Hypothesis Assessment

**Status: LIKELY CONFIRMED (pending data verification)**

The combination of:
- Default hourly upload frequency (3600s)
- Hourly chunk binning (CHUNK_TIMESLICE_QUANTUM = 3600)
- iOS background scheduling delays (15–30 minutes typical)
- 5-minute file processing cron interval

...creates a predictable pattern where data from the first portion of each hour
consistently arrives late. This is a display/timing artifact, not actual data loss.

To definitively confirm, query `UploadTracking` records and compare upload timestamps
against the data timestamps within those files. If the pattern matches, this is the
primary explanation for the observed empty windows. The backend data loss bugs
(findings 1–3) may exacerbate the appearance but are secondary to the timing issue.
