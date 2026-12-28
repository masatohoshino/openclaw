# Proof

The head of this PR is `309ee454c362d8bfbd44c36de286ef8ae8fcbc0b` (base `upstream/main` `5980525d833ee28d3ccc99cf803920afa7157f84`). The unit tests and the failed copies below ran on it. The other runs used three versions before it:

| Version | Measured with it | What the next version changed |
| --- | --- | --- |
| `97dba973aa5` | the Doctor pairs, except the last one; the first pair on NFS 4.2 | Only Doctor writes files directly, no longer the Gateway. When a plugin copy fails and cannot be removed, the error names both reasons. |
| `f9d05864f3f` | the last Doctor pair, four more pairs on NFS 4.2, the Gateway starts, what a copied file keeps, the upgrade | A direct write that fails ends the copy with its own error, code and both paths; in `f9d05864f3f` Node copied the file again. The error that names both reasons carries the code of the copy error. |
| `415552d25ce` | the messages of Doctor when a copy and its removal fail | After a failed direct write the unfinished file is removed, and an error while closing it no longer replaces the first error. |

In Doctor `97dba973aa5` and `f9d05864f3f` write the same files directly: 59,405, with 920 left to Node, counted with every mount shown as NFS 4.1 (section 11 of after.txt). What the head changes runs only after a failed write or a failed removal, so the runs that succeed were not timed again. Below, "this PR" is the version a part names.

All builds were packed from source and installed with npm. The times, requests and memory come from the real `openclaw doctor --fix --non-interactive --yes` or a real `openclaw gateway`, with six official plugins 2026.12.21 (acpx, brave, discord, feishu, perplexity, slack), Node 24.24.0 and HOME on NFS. The number of copied files was counted with HOME on a local disk, and the checks of failed copies and of what a copied file keeps come from scripts that call the copy step directly. The NFS server is the Linux 6.12.122 kernel server with a `sync` export on ext4; server and client share one Debian 13 virtual machine. The model provider is a mock. The network latency of a separate server is missing.

## First Doctor run on NFS 4.1

Before (base `5980525d833`), quiet host, disk that waits until each write is stored:

```text
$ openclaw doctor --fix --non-interactive --yes
...
—  Doctor complete.
...
rc=0 start=1798395633.146035960 last=1609.48 end=1718.11 cpu_user=83.64 cpu_sys=65.05 maxrss_kb=1815196 vm_cpu=303.64
```

After (this PR at `97dba973aa5`), same virtual machine, same steps:

```text
$ openclaw doctor --fix --non-interactive --yes
...
—  Doctor complete.
...
rc=0 start=1798394481.667042614 last=1057.93 end=1133.39 cpu_user=80.14 cpu_sys=55.56 maxrss_kb=1813884 vm_cpu=260.12
```

Observed result: `rc` is Doctor's exit code, `last` the time in seconds until its last output (−34.3%) and `end` until it exits (−34.0%). The exit code is 0 on both sides.

Messages that both builds print: in every Doctor run on NFS counted here, `Doctor could not complete Database engines` and `Doctor could not complete SQLite database size`, because the cleanup of a temporary database copy failed; in every run on the disk that waits, also that plugins are slow to stop and that Doctor is still alive after its last step.

One difference: in the run with this PR shown here, two of Doctor's own cleanup steps passed the limit of 5 seconds after which it goes on without them: the deletion of temporary database copies (`sqlite-snapshots`) and the unloading of the plugins (`plugin-registration-resources`). By the code (`src/cli/runtime-cleanup.ts`, `src/cli/one-shot-exit.ts`) the limit stops only the waiting: the steps go on, and Doctor exits when they are done, so `end` contains them. `last` lies before them. The other two runs with this PR and the three of the base on this disk did not. An earlier build of main passed the limit with the plugins in one run on the other disk; with the database copies it was seen only with this PR, in this one of three runs. Both steps delete files, which is slow on this disk with both builds, but why they passed the limit in this run is unknown. This PR changes the timing of Doctor, and an effect of that cannot be excluded.

All pairs that were run. The last one is `f9d05864f3f`, the others are `97dba973aa5`:

