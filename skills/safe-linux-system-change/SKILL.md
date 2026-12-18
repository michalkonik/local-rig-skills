---
name: safe-linux-system-change
description: Safe, reversible workflow for modifying a Linux workstation or server (packages, systemd units, GRUB boot flags, sysctl, GPU tuning): inspect current state, back up target files, dry-run when possible, apply, verify live, and provide an exact undo command.
---

# Safe Linux System Change

Use this procedure whenever modifying system configuration (`/etc/`, `/usr/local/`, `systemd`, `grub`, `sysctl`, or user service configs).

## Procedure

1. **Inspect current state first** — read the exact existing file/service and check `systemctl status` or `cat /proc/cmdline` before changing anything.
2. **Back up before editing** — create a dated backup beside the target file (e.g., `cp -a /etc/default/grub /etc/default/grub.bak-YYYYMMDD`). Never overwrite without a backup.
3. **Validate / dry-run** — run config validators (`nginx -t`, `visudo -cf`, `systemd-analyze verify`, `--dry-run`, `update-grub` check) before restarting services or rebooting.
4. **Apply cleanly** — make the minimal targeted edit; never echo or write credentials/passwords into files, scripts, or logs.
5. **Verify live** — confirm the service is `active (running)`, check `journalctl -u <unit> -n 30`, and confirm the setting took effect in `/sys` or `/proc`.
6. **Report the exact undo command** — always leave the operator with a single copy-pasteable rollback command (e.g., `sudo cp -a file.bak-YYYYMMDD file && sudo systemctl restart ...`).
