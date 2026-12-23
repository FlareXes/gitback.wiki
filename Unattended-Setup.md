Run GitBack every night as its own locked-down Linux user. Copy and paste the steps in order. Step 6 is optional.

How it fits: a systemd timer (or cron) starts GitBack as `gitback`, an account with no password, no login shell and no sudo rights. Root owns the program. The `gitback` account can write only inside `/var/lib/gitback`.

## 1. Install the requirements

```bash
# Debian / Ubuntu
sudo apt install -y git zstd curl jq

# Fedora
sudo dnf install -y git zstd curl jq

# Arch
sudo pacman -S --needed git zstd curl jq
```

## 2. Create a read-only GitHub token

In the browser: GitHub, Settings, Developer settings, Personal access tokens, Fine-grained tokens, Generate new token.

- Repository access: All repositories.
- Permissions: Contents read-only, Metadata read-only.
- Expiration: one year at most. Add a calendar reminder.
- Do not use a classic token with the `repo` scope. It can write to every repository you can reach.

Keep the token on screen until step 5.

## 3. Install the binary, owned by root

Root owns the file, so the backup user cannot modify the program it runs.

```bash
ARCH=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')
curl -fL -o /tmp/gitback "https://github.com/FlareXes/gitback/releases/latest/download/gitback-linux-$ARCH"
sudo install -m 0755 -o root -g root /tmp/gitback /usr/local/bin/gitback
rm /tmp/gitback
/usr/local/bin/gitback version
```

