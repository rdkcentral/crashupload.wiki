# Crashupload - Script Method

This page documents the legacy shell path, which is still active for some device types.

## Entry point and routing

Primary script: `uploadDumps.sh`

- Loads `DEVICE_TYPE` from `/etc/device.properties`
- Uses `/usr/bin/crashupload` when allowed
- Falls back to `/lib/rdk/runDumpUpload.sh`

Current behavior in the script:

- `mediaclient`: binary-first, fallback to legacy
- `broadband`: legacy path
- `extender`: legacy path
- unknown: legacy path

## Core legacy worker

Worker script: `runDumpUpload.sh`

Main responsibilities:

- Load platform and RDK helper scripts (`uploadDumpsUtils.sh`, etc.)
- Resolve paths for secure/non-secure modes
- Acquire lock and prevent overlapping runs
- Find dumps and assemble archive metadata
- Upload with curl and cleanup

## Arguments

Observed pattern used by script stack:

```bash
uploadDumps.sh <arg1> <dump_type> [secure] [wait_for_lock]
```

- `<dump_type>`: `0` for minidump, `1` for coredump
- `secure` enables `/opt/secure/minidumps` and `/opt/secure/corefiles`
- `wait_for_lock` enables wait semantics when lock is already held

## Service integration

Repo includes systemd units:

- `coredump-upload.path`
- `coredump-upload.service`
- `minidump-on-bootup-upload.service`
- `minidump-on-bootup-upload.timer`

The service ExecStart paths invoke `uploadDumps.sh`.

## When to use this page

Use this page when diagnosing runtime behavior on broadband/extender devices, or when investigating fallback behavior from binary to script path.

**Lines**: 122  
**Purpose**: Smart router between compiled and script implementations

**Key Functions**:
```bash
find_crashupload()    # Locate compiled binary
run_legacy()          # Execute shell script fallback
run_crashupload()     # Main execution with fallback logic
```

**Decision Logic**:
1. Look for `/usr/bin/crashupload`
2. If found, execute and check exit code
3. On critical error (exit 1), fall back to script
4. If binary not found, use script directly

### 2. `runDumpUpload.sh` - Main Processing

**Lines**: 1,177  
**Purpose**: Complete upload processing pipeline

**Key Functions**:

| Function | Purpose | Lines |
|----------|---------|-------|
| `logMessage()` | Timestamped logging | 10 |
| `sanitize()` | Input sanitization | 8 |
| `checkParameter()` | Validate parameters | 20 |
| `checkMAC()` | Get/validate MAC address | 15 |
| `create_lock_or_exit()` | Process locking | 18 |
| `create_lock_or_wait()` | Blocking lock acquisition | 15 |
| `remove_lock()` | Lock cleanup | 8 |
| `setLogFile()` | Generate dump filename | 30 |
| `getOptOutStatus()` | Check telemetry opt-out | 25 |
| `cleanup()` | Remove old/temp files | 50 |
| `deleteAllButTheMostRecentFile()` | Keep only N newest | 15 |

**Main Processing Loop**:
```bash
# Find all dump files
cd $WORKING_DIR
for dumpFile in $(ls -t1 *.dmp 2>/dev/null | head -n $MAX_CORE_FILES); do
    # Rate limit check
    if ! check_ratelimit; then
        logMessage "Rate limit exceeded, skipping"
        continue
    fi
    
    # Process metadata
    MAC=$(getMacAddressOnly)
    MODEL=$(getModel)
    SHA1=$(sha1sum "$dumpFile" | awk '{print $1}')
    UPTIME=$(getUptime)
    
    # Generate new filename
    NEW_NAME=$(setLogFile "$MAC" "$CRASHTS" "$MODEL" "$SHA1" "$dumpFile")
    
    # Create archive with logs
    create_archive "$dumpFile" "$NEW_NAME"
    
    # Upload with retry
    RETRY=0
    MAX_RETRY=3
    while [ $RETRY -lt $MAX_RETRY ]; do
        curl $TLS \
            --connect-timeout 30 \
            --max-time $CURL_UPLOAD_TIMEOUT \
            -F "file=@${ARCHIVE}.tar.gz" \
            -o "$HTTP_CODE" \
            "$UPLOAD_URL"
        
        if [ $? -eq 0 ]; then
            logMessage "Upload successful"
            send_t2_event "CRASH_UPLOAD_SUCCESS"
            rm -f "$dumpFile" "${ARCHIVE}.tar.gz"
            update_ratelimit
            break
        else
            RETRY=$((RETRY + 1))
            logMessage "Upload failed, retry $RETRY/$MAX_RETRY"
            sleep $((RETRY * 5))
        fi
    done
done

# Cleanup
cleanup
remove_lock "$LOCK_FILE"
```

