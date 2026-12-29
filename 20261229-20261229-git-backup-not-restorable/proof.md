# Proof

Tested at `1ce964418af76a74626fe8d13c3d41320209248a` (base `upstream/main` `779bf7173cbae2284691e2420ccfe9c57c1df3f3`).

Both builds were made from source, packed and installed on Ubuntu 24.04 (WSL2) with Node 24. Everything ran through the real CLI and a real Gateway with its own home folder: onboarding, the Git schedule and its first run, verify, a full archive, and the restore. Nothing was faked. The first scheduled run was started by hand instead of waiting a day, and "a new computer" is a new home folder with the old one moved away.

Before, with only Git backups (full output: before.txt):

```text
$ openclaw backup enable --repository ~/Backups/openclaw-git
Scheduled Git backups enabled: every 24h to ~/Backups/openclaw-git
-- 3 doctor, only Git backups so far
(doctor: no backup note)
$ openclaw backup git verify --repository ~/Backups/openclaw-git --global
Git backup verified: 57956981d34935fda22b00ca20bdd1a661f5ea9c
```

After (full output: after.txt):

```text
$ openclaw backup enable --repository ~/Backups/openclaw-git
Scheduled Git backups enabled: every 24h to ~/Backups/openclaw-git
These backups hold only databases. With the default SQLite storage, you also need a full archive from openclaw backup create to start the Gateway on another computer with the restored shared database.
-- 3 doctor, only Git backups so far
◇  Backups ────────────────────────────────────────────────────────────────╮
│                                                                          │
│  No full archive is recorded.                                            │
│  Git backups and SQLite snapshots hold only databases. With the default  │
│  SQLite storage, you also need a full archive from openclaw backup       │
│  create to start the Gateway on another computer with the restored       │
│  shared database.                                                        │
│  If another tool backs up the whole state directory, record it with      │
│  openclaw backup record --status ok --target <label>.                    │
│                                                                          │
├──────────────────────────────────────────────────────────────────────────╯
$ openclaw backup git verify --repository ~/Backups/openclaw-git --global
Git backup verified: 92392b15785005da80502cd1d9816984df78f6fc
This check covers only the database. With the default SQLite storage, you also need a full archive from openclaw backup create to start the Gateway on another computer with the restored shared database.
```

After one full archive, doctor shows no backup note, also when only newer Git backups follow. In another installation, one successful `openclaw backup record` ended the hint too. Verifying an agent database prints no warning.

Restore with this PR:

| Restored in the new home folder | Result |
| --- | --- |
| Newest Git backup only | refused, exit 78, as on main |
| Older full archive, then the newest Git backup | starts; the automation added after the archive is listed |

Observed result: the warning appears at each moment where only databases are backed up or checked. Doctor's hint goes away with a full archive; the line after verify and enable always shows. Following it brings the Gateway back.

Not covered: macOS and Windows, and a real PostgreSQL server (a unit test covers that doctor's new hint stays away there). An archive made with `--only-config` also hides that hint, and so does a recorded backup that copies only databases.
