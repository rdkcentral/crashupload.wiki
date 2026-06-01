# Troubleshooting

This page focuses on practical checks that match current repo behavior.

## 1) Nothing uploads

Check dump presence:

```bash
ls -lh /minidumps/*.dmp 2>/dev/null
ls -lh /opt/minidumps/*.dmp 2>/dev/null
ls -lh /var/lib/systemd/coredump/* 2>/dev/null
```

Check services:

```bash
systemctl status coredump-upload.service
systemctl status minidump-on-bootup-upload.service
systemctl status minidump-on-bootup-upload.timer
```

Check recent logs:

```bash
journalctl -u coredump-upload.service -n 100 --no-pager
journalctl -u minidump-on-bootup-upload.service -n 100 --no-pager
tail -n 100 /opt/logs/core_log.txt 2>/dev/null
tail -n 100 /rdklogs/logs/core_log.txt 2>/dev/null
```

## 2) Locked instance errors

Current C-path lock files:

- `/tmp/.uploadMinidumps`
- `/tmp/.uploadCoredumps`

Check and clear stale locks (carefully):

```bash
ls -l /tmp/.uploadMinidumps /tmp/.uploadCoredumps 2>/dev/null
ps -ef | grep -E 'crashupload|uploadDumps|runDumpUpload' | grep -v grep

# remove only if no active uploader process exists
rm -f /tmp/.uploadMinidumps /tmp/.uploadCoredumps
```

If repeated lock contention is expected, run with `wait_for_lock` arg 4.

## 3) Build problems

Preferred build entrypoint from repo root:

```bash
./cov_build.sh
```

If build setup is stale:

```bash
./cov_build.sh --clean
./cov_build.sh
```

## 4) Unit or L2 test failures

Run unit tests:

```bash
./run_ut.sh
```

Run L2 tests:

```bash
./cov_build.sh --l2-test
./run_l2.sh
```

Artifacts:

- Unit test report directory: `/tmp/Gtest_Report`
- L2 report directory: `/tmp/l2_test_report`

## 5) Routing confusion (binary vs script)

If behavior does not match expected C-path logic, verify `DEVICE_TYPE` and dispatch rules in `uploadDumps.sh`:

- `mediaclient`: binary-first
- `broadband` and `extender`: legacy script path

Also check for force-legacy marker:

```bash
ls -l /tmp/.legacy_crashuploader
```

**Common issues**:
- Mock server not running
- Incorrect test environment setup
- Network dependencies

---

## Network Issues

### Symptom: "curl: (6) Could not resolve host"

**Cause**: DNS resolution failure

**Diagnose**:
```bash
# Check DNS servers
cat /etc/resolv.conf

# Test DNS
nslookup crash.rdkcentral.com
dig crash.rdkcentral.com

# Check network interface
ifconfig
ip addr show
```

**Solutions**:
```bash
# Restart networking
/etc/init.d/networking restart

# Use alternate DNS temporarily
echo "nameserver 8.8.8.8" > /etc/resolv.conf

# Check if interface is up
ifconfig erouter0 up  # or appropriate interface
```

### Symptom: "curl: (28) Operation timed out"

**Cause**: Network unreachable or slow

**Diagnose**:
```bash
# Test connectivity
ping -c 5 crash.rdkcentral.com

# Trace route
traceroute crash.rdkcentral.com

# Test with longer timeout
curl -v --connect-timeout 30 --max-time 120 https://crash.rdkcentral.com
```

**Solutions**:
```bash
# Increase timeout
export CURL_UPLOAD_TIMEOUT=180

# Or in configuration
echo "CURL_UPLOAD_TIMEOUT=180" >> /opt/coredump.properties
```

### Symptom: "SSL certificate problem: certificate has expired"

**Cause**: Expired CA certificates or clock skew

**Diagnose**:
```bash
# Check system time
date

# Check certificate validity
openssl s_client -connect crash.rdkcentral.com:443 -showcerts

# Check CA bundle
ls -l /etc/ssl/certs/ca-certificates.crt
```

**Solutions**:
```bash
# Update CA certificates
update-ca-certificates

# Sync system time
ntpdate pool.ntp.org

# Temporary workaround (NOT for production)
export CURL_OPTIONS="--insecure"
```

### Symptom: "curl: (35) SSL connect error"

**Cause**: TLS version mismatch or cipher incompatibility

**Diagnose**:
```bash
# Test TLS versions
curl -v --tlsv1.2 https://crash.rdkcentral.com
curl -v --tlsv1.3 https://crash.rdkcentral.com

# Check OpenSSL version
openssl version
```

**Solution**:
```bash
# Force TLS 1.2
export TLS="--tlsv1.2"

# Update OpenSSL if too old
opkg update && opkg upgrade openssl
```

---

## Archive/Compression Issues

### Symptom: "Archive creation failed"

