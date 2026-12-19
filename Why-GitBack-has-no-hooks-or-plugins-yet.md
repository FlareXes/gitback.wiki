GitBack has no post-run hooks and no plugin interface today. It does not run user-supplied commands, and it does not load third-party code. Hooks are useful, for notifications or for triggering another job when a backup completes, and that is why the question is open. Whether GitBack will support them is not decided; this page records why the current architecture does not, and what to use in the meantime.

## Why it is not supported now

GitBack executes three external programs: `git`, `tar` and `zstd`. The set is fixed and GitBack builds every argument. A hook or plugin removes that guarantee in four ways.

- **Configuration becomes code.** `config.toml` is data, parsed strictly, and an unknown setting is an error. If a setting holds a command, anyone who can write that file can run arbitrary commands as the backup user, with that user’s environment.
- **GitBack cannot know what it runs.** `aws`, `curl`, a shell function and a script that deletes files look the same to it. There are no arguments it can validate, so nothing meaningful to allowlist.
- **The execution contract has to be defined.** Which environment the command sees, and whether it inherits `GITBACK_TOKEN`. How its output is logged without leaking a secret. Whether a failure changes the exit status. Which user and `PATH` apply under cron or systemd. Each answer is a security decision GitBack would own.
- **Plugins add trust in third-party code.** A plugin runs inside the process that holds the GitHub token, behind a versioned API that has to be kept compatible.

One constraint holds for any future design: GitBack will not monitor what it starts. It would launch a command and exit, with no waiting, no health check and no retry. Everything else about the design is open.

## What to use today

GitBack’s exit status is the trigger: 0 for a complete run, 1 for a failure, 2 for a partial result. A wrapper script around `gitback run` can act on it, and `gitback health --json` gives monitoring a structured view of the installation.

```bash
gitback run
status=$?

case "$status" in
    0) ;;
    1) notify-send "GitBack" "Backup failed" ;;
    2) notify-send "GitBack" "Backup completed with failures" ;;
esac

exit "$status"
```

The script runs with the permissions you give it and handles its own failures, and nothing about it needs to be known to GitBack. Replace `notify-send` with `mail`, a webhook call or another job.

## Where this is heading

The cases worth serving are narrow: something needs to be told when a backup completes, such as a notification or the start of another job. GitBack would not monitor, wait for or manage whatever that something does. The wrapper script covers this today but sits outside GitBack, so each user rebuilds it.

I'm looking at an architecture that makes these cases possible without a general plugin system or arbitrary command execution inside GitBack. No design is chosen, and it may not happen. Until a design keeps the properties above (fixed set of executed programs, configuration as data, no monitoring), GitBack stays as it is.
