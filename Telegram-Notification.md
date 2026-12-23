A Telegram message after every GitBack run: a status title on top, then the plain `gitback health` report. It is a small script that runs **after** GitBack. GitBack never calls, tracks or waits for it, and if Telegram is down the backup is not affected.

Needs a working [gitback unattended setup](https://github.com/FlareXes/gitback/wiki/Unattended-Setup) (user `gitback`, `/usr/local/bin/gitback`, a systemd timer or cron job) and `curl`. Nothing else.

## What you get

```text
⚠️ GitBack backup succeeded, health is WARNING
🖥 myserver
Backup exit 0 · Health WARNING

+- Freshness              stale
|  Last sync      2h 4m ago   limit 24h   ok
|  Last snapshot  1d 1h ago   limit 24h   stale
+- Mirrors                attention
|  Repositories   75 healthy · 1 failed
\- WARNING · 2 issues · exit 2
```

The report is sent as is, inside a monospace block. Under systemd and cron there is no UTF-8 locale, so GitBack draws the lines with `+-`, `\-` and `|` instead of the box characters you see in a terminal. The exact rows depend on your setup.

| Title | When |
| --- | --- |
| ✅ GitBack backup succeeded | backup exit 0, health OK |
| ⚠️ GitBack backup succeeded, health is WARNING (or CRITICAL) | backup exit 0, but `gitback health` found something, for example a stale snapshot |
| ⚠️ GitBack backup succeeded, health report failed | backup exit 0, but `gitback health` could not run |
| ⚠️ GitBack backup finished with problems | backup exit 2: some mirrors failed or the snapshot is partial |
| ❌ GitBack backup FAILED (exit 1) | backup exit 1: GitBack could not do its job |

The second line of every message repeats the two exit states: `Backup exit N · Health OK|WARNING|CRITICAL|unavailable`.

Files this page creates:

| File | Purpose |
| --- | --- |
| `/usr/local/bin/gitback-notify` | Sends the message |
| `/etc/gitback/notify.env` | Bot token and chat ID |
| `/etc/systemd/system/gitback-notify.service` and `gitback.service.d/hooks.conf` | systemd only: run the script after every GitBack run |

## 1. Create the bot

Make the bot for this one job: the token will be readable by the `gitback` user.

1. In Telegram open [@BotFather](https://t.me/BotFather), send `/newbot`, pick a name and a username ending in `bot`, and keep the token it prints.
2. Open your new bot and press **Start**. A bot cannot write to you until you have written to it first. Send it any message too.
3. Find your chat ID (bash; in zsh use `read -rs 'TOKEN?Bot token: '`). The token is typed silently and passed to curl on stdin, so it stays out of your shell history and `ps`:

```bash
read -rsp 'Bot token: ' TOKEN; echo
printf 'url = "https://api.telegram.org/bot%s/getUpdates"\n' "$TOKEN" \
  | curl -sS -K - | grep -Eo '"chat":\{"id":-?[0-9]+'
unset TOKEN
```

The number after `"id":` is your chat ID, for example `123456789`. No output means step 2 was skipped: press Start, send the bot a message, and run the command again. For a group, add the bot to the group and send a message there; a group ID is negative.

## 2. Install the script

Create the secrets file with placeholders, lock it down, then fill it in with `sudoedit` so the token never lands in your shell history. The file is readable by root and the `gitback` user only. Anything running as `gitback` can read the token, which is why the bot is single-purpose.

```bash
sudo install -d -m 0750 -o root -g gitback /etc/gitback
sudo tee /etc/gitback/notify.env >/dev/null <<'EOF'
# From @BotFather (section 1).
TELEGRAM_BOT_TOKEN=PASTE_TOKEN_HERE
# Your chat ID from section 1. A group's ID is negative.
TELEGRAM_CHAT_ID=PASTE_CHAT_ID_HERE
EOF
sudo chown root:gitback /etc/gitback/notify.env
sudo chmod 0640 /etc/gitback/notify.env
sudoedit /etc/gitback/notify.env
```

Install the script. It is root-owned, so the `gitback` user can run it but not change it:

```bash
sudo tee /usr/local/bin/gitback-notify >/dev/null <<'EOF'
#!/usr/bin/env bash
# gitback-notify [EXIT_CODE]
#
# Sends the result of a GitBack run to Telegram: a status title on top, then
# the plain `gitback health` report. GitBack knows nothing about this script.
#
# EXIT_CODE is the exit status of `gitback run`: 0 = ok, 2 = partial, other = failed.
# Without it, the code is read from systemd (the gitback.service run that just ended).
set -uo pipefail
PATH=/usr/local/bin:/usr/bin:/bin

CONF=/etc/gitback/notify.env
GITBACK=${GITBACK:-/usr/local/bin/gitback}

# shellcheck source=/dev/null
if [ -r "$CONF" ]; then set -a; . "$CONF"; set +a; fi
: "${TELEGRAM_BOT_TOKEN:?not set in $CONF}" "${TELEGRAM_CHAT_ID:?not set in $CONF}"

code=${1:-$(systemctl show -p ExecMainStatus --value gitback.service 2>/dev/null)}
code=${code:-1}

# `health` exits 0 when healthy, 2 for a warning or critical report (it still
# prints the report), and anything else when it could not run. Its output goes
# to a pipe, so it has no colours.
report=$("$GITBACK" health 2>&1); hc=$?

case $hc in
  0) health=OK ;;
  2) # The last line of the report is its verdict: OK, WARNING or CRITICAL.
     case $(tail -n 1 <<<"$report") in
       *CRITICAL*) health=CRITICAL ;;
       *)          health=WARNING ;;
     esac ;;
  *) health=unavailable ;;
esac

msg="
Exit.......................$code
Health..................$health
System.................$(uname -n)
<pre>$report</pre>"

# The bot token goes in through a config on stdin, so it never shows in `ps`.
printf 'url = "https://api.telegram.org/bot%s/sendMessage"\n' "$TELEGRAM_BOT_TOKEN" |
  curl -sS --fail --retry 3 --max-time 30 -K - -o /dev/null \
    --data-urlencode "chat_id=$TELEGRAM_CHAT_ID" \
    --data-urlencode "parse_mode=HTML" \
    --data-urlencode "disable_web_page_preview=true" \
    --data-urlencode "text=$msg"
EOF
sudo chmod 0755 /usr/local/bin/gitback-notify
```

Test it by hand. This sends two real messages: one with the real health report, and one with a fake failure title for exit code 1. The command starts in `/` with an empty environment, the same way `gb` does:

```bash
(cd / && sudo -u gitback env -i HOME=/var/lib/gitback /usr/local/bin/gitback-notify 0)
(cd / && sudo -u gitback env -i HOME=/var/lib/gitback /usr/local/bin/gitback-notify 1)
```

Without the number, the script asks systemd how the last `gitback.service` run ended. That is how the systemd route below passes the result on, and why cron passes `$?` instead.

## 3. Run it after every backup

Pick the route that matches how GitBack is scheduled.

### systemd

Needs systemd 249 or newer for `OnSuccess=`. Check with `systemctl --version | head -1`; on older systems (Ubuntu 20.04, Debian 11, RHEL 8) use cron. The notifier gets its own unit, and a drop-in file attaches it to `gitback.service`, so the main unit stays untouched. Deleting the drop-in removes the feature:

```bash
sudo tee /etc/systemd/system/gitback-notify.service >/dev/null <<'EOF'
[Unit]
Description=GitBack Telegram notification
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
User=gitback
Group=gitback
UMask=0077
ExecStart=/usr/local/bin/gitback-notify
TimeoutStartSec=2min

# Same sandbox as gitback.service, plus network access (it has to reach Telegram).
NoNewPrivileges=yes
CapabilityBoundingSet=
ProtectSystem=strict
# `gitback health` writes its own log file under here.
ReadWritePaths=/var/lib/gitback
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectKernelLogs=yes
ProtectControlGroups=yes
RestrictSUIDSGID=yes
LockPersonality=yes
# AF_INET/AF_INET6 = internet. AF_UNIX = talking to systemd and the DNS resolver.
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
EOF

sudo install -d /etc/systemd/system/gitback.service.d
sudo tee /etc/systemd/system/gitback.service.d/hooks.conf >/dev/null <<'EOF'
[Unit]
# Start the notifier when gitback.service ends, whether it worked or not.
# It is a separate unit that runs after GitBack: its result never changes
# GitBack's, and GitBack never waits for it.
OnSuccess=gitback-notify.service
OnFailure=gitback-notify.service
EOF

sudo systemctl daemon-reload
systemd-analyze verify /etc/systemd/system/gitback*.service
systemctl show gitback.service -p OnSuccess -p OnFailure
```

`verify` should print nothing, and `show` should list the notify unit on both lines. To try it at once, run `sudo systemctl start --no-block gitback.service` and follow the notifier with `journalctl -fu gitback-notify`.

### cron

Edit the `gitback` user's crontab (`sudo crontab -u gitback -e`) and replace the GitBack line from the Linux setup page with this one. After `gitback run` ends, its exit code is saved in `c` and passed to the notifier. Output goes to `/dev/null` because Telegram replaces the cron mail:

```cron
# 02:30 daily: back up, then send the Telegram message.
30 2 * * * /usr/local/bin/gitback run >/dev/null; c=$?; /usr/local/bin/gitback-notify $c >/dev/null
```

## 4. Check, fix, undo

After a real run the message should arrive within a minute. With systemd the notifier reports under its own name, and a failure of it never shows on `gitback.service`:

```bash
systemctl status gitback.service gitback-notify.service
systemctl --failed
journalctl -u gitback-notify --since today
```

GitBack does not track the notifier, so nobody tells you when it breaks. Glance at `systemctl --failed` now and then, or when the messages stop arriving.

| Symptom | Fix |
| --- | --- |
| `curl: (22) ... error: 401` | Wrong bot token in `/etc/gitback/notify.env` |
| `error: 400` or `chat not found` | Wrong chat ID, or you never pressed Start in the bot. A group ID is negative |
| `error: 403` | You blocked the bot or left the group; press Start again |
| `not set in /etc/gitback/notify.env` | Empty value, or `gitback` cannot read the file: `sudo -u gitback test -r /etc/gitback/notify.env && echo ok` |
| Title says `health report failed`, report shows an error | `gitback health` fails for the `gitback` user. Run `gb health` and read the error |
| Title says FAILED right after a manual test | You ran it with `1` on purpose, or with no number after an earlier failed run |
| Nothing is sent after a run, no errors | `systemctl show gitback.service -p OnSuccess` is empty: the drop-in path is wrong, you skipped `daemon-reload`, or systemd is older than 249 (use cron) |

Remove the notifier. Systemd route first, then the files:

```bash
sudo rm -r /etc/systemd/system/gitback.service.d /etc/systemd/system/gitback-notify.service
sudo systemctl daemon-reload
sudo rm /usr/local/bin/gitback-notify /etc/gitback/notify.env
```

If you use cron, remove `gitback-notify` from the crontab line as well. Then revoke the bot token with `/revoke` in @BotFather. If `/etc/gitback` holds nothing else, `sudo rmdir /etc/gitback` tidies up.