### 3. `uploadDumpsUtils.sh` - Shared Utilities

**Purpose**: Common helper functions used across scripts

**Key Functions**:

```bash
# Network utilities
getMacAddressOnly() {
    # Extract MAC from ifconfig, handle multiple interfaces
    # Prioritize: estb_mac, wan_mac, eth0, wlan0
    ifconfig | grep -o 'HWaddr [0-9A-Fa-f:]*' | head -1 | awk '{print $2}'
}

checkNetworkAvailability() {
    # Ping upload server or gateway
    # Return 0 if reachable, 1 otherwise
    ping -c 1 -W 3 "$UPLOAD_SERVER" > /dev/null 2>&1
    return $?
}

# System utilities
getUptime() {
    # Get system uptime in seconds
    awk '{print $1}' /proc/uptime
}

getModel() {
    # Extract model from device.properties
    grep '^MODEL=' /etc/device.properties | cut -d'=' -f2
}

# File utilities
calculateSHA1() {
    # Calculate SHA1 checksum
    sha1sum "$1" | awk '{print $1}'
}

# Telemetry utilities
send_t2_event() {
    if [ "$IS_T2_ENABLED" = "true" ]; then
        t2CountNotify "$1"
    fi
}

# Rate limiting
check_ratelimit() {
    RATELIMIT_FILE="/tmp/.upload_ratelimit"
    CURRENT_TIME=$(date +%s)
    WINDOW=600  # 10 minutes
    
    # Clean old entries
    if [ -f "$RATELIMIT_FILE" ]; then
        awk -v now="$CURRENT_TIME" -v window="$WINDOW" \
            '$1 > (now - window)' "$RATELIMIT_FILE" > "${RATELIMIT_FILE}.tmp"
        mv "${RATELIMIT_FILE}.tmp" "$RATELIMIT_FILE"
    fi
    
    # Count uploads in window
    COUNT=$(wc -l < "$RATELIMIT_FILE")
    if [ "$COUNT" -ge 10 ]; then
        return 1  # Rate limit exceeded
    fi
    return 0
}

update_ratelimit() {
    echo "$(date +%s)" >> /tmp/.upload_ratelimit
}
```

### 4. `uploadDumpsUtilsDevice.sh` - Device Overrides

**Purpose**: Platform-specific customizations

**Common Overrides**:
- Video devices: Different coredump paths
- Broadband: Multi-core interface selection
- Extender: Partner ID extraction from account file
- Media Client: Alternate log locations

### 5. `uploadDumpsToS3.sh` - S3 Integration

**Purpose**: AWS S3 upload support (alternative to HTTP POST)

**Features**:
- S3 credential management
- Presigned URL generation
- Multipart upload for large files
- S3-specific error handling

## Processing Details

### Archive Creation

**Process**:
1. **Identify associated logs** from `/etc/breakpad-logmapper.conf`
2. **Extract relevant log sections** based on timestamp
3. **Create tar archive** with dump + logs
4. **Compress with gzip**
5. **Store in `/tmp`** (or device-specific temp)

**Archive Structure**:
```
crash_archive.tar.gz
├── process_mac_dat_box_mod_timestamp.dmp
├── receiver.log.snippet
├── xre.log.snippet
└── version.txt
```

**Implementation**:
```bash
create_archive() {
    DUMP_FILE="$1"
    NEW_NAME="$2"
    ARCHIVE_NAME="${NEW_NAME%.dmp}"
    
    # Copy to temp with new name
    cp "$DUMP_FILE" "/tmp/$NEW_NAME"
    
    # Find logs from logmapper
    if [ -f "$LOGMAPPER_FILE" ]; then
        while IFS='|' read process logfile; do
            if echo "$DUMP_FILE" | grep -q "$process"; then
                # Extract logs around crash time
                CRASH_TIME=$(stat -c %Y "$DUMP_FILE")
                extract_log_snippet "$logfile" "$CRASH_TIME" "/tmp/${process}.log.snippet"
            fi
        done < "$LOGMAPPER_FILE"
    fi
    
    # Create archive
    cd /tmp
    tar czf "${ARCHIVE_NAME}.tar.gz" "$NEW_NAME" *.log.snippet
    
    # Cleanup temp files
    rm -f "$NEW_NAME" *.log.snippet
    
    echo "/tmp/${ARCHIVE_NAME}.tar.gz"
}
```

