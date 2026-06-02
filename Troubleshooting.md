# Troubleshooting

Practical checks aligned with current repo behavior.

## 1) Nothing uploads

Check for dumps:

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

Check logs:

```bash
journalctl -u coredump-upload.service -n 100 --no-pager
journalctl -u minidump-on-bootup-upload.service -n 100 --no-pager
tail -n 100 /opt/logs/core_log.txt 2>/dev/null
tail -n 100 /rdklogs/logs/core_log.txt 2>/dev/null
```

## 2) Lock contention

C path lock files:

- `/tmp/.uploadMinidumps`
- `/tmp/.uploadCoredumps`

Inspect and clear stale locks only if no uploader is active:

```bash
ls -l /tmp/.uploadMinidumps /tmp/.uploadCoredumps 2>/dev/null
ps -ef | grep -E 'crashupload|uploadDumps|runDumpUpload' | grep -v grep
rm -f /tmp/.uploadMinidumps /tmp/.uploadCoredumps
```

Use `wait_for_lock` to avoid immediate lock-exit behavior.

## 3) Build issues

```bash
./cov_build.sh
./cov_build.sh --clean
./cov_build.sh
```

## 4) Test issues

```bash
./run_ut.sh
./cov_build.sh --l2-test
./run_l2.sh
```

Expected reports:

- Unit: `/tmp/Gtest_Report`
- L2: `/tmp/l2_test_report`

## 5) Binary vs script routing confusion

Verify `DEVICE_TYPE` and dispatch in `uploadDumps.sh`:

- `mediaclient`: binary-first
- `broadband` and `extender`: legacy path

Check force-legacy marker:

```bash
ls -l /tmp/.legacy_crashuploader
```

## Navigation

- [Home](Home)
- [Configuration Guide](Configuration-Guide)
- [Crashupload - Compiled Code](Crashupload-Compiled-Code)
- [Crashupload - Script Method](Crashupload-Script-Method)
- [Workflows & Actions](Workflows-and-Actions)
