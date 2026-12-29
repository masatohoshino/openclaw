# Proof

Tested at `12deb57409180fa014c1beba870ee3e32c64edfd`; the commit after it only changes one line of the backup guide (base `upstream/main` `779bf7173cbae2284691e2420ccfe9c57c1df3f3`).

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
| Archive, `openclaw doctor --fix`, newer databases, start | starts |
| Archive with its own old databases | starts |

A replacement computer where OpenClaw had installed its Gateway as a systemd user service. The service was stopped, and the state of the 2026.11.4 archive was put in place (end of after.txt):

Plain `openclaw doctor --fix`:

```text
-- (a) openclaw doctor --fix, before the newer databases are in place
(state of the archive in place, steps 1 to 5)
$ systemctl --user is-active openclaw-gateway-restore.service
inactive
(client/credentials.sqlite: missing)
$ openclaw doctor --fix --non-interactive
Restarted systemd service: openclaw-gateway-restore.service
Gateway restarted and verified after Doctor maintenance.
[exit 0]
$ systemctl --user is-active openclaw-gateway-restore.service
active
(client/credentials.sqlite: there)
(Gateway answers)
$ systemctl --user is-active openclaw-gateway-restore.service
active
<id> - Old reminder every 1m in <1m <1m ago ok (suppressed) isolated announce -> last
[exit 0]
(recorded runs of "Old reminder" since then, both with status ok: 2)
```

Doctor restarted the stopped service on the old state, and an automation that had been removed after the archive ran twice in about three minutes.

The line in the guide:

```text
-- (b) the same with OPENCLAW_SERVICE_REPAIR_POLICY=external
(state of the archive in place, steps 1 to 5)
$ systemctl --user is-active openclaw-gateway-restore.service
inactive
(client/credentials.sqlite: missing)
$ OPENCLAW_SERVICE_REPAIR_POLICY=external openclaw doctor --fix --non-interactive
[exit 0]
$ systemctl --user is-active openclaw-gateway-restore.service
inactive
(client/credentials.sqlite: there)
Git backup restored: ~/restored/openclaw.sqlite (18da73443d41bbf1e30efe85e56f64716b6a98ba)
[exit 0]
Git backup restored: ~/restored/main.sqlite (18da73443d41bbf1e30efe85e56f64716b6a98ba)
[exit 0]
(newer databases in place, the old ones moved aside)
└  Doctor complete.
[exit 0]
$ systemctl --user is-active openclaw-gateway-restore.service
inactive
$ openclaw gateway start
Started systemd service: openclaw-gateway-restore.service
[exit 0]
(Gateway answers)
$ systemctl --user is-active openclaw-gateway-restore.service
active
<id> - Water the plants cron 0 9 * * 6 (exact) in 3d - idle isolated announce -> last
[exit 0]
```

The service stayed stopped, the credential file was created, and the first start listed only the newer automation.

Observed result: the warning appears when only databases are scheduled or verified, and when doctor asks for a backup, also after a failed push. Following it brings the Gateway back.

Not covered: macOS and Windows, and a real PostgreSQL server (a unit test covers that `backup git verify --global` stays silent for a PostgreSQL backup). The Cloudflare template restores only the databases on a fresh disk: the published 2026.12.23 was refused in a plain container that got only the databases back, but neither this PR nor Cloudflare nor Litestream was run for that case. Doctor stays silent after a recent Git backup, as on main.
