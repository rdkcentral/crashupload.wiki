# Configuration Guide

This page summarizes the config points used by crashupload in the current repo.

## Main config sources

- `/etc/device.properties`
- `/etc/include.properties`
- Optional non-prod overrides:
    - broadband: `/nvram/coredump.properties`
    - other types: `/opt/coredump.properties`
- CLI positional args (`dump_type`, `secure`, `wait_for_lock`)

## Device type impact

Observed behavior from scripts and C config manager:

- `mediaclient`
    - default minidump path: `/opt/minidumps`
    - default core path: `/var/lib/systemd/coredump`
    - log path usually under `/opt/logs`
- `broadband`
    - script path uses `/minidumps`
    - log path typically `/rdklogs/logs`
- `extender`
    - script path uses `/minidumps`
    - log output often `/var/log/messages`

## Secure mode

Passing `secure` as arg 3 switches to:

- `/opt/secure/minidumps`
- `/opt/secure/corefiles`

Applies in both legacy and C paths.

## Lock mode

Passing `wait_for_lock` as arg 4 enables wait mode instead of immediate exit.

In C path lock files are:

- `/tmp/.uploadMinidumps`
- `/tmp/.uploadCoredumps`

## Service trigger files

Repo includes service units and timer/path triggers:

- `coredump-upload.path`
- `coredump-upload.service`
- `minidump-on-bootup-upload.service`
- `minidump-on-bootup-upload.timer`

## Practical invocation patterns

```bash
# Minidump flow
uploadDumps.sh "" 0

# Coredump flow
uploadDumps.sh "" 1

# Secure mode
uploadDumps.sh "" 0 secure

# Wait for lock
uploadDumps.sh "" 0 secure wait_for_lock
```

For C binary direct usage, keep the same positional argument contract.

### Extender Platform

```bash
# /etc/device.properties
DEVICE_TYPE="extender"
CORE_PATH="/minidumps"
CORE_LOG="/var/log/messages"  # Syslog

# Dynamic interface detection
ARM_INTERFACE=$(getWanInterfaceName)

# Partner ID from account file
partnerId=$(cat $PERSISTENT_PATH/account | grep -o '"partnerId":"[^"]*' | sed 's/"partnerId":"//')

# Extender-specific paths
PERSISTENT_PATH="/opt"
```

### Media Client Platform

```bash
# /etc/device.properties
DEVICE_TYPE="mediaclient"
MINIDUMP_PATH="/opt/minidumps"
LOG_PATH="/opt/logs"

# Media client specific
CORE_LOG="/opt/logs/core_log.txt"
```

## Advanced Configuration

### mTLS Configuration

**Purpose**: Mutual TLS authentication for secure uploads

```bash
# Enable mTLS
export USE_MTLS=1

# Certificate paths
export MTLS_CERT="/etc/ssl/certs/client.crt"
export MTLS_KEY="/etc/ssl/private/client.key"
export MTLS_CA="/etc/ssl/certs/ca-bundle.crt"

# Curl options for mTLS
curl $TLS \
    --cert "$MTLS_CERT" \
    --key "$MTLS_KEY" \
    --cacert "$MTLS_CA" \
    -F "file=@${ARCHIVE}" \
    "$UPLOAD_URL"
```

### S3 Upload Configuration

**Purpose**: Alternative upload to AWS S3

```bash
# Enable S3 upload
export USE_S3_UPLOAD=1

# S3 configuration
export S3_BUCKET="rdk-crash-reports"
export S3_REGION="us-east-1"
export S3_PREFIX="crashes/"

# AWS credentials (use IAM role in production)
export AWS_ACCESS_KEY_ID="AKIAIOSFODNN7EXAMPLE"
export AWS_SECRET_ACCESS_KEY="wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"

# S3 upload script
if [ "$USE_S3_UPLOAD" = "1" ]; then
    source /lib/rdk/uploadDumpsToS3.sh
    uploadToS3 "$ARCHIVE" "$S3_BUCKET" "$S3_PREFIX"
fi
```

### Custom Log Mapper

**Purpose**: Associate specific log files with processes

**File**: `/etc/breakpad-logmapper.conf`

```
# Format: process_name|log_file_path
Receiver|/opt/logs/receiver.log
WPEFramework|/opt/logs/wpeframework.log
xre-receiver|/opt/logs/xre.log
rdkshell|/opt/logs/rdkshell.log
fog|/opt/logs/fog.log
```

**Usage**:
```bash
# Read logmapper and extract relevant logs
if [ -f /etc/breakpad-logmapper.conf ]; then
    while IFS='|' read process logfile; do
        if echo "$dump_filename" | grep -q "$process"; then
            # Include this log file in archive
            cp "$logfile" "/tmp/${process}.log"
        fi
    done < /etc/breakpad-logmapper.conf
fi
```

### Retry Strategy Configuration

```bash
# Minidump retry settings
export MINIDUMP_MAX_RETRY=5
export MINIDUMP_RETRY_DELAY=3  # seconds

# Coredump retry settings
export COREDUMP_MAX_RETRY=3
export COREDUMP_RETRY_DELAY=10  # seconds

# Exponential backoff
export USE_EXPONENTIAL_BACKOFF=1  # delay *= retry_count
```