| Disk | Host | First | Base | This PR | Time | Requests, base | Requests, this PR | Requests | Load of the host, base / this PR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| waits for each write | quiet | this PR | 1,718 s | 1,133 s | −34.0% | 1,897,498 | 1,641,188 | −13.5% | 1.8 / 2.1 |
| waits for each write | busy | base | 2,673 s | 1,655 s | −38.1% | 1,923,680 | 1,656,078 | −13.9% | 6.3 / 7.8 |
| waits for each write | busy | this PR | 2,129 s | 1,548 s | −27.3% | 1,935,813 | 1,646,602 | −14.9% | 4.4 / 5.5 |
| ignores flushes | quiet | this PR | 142.3 s | 126.3 s | −11.3% | 1,836,982 | 1,572,961 | −14.4% | 4.4 / 4.1 |
| ignores flushes | quiet | base | 143.2 s | 124.7 s | −12.9% | 1,843,041 | 1,571,255 | −14.7% | 3.9 / 4.2 |
| ignores flushes | busy | base | 169.1 s | 144.7 s | −14.4% | 1,879,406 | 1,569,061 | −16.5% | 6.2 / 6.5 |
| ignores flushes | quiet | base | 144.3 s | 125.7 s | −12.9% | 1,856,685 | 1,565,281 | −15.7% | 3.9 / 4.3 |

- Each pair ran in a new virtual machine, after two Doctor runs that are not counted, one run at a time, each on a fresh copy of the same HOME with empty caches.
- Quiet means that the mean one-minute load of the host was at most 5.0 in both runs and differed by at most 1.5. This limit, and that only quiet pairs decide about time, was written down before the quiet pairs ran. There is one quiet pair on the disk that waits. The pair of `f9d05864f3f` was added after all others were known, to see whether it agrees with them.
- The saved requests are SETATTR: 365,786 to 181,196 in the median of the two quiet pairs of `97dba973aa5` on the disk that ignores flushes.

## Peak memory of the first Doctor run

| Where | Base | This PR | Change |
| --- | --- | --- | --- |
| NFS 4.1, ignores flushes, two quiet pairs, median | 1,868 MiB | 1,898 MiB | +1.6%, higher in both |
| the same with the busy pair, median of three | 1,881 MiB | 1,904 MiB | +1.2%, higher in all three |
| NFS 4.1, ignores flushes, the pair of `f9d05864f3f` | 1,870 MiB | 1,903 MiB | +1.8% |
| NFS 4.1, waits for each write, three pairs, median | 1,773 MiB | 1,771 MiB | −0.1% |
| NFS 4.2, the first pair | 1,869 MiB | 2,035 MiB | +8.9% |
| NFS 4.2, four more pairs, median | 1,890 MiB | 1,900 MiB | +0.5%, higher in two of four |

The four more pairs ran because the first one gave the only large increase. The rule was written before them: an increase counts as repeated when this PR is higher in at least three of the four and the median difference is above 0. It was higher in two of four in the first run and in the second.

| NFS 4.2 | First | First run, base | This PR | Change | Second run, base | This PR | Change |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `97dba973aa5` | base | 1,869 MiB | 2,035 MiB | +8.9% | 1,961 MiB | 1,968 MiB | +0.4% |
| `f9d05864f3f` | this PR | 1,866 MiB | 1,886 MiB | +1.1% | 1,991 MiB | 1,905 MiB | −4.3% |
| `f9d05864f3f` | base | 1,942 MiB | 1,914 MiB | −1.5% | 2,007 MiB | 1,886 MiB | −6.0% |
| `f9d05864f3f` | this PR | 1,914 MiB | 1,728 MiB | −9.7% | 1,932 MiB | 2,005 MiB | +3.7% |
| `f9d05864f3f` | base | 1,774 MiB | 1,945 MiB | +9.7% | 1,900 MiB | 1,975 MiB | +4.0% |

The requests of the first run were higher in all five pairs: +0.7% in the first, +0.1 to +0.3% in the others. Those of the second run were lower in four of five. The four pairs ran beside other work on the host (load 5.9 to 12.0), so their times are not used; they are in section 5 of after.txt.

## Other runs

Disk that ignores flushes. The Doctor runs in the first, third and fourth row are `97dba973aa5`, the others `f9d05864f3f`. The first row is the median of two quiet pairs, but one of its runs had a load of 5.2, just above the limit; so had one run in the second row, with 5.1.

| Run | Base | This PR | Requests |
| --- | --- | --- | --- |
| Second Doctor run, NFS 4.1 | 132.2 s | 115.3 s | −15.8% |
| Second Doctor run, NFS 4.1, `f9d05864f3f`, one pair | 134.4 s | 117.5 s | −15.1% |
| First Doctor run, NFS 4.2, first pair | 141.0 s | 139.7 s | +0.7% |
| Second Doctor run, NFS 4.2, first pair | 131.7 s | 131.0 s | −0.3% |
| Gateway, first start until ready, median of three pairs | 49.9 s | 56.8 s | −1.2% |
| Gateway, second start until ready, median of three pairs | 49.0 s | 35.2 s | −0.8% |
| Gateway, third start until ready, median of three pairs | 41.8 s | 44.7 s | +0.3% |