### Upload with Retry

**Retry Strategy**:

| Attempt | Delay | Timeout | Notes |
|---------|-------|---------|-------|
| 1 | 0s | 45s | Initial attempt |
| 2 | 5s | 45s | Short delay |
| 3 | 10s | 45s | Longer delay |
| 4 | 15s | 45s | (Minidump only) |
| 5 | 20s | 45s | (Minidump only) |

**Implementation**:
```bash
upload_with_retry() {
    ARCHIVE="$1"
    URL="$2"
    MAX_RETRY=3  # or 5 for minidumps
    RETRY=0
    
    while [ $RETRY -lt $MAX_RETRY ]; do
        # Perform upload
        HTTP_CODE_FILE="/tmp/httpcode"
        curl $TLS \
            --connect-timeout 30 \
            --max-time $CURL_UPLOAD_TIMEOUT \
            -w "%{http_code}" \
            -F "file=@${ARCHIVE}" \
            -o "$HTTP_CODE_FILE" \
            "$URL"
        
        CURL_EXIT=$?
        HTTP_CODE=$(cat "$HTTP_CODE_FILE")
        
        # Check success
        if [ $CURL_EXIT -eq 0 ] && [ "$HTTP_CODE" = "200" ]; then
            logMessage "Upload successful (HTTP $HTTP_CODE)"
            return 0
        fi
        
        # Log failure
        RETRY=$((RETRY + 1))
        logMessage "Upload failed: curl=$CURL_EXIT, http=$HTTP_CODE (retry $RETRY/$MAX_RETRY)"
        
        # Exponential backoff
        if [ $RETRY -lt $MAX_RETRY ]; then
            DELAY=$((RETRY * 5))
            sleep $DELAY
        fi
    done
    
    logMessage "Upload failed after $MAX_RETRY attempts"
    return 1
}
```

### Rate Limiting

**Algorithm**:
```bash
RATELIMIT_FILE="/tmp/.upload_ratelimit"
WINDOW_SECONDS=600  # 10 minutes
MAX_UPLOADS=10

check_and_record_upload() {
    CURRENT_TIME=$(date +%s)
    CUTOFF=$((CURRENT_TIME - WINDOW_SECONDS))
    
    # Initialize if doesn't exist
    if [ ! -f "$RATELIMIT_FILE" ]; then
        echo "$CURRENT_TIME" > "$RATELIMIT_FILE"
        return 0
    fi
    
    # Remove old entries
    grep -v '^$' "$RATELIMIT_FILE" | \
        awk -v cutoff="$CUTOFF" '$1 > cutoff' > "${RATELIMIT_FILE}.tmp"
    mv "${RATELIMIT_FILE}.tmp" "$RATELIMIT_FILE"
    
    # Count recent uploads
    COUNT=$(wc -l < "$RATELIMIT_FILE")
    
    if [ "$COUNT" -ge "$MAX_UPLOADS" ]; then
        logMessage "Rate limit exceeded: $COUNT uploads in last 10 minutes"
        send_t2_event "CRASH_RATELIMIT_EXCEEDED"
        return 1
    fi
    
    # Record this upload
    echo "$CURRENT_TIME" >> "$RATELIMIT_FILE"
    return 0
}
```

### Cleanup Operations

**Cleanup Tasks**:
1. **Delete uploaded files** - Remove successfully uploaded dumps
2. **Remove incomplete files** - Clean up partial uploads from crashes
3. **Age-based deletion** - Remove files older than 2 days
4. **Quota enforcement** - Keep only N most recent dumps
5. **Temp file cleanup** - Remove `/tmp` archives and logs

**Implementation**:
```bash
cleanup() {
    WORKING_DIR="$1"
    logMessage "Starting cleanup in $WORKING_DIR"
    
    # 1. Delete old processed files (>2 days)
    find "$WORKING_DIR" -type f -name '*_mac*_dat*' -mtime +2 -delete
    
    # 2. Delete incomplete uploads (from previous crashes)
    find "$WORKING_DIR" -type f -name '*_mac*_dat*' ! -name '*.dmp' -delete
    
    # 3. Enforce quota (keep only MAX_CORE_FILES newest)
    FILE_COUNT=$(ls -1 "$WORKING_DIR"/*.dmp 2>/dev/null | wc -l)
    if [ "$FILE_COUNT" -gt "$MAX_CORE_FILES" ]; then
        TO_DELETE=$((FILE_COUNT - MAX_CORE_FILES))
        ls -t1 "$WORKING_DIR"/*.dmp | tail -n $TO_DELETE | xargs rm -f
        logMessage "Deleted $TO_DELETE old dumps to enforce quota"
    fi
    
    # 4. Cleanup temp files
    rm -f /tmp/*.tar.gz
    rm -f /tmp/*.log.snippet
    rm -f /tmp/httpcode
    
    logMessage "Cleanup complete"
}
```

