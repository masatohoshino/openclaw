# Proof: what the clean-up deletes on the SSH machine

OpenClaw built from source: `main` at a005c070edf ("before") and the same with this change ("after"). The Gateway runs as a systemd service in a Debian 12 container, and the SSH machine is a second container with OpenSSH. A scripted local model calls the real `exec` and `read` tools. Only the Gateway's clock is moved, with faketime.

No limits are set unless a row says so. "Deleted" and "kept" are about the folder on the SSH machine.

| Sandbox | Situation | Before | After |
| --- | --- | --- | --- |
| Scope `agent`, `rw` | 25 hours without use | deleted | **kept** |
| Scope `agent`, `rw` | used about every 20 hours, folder about 180 hours old | deleted | **kept** |
| Scope `agent`, `rw`, agent since deleted from the config | 25 hours without use, the defaults use `ssh` | deleted | deleted |
| The same, then an agent with the same ID is added | asked for the old report | not found | not found |
| Scope `agent`, `rw`, agent deleted and an agent with the same ID added at once | asked for the old report right away | found | found |
| The same | asked again 25 hours later | not found | **found** |
| Scope `agent`, `rw`, a config without an agent list | 26 hours without use | deleted | **kept** |
| Scope `agent`, `rw`, agent ID written with capitals in the config | 25 hours without use | deleted | **kept** |
| Scope `agent`, `rw`, sandbox since turned off | 25 hours without use, backend still `ssh` | deleted | **kept** |
| Scope `agent`, `rw` | SSH machine not reachable when the limit passes, back an hour later | deleted | **kept** |
| Scope `agent`, `rw`, `idleHours: 12` set | 25 hours without use | deleted | deleted |
| The same | SSH machine not reachable when the limit passes, back an hour later | deleted | deleted |
| Scope `agent`, `ro` | 25 hours without use | deleted | deleted |
| Scope `agent`, `none` | 25 hours without use | deleted | deleted |
| Scope `shared` | 25 hours without use | deleted | deleted |
| Scope `session` | 25 hours without use | deleted | deleted |
| Scope `session`, both limits `0` | 25 hours without use | kept | kept |
| Scope `agent`, `rw`, chat that uses a library skill | 25 hours without use | deleted | deleted |
| Scope `agent`, `rw`, agent since moved to `docker` | 25 hours without use | kept, no longer listed | the same |
| Scope `agent`, `rw`, only this agent used `ssh`, since deleted from the config | 25 hours without use | kept, no longer listed | the same |
| Folder made by published 2026.12.25, then an update | 25 hours without use | not run | `agent` with `rw` and the one with both limits `0` kept, the others deleted |

Four kinds of run used a build without the last condition of this change, that the agent is in the config: the SSH machine that could not be reached, the agent that alone used `ssh`, the update, and the commands below. The condition does not change these results: it only decides what the automatic clean-up removes, `recreate` does not use it, and the other agents are in the config or their backend is no longer `ssh`.

**Using the ID of a deleted agent again, with the change:** `openclaw agents delete` leaves the folder on the SSH machine. What `openclaw sandbox recreate --agent <id>` does then, with the Gateway stopped:

| When it ran | `ssh` in the defaults | `ssh` set only for that agent |
| --- | --- | --- |
| before `agents delete` | the new agent does not find the old report | the same |
| after `agents delete` | the new agent does not find the old report | reports "1 removed", but the folder stays and the new agent reads the old report |

"No longer listed" means that `openclaw sandbox list` forgets the sandbox. OpenClaw sends nothing to the SSH machine once the agent's backend is not `ssh`.

**Library skills:** on a Gateway with one user, one skill in the personal library was enough. Two new chats of the agent `main` each got a sandbox of their own. This ran on an earlier build of this change, which gives chats their sandbox in the same way.

**Skills in a kept folder:** a skill in `~/.openclaw/skills` was changed when the folder of `main` was about 180 hours old. The next message brought the new version to the SSH machine.

**Removing folders, with the change:**

| Command | Result |
| --- | --- |
| `recreate --agent main` while the Gateway runs | refused: the command needs the Gateway stopped |
| The same with the Gateway stopped | the folder of `main` is removed |
| `recreate --agent gone`, after `gone` was deleted from the config, with `ssh` in the defaults | its folder is removed |
| `recreate --agent shared` (an agent with scope `shared`) | nothing found |
| `recreate --session shared` | the shared folder is removed |
| `recreate --session "<key from sandbox list>"` | only the folder of that chat is removed |

