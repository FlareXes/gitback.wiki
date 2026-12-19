GitBack writes snapshots to a local directory and does not upload them anywhere. Uploading would add a second state machine and a write credential to a tool whose run is a single pass that ends in an exit status. Cloud providers already ship sync clients that do this job, and GitBack is built to work with them.

## Where an upload would fit

`gitback run` takes the lock, discovers, syncs, writes a snapshot and exits. The exit status (0, 1 or 2) is the whole result. An upload can go in only two places, and both break that.

- **Inside the run.** The lock is held for as long as the slowest transfer, so a large snapshot on a slow uplink blocks the next scheduled run. The exit status also has to express “backup written, upload failed”, which none of the three values does.
- **After the run, as a separate step.** GitBack has exited and cannot manage anything in flight, so it would have to persist per-snapshot state (pending, uploaded, failed) across crashes. Everything else then depends on that state: `keep_last` must not delete a snapshot that has not reached the remote, `health` has to report on a remote it cannot observe reliably, and retries and remote checksum verification need their own logic.

The second option is a transfer manager inside a backup tool, and existing transfer tools do that job better than a feature added on the side.

## Native cloud support means a second, stronger credential

Today GitBack holds one credential, a read-only GitHub token, and writes only to the local disk. Native upload adds a credential that can write and delete remotely: S3 keys, a service account, an OAuth refresh token. A leaked GitHub read token exposes what GitHub already exposes to you; a leaked storage credential lets someone overwrite or delete the backups that were meant to survive an incident. It would also bring in a cloud SDK, among the largest dependencies a Go program can take, where the architecture test currently confines each third-party library to one package so the dependency list stays short enough to audit.

The provider list is open-ended, and the providers do not behave alike:

| Target | Auth | What differs |
| --- | --- | --- |
| S3 and S3-compatible stores | access keys, roles | multipart limits, consistency and checksum behavior vary between compatible vendors |
| OneDrive, Google Drive, Dropbox | OAuth with expiring refresh tokens | quotas, rate limits, interactive consent that a cron job cannot perform |
| WebDAV, SFTP | passwords, keys | server-specific behavior |

A single maintainer cannot test this matrix. An untested backend is an untested path in the tool people trust with their only copy, and supporting only a few makes GitBack's answer depend on what its author happens to use.

## Use your provider's sync client

Snapshots are ordinary files in one directory. Any sync client can watch it: the desktop clients for Nextcloud, Dropbox, OneDrive or Google Drive, Syncthing, or `rclone`. The client runs on its own schedule, survives a machine that was off when the backup finished, and keeps the storage credential in its own configuration instead of GitBack's.

A snapshot is written under its final name, tested with `zstd -t`, and only then gets its `.sha256` file. A client may therefore pick up an archive while it is still being written. Clients re-upload a file that changes, so the end state is correct, and the `.sha256` file marks the point after which the snapshot is complete.

To upload only after a successful run, a short wrapper does it:

```bash
gitback run
status=$?

if [ "$status" -le 2 ]; then
    rclone copy "$SNAPSHOT_DIR" remote:gitback
fi

exit "$status"
```

If the provider is not one you fully trust, encrypt before the data leaves the machine; the reasoning is in [Why GitBack does not encrypt your backups](https://github.com/FlareXes/gitback/wiki/Why-GitBack-does-not-encrypt-your-backups). Running a command after a backup is covered separately in [Why GitBack has no hooks or plugins yet](https://github.com/FlareXes/gitback/wiki/Why-GitBack-has-no-hooks-or-plugins-yet).

## The cost of this decision

A fresh install keeps the mirrors and the snapshots on one machine, so a disk failure or a stolen laptop takes both. Until you add a sync client or a script, there is no offsite copy, and GitBack will not warn you. That is the main thing this decision gives up.
