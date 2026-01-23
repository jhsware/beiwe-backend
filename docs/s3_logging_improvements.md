# S3 Configuration and Access Logging Improvements

## Task Summary
This document outlines recommendations for improving logging and diagnostics for S3 configuration and access issues in the beiwe-backend codebase. The goal is to make it easier to diagnose S3 connectivity problems, missing credentials, and endpoint configuration issues during deployment, particularly for NixOS environments.

## Investigation Findings

### Current State Analysis

#### 1. Error Handling in libs/s3.py
- Global S3 client created at module import time (lines 42-53) with no error handling
- No logging module used anywhere in the file
- Uses `print()` for retry messages instead of proper logging (line 441)
- Custom exceptions defined but not consistently used for informative errors
- Retry logic exists but doesn't log retry counts or detailed error context

#### 2. Existing Logging Configuration
- Django logging config only enabled in production (when not DEBUG and SENTRY_DSN is set)
- Existing patterns use named loggers per feature area (e.g., `push_notifications`, `celery_runtime`)
- No S3-specific logger exists in the configuration

#### 3. Key Failure Points Identified
1. **Client Initialization** (CRITICAL): boto3.client() at module import with no validation
2. **Upload Operations**: `_do_upload()` has recursive retry but no logging
3. **Download Operations**: `_do_retrieve()` uses print() instead of logging
4. **Missing Configuration Detection**: No startup validation of required settings

## Implementation Recommendations

### Phase 1: Add S3-Specific Logging Module

Create `libs/s3_logging.py`:

```python
"""S3 logging and diagnostics module."""
import logging

from constants.common_constants import RUNNING_TESTS

# Named logger following existing patterns
logger = logging.getLogger("s3")

if RUNNING_TESTS:
    logger.setLevel(logging.ERROR)
else:
    logger.setLevel(logging.INFO)

# Convenience aliases
log = logger.info
log_debug = logger.debug
log_warning = logger.warning
log_error = logger.error


def log_s3_configuration():
    """Log S3 configuration values (with secrets redacted)."""
    from config.settings import (
        BEIWE_SERVER_AWS_ACCESS_KEY_ID,
        BEIWE_SERVER_AWS_SECRET_ACCESS_KEY,
        S3_BUCKET, S3_ENDPOINT, S3_REGION_NAME
    )
    
    log(f"S3 Configuration:")
    log(f"  Bucket: {S3_BUCKET or '(not set)'}")
    log(f"  Region: {S3_REGION_NAME}")
    log(f"  Endpoint: {S3_ENDPOINT or '(default AWS)'}")
    log(f"  Access Key: {'configured' if BEIWE_SERVER_AWS_ACCESS_KEY_ID else '(not set)'}")
    log(f"  Secret Key: {'configured' if BEIWE_SERVER_AWS_SECRET_ACCESS_KEY else '(not set)'}")


def validate_s3_configuration() -> list[str]:
    """
    Validate S3 configuration and return list of error messages.
    Returns empty list if configuration is valid.
    """
    from config.settings import (
        BEIWE_SERVER_AWS_ACCESS_KEY_ID,
        BEIWE_SERVER_AWS_SECRET_ACCESS_KEY,
        S3_BUCKET
    )
    
    errors = []
    
    if not S3_BUCKET:
        errors.append("S3_BUCKET environment variable is not set")
    
    if not BEIWE_SERVER_AWS_ACCESS_KEY_ID:
        errors.append("BEIWE_SERVER_AWS_ACCESS_KEY_ID is not configured")
    
    if not BEIWE_SERVER_AWS_SECRET_ACCESS_KEY:
        errors.append("BEIWE_SERVER_AWS_SECRET_ACCESS_KEY is not configured")
    
    for error in errors:
        log_error(f"S3 Configuration Error: {error}")
    
    return errors
```

### Phase 2: New Custom Exception Classes

Add to `constants/s3_constants.py`:

```python
class S3ConfigurationError(Exception):
    """Raised when S3 configuration is invalid or missing."""
    pass

class S3ConnectionError(Exception):
    """Raised when unable to connect to S3 endpoint."""
    pass

class S3CredentialsError(Exception):
    """Raised when S3 credentials are invalid or missing."""
    pass

class S3UploadError(Exception):
    """Raised when an S3 upload operation fails after retries."""
    pass

class S3RetrieveError(Exception):
    """Raised when an S3 retrieve operation fails after retries."""
    pass
```

### Phase 3: Update libs/s3.py Error Handling

#### 3.1 Add imports at top of file:
```python
from libs.s3_logging import log, log_debug, log_warning, log_error, validate_s3_configuration
```