The text of this PR names a measured difference as worse where it repeated in all pairs: the peak memory on NFS 4.1 (all four pairs on the disk that ignores flushes), the requests of the first Doctor run on NFS 4.2 (all five; no rule was written for them before the runs) and the first Gateway start. It also names the two cleanup steps above, seen in one run only. The first rule asked for every median above the base in that text; this was narrowed after the runs, and the other differences are given here instead: on NFS 4.2 in the first pair 0.4% more CPU time in the second run (69.5 to 69.8 s), where the median of the four more pairs is 5.9% lower; at the second Gateway start 0.6% more SETATTR requests, higher in all three pairs, while all requests together were 0.8% lower; at the third start 0.3% more requests and 0.3% longer for the stop. All medians are at the end of after.txt.

The three Gateway pairs ran beside other work, with a load of 2.0 to 8.1, and the same build varied by up to 23 seconds. The first start was slower with this PR in all three (49.9 to 56.8 s, 51.4 to 54.7 s, 48.0 to 57.4 s), the second faster in all three, the third slower in one (35.6 to 49.8 s) and faster in two (41.8 to 35.7 s, 58.7 to 44.7 s), median 41.8 and 44.7 s. So 12 first starts followed on a quiet host, in turn in one virtual machine, with the base installed a second time as a control. The rule for them was written before.

| 12 first Gateway starts | Base | Base, second installation | This PR |
| --- | --- | --- | --- |
| until ready, median of four | 44.48 s | 44.44 s | 44.94 s |
| until ready, lowest to highest | 44.39 to 44.67 s | 44.39 to 45.46 s | 44.17 to 45.18 s |
| planning of the upgrade inside it (`config-plan`), median | 3.81 s | 3.82 s | 3.85 s |

By that rule the first Gateway start counts as slower with this PR, by 0.46 s (1.0%); the planning step does not. The rule has a limit: it measured chance as one difference between two medians of four (0.05 s), while the single starts overlap, and the slowest of all 12 is one of the base. The longer time was spent in preparing the first four plugins, in two of the four starts.

No cause was found:

- In a first Gateway start on a local disk with every mount shown as NFS 4.1, V8 counted how often each changed place ran. The Gateway only hands on a flag that is empty and looks at it, once for each of its 4 plugin copies and once for each of the 1,573 files and folders in them. The look at the mount, the buffer, the direct write and the new error ran 0 times.
- Called the way the Gateway calls it, the copy step makes the same file operations in both builds, as many of each, and takes the same time (3,900 files on a local disk, 148.6 and 148.8 ms, median of 60).

The slow starts were not profiled. All runs, the counts and the times of the copy step are in section 4 of after.txt.

On NFS 4.2 the server still copies the files: 43,548 COPY requests and 199 MB written in the first Doctor run, on the base and with this PR.

Two goals set before the runs were missed: 18% fewer requests for the first Doctor run (14.6% in the median of the two quiet pairs, 14.4% on the disk that waits) and 10% for the first Gateway start (1.7% at `97dba973aa5`; since `f9d05864f3f` the Gateway copies as the base does).

## Which copies are affected

Counted with the base on a local disk. Only the copies that Doctor makes with `fs.cpSync` can be written directly, and only on NFS before 4.2.

```text
  Doctor, run 1
    cpSync, into /tmp: 4 copies, 13451 files, 13253 of them small
    cpSync, into the state folder: 24 copies, 46874 files, 46152 of them small
  Doctor, run 2
    cpSync, into /tmp: 4 copies, 13451 files, 13253 of them small
    cpSync, into the state folder: 20 copies, 45415 files, 44725 of them small
  Gateway, first start
    cpSync, into the state folder: 4 copies, 1459 files, 1427 of them small
  Gateway, second start
    no copies
  Reload of one plugin (slack)
    promises.cp, into the state folder: 1 copies, 6407 files, 6342 of them small
  Gateway stop
    no copies
```

## When a copy fails, and what a copied file keeps

Main against this PR at its head. A small tmpfs was really full; refused calls, a source that disappears and the write that fails once were simulated. It was presented to the copy step as NFS 4.1 (section 8 of the raw files).