## Integration Points

### 1. Systemd Integration

**Service Unit** (`coredump-upload.service`):
```ini
[Unit]
Description=Coredump Upload Service
After=network-online.target

[Service]
Type=oneshot
ExecStart=/lib/rdk/uploadDumps.sh %f 1
RemainAfterExit=no

[Install]
WantedBy=multi-user.target
```

**Path Unit** (`coredump-upload.path`):
```ini
[Unit]
Description=Monitor for coredump files

[Path]
PathChanged=/var/lib/systemd/coredump

[Install]
WantedBy=multi-user.target
```

**Minidump Service** (`minidump-on-bootup-upload.service`):
```ini
[Unit]
Description=Upload Minidumps on Startup
After=network-online.target

[Service]
Type=oneshot
ExecStart=/lib/rdk/uploadDumps.sh /opt/minidumps 0

[Install]
WantedBy=multi-user.target
```

**Timer Unit** (`minidump-on-bootup-upload.timer`):
```ini
[Unit]
Description=Timer for minidump upload on startup

[Timer]
OnBootSec=5min
Unit=minidump-on-bootup-upload.service

[Install]
WantedBy=timers.target
```

### 2. T2 Telemetry Events

**Event Markers**:
```bash
# Success events
t2CountNotify "CRASH_UPLOAD_SUCCESS"
t2CountNotify "MINIDUMP_UPLOAD_COUNT"
t2CountNotify "COREDUMP_UPLOAD_COUNT"

# Warning events
t2CountNotify "SYST_WARN_NoMinidump"
t2CountNotify "CRASH_RATELIMIT_EXCEEDED"

# Error events
t2CountNotify "CRASH_UPLOAD_FAILED_CURL_ERROR"
t2CountNotify "CRASH_UPLOAD_FAILED_HTTP_ERROR"
```

### 3. RFC Configuration

**RFC Parameters**:
```bash
# Check telemetry opt-out
tr181Set Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.TelemetryOptOut.Enable

# Privacy mode
tr181Get Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.PrivacyMode.Enable

# Upload URL override
tr181Get Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.CrashUpload.ServerURL
```

### 4. Breakpad Logmapper

**Configuration** (`/etc/breakpad-logmapper.conf`):
```
# Format: process_name|log_file_path
Receiver|/opt/logs/receiver.log
WPEFramework|/opt/logs/wpeframework.log
xre-receiver|/opt/logs/xre.log
```

**Usage in Script**:
```bash
if [ -f "$LOGMAPPER_FILE" ]; then
    while IFS='|' read process logfile; do
        if echo "$dump_filename" | grep -q "$process"; then
            echo "$logfile" >> /tmp/minidump_log_files.txt
        fi
    done < "$LOGMAPPER_FILE"
fi
```

## Usage & Configuration

### Command Line Usage

**Minidump Upload**:
```bash
/lib/rdk/uploadDumps.sh /opt/minidumps/app.dmp 0
```

**Coredump Upload**:
```bash
/lib/rdk/uploadDumps.sh /var/lib/systemd/coredump/core.123 1
```

**Secure Storage Upload**:
```bash
/lib/rdk/uploadDumps.sh /opt/secure/minidumps/app.dmp 0 secure
```

**With Wait Flag**:
```bash
/lib/rdk/uploadDumps.sh /opt/minidumps/app.dmp 0 "" wait
```

### Configuration Files

**Device Properties** (`/etc/device.properties`):
```bash
DEVICE_TYPE=broadband
MODEL=ARRIS_TG1682G
BUILD_TYPE=prod
BOX_TYPE=cable
INTERFACE=erouter0
MULTI_CORE=yes
```

**Include Properties** (`/etc/include.properties`):
```bash
RDK_PATH=/lib/rdk
LOG_PATH=/rdklogs/logs
PERSISTENT_PATH=/opt
```

**Test Overrides** (`/nvram/coredump.properties` or `/opt/coredump.properties`):
```bash
# Only loaded on non-prod builds
DUMP_SERVER_URL="https://test.crashserver.com/upload"
MAX_CORE_FILES=10
UPLOAD_TIMEOUT=120
```