**Diagnose**:
```bash
# Check available space
df -h /tmp
df -h /minidumps

# Check permissions
ls -ld /tmp
ls -ld /minidumps

# Test compression manually
tar czf /tmp/test.tar.gz /opt/minidumps/*.dmp
```

**Solutions**:

1. **No space**:
```bash
# Clean /tmp
rm -rf /tmp/*.tar.gz /tmp/*.log

# Increase tmpfs size
mount -o remount,size=100M /tmp
```

2. **Permission denied**:
```bash
chmod 1777 /tmp  # Sticky bit + world writable
```

3. **Compression too slow/large**:
```bash
# Use faster compression
export GZIP=-1  # Faster, less compression

# Or skip compression (testing only)
tar cf archive.tar file.dmp  # No compression
```

### Symptom: Archive missing log files

**Cause**: breakpad-logmapper.conf not configured

**Check**:
```bash
# Verify logmapper file
cat /etc/breakpad-logmapper.conf

# Check if logs exist
ls -lh /opt/logs/
```

**Solution**:
```bash
# Create/update logmapper
cat > /etc/breakpad-logmapper.conf << 'EOF'
Receiver|/opt/logs/receiver.log
WPEFramework|/opt/logs/wpeframework.log
xre-receiver|/opt/logs/xre.log
EOF
```

---

## Configuration Problems

### Symptom: Wrong paths being used

**Diagnose**:
```bash
# Check device type
grep DEVICE_TYPE /etc/device.properties

# Verify expected paths
case "$(grep DEVICE_TYPE /etc/device.properties | cut -d= -f2)" in
    broadband)
        echo "Expected: /minidumps, /rdklogs/logs"
        ;;
    video)
        echo "Expected: /opt/minidumps, /var/log"
        ;;
    extender)
        echo "Expected: /minidumps, /var/log/messages"
        ;;
    mediaclient)
        echo "Expected: /opt/minidumps, /opt/logs"
        ;;
esac
```

**Solution**:
```bash
# Fix device.properties
vi /etc/device.properties
# Set correct DEVICE_TYPE

# Create missing directories
mkdir -p /minidumps /opt/minidumps /rdklogs/logs
```

### Symptom: Configuration not taking effect

**Cause**: Priority order - higher priority source overriding

**Debug**:
```bash
# Print full configuration resolution
#!/bin/bash
echo "=== Configuration Resolution ==="

# Start with defaults
VALUE="default"
echo "1. Default: $VALUE"

# Load device.properties
if [ -f /etc/device.properties ]; then
    source /etc/device.properties
    echo "2. device.properties: ${SOME_VAR:-$VALUE}"
fi

# Load overrides
if [ -f /opt/coredump.properties ]; then
    source /opt/coredump.properties
    echo "3. coredump.properties: ${SOME_VAR:-$VALUE}"
fi

# Check environment
if [ -n "$SOME_VAR" ]; then
    echo "4. Environment: $SOME_VAR"
fi

echo "Final value: ${SOME_VAR:-$VALUE}"
```

---

## Performance Issues

### Symptom: Uploads taking too long

**Measure**:
```bash
# Time an upload
time /lib/rdk/uploadDumps.sh /opt/minidumps/test.dmp 0

# Profile with timestamps
export DEBUG=1
/lib/rdk/uploadDumps.sh /opt/minidumps/test.dmp 0 2>&1 | while read line; do
    echo "$(date +%T.%3N) $line"
done
```

**Optimize**:

1. **Large files**: Use compiled binary instead of shell script
2. **Slow compression**: Use faster compression level
3. **Network slow**: Check bandwidth, use closer server
4. **Many files**: Process in batches

### Symptom: High memory usage

**Check**:
```bash
# Monitor memory during upload
while true; do
    ps aux | grep -E 'crashupload|uploadDumps' | grep -v grep
    free -h
    sleep 1
done
```

**Solutions**:
- Use compiled binary (4-6MB vs shell 8-10MB)
- Process smaller batch sizes
- Increase available RAM if possible

---

## Diagnostic Commands

### Complete System Check

