# Day 06 - Linux `systemd` Service Creation & `journalctl` Logs

## Concepts Practiced
- Wrote a custom `systemd` unit file (`/etc/systemd/system/my-heartbeat.service`) with `[Unit]`, `[Service]`, and `[Install]` sections
- Configured automatic crash recovery using `Restart=always` and `RestartSec=3`
- Managed lifecycle using `systemctl daemon-reload`, `start`, `enable`, `stop`, `disable`, and `status`
- Inspected structured service logs and exit codes using `journalctl -u` and `--since`

## Troubleshooting Takeaways
- Killing a `systemd`-managed process with `kill -9` triggers automatic recovery under a new PID when `Restart=always` is set.
- `status=203/EXEC` in `journalctl` indicates `ExecStart` points to a missing file or a script lacking execute (`+x`) permissions.
