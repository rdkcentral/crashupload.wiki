# Configuration Guide

This guide covers all configuration aspects of crashupload, including device properties, environment variables, RFC parameters, and runtime customization options.

## Table of Contents

- [Configuration Sources](#configuration-sources)- [Device Properties](#device-properties)
- [Include Properties](#include-properties)
- [RFC Configuration](#rfc-configuration)
- [Environment Variables](#environment-variables)
- [Runtime Overrides](#runtime-overrides)
- [Platform-Specific Settings](#platform-specific-settings)

## Configuration Sources

Crashupload uses a **hierarchical configuration system** with the following priority (highest to lowest):

```
1. Command-line arguments          (Highest priority)
   ↓
2. Environment variables
   ↓
3. Test overrides (/nvram or /opt/coredump.properties)
   ↓
4. RFC dynamic configuration
   ↓
5. Device properties (/etc/device.properties)
   ↓
6. Include properties (/etc/include.properties)
   ↓
7. Compiled defaults               (Lowest priority)
```

### Configuration Resolution Example

If `UPLOAD_URL` is defined in multiple places:

```bash
# Compiled default
UPLOAD_URL="https://crash.rdkcentral.com/upload"

# /etc/device.properties
UPLOAD_URL="https://crash.production.com/upload"  # Overrides default

# /opt/coredump.properties (dev build only)
UPLOAD_URL="https://crash.staging.com/upload"  # Overrides device.properties

# Environment variable
export UPLOAD_URL="https://crash.local.com/upload"  # Overrides all

# Result: https://crash.local.com/upload is used
```

## Device Properties

**File**: `/etc/device.properties`  
**Purpose**: Primary device configuration, set during device provisioning

### Core Settings

```bash
# Device Identification
DEVICE_TYPE="broadband"           # broadband, video, extender, mediaclient
BOX_TYPE="cable"                  # cable, satellite, iptv
MODEL="ARRIS_TG1682G"             # Device model number
BUILD_TYPE="prod"                 # prod, dev, vbn

# Paths
CORE_PATH="/minidumps"            # Coredump storage location
MINIDUMP_PATH="/opt/minidumps"    # Minidump storage location
LOG_PATH="/rdklogs/logs"          # Log file directory
PERSISTENT_PATH="/opt"            # Persistent storage root

# Network
INTERFACE="erouter0"              # Primary network interface
MULTI_CORE="yes"                  # Multiple cores? yes/no
COMM_INTERFACE="eth0"             # Communication interface (if different)

# Upload Settings
POTOMAC_SVR=""                    # Legacy upload server URL
CRASHUPLOAD_URL=""                # Modern upload server URL
```

### Device Type Settings

#### Broadband Devices

```bash
DEVICE_TYPE="broadband"
CORE_PATH="/minidumps"
LOG_PATH="/rdklogs/logs"
INTERFACE="erouter0"
MULTI_CORE="yes"  # Most cable modems/gateways
```

#### Video Devices

```bash
DEVICE_TYPE="video"
CORE_PATH="/var/lib/systemd/coredump"
MINIDUMP_PATH="/opt/minidumps"
LOG_PATH="/var/log"
MULTI_CORE="no"
```

#### Extender Devices

```bash
DEVICE_TYPE="extender"
CORE_PATH="/minidumps"
LOG_PATH="/var/log/messages"  # Syslog
INTERFACE=""  # Determined dynamically via getWanInterfaceName()
```

#### Media Client Devices

```bash
DEVICE_TYPE="mediaclient"
MINIDUMP_PATH="/opt/minidumps"
LOG_PATH="/opt/logs"
MULTI_CORE="no"
```

## Include Properties

**File**: `/etc/include.properties`  
**Purpose**: Shared RDK system settings

### Common Settings

```bash
# RDK Paths
RDK_PATH="/lib/rdk"               # RDK scripts location
RAMDISK_PATH="/tmp"               # Temporary file system

# Logging
ENABLE_RDKLOGGER="true"           # Use RDK Logger framework
LOG_LEVEL="INFO"                  # DEBUG, INFO, WARN, ERROR

# Network
DCMFLAG=""                        # DCM flag
CLOUD_URL=""                      # Cloud service URL

# Features
ENABLE_TELEMETRY="true"           # T2 telemetry enabled
```

## RFC Configuration

**Purpose**: Dynamic feature control via RDK Feature Control

### Telemetry Opt-Out

**Path**: `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.TelemetryOptOut.Enable`  
**Type**: Boolean  
**Default**: `false`

```bash
# Check opt-out status
tr181Set Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.TelemetryOptOut.Enable

# If true, skip crash uploads
if [ "$optoutStatus" = "true" ]; then
    logMessage "Telemetry opt-out enabled, skipping upload"
    exit 0
fi
```

### Privacy Mode

**Path**: `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.PrivacyMode.Enable`  
**Type**: Boolean  
**Default**: `false`

```bash
# Check privacy mode
privacyMode=$(tr181Get Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.PrivacyMode.Enable)

if [ "$privacyMode" = "true" ]; then
    # Skip sensitive data collection
    INCLUDE_LOGS="false"
fi
```

### Upload Server Override

**Path**: `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.CrashUpload.ServerURL`  
**Type**: String  
**Default**: (empty, use device.properties)

```bash
# Override upload URL via RFC
uploadURL=$(tr181Get Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.CrashUpload.ServerURL)

if [ -n "$uploadURL" ]; then
    UPLOAD_URL="$uploadURL"
fi
```

### Rate Limit Configuration

**Path**: `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.CrashUpload.RateLimit`  
**Type**: Integer  
**Default**: 10 (uploads per 10 minutes)

```bash
# RFC-controlled rate limit
rateLimit=$(tr181Get Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.CrashUpload.RateLimit)

if [ -n "$rateLimit" ]; then
    MAX_UPLOADS="$rateLimit"
fi
```

## Environment Variables

### Upload Configuration

```bash
# Upload server URL
export UPLOAD_URL="https://crash.custom.com/upload"

# Upload timeout (seconds)
export CURL_UPLOAD_TIMEOUT=120

# mTLS certificate paths
export MTLS_CERT="/etc/ssl/client.crt"
export MTLS_KEY="/etc/ssl/client.key"
export MTLS_CA="/etc/ssl/ca.crt"
```

### Rate Limiting

```bash
# Maximum uploads per window
export MAX_UPLOADS=10

# Rate limit window (seconds)
export RATE_WINDOW=600  # 10 minutes

# Bypass rate limiting (for recovery)
export NO_RATELIMIT=1
```

### Privacy & Telemetry

```bash
# Force telemetry opt-out
export TELEMETRY_OPTOUT=1

# Enable privacy mode (minimal data)
export PRIVACY_MODE=1

# Skip log collection
export SKIP_LOGS=1
```

### Debugging

```bash
# Enable debug logging
export DEBUG=1
export LOG_LEVEL="DEBUG"

# Verbose curl output
export CURL_VERBOSE=1

# Keep temporary files (for debugging)
export KEEP_TEMP_FILES=1

# Force script mode (skip binary)
export FORCE_SCRIPT=1
```

### Test Mode

```bash
# Use test upload server
export UPLOAD_URL="https://test.crashserver.com/upload"

# Mock network checks
export SKIP_NETWORK_CHECK=1

# Mock time sync check
export SKIP_TIME_CHECK=1

# Dry run (don't actually upload)
export DRY_RUN=1
```

## Runtime Overrides

### Test Override File

**Location**: 
- Broadband: `/nvram/coredump.properties`
- Other: `/opt/coredump.properties`

**Purpose**: Override settings for non-production builds only

**Activation**: Only loaded if `BUILD_TYPE != "prod"`

```bash
# /opt/coredump.properties (example)

# Override upload server for testing
DUMP_SERVER_URL="https://staging.crashserver.com/upload"

# Increase file retention for debugging
MAX_CORE_FILES=20

# Extend upload timeout
UPLOAD_TIMEOUT=180

# Disable rate limiting for testing
NO_RATELIMIT=1

# Include additional logs
EXTRA_LOG_FILES="/var/log/debug.log,/tmp/trace.log"
```

**Usage**:
```bash
if [ "$BUILD_TYPE" != "prod" ]; then
    if [ -f /opt/coredump.properties ]; then
        source /opt/coredump.properties
        logMessage "Loaded test overrides from /opt/coredump.properties"
    fi
fi
```

### Command-Line Arguments

**Usage**: `crashupload|uploadDumps.sh <dump_path> <type> [secure] [wait]`

| Argument | Position | Values | Description |
|----------|----------|--------|-------------|
| `dump_path` | 1 | File path | Path to dump file or directory |
| `type` | 2 | `0` or `1` | 0=minidump, 1=coredump |
| `secure` | 3 | `secure` | Use secure storage paths |
| `wait` | 4 | `wait` | Wait for lock instead of exit |

**Examples**:
```bash
# Basic minidump upload
crashupload /opt/minidumps/app.dmp 0

# Coredump upload
crashupload /var/lib/systemd/coredump/core.123 1

# Secure storage upload
uploadDumps.sh /opt/secure/minidumps/app.dmp 0 secure

# Wait for lock (don't exit if locked)
uploadDumps.sh /opt/minidumps/app.dmp 0 "" wait
```

## Platform-Specific Settings

### Broadband Platform

```bash
# /etc/device.properties
DEVICE_TYPE="broadband"
CORE_PATH="/minidumps"
LOG_PATH="/rdklogs/logs"

# Multi-core devices
MULTI_CORE="yes"
INTERFACE="erouter0"  # or auto-detected

# Broadband-specific
ARM_INTERFACE=$(get_interface_value)  # From utils

# Override in /nvram/coredump.properties (non-prod)
DUMP_SERVER_URL="https://broadband.crash.staging.com/upload"
```

### Video Platform

```bash
# /etc/device.properties
DEVICE_TYPE="video"
CORE_PATH="/var/lib/systemd/coredump"
MINIDUMP_PATH="/opt/minidumps"
LOG_PATH="/var/log"

# Systemd coredump integration
SYSTEMD_COREDUMP="true"

# Video-specific logging
CORE_LOG="/var/log/core_log.txt"

# TLS enforcement (Yocto-based)
TLS="--tlsv1.2"

# OCSP stapling
EnableOCSPStapling="/tmp/.EnableOCSPStapling"
EnableOCSP="/tmp/.EnableOCSPCA"
```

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