| Failure | Base | This PR |
| --- | --- | --- |
| full disk | `ENOSPC: no space left on device, copyfile 'SRC/01.js' -> 'DST/01.js'`; no unfinished file | `ENOSPC: no space left on device, write, copy 'SRC/01.js' -> 'DST/01.js'`; no unfinished file |
| full disk, no deletion | `ENOSPC: no space left on device, copyfile 'SRC/01.js' -> 'DST/01.js'`; unfinished file stays | `ENOSPC: no space left on device, write, copy 'SRC/01.js' -> 'DST/01.js'`; unfinished file stays |
| full disk, closing the file fails too (EIO) | `ENOSPC: no space left on device, copyfile 'SRC/01.js' -> 'DST/01.js'`; no unfinished file | `ENOSPC: no space left on device, write, copy 'SRC/01.js' -> 'DST/01.js'`; no unfinished file |
| full disk, read-only source | `ENOSPC: no space left on device, copyfile 'SRC/01.js' -> 'DST/01.js'`; no unfinished file | `ENOSPC: no space left on device, write, copy 'SRC/01.js' -> 'DST/01.js'`; no unfinished file |
| full disk, read-only source, no mode change | `EPERM: operation not permitted, copyfile 'SRC/02.js' -> 'DST/02.js'`; no unfinished file | `ENOSPC: no space left on device, write, copy 'SRC/01.js' -> 'DST/01.js'`; no unfinished file |
| full disk, source gone after the first failure | `ENOSPC: no space left on device, copyfile 'SRC/01.js' -> 'DST/01.js'`; no unfinished file | `ENOSPC: no space left on device, write, copy 'SRC/01.js' -> 'DST/01.js'`; no unfinished file |
| source gone before the copy | `ENOENT: no such file or directory, copyfile 'SRC/02.js' -> 'DST/02.js'`; no unfinished file | `ENOENT: no such file or directory, lstat 'SRC/02.js'`; no unfinished file |
| source gone once the target exists | `ENOENT: no such file or directory, copyfile 'SRC/02.js' -> 'DST/02.js'`; no unfinished file | copied |
| mode to correct, refused | `EPERM: operation not permitted, copyfile 'SRC/02.js' -> 'DST/02.js'`; no unfinished file | `EPERM: operation not permitted, fchmod, copy 'SRC/02.js' -> 'DST/02.js'`; no unfinished file |
| first write fails once (EIO), then works | `EIO: i/o error, write`; no unfinished file | `EIO: i/o error, write, copy 'SRC/02.js' -> 'DST/02.js'`; no unfinished file |

- Both builds report the first error and remove the unfinished file, unless deleting is refused. A file that was at the target before is never removed by the direct write: it stops there and leaves that file to Node's copy (unit test).
- After a failure that passes, both builds stop. An earlier version of this PR copied the file a second time and succeeded there. Nobody produced such a failure on a real NFS.
- On a full disk on NFS 4.1 this PR also ends with `ENOSPC`. With an unreadable source, an existing target, a setgid file and a file of another group, both builds give the same output, also for `fs.promises.cp` and the copy worker (section 7).
- When a copy fails and its folder cannot be removed either (both injected into Doctor), the base shows only `EACCES: permission denied, rm ...`. The error of this PR names both reasons. A first Doctor run makes 28 plugin copies, and each was made to fail once: 9 of them with `415552d25ce`, whose code for this is that of the head, the other 19 only with an earlier build patched to carry the same error code. The failed copy is named for all 28; for 24 to 27 Doctor shortens the line, so the refused removal is cut off. For the two that load a plugin (19 and 28), Doctor adds `free space on the filesystem used by the plugin load and rerun Doctor`; for the other 26 it does not. Section 9 has these 9 and 6 of the base.

- 18 kinds of file, among them special mode bits, another group, an owner that cannot be set, empty and sparse files, were copied by both builds with two umasks. Content, mode, owner, group, size, links, extended attributes and ACLs are equal on NFS 4.1, ext4 and btrfs. On NFS 4.1 the access time of a file written directly and the modification time of an empty one are new; the base keeps them.
- `pluginSourceStatIdentity` (`plugin-source-file.ts`) and `sameOpenedFileMetadata` (`plugin-runtime-artifact-fingerprint.ts`) can check such a copy by its modification time. Both compare a file with an earlier look at the same file, never a copy with its source.

## Upgrade

From the published 2026.12.22 with six plugins, the repository's `published-upgrade-survivor` lane passes. In a second test, `openclaw update`, a Gateway start and `openclaw doctor --fix` twice exit 0 and the plugins stay enabled and loaded. There the version number of this build was raised from 2026.12.21 to 2026.12.23, because an OpenClaw older than the plugins does not load them (section 13 of after.txt).

## Not covered

- An NFS server on another machine.
- A whole Doctor run on a disk that fills up; only the copy step was run.
- `f9d05864f3f` on the disk that waits, any timing of the head itself, and a second Doctor run or a Gateway start on the disk that waits.
- A write on a real NFS that fails once and would then succeed.
- NFS 3 and 4.0, which only a unit test with a simulated mount table reaches.
- macOS, and Doctor on Windows or on Bun.

## Full output

Every run: [before.txt](https://raw.githubusercontent.com/masatohoshino/openclaw/proof-assets/20261224-issue-230161/before.txt) (base) and [after.txt](https://raw.githubusercontent.com/masatohoshino/openclaw/proof-assets/20261224-issue-230161/after.txt) (this PR). Scripts and the rule for the runs: [workload.txt](https://raw.githubusercontent.com/masatohoshino/openclaw/proof-assets/20261224-issue-230161/workload.txt).
