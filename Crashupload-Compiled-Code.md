# Crashupload - Compiled Code

This page covers the C implementation under `c_sourcecode/`.

## Build

From repo root:

```bash
./cov_build.sh
```

Build with L2 test mode:

```bash
./cov_build.sh --l2-test
```

Notes:

- `cov_build.sh` builds and installs the binary under `/usr/local/bin/crashupload`
- `--l2-test` adds `-DL2_TEST` so uptime is read from `/opt/uptime` for deterministic tests

## CLI contract used in code

Current argument pattern in C path is positional:

```bash
crashupload <arg1> <dump_type> [secure] [wait_for_lock]
```

- `<dump_type>`: `0` for minidump, `1` for coredump
- `secure`: optional, switches paths to `/opt/secure/*`
- `wait_for_lock`: optional, lock mode wait instead of immediate exit

## Key implementation areas

- `src/main.c`: high-level orchestration
- `src/config/config_manager.c`: config load, dump mode, lock mode selection
- `src/utils/lock_manager.h`: lock files
  - `/tmp/.uploadMinidumps`
  - `/tmp/.uploadCoredumps`
- `src/scanner/`, `src/archive/`, `src/upload/`, `src/ratelimit/`: processing pipeline

## Runtime caveat

Even with C binary available, top-level runtime dispatch in `uploadDumps.sh` currently routes:

- `mediaclient`: binary-first behavior
- `broadband`/`extender`: legacy script path

See [[Crashupload - Script Method]] for details.

## Test references

- L1 unit tests: `./run_ut.sh`
- L2 functional tests: `./run_l2.sh` (after `./cov_build.sh --l2-test`)
- Detailed L2 TC mapping: `L2_TESTS.md`
| **Coredump** | 3 | 10 seconds | 480s | Larger files, need stable connection |

**TLS Configuration**:
```c
// Enforced settings
curl_easy_setopt(curl, CURLOPT_SSLVERSION, CURL_SSLVERSION_TLSv1_2);
curl_easy_setopt(curl, CURLOPT_SSL_VERIFYPEER, 1L);
curl_easy_setopt(curl, CURLOPT_SSL_VERIFYHOST, 2L);

// OCSP stapling (if enabled)
if (ocsp_enabled) {
    curl_easy_setopt(curl, CURLOPT_SSL_VERIFYSTATUS, 1L);
}
```

### 4. Rate Limit Module (`ratelimit.c`)

**Purpose**: Prevent upload flooding and detect crash loops

**Key Features**:
- Unified 10 uploads per 10 minutes limit
- Crash loop detection (same process repeatedly)
- Recovery mode support (bypass limits)
- Persistent state tracking

**API**:
```c
typedef struct {
    int max_uploads;
    int window_minutes;
    bool recovery_mode;
    char state_file[MAX_PATH];
} ratelimit_config_t;

typedef enum {
    RATELIMIT_ALLOWED,
    RATELIMIT_EXCEEDED,
    RATELIMIT_CRASH_LOOP
} ratelimit_result_t;

ratelimit_result_t ratelimit_check(const char *process_name);
void ratelimit_record_upload(const char *process_name);
```

**Algorithm**:
```
┌──────────────────────┐
│  Recovery Mode?      │───YES──► ALLOWED
└──────┬───────────────┘
       │ NO
       ▼
┌──────────────────────┐
│ Load upload history  │  ◄── File: /tmp/.upload_ratelimit
│ (last 10 minutes)    │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Count uploads        │
│ for this process     │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ Same process ≥ 5     │───YES──► CRASH_LOOP
│ times in 5 min?      │
└──────┬───────────────┘
       │ NO
       ▼
┌──────────────────────┐
│ Total uploads ≥ 10?  │───YES──► EXCEEDED
└──────┬───────────────┘
       │ NO
       ▼
    ALLOWED
```

### 5. Configuration Manager (`config_manager.c`)

**Purpose**: Multi-source configuration with priority

**Key Features**:
- Hierarchical configuration sources
- Device type detection
- Fallback to defaults
- Runtime overrides for testing

**Configuration Sources** (priority order):
1. **Command-line arguments** (highest priority)
2. **Test overrides** (`/nvram/coredump.properties` or `/opt/coredump.properties`)
3. **Device properties** (`/etc/device.properties`)
4. **Include properties** (`/etc/include.properties`)
5. **Compiled defaults** (lowest priority)

