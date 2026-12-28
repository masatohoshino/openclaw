# Proof

Tested at `97dba973aa51d3055692f835140bdd7281419e86` (base `upstream/main` `5980525d833ee28d3ccc99cf803920afa7157f84`).

Both builds were packed from source and installed with npm. The times, requests and memory come from the real `openclaw doctor --fix --non-interactive --yes` or a real `openclaw gateway`, with six official plugins 2026.12.21 (acpx, brave, discord, feishu, perplexity, slack), Node 24.24.0 and HOME on NFS. The number of copied files was counted with HOME on a local disk, and the checks of failed copies and of what a copied file keeps come from scripts that call the copy step directly. The NFS server is the Linux 6.12.122 kernel server with a `sync` export on ext4; server and client share one Debian 13 virtual machine. The model provider is a mock. The network latency of a separate server is missing.

## First Doctor run on NFS 4.1

Before (base `5980525d833`), quiet host, disk that waits until each write is stored:

```text
$ openclaw doctor --fix --non-interactive --yes
...
—  Doctor complete.
...
rc=0 start=1798395633.146035960 last=1609.48 end=1718.11 cpu_user=83.64 cpu_sys=65.05 maxrss_kb=1815196 vm_cpu=303.64
```

After (this PR), same virtual machine, same steps:

```text
$ openclaw doctor --fix --non-interactive --yes
...
—  Doctor complete.
...
rc=0 start=1798394481.667042614 last=1057.93 end=1133.39 cpu_user=80.14 cpu_sys=55.56 maxrss_kb=1813884 vm_cpu=260.12
```

Observed result: `rc` is Doctor's exit code, `last` the time in seconds until its last output (−34.3%) and `end` until it exits (−34.0%). The exit code is 0 on both sides.

Messages that both builds print: in every Doctor run on NFS counted here, `Doctor could not complete Database engines` and `Doctor could not complete SQLite database size`, because the cleanup of a temporary database copy failed; in every run on the disk that waits, also that plugins are slow to stop and that Doctor is still alive after its last step.

One difference: in the run with this PR shown here, Doctor gave up waiting for two of its own cleanup steps after 5 seconds each, the deletion of temporary database copies (`sqlite-snapshots`) and the unloading of the plugins (`plugin-registration-resources`). The other two runs with this PR and the three of the base on this disk did not. An earlier build of main gave up on the plugins in one run on the other disk; giving up on the database copies was seen only with this PR, in this one of three runs. No cause in this change was found, but it changes the timing of Doctor, and an effect of that cannot be excluded.

All pairs that were run:

| Disk | Host | First | Base | This PR | Time | Requests, base | Requests, this PR | Requests | Load of the host, base / this PR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| waits for each write | quiet | this PR | 1,718 s | 1,133 s | −34.0% | 1,897,498 | 1,641,188 | −13.5% | 1.8 / 2.1 |
| waits for each write | busy | base | 2,673 s | 1,655 s | −38.1% | 1,923,680 | 1,656,078 | −13.9% | 6.3 / 7.8 |
| waits for each write | busy | this PR | 2,129 s | 1,548 s | −27.3% | 1,935,813 | 1,646,602 | −14.9% | 4.4 / 5.5 |
| ignores flushes | quiet | this PR | 142.3 s | 126.3 s | −11.3% | 1,836,982 | 1,572,961 | −14.4% | 4.4 / 4.1 |
| ignores flushes | quiet | base | 143.2 s | 124.7 s | −12.9% | 1,843,041 | 1,571,255 | −14.7% | 3.9 / 4.2 |
| ignores flushes | busy | base | 169.1 s | 144.7 s | −14.4% | 1,879,406 | 1,569,061 | −16.5% | 6.2 / 6.5 |

- Each pair ran in a new virtual machine, after two Doctor runs that are not counted, one run at a time, each on a fresh copy of the same HOME with empty caches.
- Quiet means that the mean one-minute load of the host was at most 5.0 in both runs and differed by at most 1.5. This limit, and that only quiet pairs decide about time, was written down before the quiet pairs ran. There is one quiet pair on the disk that waits.
- The saved requests are SETATTR: 365,786 to 181,196 in the median of the two quiet pairs on the disk that ignores flushes.