Compare the download with the checksums file on the [releases page](https://github.com/FlareXes/gitback/releases) if you want to verify it.

## 4. Create a dedicated user

No password, no login shell, private home directory. The token and every mirror then belong to this user alone.

```bash
sudo useradd --system --user-group \
  --home-dir /var/lib/gitback --create-home \
  --shell /usr/sbin/nologin gitback
sudo chmod 700 /var/lib/gitback
```

Confirm it:

```bash
id gitback
sudo passwd -S gitback
```

The first command should list only the `gitback` group, with no `sudo` or `wheel`. The second should show `L` after the name, which means the password is locked.

## 5. Add the `gb` helper, then initialise

`gb` runs GitBack as the `gitback` user. Use it for every manual GitBack command. Running plain `gitback` as yourself would create a second GitBack setup in your own home.

```bash
gb() {
  # cd /   : git fails when it starts in a folder the gitback user cannot read, such as your home
  # env -i : starts GitBack with an empty environment, so nothing from your shell
  #          (GITBACK_TOKEN, GITBACK_HOME, XDG_*, ...) can point it at other files or another token
  # HOME    : the gitback user's folder; GitBack keeps all its files under it
  # PATH    : where GitBack finds git, tar and zstd
  # TERM    : passed on only so colours and the progress line work in your terminal
  (cd / && sudo -u gitback env -i HOME=/var/lib/gitback PATH=/usr/local/bin:/usr/bin:/bin TERM="$TERM" /usr/local/bin/gitback "$@")
}
```

**⚠️ zsh says `defining function based on alias gb`?** A plugin (the oh-my-zsh `git` plugin) already makes `gb` an alias for `git branch`, and an alias beats a function. Remove the alias in the same terminal, then paste the function again:

```bash
unalias gb
```

If you would rather keep your alias, name the function something else, for example `gitbk`, and use that name for the rest of this guide.

The function lasts until you close the terminal. To keep it, run `declare -f gb >> ~/.bashrc` (bash) or `{ echo 'unalias gb 2>/dev/null'; declare -f gb; } >> ~/.zshrc` (zsh).

Now initialise. Paste the token when asked. Nothing is echoed.

```bash
gb init
gb doctor
```

Check that the token is readable by `gitback` only:

```bash
sudo stat -c '%U:%G %a %n' /var/lib/gitback /var/lib/gitback/.local/share/gitback/state/github.token
```

Expected: `gitback:gitback 700` for the directory and `gitback:gitback 600` for the token file.

## 6. Configure (optional but recommended)

Edit the config with `sudoedit`. It opens the file in your own editor and saves it back as `gitback`, so the editor itself never runs with the service account’s rights. If it complains about a missing editor, run `export EDITOR=nano` first.

```bash
sudoedit -u gitback /var/lib/gitback/.config/gitback/config.toml
```

Set `keep_last = 7`. By default GitBack keeps every snapshot forever. The same change as a one-liner, without an editor:

```bash
sudo -u gitback sed -i 's/^keep_last = .*/keep_last = 7/' /var/lib/gitback/.config/gitback/config.toml
```

If `/var/lib` is short on space, put the data on a bigger disk before the first run. Replace `/srv/gitback` with your own mount point:

```bash
sudo install -d -o gitback -g gitback -m 700 /srv/gitback
sudo -u gitback sed -i 's|^mirror_root = .*|mirror_root = "/srv/gitback/mirrors"|; s|^output_directory = .*|output_directory = "/srv/gitback/snapshots"|' /var/lib/gitback/.config/gitback/config.toml
```

Do this before the first run. Changing these paths later does not move existing data. If you do it, also add `/srv/gitback` to `ReadWritePaths=` in step 7.

## 7. Create the schedule

systemd is the better choice: if the machine is off at 02:30, the timer runs the backup at the next boot. Cron skips that night. If you use cron, skip to step 8 and install the cron line in step 9.

Every `#` line in these files is a comment. Nothing to type there.

```bash
sudo tee /etc/systemd/system/gitback.service >/dev/null <<'EOF'
[Unit]
Description=GitBack backup
# Start only after the network is up.
Wants=network-online.target
After=network-online.target

[Service]
# A job that runs once and exits, not a long-running daemon.
Type=oneshot
# Run as the dedicated user, never as root.
User=gitback
Group=gitback
# Files GitBack creates are readable by gitback only (mode 600 and 700).
UMask=0077
# Lowest priority for CPU and disk, so the backup never slows down your work.
Nice=10
IOSchedulingClass=idle
# Kill a stuck run after 6 hours. A hung run holds GitBack's lock and would block
# every later run. Raise this if your first clone needs longer.
TimeoutStartSec=6h
ExecStart=/usr/local/bin/gitback run

# Sandbox: what the process is not allowed to do.
# It can never gain new privileges, so setuid tricks do not work.
NoNewPrivileges=yes
# It holds no Linux capabilities at all. A backup needs none.
CapabilityBoundingSet=
# The whole filesystem is read-only for this service...
ProtectSystem=strict
# ...except its own folder. Add your data folder here if you moved it in step 6.
ReadWritePaths=/var/lib/gitback
# /home, /root and /run/user are invisible to it.
ProtectHome=yes
# It gets a private /tmp that no other program can see.
PrivateTmp=yes
# It sees only a minimal /dev (null, zero, random), not your hardware.
PrivateDevices=yes
# It cannot change kernel settings, load kernel modules or read the kernel log.
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
# It cannot modify control groups (resource limits).
ProtectControlGroups=yes
# It cannot create setuid or setgid files.
RestrictSUIDSGID=yes
# It cannot switch to a legacy execution mode, an old exploit trick.
LockPersonality=yes
EOF
```

```bash
sudo tee /etc/systemd/system/gitback.timer >/dev/null <<'EOF'
[Unit]
Description=Run GitBack every night

[Timer]
# Every day at 02:30 (24-hour clock: 14:30 is 2:30 pm), in the machine's local time zone.
OnCalendar=*-*-* 02:30:00
# If the machine was off at 02:30, run once at the next boot.
Persistent=true

[Install]
# Lets `systemctl enable` start this timer at boot.
WantedBy=timers.target
EOF
```

Check the files. `verify` should print nothing. `security` prints an exposure score for the sandbox; lines marked OK or MEDIUM are fine for a backup job.

```bash
sudo systemctl daemon-reload
systemd-analyze verify /etc/systemd/system/gitback.service /etc/systemd/system/gitback.timer
systemd-analyze security gitback.service
```

GitBack exits with `2` when a run finished but something failed. systemd then marks the unit as failed, which is what you want. To ignore exit 2, add `SuccessExitStatus=2` under `[Service]`.

## 8. Run it once now

The first run clones everything, so it takes as long as your account is big. `Ctrl+C` is safe: finished mirrors are kept.

systemd:

```bash
sudo systemctl start --no-block gitback.service
sudo journalctl -u gitback.service -f
```

`Ctrl+C` stops the log view, not the backup. When it ends, `systemctl status gitback.service` should say `inactive (dead)` and `status=0/SUCCESS`.

cron (use `tmux` or `screen` so a dropped connection does not stop it):

```bash
gb run
```

Do not start a second run while one is in progress. GitBack holds a lock and the second run exits with an error.

## 9. Turn the schedule on

systemd:

```bash
sudo systemctl enable --now gitback.timer
systemctl list-timers gitback.timer
```

cron:

```bash
sudo crontab -u gitback - <<'EOF'
# minute hour day-of-month month day-of-week  command
# 02:30 every day. Normal output is thrown away. If gitback exits with an error,
# the echo prints one line, and cron mails it if the machine can send mail.
30 2 * * * /usr/local/bin/gitback run >/dev/null || echo "gitback failed, exit code $?"
EOF
sudo crontab -u gitback -l
```

Cron starts jobs with a bare `PATH`. Test with the same environment. If it says a program is missing, add a `PATH=` line at the top of the crontab.

```bash
cd /
sudo -u gitback env -i HOME=/var/lib/gitback PATH=/usr/bin:/bin /usr/local/bin/gitback doctor
```

## 10. Check that it worked

```bash
gb health
sudo ls -lh /var/lib/gitback/.local/share/gitback/snapshots/
sudo ls /var/lib/gitback/.local/state/gitback/
```

You should see a `.tar.zst` snapshot with a `.sha256` file beside it. Exit codes for `run` and `health`: `0` all good, `1` it could not do its job, `2` it finished but something failed or needs attention.

How you notice a failure: `systemctl --failed` lists a bad systemd run, cron mails you, and `gb health` warns when the last sync is older than expected. After the first scheduled night, read the log. It lists every warning and error with a cause and a fix:

```bash
sudo sh -c 'cat /var/lib/gitback/.local/state/gitback/gitback-*.log' | jq 'select(.level=="WARN" or .level=="ERROR" or .level=="CRITICAL")'
```

To restore without GitBack, see [Restoring without GitBack](https://github.com/FlareXes/gitback#restoring-without-gitback) in the README.

## 11. Good to know

- Weekly instead of daily: use `OnCalendar=Sun *-*-* 02:30:00` (systemd) or `30 2 * * 0` (cron), and raise the age warnings so `health` does not complain:

```bash
sudo -u gitback sed -i 's/^max_sync_age_hours = .*/max_sync_age_hours = 192/; s/^max_snapshot_age_hours = .*/max_snapshot_age_hours = 192/' /var/lib/gitback/.config/gitback/config.toml
```

- New or expired token: `gb init --force`. It also rewrites `config.toml` with defaults, so repeat step 6 afterwards.
- Mirrors and snapshots are not encrypted. They contain your private code in plain form. Keep `/var/lib/gitback` (or `/srv/gitback`) on an encrypted disk, and encrypt before copying snapshots offsite.
- GitBack does not upload anything. For an offsite copy, sync the snapshots directory with a tool such as `rclone`.
- Logs contain repository names and usernames. Remove them before sharing a log with anyone.
- Once a quarter, restore something to a scratch folder and open it. A backup you have never restored is only a hope.

## 12. Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `status=226/NAMESPACE` | A path in `ReadWritePaths=` does not exist | Create it (step 6) or correct the path |
| `status=203/EXEC` | The binary is missing or not executable | `sudo chmod 755 /usr/local/bin/gitback` |
| “Permission denied” in the log | Files under `/var/lib/gitback` belong to the wrong user | `sudo chown -R gitback:gitback /var/lib/gitback` |
| “another gitback process is already running” | The previous run is still going | Wait, or check `systemctl status gitback.service` |
| Works with `gb`, fails under systemd | A sandbox line is too strict for your setup | Comment sandbox lines out one at a time, run `sudo systemctl daemon-reload`, and read `journalctl -u gitback.service` |
| Authentication error | The token expired | `gb init --force`, then repeat step 6 |

To undo everything:

```bash
sudo systemctl disable --now gitback.timer   # skip if you use cron
sudo rm -f /etc/systemd/system/gitback.service /etc/systemd/system/gitback.timer
sudo systemctl daemon-reload
sudo crontab -u gitback -r                   # skip if you use systemd
sudo userdel gitback                         # your backups stay in /var/lib/gitback until you delete that folder
```
