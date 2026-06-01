# Crashupload

Crashupload is the crash dump upload component for RDK devices.

## Scope

It is responsible for:

- Detecting crash dumps (`.dmp`, coredump variants)
- Preparing archives and metadata
- Uploading to configured crash endpoints
- Applying lock and rate-limit controls

## Two implementation paths

1. Shell path (`uploadDumps.sh`, `runDumpUpload.sh`)
2. C path (`c_sourcecode/` -> binary `crashupload`)

Current device routing is documented in [[Home]].

## Useful links

- [[Home]]
- [[Crashupload - Compiled Code]]
- [[Crashupload - Script Method]]
- [[Configuration Guide]]
- [[Troubleshooting]]
- [[Workflows & Actions]]