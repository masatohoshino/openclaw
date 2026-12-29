# Proof

Tested at `53c3554624f24a2c1df3249c9ad1f0a80349a050`; the commits after it only change sentences in the two guides (base `upstream/main` `779bf7173cbae2284691e2420ccfe9c57c1df3f3`).

Both builds were made from source, packed and installed on Ubuntu 24.04 (WSL2) with Node 24. Everything ran through the real CLI and a real Gateway with its own home folder: onboarding, the Git schedule and its first run, verify, a full archive, and the restore. Nothing was faked. The first scheduled run was started by hand instead of waiting a day, and "a new computer" is a new home folder with the old one moved away.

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
Git backup verified: 83fc860db93831ced37193e5c08ce197904c4992
This check covers only the database. With the default SQLite storage, you also need a full archive from openclaw backup create to start the Gateway on another computer with the restored shared database.
```

`openclaw backup sqlite verify` of the shared database adds the same line. Verifying an agent database adds nothing, and the JSON keys are unchanged.

Verifying a Git backup and a SQLite snapshot made by the published 2026.11.4 prints only "verified": their shared database still holds its own credentials and does not need the archive. The end of after.txt shows both.

Restore with this PR, in a new home folder:

| Restored | Result |
| --- | --- |
| Newest Git backup only | refused, exit 78, as on main |
| Older full archive, then the newer Git databases, then one Gateway start (the order of the guide) | starts; the automation added after the archive is listed, the one removed after the archive is not |

A full archive made by the published 2026.11.4, before the credentials had their own file, with a newer Git backup of the same installation after an upgrade (three more restores in new home folders, run from a source checkout on Ubuntu 22.04, same production code; checked only that the Gateway starts):

| Order | Result |
| --- | --- |
| Archive, newer databases, doctor, start | refused, exit 78, "Local credentials are missing" |
| Archive, `openclaw doctor --fix`, newer databases, start (the order of the guide for such an archive) | starts |
| Archive with its own old databases | starts |

Observed result: the warning appears when only databases are scheduled or verified, and when doctor asks for a backup. Following it brings the Gateway back.

Not covered: macOS and Windows, and a real PostgreSQL server (a unit test covers that `backup git verify --global` stays silent for a PostgreSQL backup). The Cloudflare template restores only the databases on a fresh disk: the published 2026.12.23 was refused in a plain container that got only the databases back, but neither this PR nor Cloudflare nor Litestream was run for that case. A backup made within about half an hour of updating directly from 2026.9.2 can miss the warning at verify, because OpenClaw publishes the new database version number only some minutes after such an update. Later backups show it. Doctor stays silent after a recent Git backup, as on main.
