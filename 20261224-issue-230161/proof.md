# Proof

The head of this PR is `38fd1e6d37928b9c3548073655a0c7a486073bbd` (base `upstream/main` `5980525d833ee28d3ccc99cf803920afa7157f84`). The unit tests ran on it. The measurements ran on two versions before it:

| Version | Measured with it | What the next version changed |
| --- | --- | --- |
| `97dba973aa5` | the Doctor pairs, except the last one; NFS 4.2 | Only Doctor writes files directly, no longer the Gateway. Node copies a file again when its direct write fails. The error names both reasons when a plugin copy fails and cannot be removed. |
| `f9d05864f3f` | the last Doctor pair, the Gateway starts, failed copies, what a copied file keeps, the upgrade | When a direct write has failed and the mode of the unfinished file cannot be changed, Node's copy still runs. |

In Doctor both measured versions write the same files directly: 59,405, with 920 left to Node, counted with every mount shown as NFS 4.1 (section 10 of after.txt). What the head changes runs only after a failed write. Below, "this PR" is the version a part names.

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
| NFS 4.2, one pair | 1,869 MiB | 2,035 MiB | +8.9% |

## Other runs

Disk that ignores flushes. The Doctor runs in the first, third and fourth row are `97dba973aa5`, the others `f9d05864f3f`. The first row is the median of two quiet pairs, but one of its runs had a load of 5.2, just above the limit; so had one run in the second row, with 5.1.

| Run | Base | This PR | Requests |
| --- | --- | --- | --- |
| Second Doctor run, NFS 4.1 | 132.2 s | 115.3 s | −15.8% |
| Second Doctor run, NFS 4.1, `f9d05864f3f`, one pair | 134.4 s | 117.5 s | −15.1% |
| First Doctor run, NFS 4.2, one pair | 141.0 s | 139.7 s | +0.7% |
| Second Doctor run, NFS 4.2, one pair | 131.7 s | 131.0 s | −0.3% |
| Gateway, first start until ready, median of three pairs | 49.9 s | 56.8 s | −1.2% |
| Gateway, second start until ready, median of three pairs | 49.0 s | 35.2 s | −0.8% |
| Gateway, third start until ready, median of three pairs | 41.8 s | 44.7 s | +0.3% |

The requests of the first Doctor run on NFS 4.2 rose from 1,814,647 to 1,828,117. Its second run used 0.4% more CPU time (69.5 to 69.8 s) and 0.4% more memory (1,961 to 1,968 MiB). All medians, also the small ones that are worse and not named here, are in section 13 of after.txt.

The three Gateway pairs ran beside other work, with a load of 2.0 to 8.1, and the same build varied by up to 23 seconds. The first start was slower with this PR in all three (49.9 to 56.8 s, 51.4 to 54.7 s, 48.0 to 57.4 s), the second faster in all three, the third slower in one (35.6 to 49.8 s) and faster in two (41.8 to 35.7 s, 58.7 to 44.7 s), which makes its median 2.9 s higher. So 12 first starts followed on a quiet host, in turn in one virtual machine, with the base installed a second time as a control. The rule for them was written before.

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

- On NFS 4.1 with a full disk, a source file that cannot be read, a file that already exists or a file of another group, both builds print the same error and leave the same files (section 7 of before.txt and after.txt).
- When the disk is full and the unfinished file cannot be deleted either, both builds report the full disk and leave the same files, the unfinished one among them (section 8). Both ran under the same condition: a small library refused every deletion in that folder. `97dba973aa5` reported only that the file could not be deleted.
- When the direct write fails and the mode of the unfinished file cannot be changed, Node's copy runs all the same (a unit test at the head). One corner stays different from the base: if the source is also read-only, so is the unfinished file, and Node then reports that it may not write it, not the first reason.
- When a copy fails and its folder cannot be removed, the error now names both reasons; the base names only the second. A unit test covers this, and the base fails it.
- 18 kinds of file, among them special mode bits, another group, an owner that cannot be set, empty and sparse files, were copied by both builds with two umasks. Content, mode, owner, group, size, links, extended attributes and ACLs are equal on NFS 4.1, ext4 and btrfs. On NFS 4.1 the access time of a file written directly and the modification time of an empty one are new; the base keeps them.
- `pluginSourceStatIdentity` (`plugin-source-file.ts`) and `sameOpenedFileMetadata` (`plugin-runtime-artifact-fingerprint.ts`) can check such a copy by its modification time. Both compare a file with an earlier look at the same file, never a copy with its source.

## Upgrade

From the published 2026.12.22 with six plugins, the repository's `published-upgrade-survivor` lane passes. In a second test, `openclaw update`, a Gateway start and `openclaw doctor --fix` twice exit 0 and the plugins stay enabled and loaded. There the version number of this build was raised from 2026.12.21 to 2026.12.23, because an OpenClaw older than the plugins does not load them (section 12 of after.txt).

## Not covered

- An NFS server on another machine.
- A whole Doctor run on a disk that fills up; only the copy step was run.
- `f9d05864f3f` and the head on the disk that waits and on NFS 4.2, any timing of the head itself, and a second Doctor run or a Gateway start on the disk that waits.
- NFS 3 and 4.0, which only a unit test with a simulated mount table reaches.
- macOS, and Doctor on Windows or on Bun.

## Full output

Every run: [before.txt](https://raw.githubusercontent.com/masatohoshino/openclaw/proof-assets/20261224-issue-230161/before.txt) (base) and [after.txt](https://raw.githubusercontent.com/masatohoshino/openclaw/proof-assets/20261224-issue-230161/after.txt) (this PR). Scripts and the rule for the runs: [workload.txt](https://raw.githubusercontent.com/masatohoshino/openclaw/proof-assets/20261224-issue-230161/workload.txt).
