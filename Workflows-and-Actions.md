# Workflows & Actions

Crashupload uses GitHub Actions for build, test, CLA, and FossID checks.

## Active workflows

1. `.github/workflows/native_full_build.yml`
2. `.github/workflows/L1-Test.yml`
3. `.github/workflows/L2-Test.yml`
4. `.github/workflows/cla.yml`
5. `.github/workflows/fossid_integration_stateless_diffscan_target_repo.yml`

## Trigger summary

- `native_full_build.yml`
  - `pull_request` on `develop`/`main`
  - path filters for C/C++ and autotools files
- `L1-Test.yml`
  - `pull_request` on `develop`/`main`
- `L2-Test.yml`
  - `pull_request` on `develop`/`main`
- `cla.yml`
  - `pull_request_target` events and `issue_comment`
- `fossid_integration_stateless_diffscan_target_repo.yml`
  - `pull_request` events

## Execution model

### Native build

Container image:

- `ghcr.io/rdkcentral/docker-device-mgt-service-test/native-platform:latest`

Command:

```bash
chmod +x cov_build.sh
./cov_build.sh
```

### L1 workflow

Runs in `native-platform` container:

```bash
sh cov_build.sh
sh run_ut.sh
```

Uploads `/tmp/Gtest_Report` for `rdkcentral` owner.

### L2 workflow

Runs with `mockxconf` + `native-platform` containers:

```bash
sh cov_build.sh --l2-test
sh run_l2.sh
```

Uploads `/tmp/L2_TEST_RESULTS` for `rdkcentral` owner.

## Contributor pre-PR checklist

```bash
./cov_build.sh
./run_ut.sh
./cov_build.sh --l2-test
./run_l2.sh
```

## Working links

Use these wiki paths:

- [Workflows & Actions](Workflows-and-Actions)
- [Crashupload - Compiled Code](Crashupload-Compiled-Code)
- [Crashupload - Script Method](Crashupload-Script-Method)

## Navigation

- [Home](Home)
- [Crashupload - Compiled Code](Crashupload-Compiled-Code)
- [Crashupload - Script Method](Crashupload-Script-Method)