One run used the real clock: published 2026.12.25 with `idleHours: 1`. The last use was at 01:07 UTC, and the folder was gone at 02:11 UTC.

A generated unit test covers 60 configurations (backend `ssh` or `docker`; access `rw`, `ro` or `none`; both set in the defaults or for the agent; five ways to set the limits), each with eight kinds of sandbox. One of these is the sandbox of a person whose role requires it, which was not run for real.

Not run: OpenShell in `remote` mode, macOS and Windows.

In the "After" run, the command that turns the library skill off again failed, because the command that created it had timed out. Its line "disable failed" is left out below. The skill existed, and the chat had its own sandbox.

## Before

```text
# Before: OpenClaw built from source, main at a005c070edf
# main, gone: scope agent, access rw (gone was then deleted from the config).  readonly: ro.  none: no access.
# shared: scope shared.  chat: scope session.  library: a chat that uses a library skill.
# limit: idleHours 12 set.  never: scope session, both limits 0.

== day 0: every agent writes report.md in its sandbox on the SSH machine
   main      write report.md -> work of main
   readonly  write report.md -> work of readonly
   none      write report.md -> work of none
   chat      write report.md -> work of chat
   shared    write report.md -> work of shared
   limit     write report.md -> work of limit
   never     write report.md -> work of never
   gone      write report.md -> work of gone
   library   write report.md -> work of library
   on the SSH machine:
     openclaw-ssh-workspace-d1f45dd3  work of chat
     openclaw-ssh-workspace-6e6b5a98  work of gone
     openclaw-ssh-workspace-b37cdefc  work of library
     openclaw-ssh-workspace-90f89894  work of limit
     openclaw-ssh-workspace-278fe8b9  work of main
     openclaw-ssh-workspace-0939ba58  work of never
     openclaw-ssh-workspace-aaaf54bb  work of none
     openclaw-ssh-workspace-ec99409c  work of readonly
     openclaw-ssh-shared-8198076c  work of shared

== next day: Gateway clock +25 h, nobody wrote to the agents in between
   on the SSH machine:
     openclaw-ssh-workspace-0939ba58  work of never
== the person asks for the report
   main      read report.md  -> File not found: report.md.
   readonly  read report.md  -> File not found: report.md.
   library   read report.md  -> File not found: report.md.
   limit     read report.md  -> File not found: report.md.

== main again, now used about every 20 hours; its file was written at clock +25h
   clock +45h  main      read report.md  -> work of main
   clock +125h main      read report.md  -> work of main
   clock +185h main      read report.md  -> work of main
   clock +205h main      read report.md  -> File not found: report.md.
```

## After

```text
# After: OpenClaw built from source, the same with this change
# main, gone: scope agent, access rw (gone was then deleted from the config).  readonly: ro.  none: no access.
# shared: scope shared.  chat: scope session.  library: a chat that uses a library skill.
# limit: idleHours 12 set.  never: scope session, both limits 0.

== day 0: every agent writes report.md in its sandbox on the SSH machine
   main      write report.md -> work of main
   readonly  write report.md -> work of readonly
   none      write report.md -> work of none
   chat      write report.md -> work of chat
   shared    write report.md -> work of shared
   limit     write report.md -> work of limit
   never     write report.md -> work of never
   gone      write report.md -> work of gone
   library   write report.md -> work of library
   on the SSH machine:
     openclaw-ssh-workspace-d1f45dd3  work of chat
     openclaw-ssh-workspace-6e6b5a98  work of gone
     openclaw-ssh-workspace-d07a6a5e  work of library
     openclaw-ssh-workspace-90f89894  work of limit
     openclaw-ssh-workspace-278fe8b9  work of main
     openclaw-ssh-workspace-0939ba58  work of never
     openclaw-ssh-workspace-aaaf54bb  work of none
     openclaw-ssh-workspace-ec99409c  work of readonly
     openclaw-ssh-shared-8198076c  work of shared

== next day: Gateway clock +25 h, nobody wrote to the agents in between
   on the SSH machine:
     openclaw-ssh-workspace-278fe8b9  work of main
     openclaw-ssh-workspace-0939ba58  work of never
== the person asks for the report
   main      read report.md  -> work of main
   readonly  read report.md  -> File not found: report.md.
   library   read report.md  -> File not found: report.md.
   limit     read report.md  -> File not found: report.md.

== main again, now used about every 20 hours; its file was written at clock +25h
   clock +45h  main      read report.md  -> work of main
   clock +125h main      read report.md  -> work of main
   clock +185h main      read report.md  -> work of main
   clock +205h main      read report.md  -> work of main
```
