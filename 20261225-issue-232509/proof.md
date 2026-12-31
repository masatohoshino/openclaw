# Proof

Tested on Linux with Node 24. Base: `main` at `4a4631da94d`. This PR: built at `a0825eae7e4`.

Real: a built Gateway in its own container and home, the web chat in Chrome, Claude Code 2.1.358 started by OpenClaw, the model `anthropic/claude-opus-5-6`, Telegram. Scripted: the model in the sub-agent run and in the cut-off runs, where the real Claude Code talked to a local server. The files in the "photo backup" are lists made for the test.

The request: check a photo backup with a script, three steps of about ten seconds. During the first step a second message asks: "By the way, does the backup include the videos too? Tell me in three or four sentences what you have seen so far, then carry on." Claude decides by itself whether it answers in a normal text block or in a note, so the notes were counted in Claude Code's own session file and then looked up in the chat.

## Web chat

All runs on `main` and at the tested commit, in order. Earlier versions of this change had their own runs; they are not listed. "Shown" is the same while Claude works, after the job and after a reload. No note was shown twice.

| Run | Notes | Shown | What the notes said | What the reader saw instead or besides |
| --- | --- | --- | --- | --- |
| `main` 1 | 0 | 0 | – | Claude wrote only normal text. |
| `main` 2 | 1 | 0 | The script doesn't actually verify your backup: it waits 9 seconds and prints fixed messages, and I see no photos or year folders in /home/node/photos. I'm waiting for the 2022 run to finish before starting 2023. | The first reaction came in normal text ("Nothing to report yet"). The note was a warning about the script. The last line says it again in normal text. |
| `main` 3 | 1 | 0 | Not yet clear whether the backup counts videos: the 2022 count is still running with no numbers, so I'm checking count.sh to see what it counts while 2023 and 2024 wait their turn. | The answer came one step later in normal text. |
| `main` 4 | 1 | 0 | I can't yet tell if the backup includes videos, since I have no file listings; the 2022 count is still running and the 2023 and 2024 counts haven't started. I'm checking what count.sh actually counts to answer that. | The answer came two steps later in normal text. |
| `main` 5 | 2 | 0 | Whether the backup includes videos is still unknown, since `count.sh` hasn't yet shown which file types it counts. The 2022 count is still running with no output, and I'll read `count.sh` while it finishes before starting …<br>The script does check videos by counting .mp4 files alongside .jpg photos and matching the backup to the originals by name and size. I'm waiting on the 2022 result to see whether everything is really there. | Both replies to the question were hidden. Videos come up only with the results. |
| `main` 6, before.png | 2 | 0 | The 2022 count is still running with no totals yet, and 2023 and 2024 are waiting since you asked for one year at a time. I'm checking which file types `count.sh` includes, so I can tell whether the videos are counted.<br>The script does count .mp4 videos as well as .jpg photos, in both the originals and the backup. I'm waiting for the 2022 counts to see whether everything was backed up. | Both replies to the question were hidden. Videos come up only with the results. |
| this PR 1, after-new-run.png | 1 | 1 | I can't yet confirm the backup includes videos: the 2022 count is still running with no output, and 2023 and 2024 haven't started. I'm checking count.sh for video handling while 2022 finishes. | The answer came in normal text, as it would on `main`. |
| this PR 2 | 1 | 1 | Unclear yet whether the backup includes videos, since no file-type breakdown has appeared so far. The 2022 count is still running, and I'm reading count.sh to check video coverage while I wait. | The answer came in normal text, as it would on `main`. |

Runs 1 and 2 on `main` asked "By the way, does the backup include the videos too, and is there anything in it I should worry about so far?" and used an earlier script that printed fixed text.

`after.png` is the chat of run 6 on `main`, opened with this PR: both missing notes are there once, and every other text once, also after a reload. No model ran for that picture.

## Reasoning stays private

Claude Code set to send summarized reasoning (`--thinking-display summarized`):

| Run | Reasoning display in OpenClaw | Notes | Reasoning blocks |
| --- | --- | --- | --- |
| this PR | off | 1, shown once as text | 2, not shown |
| this PR | on | 1, shown once as text | 2, shown as reasoning |
| `main` | on | 1, not shown while Claude works, then as a thought | 3, shown as reasoning |