## Peak memory of the first Doctor run

| Where | Base | This PR | Change |
| --- | --- | --- | --- |
| NFS 4.1, ignores flushes, two quiet pairs, median | 1,868 MB | 1,898 MB | +1.6%, higher in both |
| the same with the busy pair, median of three | 1,881 MB | 1,904 MB | +1.2%, higher in all three |
| NFS 4.1, waits for each write, three pairs, median | 1,773 MB | 1,771 MB | −0.1% |
| NFS 4.2, one pair | 1,869 MB | 2,035 MB | +8.9% |

## Other runs

Disk that ignores flushes. Second Doctor run and Gateway: median of two quiet pairs, but one of the second Doctor runs had a load of 5.2, just above the limit.

| Run | Base | This PR | Requests |
| --- | --- | --- | --- |
| Second Doctor run, NFS 4.1 | 132.2 s | 115.3 s | −15.8% |
| Gateway, first start until ready | 43.2 s | 43.1 s | −1.7% |
| Gateway, second start until ready | 32.4 s | 32.3 s | +0.1% |
| Gateway, third start until ready | 32.2 s | 32.0 s | −0.1% |
| Gateway, stop after the first, second and third start | 3.10, 2.74, 3.07 s | 3.15, 2.79, 3.11 s | |
| First Doctor run, NFS 4.2, one pair | 141.0 s | 139.7 s | +0.7% |
| Second Doctor run, NFS 4.2, one pair | 131.7 s | 131.0 s | −0.3% |

On NFS 4.2 the server still copies the files: 43,548 COPY requests and 199 MB written in the first Doctor run, on the base and with this PR. The second run used 69.8 instead of 69.5 s of CPU time.

Two goals set before the runs were missed: 18% fewer requests for the first Doctor run (14.6% in the median of the two quiet pairs, 14.4% on the disk that waits) and 10% for the first Gateway start (1.7%).

## Which copies are affected

Counted with the base on a local disk. Only the copies made with `fs.cpSync` can be written directly, and only on NFS before 4.2.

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

- On NFS 4.1 with a full disk, a source file that cannot be read, a file that already exists or a file of another group, both builds print the same error and leave the same files (section 6 of before.txt and after.txt).
- 18 kinds of file, among them special mode bits, another group, an owner that cannot be set, empty and sparse files, were copied by both builds with two umasks. Content, mode, owner, group, size, links, extended attributes and ACLs are equal on NFS 4.1, ext4 and btrfs. On NFS 4.1 the access time of a file written directly and the modification time of an empty one are new; the base keeps them.
- `pluginSourceStatIdentity` (`plugin-source-file.ts`) and `sameOpenedFileMetadata` (`plugin-runtime-artifact-fingerprint.ts`) can check such a copy by its modification time. Both compare a file with an earlier look at the same file, never a copy with its source.

## Upgrade

From the published 2026.12.22 with six plugins, the repository's `published-upgrade-survivor` lane passes. In a second test, `openclaw update`, a Gateway start and `openclaw doctor --fix` twice exit 0 and the plugins stay enabled and loaded. There the version number of this build was raised from 2026.12.21 to 2026.12.23, because an OpenClaw older than the plugins does not load them (section 10 of after.txt).

## Not covered

- An NFS server on another machine.
- A whole Doctor run on a disk that fills up; only the copy step was run.
- A second Doctor run or a Gateway start on the disk that waits.
- NFS 3 and 4.0, which only a unit test with a simulated mount table reaches.
- macOS, and Doctor on Windows or on Bun.

## Full output

Every run: [before.txt](https://raw.githubusercontent.com/masatohoshino/openclaw/proof-assets/20261224-issue-230161/before.txt) (base) and [after.txt](https://raw.githubusercontent.com/masatohoshino/openclaw/proof-assets/20261224-issue-230161/after.txt) (this PR). Scripts and the rule for the runs: [workload.txt](https://raw.githubusercontent.com/masatohoshino/openclaw/proof-assets/20261224-issue-230161/workload.txt).