## Configuration Validation

### Verify Configuration

```bash
#!/bin/bash
# validate_config.sh - Validate crashupload configuration

echo "=== Crashupload Configuration Validation ==="

# Check device.properties
if [ ! -f /etc/device.properties ]; then
    echo "❌ ERROR: /etc/device.properties not found"
    exit 1
fi

# Load configuration
source /etc/device.properties

# Validate required variables
check_var() {
    var_name="$1"
    var_value=$(eval echo \$$var_name)
    if [ -z "$var_value" ]; then
        echo "❌ ERROR: $var_name not set"
        return 1
    else
        echo "✅ $var_name = $var_value"
        return 0
    fi
}

check_var "DEVICE_TYPE"
check_var "MODEL"
check_var "BUILD_TYPE"
check_var "LOG_PATH"

# Validate paths exist
check_path() {
    path="$1"
    if [ ! -d "$path" ]; then
        echo "⚠️  WARNING: Directory $path does not exist"
        return 1
    else
        echo "✅ Directory $path exists"
        return 0
    fi
}

case "$DEVICE_TYPE" in
    broadband)
        check_path "/minidumps"
        check_path "/rdklogs/logs"
        ;;
    video)
        check_path "/var/lib/systemd/coredump"
        check_path "/opt/minidumps"
        ;;
    extender)
        check_path "/minidumps"
        ;;
    mediaclient)
        check_path "/opt/minidumps"
        check_path "/opt/logs"
        ;;
esac

echo "=== Validation Complete ==="
```

## Configuration Examples

### Example 1: Production Broadband

```bash
# /etc/device.properties
DEVICE_TYPE="broadband"
MODEL="ARRIS_TG1682G"
BUILD_TYPE="prod"
CORE_PATH="/minidumps"
LOG_PATH="/rdklogs/logs"
INTERFACE="erouter0"
MULTI_CORE="yes"
POTOMAC_SVR="https://crash.rdkcentral.com/upload"
```

### Example 2: Development Video

```bash
# /etc/device.properties
DEVICE_TYPE="video"
MODEL="XI6_TEST"
BUILD_TYPE="dev"
CORE_PATH="/var/lib/systemd/coredump"
MINIDUMP_PATH="/opt/minidumps"
LOG_PATH="/var/log"

# /opt/coredump.properties (dev only)
DUMP_SERVER_URL="https://staging.crashserver.com/upload"
MAX_CORE_FILES=20
DEBUG=1
NO_RATELIMIT=1
```

### Example 3: Extender with Custom Settings

```bash
# /etc/device.properties
DEVICE_TYPE="extender"
MODEL="XLE100"
BUILD_TYPE="prod"
CORE_PATH="/minidumps"
PERSISTENT_PATH="/opt"

# Environment overrides
export UPLOAD_TIMEOUT=90
export MAX_UPLOADS=5  # Lower for mesh nodes
export PRIVACY_MODE=1  # Enhanced privacy
```

## Troubleshooting Configuration

### Check Active Configuration

```bash
# Script to dump current configuration
#!/bin/bash

echo "=== Active Crashupload Configuration ==="
echo ""

# Source all config files
[ -f /etc/device.properties ] && source /etc/device.properties
[ -f /etc/include.properties ] && source /etc/include.properties
[ -f /opt/coredump.properties ] && source /opt/coredump.properties

# Display key variables
echo "Device Configuration:"
echo "  DEVICE_TYPE: $DEVICE_TYPE"
echo "  MODEL: $MODEL"
echo "  BUILD_TYPE: $BUILD_TYPE"
echo ""

echo "Paths:"
echo "  CORE_PATH: $CORE_PATH"
echo "  MINIDUMP_PATH: $MINIDUMP_PATH"
echo "  LOG_PATH: $LOG_PATH"
echo ""

echo "Upload:"
echo "  UPLOAD_URL: ${UPLOAD_URL:-$POTOMAC_SVR}"
echo "  UPLOAD_TIMEOUT: ${CURL_UPLOAD_TIMEOUT:-45}"
echo ""

echo "Rate Limiting:"
echo "  MAX_UPLOADS: ${MAX_UPLOADS:-10}"
echo "  NO_RATELIMIT: ${NO_RATELIMIT:-0}"
echo ""

echo "Features:"
echo "  TELEMETRY_OPTOUT: ${TELEMETRY_OPTOUT:-0}"
echo "  PRIVACY_MODE: ${PRIVACY_MODE:-0}"
echo "  DEBUG: ${DEBUG:-0}"
```

### Common Configuration Issues

| Issue | Symptom | Solution |
|-------|---------|----------|
| **Wrong paths** | Dumpsignored | Check DEVICE_TYPE-specific paths |
| **Upload fails** | HTTP errors | Verify UPLOAD_URL is correct |
| **Rate limited** | Uploads blocked | Check MAX_UPLOADS setting |
| **No logs included** | Archive incomplete | Verify breakpad-logmapper.conf |
| **Permission denied** | Cannot write lock | Check /tmp permissions |

## References

- [[Home]] - Project overview
- [[Crashupload - Compiled Code]] - Implementation details
- [[Troubleshooting]] - Common problems and solutions

---

**Navigation**: [[Home]] | [[Troubleshooting]]
