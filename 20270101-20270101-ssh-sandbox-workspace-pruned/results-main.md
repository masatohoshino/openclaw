# What the clean-up deletes on the SSH machine, on `main`

OpenClaw built from `main` at a005c070edf. The Gateway runs as a systemd service in a Debian 12 container, and the SSH machine is a second container with OpenSSH. A scripted local model calls the real `exec` and `read` tools. Only the Gateway's clock is moved, with faketime.

"Deleted" and "kept" are about the agent's folder on the SSH machine.

**The example on the SSH page** (scope `session`, `rw`, default `workspaceRoot`; the address and key are those of the test machine):

| Example | Time without use | Folder |
| --- | --- | --- |
| as it is | 25 hours | deleted; the next message answers "File not found: report.md" |
| with `prune: { idleHours: 0, maxAgeDays: 0 }`, two chats | 25 hours | both kept |
| the same | 200 hours | both kept; the first chat reads its report |
| the same, then `openclaw sandbox recreate --agent <id>` with the Gateway stopped | | both removed |

After the deletion, a search of the last 400 lines of the Gateway log for the clean-up found no message about it.

**Other settings, default limits:**

| Scope | `workspaceAccess` | Situation | Folder |
| --- | --- | --- | --- |
| `agent` | `rw` | 25 hours without use | deleted |
| `agent` | `rw` | used about every 20 hours, about 160 hours old | kept |
| `agent` | `rw` | the same, about 180 hours old | deleted |
| `agent` | `ro` | 25 hours without use | deleted |
| `agent` | `none` | 25 hours without use | deleted |
| `shared` | `rw` | 25 hours without use | deleted |
| `session` | `rw` | 25 hours without use | deleted |

**Both limits `0`, scope `agent`:**

| Situation | Result |
| --- | --- |
| The agent is deleted, and 200 hours later an agent with the same ID is added | the folder is still there, and the new agent reads the old report |
| `openclaw sandbox recreate --agent <id>` before the agent is deleted (run with the default limits) | the new agent does not find the old report |
| `ro`: a skill changes on the Gateway, and the agent is used again | the old skill version stays on the SSH machine |
| The same, after `recreate` | the new version is there |

**Both limits `0`, scope `agent`, `workspaceAccess` changed after the folder was made.** The local workspace holds a file `LOCAL.md`. Read 200 hours after the change:

| Change | `LOCAL.md` in the remote folder | The report the agent wrote before | After `recreate` |
| --- | --- | --- | --- |
| `none` to `rw` | missing | still there | `LOCAL.md` there, report gone |
| `ro` to `rw` | missing | still there | `LOCAL.md` there, report gone |
| `rw` to `none` | still there | still there | both gone |

**Both limits `0`, scope `shared`, `ssh` in the defaults, two agents that use one folder:**

| Command | Result |
| --- | --- |
| `openclaw sandbox recreate --session shared` while the Gateway runs | refused, the folder stays |
| `openclaw sandbox recreate --agent <id>` with the Gateway stopped | nothing found, the folder stays |
| `openclaw sandbox recreate --session shared` with the Gateway stopped | the folder is removed; the other agent does not find the report either |

**Default limits, scope `agent`, `rw`: `ssh.workspaceRoot` changed from the default to another directory after the folder was made:**

| Step | Folder in the old directory | Folder in the new directory |
| --- | --- | --- |
| The agent is asked for its report | still there, with the report | made from the local workspace; the agent answers "File not found: report.md" |
| 29 hours later, after the clean-up | still there | deleted |
| The agent is used again, then `recreate` | still there | deleted |

One run used the real clock: published 2026.12.25 with `idleHours: 1`. The last use was at 01:07 UTC, and the folder was gone at 02:11 UTC.

Read in the code, not run: OpenShell in `remote` mode, the 7-day limit for settings other than `agent` with `rw`, and `none` with a changed skill. Not run: whether a remote machine empties `/tmp`, macOS, and Windows.
