# Proof

Tested at `12deb57409180fa014c1beba870ee3e32c64edfd` (base `upstream/main` `779bf7173cbae2284691e2420ccfe9c57c1df3f3`).

Both builds were made from source, packed and installed on Ubuntu 24.04 (WSL2) with Node 24. Everything ran through the real CLI and a real Gateway with its own home folder: onboarding, the Git schedule and its first run, verify, a full archive, and the restore. The first scheduled run was started by hand instead of waiting a day, and "a new computer" is a new home folder with the old one moved away.

Before (trimmed output: before.txt):

```text
$ openclaw backup enable --repository ~/Backups/openclaw-git
Scheduled Git backups enabled: every 24h to ~/Backups/openclaw-git
$ openclaw backup git verify --repository ~/Backups/openclaw-git --global
Git backup verified: 57956981d34935fda22b00ca20bdd1a661f5ea9c
```

After (trimmed output: after.txt):

```text
-- 1 doctor, nothing backed up
◇  Backups ────────────────────────────────────────────────────────────────╮
│                                                                          │
│  No successful backup is recorded.                                       │
│  Create one now with openclaw backup create.                             │
│  Schedule full archives with openclaw backup enable --to <location>.     │
│  Schedule versioned database backups with openclaw backup enable         │
│  --repository <dir>.                                                     │
│  Git backups and SQLite snapshots hold only databases. With the default  │
│  SQLite storage, you also need a full archive from openclaw backup       │
│  create to start the Gateway on another computer with the restored       │
│  shared database.                                                        │
│                                                                          │
├──────────────────────────────────────────────────────────────────────────╯
$ openclaw backup enable --repository ~/Backups/openclaw-git
Scheduled Git backups enabled: every 24h to ~/Backups/openclaw-git
These backups hold only databases. With the default SQLite storage, you also need a full archive from openclaw backup create to start the Gateway on another computer with the restored shared database.
$ openclaw backup git verify --repository ~/Backups/openclaw-git --global
Git backup verified: e8cfbbe7a5d50884e406c8f502bb703f5b028791
This check covers only the database. If OpenClaw 2026.11.5 or later made this backup, you also need a full archive from openclaw backup create to start the Gateway on another computer with the restored shared database.
```

`openclaw backup sqlite verify` of the shared database adds the same line. Verifying an agent database adds nothing, and the JSON keys are unchanged.

The published 2026.11.4 made backups that start without an archive. Verifying them prints the same line, which says that it is about backups from 2026.11.5 or later.

When the push of the last Git backup failed and that backup is older than 14 days, doctor on the published 2026.12.23 shows only the push hint (end of before.txt):

```text
-- doctor, 15 days later
◇  Backups ───────────────────────────────────────────────────────────────╮
│                                                                         │
│  The newest local Git backup succeeded, but its requested push failed.  │
│  Check the configured Git remote for                                    │
│  ~/Backups/openclaw-git, then retry the backup.  │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────╯
```

With this PR it shows both (end of after.txt):

```text
-- doctor, 15 days later
◇  Backups ────────────────────────────────────────────────────────────────╮
│                                                                          │
│  The newest local Git backup succeeded, but its requested push failed.   │
│  Check the configured Git remote for                                     │
│  ~/Backups/openclaw-git, then retry the backup.  │
│                                                                          │
│  The newest successful backup is more than 14 days old.                  │
│  Create one now with openclaw backup create.                             │
│  Schedule full archives with openclaw backup enable --to <location>.     │
│  Schedule versioned database backups with openclaw backup enable         │
│  --repository <dir>.                                                     │
│  Git backups and SQLite snapshots hold only databases. With the default  │
│  SQLite storage, you also need a full archive from openclaw backup       │
│  create to start the Gateway on another computer with the restored       │
│  shared database.                                                        │
│                                                                          │
├──────────────────────────────────────────────────────────────────────────╯
```

On the day of the failed push both versions show only the push hint. For "15 days later" the clock of that one doctor command was moved forward.

Restore with this PR, in a new home folder:

| Restored | Result |
| --- | --- |
| Newest Git backup only | refused, exit 78, as on main |
| Older full archive, then the newer Git databases, then one Gateway start (the order of the guide) | starts; the automation added after the archive is listed, the one removed after the archive is not |

A full archive made by the published 2026.11.4, before the credentials had their own file, with a newer Git backup of the same installation after an upgrade (three more restores in new home folders, run from a source checkout of an earlier version of this PR on Ubuntu 22.04; the restore code is the same; checked only that the Gateway starts):

| Order | Result |
| --- | --- |
| Archive, newer databases, doctor, start | refused, exit 78, "Local credentials are missing" |
| Archive, `openclaw doctor --fix`, newer databases, start (the order of the guide for such an archive) | starts |
| Archive with its own old databases | starts |

Observed result: the warning appears when only databases are scheduled or verified, and when doctor asks for a backup, also after a failed push. Following it brings the Gateway back.

Not covered: macOS and Windows, and a real PostgreSQL server (a unit test covers that `backup git verify --global` stays silent for a PostgreSQL backup). The Cloudflare template restores only the databases on a fresh disk: the published 2026.12.23 was refused in a plain container that got only the databases back, but neither this PR nor Cloudflare nor Litestream was run for that case. Doctor stays silent after a recent Git backup, as on main.
