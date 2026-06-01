# Crashupload Wiki

Crashupload handles crash dump discovery, packaging, and upload on RDK platforms.

## What is in this repo today

- Legacy shell path: `uploadDumps.sh` -> `runDumpUpload.sh`
- C implementation path: `c_sourcecode/` (binary `crashupload`)
- Unit tests: `unittest/`
- Functional tests: `test/functional-tests/`
- OpenSpec and migration docs: `openspec/`, `docs/migration/`

## Runtime behavior (important)

Current routing in `uploadDumps.sh` is device-type dependent:

- `mediaclient`: prefers `/usr/bin/crashupload`, can force legacy with `/tmp/.legacy_crashuploader`
- `broadband`: uses legacy `runDumpUpload.sh`
- `extender`: uses legacy `runDumpUpload.sh`
- unknown type: falls back to legacy path

## Quick commands

Build C binary:

```bash
./cov_build.sh
```

Run unit tests:

```bash
./run_ut.sh
```

Build for L2 and run functional tests:

```bash
./cov_build.sh --l2-test
./run_l2.sh
```

## Documentation map

- [[Crashupload]]: high-level project summary
- [[Crashupload - Compiled Code]]: C path build, flow, and caveats
- [[Crashupload - Script Method]]: legacy script behavior and arguments
- [[Configuration Guide]]: paths, flags, and config sources
- [[Troubleshooting]]: practical diagnostics
- [[Workflows & Actions]]: GitHub Actions CI details

## Current release line

As of `CHANGELOG.md`, latest listed version is `2.1.2`.

## External links

- Repo: https://github.com/rdkcentral/crashupload
- Changelog: https://github.com/rdkcentral/crashupload/blob/develop/CHANGELOG.md
- Contributing: https://github.com/rdkcentral/crashupload/blob/develop/CONTRIBUTING.md
