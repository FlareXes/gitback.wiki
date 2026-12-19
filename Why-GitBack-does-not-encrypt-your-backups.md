# Why GitBack doesn’t encrypt your backups

GitBack does not encrypt its mirrors or its snapshots. This is a deliberate decision, and this page explains the reasons.

## What GitBack is for

GitBack has one purpose: if your GitHub account is deleted, or you lose access to your repositories, you still have a complete copy of them on your own system. That is a rare event, and many users will go years without it happening to them. GitBack is a local mirror and backup utility, and it is designed around that single case.

## Encrypting snapshots alone does not protect the data

GitBack keeps two forms of your data on disk. The mirrors are bare git repositories, updated in place on every sync. The snapshots are `tar.zst` archives made from those mirrors. If only the snapshots were encrypted, the mirrors would still hold the same data in plain form, and the exposure would be unchanged.

## Encrypting the mirrors is a redesign, not a feature

The mirrors are live data. Every sync runs `git` against them directly, to fetch updates and to check integrity with `git fsck`. Encrypting them means encrypting a live file system. GitBack would either have to decrypt, update and re-encrypt each mirror on every run, or take on the job of an encrypted file system itself. Both add key management, new ways to fail, and a large amount of new code to a tool whose job is not to lose your data. That is a new design rather than an addition to this one, and it is not what GitBack is meant to be.

## Encryption on the backup machine protects less than it seems

Encryption at rest defends against an attacker who has the storage but not the running system: a stolen laptop, a discarded disk, a machine that is powered off. It does nothing against someone who can act as you on the running machine, and the machine that runs GitBack also holds everything needed to fetch the data again. GitBack authenticates to GitHub with a token, kept in the state directory or in the environment. With that token, `gitback discover` followed by `gitback sync` lists and clones every repository your configuration selects, and a plain `git clone` using the same token does the same without GitBack at all. Encrypting the live mirrors on that machine would hide data from an attacker who can already download it from GitHub with a credential sitting next to it.

There is one honest exception. A mirror can hold history that GitHub no longer has: branches deleted upstream (GitBack does not prune by default), force-pushed history, or repositories you have since deleted. So a backup can contain more than the token can fetch. That is the case for protecting the copies that leave the machine, and it is why the snapshot, not the live mirror, is the thing worth encrypting.

| Threat | Does encryption help? | Where it belongs |
| --- | --- | --- |
| Lost, stolen or discarded disk | Yes | Full-disk encryption on the machine (LUKS) |
| Someone logged in as you, or malware running as your user | No: the token and the mirrors are readable by the same user | A narrowly scoped, expiring token |
| A copy stored with a third party (cloud storage, a drive you hand over) | Yes | Before it leaves the machine, or with a provider that encrypts for you |
| The token itself, stored on disk | Little: an unattended job needs the decryption key to be available too | A scoped token, or an environment variable fed from a secret store (below) |

## Encryption belongs where the data leaves the machine

For the disk itself, use what Linux already provides. LUKS encrypts a whole volume, and fscrypt or gocryptfs encrypt a single directory if only the GitBack directory needs it. Any of them covers the mirrors, the snapshots and the saved token together, works underneath GitBack without it knowing, and is maintained by people who work on nothing else. This is the better option because it sits at the layer where the problem actually is.

For anything that leaves the machine, the choice is yours, and GitBack does not make it for you. You can store the copy with a cloud provider you trust that encrypts your data, whether on the client side, on the server side or end to end. Or you can encrypt the snapshot yourself before uploading it, with a tool such as `age`, using symmetric or asymmetric encryption as you prefer, and send it wherever you like. Snapshots are ordinary `tar.zst` files, so anything that handles a file will handle them.

## Why the GitHub token is not encrypted either

A token is a bearer credential: whoever presents it is authenticated, so it has to exist in plain form at the moment `git` and the API client use it. Encrypting it on disk helps only if the key that decrypts it is somewhere an attacker cannot reach. A job that runs unattended needs that key without a human, so the key ends up next to the ciphertext, and the result is no safer than a file readable only by its owner, with more parts to break. GitBack stores a saved token owner-only (mode `0600`) in the state directory, and passes it to `git` through the environment of the `git` process, never in a URL or on a command line.

The controls that actually limit a token are its scope and its lifetime, and both are set on GitHub’s side: a fine-grained token with read-only access to Contents and Metadata, an expiry date, and revocation when you are done with it. A leaked read-only token can read the same repositories GitBack reads, and nothing more.

If you want the token encrypted at rest anyway, GitBack reads `GITBACK_TOKEN` from the environment, and the variable takes precedence over the saved file. With `gitback init --use-env-token` the token is never written to disk, so any secret store can supply it when the job starts. On a desktop, `secret-tool` (the libsecret command line, backed by GNOME Keyring or KWallet) is a good example:

```bash
GITBACK_TOKEN=$(secret-tool lookup service gitback) gitback run
```

`pass`, a password manager’s command line, or `systemd-creds` for a service follow the same pattern. The trade-off is the one above, moved one step: the store has to be unlocked when the job runs. A keyring tied to your login session usually is not unlocked for a timer that fires while nobody is logged in, so choose the store by how unattended the job needs to be.

## Why GitBack stays plain

Encryption is not free, and inside GitBack its costs fall on exactly the properties the tool exists to have.

**It stays auditable.** GitBack is small on purpose, so that one person can read all of it and a reviewer can check that it does what it says. Encryption is code that is hard to review well and costly to get wrong: key handling, file formats, rotation, and upgrades that must still read old data. It would become the largest and riskiest part of a tool whose appeal is that it is boring.

**It keeps the restore guarantee.** A GitBack backup does not depend on GitBack. Mirrors are bare git repositories and snapshots are `tar.zst` archives, so `git`, `tar` and `zstd` are enough to get your code back, and every snapshot is checked with `zstd -t` before it counts. Built-in encryption would need either a custom format, which breaks that guarantee, or a standard one, which still puts a key into the verification and restore path.

**It changes the failure mode.** A plain backup fails visibly, and the tools that already check it say so. A bug or a lost key in an encryption layer produces backups that look intact and cannot be read, and nobody finds out until the day of the restore. For a tool meant for a rare, high-stakes event, that is the one failure worth designing out.

Weighed this way, the pattern is consistent. Where encryption adds real value, which is storage you do not control, it is cheap to add around GitBack with tools built for it. Where it would have to live inside GitBack, in the live mirrors and the token, it adds cost and complexity and protects little.

What GitBack does and does not protect against is listed in [SECURITY.md](https://github.com/FlareXes/gitback/blob/main/SECURITY.md#what-gitback-does-not-do).
