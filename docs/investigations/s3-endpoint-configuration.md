# S3 Endpoint Configuration Investigation

**Task ID**: ed822945-4b60-43c0-a8ed-c01830340d3c  
**Date**: 2026-01-23  
**Status**: Complete

## Overview

This investigation examines whether beiwe-backend correctly uses the `S3_ENDPOINT` environment variable when accessing S3, particularly for local/NixOS deployments that may use MinIO or other S3-compatible storage instead of AWS S3.

## Findings

### 1. S3_ENDPOINT Configuration

**Location**: `config/settings.py` (Line 38)

```python
# The endpoint for the S3 bucket, this is used to specify a non-AWS S3 compatible service.
S3_ENDPOINT = getenv("S3_ENDPOINT", None)
```

Related S3 settings in the same file:
- `S3_BUCKET` (Line 35): The S3 bucket name
- `S3_REGION_NAME` (Line 42): Defaults to "us-east-1"
- `BEIWE_SERVER_AWS_ACCESS_KEY_ID` (Line 25): AWS/S3 access key
- `BEIWE_SERVER_AWS_SECRET_ACCESS_KEY` (Line 26): AWS/S3 secret key

### 2. S3 Client Implementation

**Location**: `libs/s3.py` (Lines 42-53)

```python
conn: BaseClient = boto3.client(
    's3',
    aws_access_key_id=BEIWE_SERVER_AWS_ACCESS_KEY_ID,
    aws_secret_access_key=BEIWE_SERVER_AWS_SECRET_ACCESS_KEY,
    region_name=S3_REGION_NAME,
    endpoint_url=S3_ENDPOINT,  # <-- Correctly passed here
    config=botocore.config.Config(
        max_pool_connections=100,
        tcp_keepalive=True,
        disable_request_compression=True,
    ),
)
```

**Key Observations**:
- S3_ENDPOINT is properly imported from `config.settings`
- Passed to boto3 as `endpoint_url` parameter
- This is the standard boto3 parameter for custom S3-compatible endpoints

### 3. Centralized S3 Access

The codebase uses a **single global S3 client** (`conn`) for all S3 operations. A search for `boto3.client` across the codebase confirms:

- Only ONE S3 client instantiation exists (in `libs/s3.py`)
- All S3 operations go through this centralized client
- No code bypasses the configured endpoint

### 4. None/Empty Value Handling

When `S3_ENDPOINT` environment variable is:
- **Not set**: `getenv()` returns `None` → boto3 uses default AWS S3 endpoints
- **Set to a URL**: That URL is used as the S3 endpoint (e.g., MinIO)
- **Set to empty string**: Would pass `""` to boto3, which may cause issues

## Usage for NixOS/MinIO Deployments

To use with MinIO or other S3-compatible storage:

```bash
# Environment variables for NixOS deployment
export S3_ENDPOINT="http://localhost:9000"  # MinIO endpoint
export S3_BUCKET="beiwe-data"
export S3_REGION_NAME="us-east-1"  # Can be any value for MinIO
export BEIWE_SERVER_AWS_ACCESS_KEY_ID="minioadmin"
export BEIWE_SERVER_AWS_SECRET_ACCESS_KEY="minioadmin"
```

## Conclusion

**The S3_ENDPOINT configuration is correctly implemented.** The beiwe-backend properly supports custom S3-compatible storage services like MinIO for NixOS deployments. All S3 operations use the configured endpoint through a centralized client.

### Optional Minor Improvement

To handle the edge case where someone sets `S3_ENDPOINT=""` (empty string), the setting could be normalized:

```python
# config/settings.py
S3_ENDPOINT = getenv("S3_ENDPOINT", None) or None
```

This ensures empty strings are treated the same as unset (defaulting to AWS S3).