**Configuration Parameters**:
```c
typedef struct {
    // Device identification
    char device_type[32];      // broadband, video, extender, mediaclient
    char build_type[16];       // prod, dev, vbn
    char model[64];            // Device model
    
    // Paths
    char core_path[256];       // Coredump directory
    char minidump_path[256];   // Minidump directory
    char log_path[256];        // Log directory
    
    // Upload settings
    char upload_url[512];      // Crash server URL
    bool use_mtls;             // mTLS authentication
    int upload_timeout;        // Seconds
    
    // Rate limiting
    int max_uploads;           // Per window
    int window_minutes;        // Time window
    
    // Network
    char interface[32];        // Network interface
    bool wait_for_network;     // Wait for connectivity
    int network_timeout;       // Max wait time
    
    // Privacy
    bool check_optout;         // Check telemetry opt-out
    bool privacy_mode;         // Privacy mode enabled
    
} config_t;
```

### 6. Platform Module (`platform.c`)

**Purpose**: Platform-specific initialization and detection

**Key Features**:
- Automatic device type detection
- T2 telemetry detection
- Platform-specific path configuration
- Interface selection (single/multi-core)

**Device Type Detection**:
```c
typedef enum {
    DEVICE_BROADBAND,
    DEVICE_VIDEO,
    DEVICE_EXTENDER,
    DEVICE_MEDIACLIENT,
    DEVICE_UNKNOWN
} device_type_t;

device_type_t platform_detect_device_type(void);
```

**Detection Logic**:
1. Read `/etc/device.properties`
2. Parse `DEVICE_TYPE` variable
3. Apply device-specific defaults:
   - Paths (coredump, log)
   - Network interface
   - Timeout values

## Build System

### Autotools Configuration

The project uses GNU Autotools for portable building:

**Main Build** (`c_sourcecode/configure.ac`):
```bash
AC_INIT([crashupload], [2.0.0], [support@rdkcentral.com])
AC_CONFIG_SRCDIR([src/main.c])
AC_CONFIG_HEADERS([config.h])
AM_INIT_AUTOMAKE([-Wall -Werror foreign])

# Compiler checks
AC_PROG_CC
AC_PROG_CC_C99

# Library dependencies
PKG_CHECK_MODULES([LIBCURL], [libcurl >= 7.58.0])
PKG_CHECK_MODULES([OPENSSL], [openssl >= 1.1.0])

# Optional: RDK Logger
PKG_CHECK_MODULES([RDKLOGGER], [rdklogger],
    [AC_DEFINE([HAVE_RDKLOGGER], [1], [RDK Logger available])],
    [AC_MSG_WARN([RDK Logger not found, using fallback])])
```

**Test Build** (`unittest/configure.ac`):
```bash
# Additional for tests
PKG_CHECK_MODULES([GTEST], [gtest >= 1.10.0])
PKG_CHECK_MODULES([GMOCK], [gmock >= 1.10.0])
```

### Compiler Flags

**Security Hardening**:
```makefile
AM_CFLAGS = \
    -Wall -Wextra -Werror \
    -Wformat=2 -Wformat-security \
    -fstack-protector-strong \
    -D_FORTIFY_SOURCE=2 \
    -fPIC -fPIE \
    -Wl,-z,relro -Wl,-z,now
```

**Optimization** (for embedded):
```makefile
# Production
AM_CFLAGS += -O2 -DNDEBUG

# Debug
AM_CFLAGS += -O0 -g -DDEBUG
```

### Build Instructions

**Standard Build**:
```bash
cd c_sourcecode
autoreconf -i
./configure
make
sudo make install
```

**Debug Build**:
```bash
./configure CFLAGS="-O0 -g -DDEBUG"
make
```

**Cross-Compilation** (for RDK devices):
```bash
./configure \
    --host=arm-linux-gnueabihf \
    --prefix=/usr \
    CC=arm-linux-gnueabihf-gcc \
    PKG_CONFIG_PATH=/path/to/rdk/sysroot/usr/lib/pkgconfig
make
```

**Static Analysis** (Coverity):
```bash
chmod +x cov_build.sh
./cov_build.sh
```

## Performance Metrics

### Startup Performance

**Detailed Breakdown**:

| Phase | Time (ms) | Percentage | Optimization |
|-------|-----------|------------|--------------|
| Logger init | 5-10 | 8% | Lazy RDK Logger, fallback |
| Config loading | 15-20 | 20% | Cached file reads |
| Platform detect | 10-15 | 13% | ∞ cached model string |
| Lock acquisition | 5-10 | 8% | Fast file-based lock |
| Network wait | 0-30 | 25% | Async ioctl, timeout |
| Prerequisites | 5-10 | 8% | Parallel checks |
| **Total** | **80-100** | **100%** | **50% faster than shell** |

### Memory Profile

**Typical Runtime Memory**:
```
Text (code):         120 KB
Data (globals):       40 KB
Heap (malloc):     4-6 MB
Stack:              128 KB
─────────────────────────
Total:             4-6 MB
```

**Heap Breakdown**:
- Configuration: ~1 KB
- File buffers: ~8 KB (SHA1 streaming)
- libcurl: ~2-3 MB (TLS, buffers)
- Archive buffer: ~1-2 MB (temp compression)