```bash
#!/bin/bash
# crashupload_diag.sh - Complete diagnostic script

echo "=== Crashupload Diagnostics ==="
echo ""

echo "1. System Information:"
uname -a
cat /etc/device.properties | grep -E "DEVICE_TYPE|MODEL|BUILD_TYPE"
echo ""

echo "2. Dump File Status:"
ls -lh /minidumps/*.dmp 2>/dev/null | head -5 || echo "  No dumps in /minidumps"
ls -lh /opt/minidumps/*.dmp 2>/dev/null | head -5 || echo "  No dumps in /opt/minidumps"
echo ""

echo "3. Service Status:"
systemctl is-active coredump-upload.service 2>/dev/null || echo "  coredump-upload: unknown"
systemctl is-active minidump-on-bootup-upload.service 2>/dev/null || echo "  minidump-upload: unknown"
echo ""

echo "4. Process Status:"
ps aux | grep -E 'crashupload|uploadDumps' | grep -v grep || echo "  No upload process running"
echo ""

echo "5. Lock Files:"
ls -l /tmp/.*.lock 2>/dev/null || echo "  No lock files"
echo ""

echo "6. Rate Limit Status:"
if [ -f /tmp/.upload_ratelimit ]; then
    COUNT=$(wc -l < /tmp/.upload_ratelimit)
    echo "  $COUNT uploads in rate limit file"
else
    echo "  No rate limit file"
fi
echo ""

echo "7. Recent Logs:"
tail -20 /var/log/core_log.txt 2>/dev/null || tail -20 /rdklogs/logs/core_log.txt 2>/dev/null || echo "  No logs found"
echo ""

echo "8. Network Connectivity:"
ping -c 2 8.8.8.8 > /dev/null 2>&1 && echo "  Internet: ✅" || echo "  Internet: ❌"
echo ""

echo "9. Disk Space:"
df -h | grep -E "Filesystem|/tmp|/opt|/minidumps"
echo ""

echo "=== End Diagnostics ==="
```

### Live Upload Debugging

```bash
# Watch uploads in real-time
tail -f /var/log/core_log.txt | grep -E "CRASH_UPLOAD|Upload|Error"

# Monitor network traffic
tcpdump -i any -nn 'tcp port 443' -A

# Watch file changes
inotifywait -m -r /minidumps /opt/minidumps
```

---

## Log Analysis

### Key Log Patterns

**Successful upload**:
```
[CRASH_UPLOAD] Upload successful: test.dmp (HTTP 200)
[CRASH_UPLOAD] Deleted file: /opt/minidumps/test.dmp
```

**Rate limit hit**:
```
[CRASH_UPLOAD] Rate limit exceeded: 10 uploads in 10 minutes
[CRASH_UPLOAD] Skipping upload for: app.dmp
```

**Network failure**:
```
[CRASH_UPLOAD] curl error (6): Could not resolve host
[CRASH_UPLOAD] Retry 1/3 in 5 seconds...
```

**Crashloop detection**:
```
[CRASH_UPLOAD] Crash loop detected for process 'Receiver'
[CRASH_UPLOAD] 5 crashes in last 5 minutes
```

### Log Parsing Script

```bash
#!/bin/bash
# analyze_logs.sh - Parse crashupload logs

LOG_FILE="/var/log/core_log.txt"

echo "=== Crashupload Log Analysis ==="
echo ""

echo "Upload Statistics:"
echo "  Total attempts: $(grep -c "Starting upload" "$LOG_FILE")"
echo "  Successful: $(grep -c "Upload successful" "$LOG_FILE")"
echo "  Failed: $(grep -c "Upload failed" "$LOG_FILE")"
echo ""

echo "Top Error Types:"
grep -i error "$LOG_FILE" | awk '{print $NF}' | sort | uniq -c | sort -rn | head -5
echo ""

echo "Rate Limit Events:"
grep -c "Rate limit exceeded" "$LOG_FILE"
echo ""

echo "Recent Failures (last 10):"
grep "Upload failed" "$LOG_FILE" | tail -10
echo ""
```

---

## Debug Mode

### Enable Full Debug Logging

```bash
# Set environment variables
export DEBUG=1
export LOG_LEVEL="DEBUG"
export CURL_VERBOSE=1
export KEEP_TEMP_FILES=1

# Run with debug
/lib/rdk/uploadDumps.sh /opt/minidumps/test.dmp 0

# Or for compiled binary
RDK_LOG_LEVEL=DEBUG /usr/bin/crashupload /opt/minidumps/test.dmp 0
```

### Trace Script Execution

```bash
# Shell tracing
bash -x /lib/rdk/uploadDumps.sh /opt/minidumps/test.dmp 0 2>&1 | tee /tmp/trace.log

# System call tracing
strace -o /tmp/strace.log -ff /usr/bin/crashupload /opt/minidumps/test.dmp 0

# Library call tracing
ltrace -o /tmp/ltrace.log /usr/bin/crashupload /opt/minidumps/test.dmp 0
```

---

## Getting Help

If you've tried the solutions above and still have issues:

1. **Gather diagnostic information**:
```bash
./crashupload_diag.sh > /tmp/diagnostic_report.txt
```

2. **Collect relevant logs**:
```bash
tar czf /tmp/crashupload_logs.tar.gz \
    /var/log/core_log.txt \
    /rdklogs/logs/core_log.txt \
    /tmp/.upload_ratelimit \
    /etc/device.properties
```

3. **Report the issue**:
- GitHub Issues: https://github.com/rdkcentral/crashupload/issues
- Include diagnostic report
- Describe expected vs actual behavior
- List troubleshooting steps already tried

## References

- [[Home]] - Project overview
- [[Configuration Guide]] - Configuration details
- [[Crashupload - Compiled Code]] - C implementation
- [[Crashupload - Script Method]] - Shell script implementation

---

**Navigation**: [[Home]] | [[Configuration Guide]]
