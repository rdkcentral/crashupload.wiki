# Crashupload

Crashupload is the crash dump upload component for RDK devices.

## Scope

Crashupload is responsible for:

- Detecting dumps (`.dmp`, coredump variants)
- Preparing archives and metadata
- Uploading to configured endpoints
- Applying lock and rate-limit controls

## Implementation paths

- Script path: `uploadDumps.sh`, `runDumpUpload.sh`
- C path: `c_sourcecode/` (binary: `crashupload`)

## Runtime routing summary

Current behavior in `uploadDumps.sh`:

- `mediaclient`: binary-first, then fallback to legacy
- `broadband`: legacy script path
- `extender`: legacy script path
- unknown: legacy script path

## Navigation

- [Home](Home)
- [Crashupload - Compiled Code](Crashupload-Compiled-Code)
- [Crashupload - Script Method](Crashupload-Script-Method)
- [Configuration Guide](Configuration-Guide)
- [Troubleshooting](Troubleshooting)
- [Workflows & Actions](Workflows-and-Actions)