#### 3.2 Improve `_do_upload()`:
```python
def _do_upload(key_path: str, data_string: bytes, number_retries=3):
    """Upload data to S3 with retry logic and logging."""
    try:
        conn.put_object(Body=data_string, Bucket=S3_BUCKET, Key=key_path)
        log_debug(f"Uploaded {len(data_string)} bytes to {key_path}")
    except Boto3ClientError as e:
        error_code = e.response.get('Error', {}).get('Code', 'Unknown')
        error_msg = e.response.get('Error', {}).get('Message', str(e))
        
        if number_retries > 0 and "Please try again" in str(e):
            log_warning(f"S3 upload retry ({number_retries} remaining) for {key_path}: {error_code}")
            return _do_upload(key_path, data_string, number_retries - 1)
        
        log_error(f"S3 upload failed for {key_path}: {error_code} - {error_msg}")
        raise S3UploadError(f"Upload failed for {key_path}: {error_code}") from e
```

#### 3.3 Improve `_do_retrieve()`:
```python
def _do_retrieve(key_path: str, number_retries=3) -> Boto3Response:
    """Retrieve data from S3 with retry logic and logging."""
    try:
        return conn.get_object(Bucket=S3_BUCKET, Key=key_path, ResponseContentType='string')
    except Boto3ClientError as e:
        error_code = e.response.get('Error', {}).get('Code', 'Unknown')
        
        if error_code == 'NoSuchKey':
            log_debug(f"Key not found: {key_path}")
            raise NoSuchKeyException(f"{key_path}") from None
        
        if number_retries > 0:
            log_warning(f"S3 retrieve retry ({number_retries} remaining) for {key_path}: {error_code}")
            return _do_retrieve(key_path, number_retries - 1)
        
        log_error(f"S3 retrieve failed for {key_path}: {error_code}")
        raise
```

### Phase 4: Create Diagnostic Management Command

Create `database/management/commands/check_s3.py`:

```python
"""Django management command for S3 diagnostics."""
from django.core.management.base import BaseCommand

from config.settings import (
    BEIWE_SERVER_AWS_ACCESS_KEY_ID,
    BEIWE_SERVER_AWS_SECRET_ACCESS_KEY,
    S3_BUCKET, S3_ENDPOINT, S3_REGION_NAME
)


class Command(BaseCommand):
    help = "Diagnose S3 configuration and connectivity issues"
    
    def add_arguments(self, parser):
        parser.add_argument(
            '--verbose', '-v',
            action='store_true',
            help='Show detailed output'
        )
        parser.add_argument(
            '--test-write',
            action='store_true',
            help='Test write permissions (creates and deletes a test file)'
        )
    
    def handle(self, *args, **options):
        verbose = options['verbose']
        test_write = options['test_write']
        
        self.stdout.write("\nS3 Configuration Check")
        self.stdout.write("=" * 50)
        
        errors = []
        
        # Check configuration
        errors.extend(self._check_config(verbose))
        
        # If configuration is valid, test connectivity
        if not errors:
            errors.extend(self._test_connectivity(verbose))
        
        # If connectivity works and requested, test write
        if not errors and test_write:
            errors.extend(self._test_write(verbose))
        
        # Report final status
        self.stdout.write("\n" + "=" * 50)
        if errors:
            self.stdout.write(self.style.ERROR("Overall Status: FAIL"))
            self.stdout.write("\nRecommendations:")
            for i, error in enumerate(errors, 1):
                self.stdout.write(f"  {i}. {error}")
            return
        
        self.stdout.write(self.style.SUCCESS("Overall Status: PASS"))
    
    def _check_config(self, verbose):
        """Check S3 configuration values."""
        errors = []
        
        # Bucket
        if S3_BUCKET:
            self.stdout.write(f"Bucket:      {S3_BUCKET:20} " + self.style.SUCCESS("[OK]"))
        else:
            self.stdout.write(f"Bucket:      {'(not set)':20} " + self.style.ERROR("[FAIL]"))
            errors.append("Set S3_BUCKET environment variable")
        
        # Region
        self.stdout.write(f"Region:      {S3_REGION_NAME:20} " + self.style.SUCCESS("[OK]"))
        
        # Endpoint
        endpoint_display = S3_ENDPOINT or "(default AWS)"
        self.stdout.write(f"Endpoint:    {endpoint_display:20} " + self.style.SUCCESS("[OK]"))
        
        # Credentials
        if BEIWE_SERVER_AWS_ACCESS_KEY_ID and BEIWE_SERVER_AWS_SECRET_ACCESS_KEY:
            self.stdout.write(f"Credentials: {'configured':20} " + self.style.SUCCESS("[OK]"))
        else:
            self.stdout.write(f"Credentials: {'missing':20} " + self.style.ERROR("[FAIL]"))
            if not BEIWE_SERVER_AWS_ACCESS_KEY_ID:
                errors.append("Set BEIWE_SERVER_AWS_ACCESS_KEY_ID")
            if not BEIWE_SERVER_AWS_SECRET_ACCESS_KEY:
                errors.append("Set BEIWE_SERVER_AWS_SECRET_ACCESS_KEY")
        
        return errors
    
    def _test_connectivity(self, verbose):
        """Test S3 bucket connectivity."""
        from libs.s3 import conn
        
        self.stdout.write("\nConnectivity Test")
        self.stdout.write("-" * 50)
        
        errors = []
        try:
            conn.head_bucket(Bucket=S3_BUCKET)
            self.stdout.write(f"Bucket access: " + self.style.SUCCESS("[OK]"))
        except Exception as e:
            error_type = type(e).__name__
            self.stdout.write(f"Bucket access: " + self.style.ERROR(f"[FAIL] {error_type}"))
            errors.append(f"Cannot access bucket: {e}")
            if verbose:
                self.stdout.write(f"  Detail: {e}")
        
        return errors
    
    def _test_write(self, verbose):
        """Test S3 write permissions."""
        from libs.s3 import conn
        import uuid
        
        errors = []
        test_key = f"_beiwe_connectivity_test/{uuid.uuid4()}.txt"
        test_content = b"Beiwe S3 connectivity test"
        
        # Test upload
        try:
            conn.put_object(Bucket=S3_BUCKET, Key=test_key, Body=test_content)
            self.stdout.write(f"Test upload:   " + self.style.SUCCESS("[OK]"))
        except Exception as e:
            self.stdout.write(f"Test upload:   " + self.style.ERROR(f"[FAIL]"))
            errors.append(f"Cannot write to bucket: {e}")
            if verbose:
                self.stdout.write(f"  Detail: {e}")
            return errors
        
        # Test delete
        try:
            conn.delete_object(Bucket=S3_BUCKET, Key=test_key)
            self.stdout.write(f"Test delete:   " + self.style.SUCCESS("[OK]"))
        except Exception as e:
            self.stdout.write(f"Test delete:   " + self.style.ERROR(f"[FAIL]"))
            errors.append(f"Cannot delete from bucket: {e}")
            if verbose:
                self.stdout.write(f"  Detail: {e}")
        
        return errors
```

