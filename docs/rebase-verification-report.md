# Self-Hosting Rebase Verification Report

**Date**: 2026-03-10
**Verified by**: Automated analysis
**Result**: PASS — All upstream changes preserved

## Summary

The `self-hosting` branch rebase onto `main` has been verified. All upstream changes
between `9aa778cb` and `d2b36720` are intact. The rebase correctly placed 12 self-hosting
commits on top of `main` without reverting any upstream work.

## Key References

| Ref | Commit | Description |
|-----|--------|-------------|
| Original branch point | `9aa778cb` | Where `investigate/telemetry-data-loss-ios-hourly` branched |
| Current main | `d2b36720` | Synced with `upstream/main` |
| Original self-hosting tip | `b42a06f8` | Tip of `investigate/telemetry-data-loss-ios-hourly` |
| Rebased self-hosting tip | `de1ed280` | Tip of `self-hosting` (rebased) |

## Structural Verification

**Critical finding**: `d2b36720` (main) is a **direct ancestor** of `de1ed280` (self-hosting)
in a clean linear history. The `git log` confirms `d2b36720` appears directly in the
self-hosting branch's commit history, with 12 self-hosting commits applied on top.

This is the strongest possible proof that all upstream changes are preserved: since
`d2b36720` contains all upstream work from `9aa778cb` onward, and it is an unmodified
ancestor of `de1ed280`, every file at `d2b36720` serves as the base for the self-hosting
changes.

## Upstream Changes (9aa778cb..d2b36720)

Approximately 80 commits spanning multiple feature branches:
- `file-processing-updates`: File processing improvements, tests, bug fixes
- `fix-bad-commits`: Test fixes, ALSFRS rebasing
- `staged-updates`: Celery scaling, participant fixes, data access API, compression
- `check-credentials-endpoint`: New credentials endpoint
- `bigint-ids` / `bigint-patch`: BigInt database changes

## Self-Hosting Commits (12 commits on top of main)

1. `3f768586` — Allow passing celery config via env vars
2. `293888c8` — docs: Add investigation of STATIC_ROOT env var for NixOS deployment
3. `78dddcd0` — tests: Add comment about ABS_STATIC_ROOT path concatenation bug
4. `e0dadd94` — Add STATIC_ROOT_PATH to config/settings.py
5. `27b42755` — Update django_settings.py to use configurable STATIC_ROOT_PATH
6. `9de66e20` — Ignore project planner
7. `675923e4` — Add STATIC_ROOT_PATH to Jinja2 template search paths
8. `b9c2eb3f` — Add MINIFY_CSS setting to control CSS minification
9. `0eb278e3` — docs: investigate default_admin creation during migration process
10. `d830e135` — docs: add S3 endpoint configuration investigation findings
11. `f9ec91b8` — docs: Add S3 logging and diagnostics improvement recommendations
12. `de1ed280` — docs: Add comprehensive telemetry data loss investigation for iOS

## File Categorization

### Upstream-only files (NOT touched by self-hosting)
All files changed by upstream that are NOT in the overlap list below. These are
**guaranteed identical** between main and self-hosting because `d2b36720` is a direct
ancestor — untouched files are inherited byte-for-byte.

Upstream-only files include changes across: `services/`, `database/`, `frontend/`,
`constants/`, `libs/` (except celery_control.py), `tests/` (except helpers.py),
`scripts/`, `cluster_management/`, `requirements.txt`, etc.

**Verdict**: PASS (guaranteed by git ancestry)

### Overlap files (modified by BOTH upstream and self-hosting)
These required manual verification:

| File | Upstream content | Self-hosting additions | Status |
|------|-----------------|----------------------|--------|
| `config/settings.py` | DEVELOPER_TIMEZONE, DATA_COMPRESSION_LEVEL, FILE_PROCESS_PAGE_SIZE, INACTIVITY_LOCKOUT_DAYS, REQUIRE_SITE_ADMIN_MFA, DATA_DELETION_USERTYPE, ENABLE_EXPERIMENTS | STATIC_ROOT_PATH, MINIFY_CSS (lines 48-61) | PASS |
| `config/django_settings.py` | Connection pool config, CONN_HEALTH_CHECKS, patch_sterr_write, assert_assertions_not_disabled, RedGreenDiscoverRunner, WhiteSpaceCollapser in MIDDLEWARE | STATIC_ROOT_PATH import/usage (lines 13, 196, 214-218) | PASS |
| `config/jinja2.py` | CdnAssets class, WhiteSpaceCollapser, timer/COUNTER, environment function | MINIFY_CSS import and CSS minification logic (lines 14, 102-117) | PASS |
| `libs/celery_control.py` | AbstractQueueWrapper, CeleryScriptTask, CeleryDataProcessingTask, SentryTimerWarning integration, SnapShot, broker_connection_retry_on_startup | Env var fallback for CELERY_MANAGER_IP/CELERY_PASSWORD (lines 102-112) | PASS |
| `tests/helpers.py` | Extensive test helper infrastructure, ABS_STATIC_ROOT usage | Comment about path_join bug fix (line 44) | PASS |

**Verdict**: PASS (all upstream content verified present)

### Self-hosting-only files (new files, no upstream equivalent)
- `docs/STATIC_FILES_ENV_VAR_INVESTIGATION.md` (NEW)
- `docs/investigations/default_admin_creation.md` (NEW)
- `docs/investigations/s3-endpoint-configuration.md` (NEW)
- `docs/investigations/telemetry-data-loss-ios-hourly.md` (NEW)
- `docs/s3_logging_improvements.md` (NEW)
- `.gitignore` modifications (planner ignore)

**Verdict**: N/A (no upstream content to verify)

## Full Diff Review

Since `d2b36720` is a direct ancestor of `de1ed280`, the diff between main and
self-hosting contains ONLY additions from the 12 self-hosting commits. No upstream
code deletions or reversals are possible unless explicitly introduced by a self-hosting
commit. Manual review of all 5 overlap files confirmed no such reversals exist.

**Verdict**: PASS (no unexpected reversals)

## Conclusion

**OVERALL RESULT: PASS**

All acceptance criteria met:
- All files changed by upstream between 9aa778cb and d2b36720 are verified present in self-hosting
- No upstream changes are reverted or missing in self-hosting
- No conflicts or discrepancies found
- This verification summary report has been produced

The rebase was performed correctly. The `self-hosting` branch cleanly extends `main`
with 12 additional commits for self-hosting functionality (celery env config,
STATIC_ROOT_PATH, MINIFY_CSS, documentation, and planner ignore).