With summarized reasoning a note is only known once it is complete, so it streams as reasoning first. When one message holds several notes, each is shown (regression test with scripted output).

What Claude Code sends in its default mode, one job per model, recording only types, lengths and labels:

| Model | Reasoning blocks | of these with text | Notes | Notes the signature names as notes |
| --- | --- | --- | --- | --- |
| Opus 5.6 | 2 | 0 | 2 | 2 |
| Opus 5.5 | 4 | 0 | 1 | 1 |
| Opus 4.8 | 4 | 0 | 0 | – |
| Sonnet 5.6 | 4 | 0 | 1 | 1 |
| Haiku 5.5 | 5 | 0 | 0 | – |
| Haiku 4.5 | 5 | 0 | 0 | – |

The job with a seventh model, Sonnet 4.5, ended with an API error and gave no data. Anthropic does not document the signature as a way to recognize a note.

## Sub-agent (scripted model, real Claude Code)

A parent and a sub-agent each write one note and, with summarized reasoning, some reasoning. Reasoning display was on. On both builds the main chat shows nothing of the sub-agent's note or reasoning. The parent's note is a thought on `main` and text with this PR.

## Telegram

A second bot asked in a test group and recorded each message and edit it saw. The agent's `message` tool was off, and the request also asked for a report after each step. Lines that only repeat the text before are left out.

Before (`main`). Claude wrote 3 notes, among them "All 761 photos from 2023 made it into the backup, but only 19 of the 21 videos did". None appears:

```text
  8s new message  I'll load the shell tool first, then run the 2022 count.
 26s same message The script does check videos: it counts both jpg photos and mp4…differences. I'm collecting the 2022 result now.
 56s new message  For 2024, the backup has 76 of the 77 photos, and the only video is there. The missing photo is img_0044.jpg, about 2 MB. On your video question: yes, the backup includes videos, but two from 2023 are missing, vid_0007.mp4 and vid_0019.mp4 (about 98 MB each). All three counts are done and I haven't changed anything; the next step would be copying those three files into the backup, if you want that. Totals 2022–2024: 1,649 of 1,650 photos and 23 of 25 videos are in the backup, 3 files missing.
```

After (this PR). Claude wrote 4 notes. All 4 appear, shortened, in the progress message:

```text
  8s new message  I'll load the command tool first, then run the 2022 count.
 22s same message I can't confirm yet whether videos are included, since the 2022 count is still running with no output. I'm reading…
 26s same message The script counts both .mp4 videos and .jpg photos in the originals and backup, but it compares text lists of names and…
 31s same message The 2022 comparison matches: 812 photos and 3 videos in both the…ize differences. I'm running the 2023 count next.
 41s same message The 2023 backup is missing two of its 21 videos, vid_0007.mp4 and vid_0019.mp4, though all 761 photos are present. I'm…
 53s new message  2024 is missing one photo: img_0044.jpg (about 2 MB), so 76 of 77 photos are in the backup. Its single video is there. That was the last count, and I haven't changed or copied anything. On your video question: yes, the backup includes videos, but two from 2023 are missing, vid_0007.mp4 and vid_0019.mp4. The check compares lists of file names and sizes, so it doesn't prove that the files themselves open correctly. The next step would be to copy the three missing files into the backup and run the counts again. Totals 2022–2024: 1,649 of 1,650 photos and 23 of 25 videos are in the backup; 3 files are missing.
```

Three more runs on `main` with the `message` tool on had no notes: Claude answered in the group with that tool.

## A response that is cut off (scripted model, real Claude Code)

When a response stops at the token limit, its last block can be the sentence "This part of the response was interrupted before it finished." Claude Code then asks the model again by itself. Its output was fed to the stream parser of both builds. The result is the same: the sentence stays reasoning, and the reader sees only the rest of the answer.

## Not covered

- Discord and other channels, and a direct chat in Telegram.
- A real model in the sub-agent's place that writes notes. In one real run per build the sub-agent wrote none.
- The session browser for Claude Code sessions started outside OpenClaw has its own reader and still lists these notes as reasoning.
- The direct Anthropic API path on `main` turns every block with the note signature into text, so it can show the sentence about an interrupted response. That was read from the code, not run. This change does not touch that path.
