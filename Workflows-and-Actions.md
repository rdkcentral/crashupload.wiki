# Workflows & Actions

The crashupload project uses GitHub Actions for comprehensive CI/CD automation, ensuring code quality, test coverage, and license compliance. This page documents all automated workflows, their triggers, and purposes.

## Table of Contents

- [Overview](#overview)
- [CI/CD Pipeline Architecture](#cicd-pipeline-architecture)
- [Workflow Details](#workflow-details)
- [Testing Strategy](#testing-strategy)
- [Quality Gates](#quality-gates)
- [Deployment Process](#deployment-process)
- [Troubleshooting Workflows](#troubleshooting-workflows)

## Overview

### Automated Workflows

The project implements **5 primary workflows** that automatically execute on pull requests and commits:

| Workflow | Trigger | Purpose | Duration |
|----------|---------|---------|----------|
| **Native Full Build** | PR to develop/main (code changes) | Validate compilation | ~5 min |
| **L1 Unit Tests** | All PRs | Execute unit test suite | ~8 min |
| **L2 Functional Tests** | All PRs | Run functional/integration tests | ~12 min |
| **CLA Assistant** | PR opened, comments | Verify contributor agreement | <1 min |
| **Fossid Scan** | All PRs | License compliance scanning | ~10 min |

### Workflow Status Badges

Add these to your README to show workflow status:

```markdown
![Build Status](https://github.com/rdkcentral/crashupload/actions/workflows/native_full_build.yml/badge.svg)
![L1 Tests](https://github.com/rdkcentral/crashupload/actions/workflows/L1-Test.yml/badge.svg)
![L2 Tests](https://github.com/rdkcentral/crashupload/actions/workflows/L2-Test.yml/badge.svg)
```

## CI/CD Pipeline Architecture

### Pull Request Pipeline

```
┌──────────────────────────────────────────────────────────┐
│           Developer Creates Pull Request                  │
└─────────────────────┬────────────────────────────────────┘
                      │
                      ▼
┌──────────────────────────────────────────────────────────┐
│              GitHub Actions Triggered                     │
│         (5 workflows run in parallel)                     │
└──┬──────────┬──────────┬──────────┬──────────┬──────────┘
   │          │          │          │          │
   │          │          │          │          │
   ▼          ▼          ▼          ▼          ▼
┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐  ┌─────────┐
│Build│  │ L1  │  │ L2  │  │ CLA │  │ Fossid  │
│     │  │Test │  │Test │  │     │  │  Scan   │
└──┬──┘  └──┬──┘  └──┬──┘  └──┬──┘  └────┬────┘
   │        │        │        │          │
   │        │        │        │          │
   └────────┴────────┴────────┴──────────┘
                     │
                     ▼
          ┌──────────────────┐
          │  All Checks Pass? │
          └────────┬───────────┘
                   │
         ┌─────────┴─────────┐
         │                   │
       PASS                FAIL
         │                   │
         ▼                   ▼
   ┌──────────┐      ┌─────────────┐
   │  Ready   │      │  Fix Issues │
   │   for    │      │  & Re-push  │
   │  Merge   │      └─────────────┘
   └──────────┘
         │
         ▼
   ┌──────────────────────┐
   │  Maintainer Reviews  │
   └──────────┬───────────┘
              │
              ▼
   ┌──────────────────────┐
   │   Merge to develop   │
   └──────────────────────┘
```

### Container-Based Testing

All build and test workflows use a consistent container environment:

```
┌─────────────────────────────────────────────────────────┐
│         GitHub Runners (ubuntu-latest)                   │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│  ghcr.io/rdkcentral/docker-device-mgt-service-test/     │
│              native-platform:latest                      │
├─────────────────────────────────────────────────────────┤
│  Pre-installed Dependencies:                             │
│  • GCC/G++ toolchain                                     │
│  • Autotools (autoconf, automake, libtool)              │
│  • libcurl-dev, libssl-dev                              │
│  • GTest/GMock frameworks                                │
│  • RDK-specific libraries                                │
│  • Python (for test reporting)                           │
└─────────────────────────────────────────────────────────┘
```

## Workflow Details

### 1. Native Full Build

**File**: `.github/workflows/native_full_build.yml`  
**Purpose**: Validate that the code compiles successfully in a native Linux environment

#### Configuration

```yaml
name: Build Component in Native Environment

on:
  pull_request:
    branches: [ develop, main ]
    paths: 
      - '**/*.c'
      - '**/*.cpp'
      - '**/*.cc'
      - '**/*.cxx'
      - '**/*.h'
      - '**/*.hpp'
      - '**/Makefile.am'
      - '**/configure.ac'
      - '.github/workflows/build-on-pr.yml'

jobs:
  build-crashupload-on-pr:
    name: Build crashupload component
    runs-on: ubuntu-latest
    container:
      image: ghcr.io/rdkcentral/docker-device-mgt-service-test/native-platform:latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Build crashupload binary
        run: |
          chmod +x cov_build.sh
          ./cov_build.sh
```

#### Build Script (`cov_build.sh`)

**Purpose**: Execute autotools build process

```bash
#!/bin/bash
set -e

echo "=== Building Crashupload ==="

# Navigate to C source code
cd c_sourcecode

# Generate configure script
echo "Running autoreconf..."
autoreconf -i

# Configure with appropriate flags
echo "Configuring..."
./configure \
    --prefix=/usr \
    CFLAGS="-Wall -Wextra -Werror -O2"

# Build
echo "Building..."
make -j$(nproc)

echo "=== Build Complete ==="

# Optionally run static analysis
if [ "$COV_BUILD" = "1" ]; then
    echo "Running Coverity scan..."
    cov-build --dir cov-int make clean all
fi
```

#### Success Criteria

- ✅ Autotools configuration succeeds
- ✅ Code compiles without errors or warnings
- ✅ Binary `crashupload` is generated
- ✅ All modules link successfully

#### Failure Scenarios

| Error | Cause | Resolution |
|-------|-------|------------|
| **Syntax errors** | Invalid C code | Fix compilation errors |
| **Missing headers** | Include path issues | Update `Makefile.am` |
| **Linker errors** | Undefined references | Add missing libraries |
| **Warnings** | Code quality issues | Fix warnings (treated as errors) |

---

### 2. L1 Unit Tests

**File**: `.github/workflows/L1-Test.yml`  
**Purpose**: Execute comprehensive unit test suite with GTest framework

#### Configuration

```yaml
name: L1 Unit Tests

on:
  pull_request:
    branches: [ develop, main ]

env:
  AUTOMATICS_UNAME: ${{ secrets.AUTOMATICS_UNAME }}
  AUTOMATICS_PASSCODE: ${{ secrets.AUTOMATICS_PASSCODE }}

jobs:
  execute-L1-tests-on-pr:
    name: Execute L1 test suite
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v2
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Pull native-platform docker image
        run: |
          docker pull ghcr.io/rdkcentral/docker-device-mgt-service-test/native-platform:latest

      - name: Start native-platform container
        run: |
          docker run -d --name native-platform \
            -v ${{ github.workspace }}:/mnt/L1_CONTAINER_SHARED_VOLUME \
            ghcr.io/rdkcentral/docker-device-mgt-service-test/native-platform:latest

      - name: Build crashupload and run L1 unit tests
        run: |
          docker exec -i native-platform /bin/bash -c \
            "cd /mnt/L1_CONTAINER_SHARED_VOLUME/ && \
             chmod +x cov_build.sh run_ut.sh && \
             sh cov_build.sh && \
             sh run_ut.sh"

      - name: Copy L1 test results to runner
        run: |
          docker cp native-platform:/tmp/Gtest_Report /tmp/Gtest_Report
          echo "L1 test results:"
          ls -l /tmp/Gtest_Report

  upload-test-results:
    name: Upload L1 test results
    needs: execute-L1-tests-on-pr
    runs-on: ubuntu-latest
    container:
      image: ghcr.io/rdkcentral/docker-rdk-ci:latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Upload results
        if: github.repository_owner == 'rdkcentral'
        run: |
          gtest-json-result-push.py \
            /tmp/Gtest_Report \
            https://rdkeorchestrationservice.apps.cloud.comcast.net/rdke_orchestration_api/push_unit_test_results \
            `pwd`
```

#### Test Script (`run_ut.sh`)

**Purpose**: Execute unit test suite and generate reports

```bash
#!/bin/bash
set -e

echo "=== Running Unit Tests ==="

# Build main application first
cd c_sourcecode
if [ ! -f crashupload ]; then
    echo "Building main application..."
    ./configure
    make
fi

# Build unit tests
cd ../unittest
echo "Building unit tests..."
autoreconf -i
./configure
make

# Run tests with XML output
echo "Executing tests..."
make check

# Generate JSON report
echo "Generating test report..."
mkdir -p /tmp/Gtest_Report

# Convert XML to JSON for reporting
for xml_file in *.xml; do
    if [ -f "$xml_file" ]; then
        python3 /usr/local/bin/xml2json.py "$xml_file" > "/tmp/Gtest_Report/${xml_file%.xml}.json"
    fi
done

echo "=== Unit Tests Complete ==="
echo "Results saved to /tmp/Gtest_Report"
```

#### Test Coverage

| Module | Test File | Tests | Coverage |
|--------|-----------|-------|----------|
| **Network Utils** | `network_utils_gtest.cpp` | 10 | 100% |
| **File Utils** | `file_utils_gtest.cpp` | 13 | 100% |
| **System Utils** | `system_utils_gtest.cpp` | 11 | 100% |
| **Scanner** | `scanner_gtest.cpp` | 11 | 100% |
| **Archive** | `archive_gtest.cpp` | 11 | 100% |
| **Rate Limit** | `ratelimit_gtest.cpp` | 13 | 100% |
| **Total** | 6 test suites | **69** | **100%** |

#### Success Criteria

- ✅ All 69 test cases pass
- ✅ No memory leaks detected
- ✅ No failed assertions
- ✅ Test report generated successfully

#### Sample Test Output

```
[==========] Running 69 tests from 6 test suites.
[----------] Global test environment set-up.
[----------] 10 tests from NetworkUtilsTest
[ RUN      ] NetworkUtilsTest.GetMACAddress
[       OK ] NetworkUtilsTest.GetMACAddress (5 ms)
[ RUN      ] NetworkUtilsTest.GetMACAddressWithCache
[       OK ] NetworkUtilsTest.GetMACAddressWithCache (1 ms)
...
[----------] 10 tests from NetworkUtilsTest (45 ms total)

[----------] 13 tests from FileUtilsTest
[ RUN      ] FileUtilsTest.CalculateSHA1ValidFile
[       OK ] FileUtilsTest.CalculateSHA1ValidFile (8 ms)
...
[----------] 13 tests from FileUtilsTest (95 ms total)

...

[==========] 69 tests from 6 test suites ran. (1234 ms total)
[  PASSED  ] 69 tests.
```

---

### 3. L2 Functional Tests

**File**: `.github/workflows/L2-Test.yml`  
**Purpose**: Execute end-to-end functional and integration tests

#### Configuration

```yaml
name: L2 Functional Tests

on:
  pull_request:
    branches: [ develop, main ]

env:
  AUTOMATICS_UNAME: ${{ secrets.AUTOMATICS_UNAME }}
  AUTOMATICS_PASSCODE: ${{ secrets.AUTOMATICS_PASSCODE }}

jobs:
  execute-L2-tests-on-pr:
    name: Execute L2 functional test suite
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v2
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Pull native-platform docker image
        run: |
          docker pull ghcr.io/rdkcentral/docker-device-mgt-service-test/native-platform:latest

      - name: Start native-platform container
        run: |
          docker run -d --name native-platform \
            -v ${{ github.workspace }}:/mnt/L2_CONTAINER_SHARED_VOLUME \
            ghcr.io/rdkcentral/docker-device-mgt-service-test/native-platform:latest

      - name: Build crashupload and run L2 tests
        run: |
          docker exec -i native-platform /bin/bash -c \
            "cd /mnt/L2_CONTAINER_SHARED_VOLUME/ && \
             chmod +x cov_build.sh run_l2.sh && \
             sh cov_build.sh && \
             export LD_LIBRARY_PATH=\$LD_LIBRARY_PATH:/usr/lib/x86_64-linux-gnu:/lib/aarch64-linux-gnu:/usr/local/lib: && \
             sh run_l2.sh"

      - name: Copy L2 test results to runner
        run: |
          docker cp native-platform:/tmp/l2_test_report /tmp/L2_TEST_RESULTS
          echo "L2 test results:"
          ls -l /tmp/L2_TEST_RESULTS

  upload-test-results:
    name: Upload L2 test results
    needs: execute-L2-tests-on-pr
    runs-on: ubuntu-latest

    steps:
      - name: Upload results
        run: |
          gtest-json-result-push.py \
            /tmp/L2_TEST_RESULTS \
            https://rdkeorchestrationservice.apps.cloud.comcast.net/rdke_orchestration_api/push_unit_test_results \
            `pwd`
```

#### Test Script (`run_l2.sh`)

**Purpose**: Execute functional test scenarios

```bash
#!/bin/bash
set -e

echo "=== Running L2 Functional Tests ==="

# Setup test environment
export TEST_ENV="functional"
export CRASH_SERVER_MOCK="http://localhost:8080/upload"

# Build application
cd c_sourcecode
./configure --enable-testing
make

# Start mock crash server
echo "Starting mock upload server..."
python3 ../test/functional-tests/mock_server.py &
SERVER_PID=$!
sleep 2

# Run functional test scenarios
echo "Executing test scenarios..."
cd ../test/functional-tests

# Scenario 1: Basic minidump upload
python3 -m pytest tests/test_basic_upload.py -v

# Scenario 2: Rate limiting
python3 -m pytest tests/test_rate_limiting.py -v

# Scenario 3: Network failure & retry
python3 -m pytest tests/test_retry_logic.py -v

# Scenario 4: Large coredump upload
python3 -m pytest tests/test_large_upload.py -v

# Scenario 5: Archive creation
python3 -m pytest tests/test_archive.py -v

# Generate report
mkdir -p /tmp/l2_test_report
pytest --html=/tmp/l2_test_report/report.html --self-contained-html

# Cleanup
kill $SERVER_PID

echo "=== L2 Tests Complete ==="
```

#### Test Scenarios

| Scenario | Test Focus | Expected Result |
|----------|------------|-----------------|
| **Basic Upload** | Single minidump upload | HTTP 200, file deleted |
| **Rate Limiting** | 10 uploads in 10 min | 11th upload blocked |
| **Network Retry** | Server unavailable | 3 retries with backoff |
| **Large File** | 100MB coredump | Successful with longer timeout |
| **Archive Creation** | Dump + logs | Correct tar.gz structure |
| **Privacy Opt-out** | Telemetry disabled | Upload skipped |
| **Crash Loop** | Same process 5x | Detected, limited |
| **TLS Verification** | Invalid cert | Upload fails |

#### Success Criteria

- ✅ All test scenarios pass
- ✅ No unexpected exceptions
- ✅ Proper cleanup after tests
- ✅ Test report generated

---

### 4. CLA Assistant

**File**: `.github/workflows/cla.yml`  
**Purpose**: Verify contributors have signed the Contributor License Agreement

#### Configuration

```yaml
name: "CLA"

permissions:
  contents: read
  pull-requests: write
  actions: write
  statuses: write

on:
  issue_comment:
    types: [created]
  pull_request_target:
    types: [opened, closed, synchronize]

jobs:
  CLA-Lite:
    name: "Signature"
    uses: rdkcentral/cmf-actions/.github/workflows/cla.yml@v1
    secrets:
      PERSONAL_ACCESS_TOKEN: ${{ secrets.CLA_ASSISTANT }}
```

#### How It Works

```
┌────────────────────────┐
│  Contributor opens PR  │
└───────────┬────────────┘
            │
            ▼
┌────────────────────────┐
│  CLA check triggered   │
└───────────┬────────────┘
            │
    ┌───────┴────────┐
    │                │
  Signed?          Not Signed?
    │                │
    ▼                ▼
┌─────────┐    ┌──────────────┐
│ ✅ Pass │    │ ❌ Fail      │
│         │    │              │
│ PR can  │    │ Bot comments │
│ proceed │    │ with CLA     │
│         │    │ instructions │
└─────────┘    └──────┬───────┘
                      │
                      ▼
            ┌──────────────────┐
            │ Contributor      │
            │ comments:        │
            │ "I have read the │
            │ CLA Document and │
            │ I hereby sign"   │
            └─────────┬────────┘
                      │
                      ▼
            ┌──────────────────┐
            │ ✅ Signed        │
            │ PR can proceed   │
            └──────────────────┘
```

#### CLA Process

1. **PR opened**: Workflow checks if contributor has signed CLA
2. **Not signed**: Bot adds comment with CLA link and instructions
3. **Sign CLA**: Contributor posts specific comment to acknowledge
4. **Signed**: Check passes, PR can be reviewed and merged

---

### 5. Fossid License Scan

**File**: `.github/workflows/fossid_integration_stateless_diffscan_target_repo.yml`  
**Purpose**: Scan for license compliance and open-source vulnerabilities

#### Configuration

```yaml
name: Fossid Stateless Diff Scan

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: read

jobs:
  call-fossid-workflow:
    if: ${{ ! github.event.pull_request.head.repo.fork }}
    uses: rdkcentral/build_tools_workflows/.github/workflows/fossid_integration_stateless_diffscan.yml@1.0.0
    secrets:
        FOSSID_CONTAINER_USERNAME: ${{ secrets.FOSSID_CONTAINER_USERNAME }}
        FOSSID_CONTAINER_PASSWORD: ${{ secrets.FOSSID_CONTAINER_PASSWORD }}
        FOSSID_HOST_USERNAME: ${{ secrets.FOSSID_HOST_USERNAME }}
        FOSSID_HOST_TOKEN: ${{ secrets.FOSSID_HOST_TOKEN }}
```

#### What It Scans

- **License compliance**: Verify all code has Apache 2.0 license
- **Third-party dependencies**: Check libcurl, OpenSSL licenses
- **Copyright headers**: Ensure proper RDK Management copyright
- **Known vulnerabilities**: CVE database matching
- **Code snippets**: Detect copyrighted code fragments

#### Success Criteria

- ✅ All files have proper license headers
- ✅ No GPL/LGPL contamination
- ✅ No high-severity vulnerabilities
- ✅ Third-party licenses documented

---

## Testing Strategy

### Test Pyramid

```
                 ┌───────────┐
                 │    E2E    │  ← L2 Functional (few)
                 │  Tests    │
                 └───────────┘
              ┌─────────────────┐
              │   Integration   │  ← L2 (some)
              │     Tests       │
              └─────────────────┘
          ┌───────────────────────────┐
          │      Unit Tests           │  ← L1 (many - 69 tests)
          │       (GTest)             │
          └───────────────────────────┘
```

### Test Levels

| Level | Type | Count | Duration | Frequency |
|-------|------|-------|----------|-----------|
| **L1** | Unit tests | 69 | ~5 min | Every PR |
| **L2** | Functional tests | ~20 | ~10 min | Every PR |
| **L3** | System tests | Manual | Hours | Pre-release |
| **L4** | Acceptance tests | Manual | Days | Release validation |

### Test Coverage Goals

| Component | Target | Current | Status |
|-----------|--------|---------|--------|
| Core modules | 100% | 100% | ✅ |
| Utilities | 100% | 100% | ✅ |
| Error paths | 90% | 90% | ✅ |
| Integration | 80% | 75% | ⚠️ |
| End-to-end | 50% | 40% | ⚠️ |

## Quality Gates

### Pull Request Requirements

Before a PR can be merged, it must pass:

1. ✅ **Build**: Compiles successfully without errors
2. ✅ **L1 Tests**: All 69 unit tests pass
3. ✅ **L2 Tests**: Functional test scenarios pass
4. ✅ **CLA**: Contributor has signed agreement
5. ✅ **Fossid**: No license violations
6. ✅ **Code Review**: Approved by maintainer
7. ✅ **No Conflicts**: Up to date with base branch

### Branch Protection Rules

**develop branch**:
- Require status checks to pass
- Require branches to be up to date
- Require review from code owners
- No force pushes
- No deletions

**main branch**:
- All develop rules plus:
- Require 2 approvals
- Dismiss stale reviews
- Require signed commits

## Deployment Process

### Release Workflow

```
┌─────────────────────┐
│  develop branch     │  ← Active development
└──────────┬──────────┘
           │
           │ (Feature complete)
           │
           ▼
┌─────────────────────┐
│  Create release PR  │  ← develop → main
└──────────┬──────────┘
           │
           │ (All checks pass)
           │
           ▼
┌─────────────────────┐
│  Merge to main      │  ← Production release
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Tag version        │  ← e.g., v2.0.0
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Create GitHub      │  ← Release notes
│  Release            │     Binary artifacts
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Deploy to RDK      │  ← Build system integration
│  build infrastructure│
└─────────────────────┘
```

### Versioning

Following Semantic Versioning (SemVer):

- **MAJOR**: Breaking API changes
- **MINOR**: New features, backward compatible
- **PATCH**: Bug fixes, backward compatible

Example: `v2.0.0` → `v2.1.0` (new feature) → `v2.1.1` (bugfix)

## Troubleshooting Workflows

### Common Workflow Failures

#### Build Failure

**Symptoms**:
```
ERROR: make: *** [main.o] Error 1
```

**Solutions**:
1. Check compilation errors in workflow log
2. Fix code and push new commit
3. Ensure all headers are included
4. Verify Makefile.am is correct

#### L1 Test Failure

**Symptoms**:
```
[  FAILED  ] 1 test, listed below:
[  FAILED  ] ScannerTest.FindValidMinidumps
```

**Solutions**:
1. Review test output in workflow log
2. Run tests locally: `cd unittest && make check`
3. Fix failing test or implementation
4. Ensure mocks are properly configured

#### L2 Test Failure

**Symptoms**:
```
AssertionError: Expected HTTP 200, got 503
```

**Solutions**:
1. Check mock server logs
2. Verify test environment setup
3. Ensure network connectivity in tests
4. Review rate limiting logic

#### CLA Not Signed

**Symptoms**:
```
❌ CLA check failed
```

**Solutions**:
1. Click CLA link in PR comment
2. Read and agree to CLA terms
3. Post required comment: "I have read the CLA Document and I hereby sign"
4. Wait for bot to verify signature

#### Fossid License Issue

**Symptoms**:
```
❌ License compliance check failed
```

**Solutions**:
1. Review Fossid scan results
2. Add missing license headers
3. Document third-party licenses
4. Remove incompatible code

### Debugging Workflows

**View workflow logs**:
1. Go to PR "Checks" tab
2. Click failed workflow
3. Expand failing step
4. Review detailed logs

**Re-run workflows**:
1. Click "Re-run jobs" button
2. Select specific job or all
3. Wait for completion

**Local reproduction**:
```bash
# Build locally
docker run -v $(pwd):/workspace \
  ghcr.io/rdkcentral/docker-device-mgt-service-test/native-platform:latest \
  sh -c "cd /workspace && ./cov_build.sh"

# Run tests locally
docker run -v $(pwd):/workspace \
  ghcr.io/rdkcentral/docker-device-mgt-service-test/native-platform:latest \
  sh -c "cd /workspace && ./run_ut.sh"
```

## Best Practices

### For Contributors

1. **Run tests locally** before pushing
2. **Keep PRs small** (< 500 lines) for faster review
3. **Write tests** for new features
4. **Update documentation** when changing APIs
5. **Sign CLA** before first contribution
6. **Follow coding standards** (enforced by compiler flags)

### For Maintainers

1. **Review tests** not just code
2. **Check workflow results** before approving
3. **Ensure documentation** is updated
4. **Verify changelog** is maintained
5. **Tag releases** consistently
6. **Monitor workflow** execution times

## Metrics & Reporting

### Workflow Statistics

Track these metrics for continuous improvement:

| Metric | Target | Current |
|--------|--------|---------|
| **Build time** | < 6 min | ~5 min |
| **L1 test time** | < 10 min | ~8 min |
| **L2 test time** | < 15 min | ~12 min |
| **Total PR time** | < 20 min | ~15 min |
| **Success rate** | > 95% | ~97% |

### Test Result Dashboard

Results are uploaded to RDK orchestration service for centralized tracking:
- Test trend analysis
- Failure rate by module
- Coverage reports
- Historical comparisons

## References

- [[Home]] - Project overview
- [[Crashupload - Compiled Code]] - C implementation details
- [[Testing Guide]] - Detailed testing documentation
- [GitHub Actions Docs](https://docs.github.com/en/actions)
- [GTest Documentation](https://google.github.io/googletest/)

---

**Navigation**: [[Home]] | [[Crashupload - Compiled Code]] | [[Crashupload - Script Method]]