### Upload Performance

**Measured Upload Times** (on 10 Mbps connection):

| File Size | Type | Compress | Upload | Total | Throughput |
|-----------|------|----------|--------|-------|------------|
| 100 KB | Minidump | 50ms | 80ms | 130ms | 7.7 Mbps |
| 1 MB | Minidump | 200ms | 800ms | 1.0s | 8 Mbps |
| 10 MB | Coredump | 2.5s | 8.0s | 10.5s | 7.6 Mbps |
| 100 MB | Coredump | 25s | 82s | 107s | 7.5 Mbps |

## Security Features

### CVE Prevention

| Vulnerability Type | Mitigation | Implementation |
|-------------------|------------|----------------|
| **Command Injection** | No `system()` calls | Direct syscall/library usage |
| **Buffer Overflow** | Bounds checking | `sizeof`, `strncpy`, `-fstack-protector` |
| **Format String** | No user input in format | `%s` for all strings |
| **Integer Overflow** | Size validation | Check before allocation |
| **Race Conditions** | File locking | `fcntl(F_SETLK)` for exclusive |
| **TOCTOU** | Atomic operations | Open with O_EXCL, fstat after open |
| **TLS Downgrade** | Version enforcement | `--tlsv1.2` minimum |
| **Certificate MITM** | OCSP stapling | `CURLOPT_SSL_VERIFYSTATUS` |

### Secure Coding Practices

**Input Validation**:
```c
// Validate all user inputs
if (argc < 3) {
    CRASHUPLOAD_ERROR("Invalid arguments\n");
    return EXIT_FAILURE;
}

// Sanitize file paths
if (strstr(argv[1], "..") != NULL) {
    CRASHUPLOAD_ERROR("Path traversal attempt\n");
    return EXIT_FAILURE;
}
```

**Safe String Operations**:
```c
// Always use bounded functions
strncpy(dest, src, sizeof(dest) - 1);
dest[sizeof(dest) - 1] = '\0';

// Check buffer sizes
if (strlen(filename) >= MAX_PATH) {
    return ERROR_PATH_TOO_LONG;
}
```

**Error Handling**:
```c
// Always check return values
if (ret < 0) {
    CRASHUPLOAD_ERROR("Operation failed: %d\n", ret);
    cleanup_resources();
    return ret;
}
```

## Testing

### Unit Tests (L1)

**Total Coverage**: 69 test cases across 6 modules

| Module | Test File | Test Cases | Coverage |
|--------|-----------|------------|----------|
| Network Utils | `test_network_utils.cpp` | 10 | 100% |
| File Utils | `test_file_utils.cpp` | 13 | 100% |
| System Utils | `test_system_utils.cpp` | 11 | 100% |
| Scanner | `test_scanner.cpp` | 11 | 100% |
| Archive | `test_archive.cpp` | 11 | 100% |
| Rate Limit | `test_ratelimit.cpp` | 13 | 100% |

**Running Tests**:
```bash
cd unittest
autoreconf -i
./configure
make check

# Or use helper script
./build_and_test.sh
```

**Sample Test Output**:
```
[==========] Running 69 tests from 6 test suites.
[----------] Global test environment set-up.
[----------] 10 tests from NetworkUtilsTest
[ RUN      ] NetworkUtilsTest.GetMACAddress
[       OK ] NetworkUtilsTest.GetMACAddress (5 ms)
...
[==========] 69 tests from 6 test suites ran. (1234 ms total)
[  PASSED  ] 69 tests.
```

### Test Categories

**1. Positive Tests** - Expected behavior:
```cpp
TEST(ScannerTest, FindValidMinidumps) {
    // Setup: Create test dump files
    // Execute: scanner_find_dumps()
    // Verify: Correct count and sorting
}
```

**2. Negative Tests** - Error handling:
```cpp
TEST(UploadTest, FailOnNetworkError) {
    // Setup: Mock network failure
    // Execute: upload_file()
    // Verify: Proper error code and retry
}
```

**3. Edge Cases** - Boundary conditions:
```cpp
TEST(RateLimitTest, ExactlyTenUploads) {
    // Setup: Record 9 uploads
    // Execute: Check 10th
    // Verify: Allowed (not exceeded)
}
```

**4. Integration Tests** - Module interaction:
```cpp
TEST(MainFlowTest, EndToEndUpload) {
    // Setup: Complete environment
    // Execute: main() with test dump
    // Verify: Successful upload and cleanup
}
```

### Mocking Framework

Uses Google Mock for external dependencies:

```cpp
class MockCURL {
public:
    MOCK_METHOD(CURLcode, easy_perform, (CURL*));
    MOCK_METHOD(CURLcode, easy_setopt, (CURL*, CURLoption, ...));
};

TEST(UploadTest, RetriesOnTimeout) {
    MockCURL mock_curl;
    EXPECT_CALL(mock_curl, easy_perform(_))
        .Times(3)
        .WillRepeatedly(Return(CURLE_OPERATION_TIMEDOUT));
    
    // Test should trigger 3 retries
}
```

## Usage Examples

### Basic Minidump Upload

```bash
# Upload a minidump file
./crashupload /opt/minidumps/app.dmp 0
```

### Coredump Upload

```bash
# Upload a coredump file
./crashupload /var/lib/systemd/coredump/core.123 1
```

### With Environment Variables

```bash
# Override upload URL for testing
export UPLOAD_URL="https://test.crashserver.com/upload"
./crashupload /opt/minidumps/test.dmp 0
```

### Debugging

```bash
# Enable verbose logging
export RDK_LOG_LEVEL=DEBUG
./crashupload /opt/minidumps/debug.dmp 0

# Check log output
tail -f /var/log/core_log.txt
```

## Comparison: C vs Shell

### Performance Comparison

| Operation | C Implementation | Shell Script | Speedup |
|-----------|------------------|--------------|---------|
| Process startup | 8-10ms | 50-80ms | **6x** |
| MAC address retrieval | 2ms (cached: 0ms) | 15-20ms | **7.5x** |
| SHA1 calculation (10MB) | 150ms | 450ms | **3x** |
| File scanning (100 files) | 5ms | 50ms | **10x** |
| Network check | 10ms | 40ms | **4x** |
| **Overall** | **80-100ms** | **150-200ms** | **1.8x** |

### Code Quality Comparison

| Aspect | C Implementation | Shell Script |
|--------|------------------|--------------|
| **Type Safety** | ✅ Strong typing | ❌ Everything is string |
| **Error Handling** | ✅ Explicit return codes | ⚠️ Easy to ignore |
| **Memory Safety** | ✅ Bounds checking | ❌ No concept |
| **Testability** | ✅ Unit testable | ⚠️ Difficult |
| **Debugging** | ✅ GDB, valgrind | ⚠️ Limited tools |
| **Portability** | ✅ Compile once | ⚠️ Shell dependency |
| **Maintainability** | ✅ Modular design | ⚠️ Monolithic |

## Troubleshooting

### Common Issues

**1. Build Failures**

```bash
# Missing dependencies
./configure: error: libcurl development files not found

# Solution: Install dependencies
sudo apt-get install libcurl4-openssl-dev libssl-dev
```

**2. Runtime Errors**

```bash
# Permission denied on lock file
ERROR: Cannot acquire lock: /tmp/.minidump_upload.lock

# Solution: Fix permissions
sudo chmod 666 /tmp/.minidump_upload.lock
```

**3. Upload Failures**

```bash
# TLS certificate verification failed
ERROR: SSL certificate problem: certificate has expired

# Solution: Update CA certificates
sudo update-ca-certificates
```

**4. Rate Limit Issues**

```bash
# Too many uploads
WARN: Rate limit exceeded: 10 uploads in 10 minutes

# Solution: Wait or check for crash loops
# Check: /tmp/.upload_ratelimit
```

### Debug Techniques

**GDB Debugging**:
```bash
gdb --args ./crashupload /opt/minidumps/test.dmp 0
(gdb) break main
(gdb) run
(gdb) backtrace
```

**Valgrind Memory Check**:
```bash
valgrind --leak-check=full ./crashupload /opt/minidumps/test.dmp 0
```

**strace System Calls**:
```bash
strace -o /tmp/trace.txt ./crashupload /opt/minidumps/test.dmp 0
```

## Future Enhancements

### Planned Features

1. **Parallel Upload Support** - Upload multiple dumps simultaneously
2. **Incremental Coredumps** - Delta compression for similar dumps
3. **Local Caching** - Retry failed uploads after connectivity restore
4. **Symbolication** - Optional on-device stack trace symbolication
5. **Crash Clustering** - Group similar crashes locally before upload

### Performance Goals

- Target startup: **<50ms**
- Target memory: **<3MB**
- Target binary: **<30KB** (with static linking optimizations)

## References

- [[Home]] - Project overview
- [[Crashupload - Script Method]] - Shell script implementation
- [[Workflows & Actions]] - CI/CD and testing
- [IMPLEMENTATION_SUMMARY.md](https://github.com/rdkcentral/crashupload/blob/develop/c_sourcecode/IMPLEMENTATION_SUMMARY.md) - Implementation details
- [Source Code](https://github.com/rdkcentral/crashupload/tree/develop/c_sourcecode) - Browse the code

---

**Navigation**: [[Home]] | [[Crashupload - Script Method]] | [[Workflows & Actions]]