### Phase 5: Add S3 Logger to Django Configuration

Update `config/django_settings.py` logging configuration:

```python
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'formatters': {
        'verbose': {
            'format': '%(levelname)s %(asctime)s %(module)s %(process)d %(thread)d %(message)s'
        },
    },
    'handlers': {
        'console': {
            'level': 'DEBUG',
            'class': 'logging.StreamHandler',
            'formatter': 'verbose'
        }
    },
    'loggers': {
        'root': {
            'level': 'WARNING',
            'handlers': ['console'],
        },
        'django.db.backends': {
            'level': 'ERROR',
            'handlers': ['console'],
            'propagate': True,
        },
        'sentry.errors': {
            'level': 'WARNING',
            'handlers': ['console'],
            'propagate': True,
        },
        # NEW: S3 operations logger
        's3': {
            'level': 'INFO',
            'handlers': ['console'],
            'propagate': True,
        },
    },
}
```

## Usage Examples

### Running the Diagnostic Command

```bash
# Basic check
python manage.py check_s3

# Verbose output
python manage.py check_s3 --verbose

# Full test including write permissions
python manage.py check_s3 --verbose --test-write
```

### Example Output (Success)

```
S3 Configuration Check
==================================================
Bucket:      my-beiwe-bucket       [OK]
Region:      us-east-1             [OK]
Endpoint:    (default AWS)         [OK]
Credentials: configured            [OK]

Connectivity Test
--------------------------------------------------
Bucket access: [OK]

==================================================
Overall Status: PASS
```

### Example Output (Failure)

```
S3 Configuration Check
==================================================
Bucket:      (not set)             [FAIL]
Region:      us-east-1             [OK]
Endpoint:    https://minio:9000    [OK]
Credentials: missing               [FAIL]

==================================================
Overall Status: FAIL

Recommendations:
  1. Set S3_BUCKET environment variable
  2. Set BEIWE_SERVER_AWS_ACCESS_KEY_ID
  3. Set BEIWE_SERVER_AWS_SECRET_ACCESS_KEY
```

## Implementation Priority

1. **High Priority**: 
   - Create `libs/s3_logging.py` with basic logging functions
   - Update `_do_upload()` and `_do_retrieve()` to use logging
   - Create `check_s3` management command

2. **Medium Priority**:
   - Add new exception classes for better error categorization
   - Add S3 logger to Django configuration

3. **Lower Priority**:
   - Optional startup validation in `database/apps.py`
   - Optional `/s3_status` endpoint for monitoring systems

## Backward Compatibility

All changes are additive and backward compatible:
- Existing exception types preserved
- Logging is added alongside existing behavior
- Management command is opt-in
- No changes to public API signatures

## Testing Recommendations

1. Test management command with various configurations
2. Test logging output in both DEBUG and non-DEBUG modes
3. Test error handling with mocked S3 failures
4. Test with real S3 and MinIO/alternative endpoints

---

*Task ID: 2b191e59-a1c5-4c61-818d-21385ca87978*
*Generated: 2026-01-23*