### Environment Variables

```bash
# Override upload URL
export UPLOAD_URL="https://custom.server.com/upload"

# Enable debug logging
export DEBUG=1

# Skip rate limiting
export NO_RATELIMIT=1

# Force fallback to script
export FORCE_SCRIPT=1
```

## Limitations

### Performance Constraints

| Issue | Impact | Mitigation |
|-------|--------|------------|
| **Slow startup** | 150-200ms overhead | Use compiled binary |
| **Shell spawning** | Multiple process creation | Minimize external commands |
| **Text processing** | grep/sed/awk overhead | Use built-in string ops where possible |
| **Sequential processing** | No parallelism | Process one dump at a time |

### Security Concerns

| Vulnerability | Risk | Status |
|---------------|------|--------|
| **Command injection** | High if inputs not sanitized | `sanitize()` function required |
| **Path traversal** | Medium | Limited validation |
| **Race conditions** | Low | Lock files used |
| **Credential exposure** | Medium if logs not secured | Sensitive data in logs |

### Maintainability Issues

| Challenge | Description | Resolution |
|-----------|-------------|------------|
| **Code duplication** | Similar logic across scripts | Consolidate in utils |
| **Difficult testing** | Shell scripts hard to unit test | Migrate to C |
| **Platform variations** | Device-specific workarounds | Abstract in device utils |
| **Error handling** | Inconsistent across scripts | Centralize error handling |

## Migration Path

### Transition Strategy

The project is actively migrating from shell scripts to compiled C code:

**Phase 1: Parallel Deployment** (Current)
- Both implementations coexist
- `uploadDumps.sh` routes to C binary with shell fallback
- Production devices gradually adopt C binary

**Phase 2: C Binary as Primary** (In Progress)
- C binary becomes default
- Shell scripts only for explicit fallback
- Limited shell script maintenance

**Phase 3: Shell Script Deprecation** (Future)
- Shell scripts marked as legacy
- Only compatibility layer remains
- New features only in C implementation

### Feature Parity

| Feature | Shell Script | C Binary | Notes |
|---------|--------------|----------|-------|
| Basic upload | ✅ | ✅ | Complete |
| TLS 1.2 | ✅ | ✅ | Complete |
| Rate limiting | ✅ | ✅ | Complete |
| T2 telemetry | ✅ | ✅ | Complete |
| Archive creation | ✅ | ✅ | Complete |
| S3 upload | ✅ | ⚠️ | Planned |
| mTLS | ✅ | ✅ | Complete |
| Crash loop detection | ⚠️ | ✅ | Enhanced in C |

## Troubleshooting

### Common Issues

**1. Lock File Issues**
```bash
# Problem: Script won't start due to stale lock
ERROR: Lock file exists: /tmp/.minidump_upload.lock

# Solution: Remove stale lock
rm -f /tmp/.minidump_upload.lock
```

**2. Upload Timeouts**
```bash
# Problem: curl timeout
curl: (28) Operation timed out after 45000 milliseconds

# Solution: Increase timeout
export CURL_UPLOAD_TIMEOUT=120
```

**3. Rate Limit Exceeded**
```bash
# Problem: Too many uploads
WARN: Rate limit exceeded: 10 uploads in 10 minutes

# Solution: Wait or clear rate limit file
rm /tmp/.upload_ratelimit
```

**4. Missing Dependencies**
```bash
# Problem: curl not found
sh: curl: not found

# Solution: Install curl
opkg install curl
```

### Debugging

**Enable verbose logging**:
```bash
# Run with debug
DEBUG=1 /lib/rdk/uploadDumps.sh /opt/minidumps/test.dmp 0

# Check logs
tail -f /var/log/core_log.txt
```

**Trace execution**:
```bash
# Run with shell tracing
sh -x /lib/rdk/uploadDumps.sh /opt/minidumps/test.dmp 0 2>&1 | tee /tmp/trace.log
```

## References

- [[Home]] - Project overview
- [[Crashupload - Compiled Code]] - Modern C implementation
- [[Workflows & Actions]] - CI/CD and testing
- [runDumpUpload.sh](https://github.com/rdkcentral/crashupload/blob/develop/runDumpUpload.sh) - Source code
- [uploadDumpsUtils.sh](https://github.com/rdkcentral/crashupload/blob/develop/uploadDumpsUtils.sh) - Utility functions

---

**Navigation**: [[Home]] | [[Crashupload - Compiled Code]] | [[Workflows & Actions]]
