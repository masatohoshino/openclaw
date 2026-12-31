# Proof

Tested on Linux with Node 24. Base: `main` at `4a4631da94d`. This PR: built at `3c6d8adc868`.

Real: a built Gateway in its own container and home, the web chat in Chrome, Claude Code 2.1.358 started by OpenClaw, the model `anthropic/claude-opus-5-6`, Telegram. Scripted: the model in the sub-agent run, the cut-off runs, the runs with a model that ignores the display setting, the scheduled jobs, the older chat and, where marked, the runs with a reload during the job or a refused stream. There the real Claude Code talked to a local server. The files in the "photo backup" are lists made for the test.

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
| `main` 7, reload during the job | 1 | 0 | I can't tell yet whether the backup covers videos, since the file types counted aren't visible so far. The 2022 count is still running in a background session, and I'm holding 2023 and 2024 until it finishes; next I'm reading count.sh to check its file types. | The answer came one step later in normal text. |
| this PR 1, reload during the job | 1 | 1 | I can't yet tell if the backup includes videos, since I haven't checked the file listings or the script's logic. The 2022 count is still running, and I'll read count.sh next before resuming it. | The answer came two steps later in normal text, as it would on `main`. |
| this PR 2, reload during the job, after-new-run.png | 1 | 1 | I can't yet tell if the backup covers videos, since nothing so far shows which file types are counted. The 2022 count is still running, and I'll check `count.sh` for video coverage while I wait. | The answer came two steps later in normal text, as it would on `main`. |

In the three runs with a reload during the job, the page was reloaded while Claude still worked, after a note and at least one later text. Right after that reload, at the end of the job without another reload, and after a second reload, every normal text was there once, and each note as in the table.

Runs 1 and 2 on `main` asked "By the way, does the backup include the videos too, and is there anything in it I should worry about so far?" and used an earlier script that printed fixed text.

`after.png` is the chat of run 6 on `main`, opened with this PR: both missing notes are there once, and every other text once, also after a reload. No model ran for that picture.

### The same with a scripted model

A fixed order, to compare the builds: note, tool call, "Running 2023 next.", tool call, "Running 2024 now.", tool call, a pause, "The backup is complete." The web chat was reloaded in the pause. How often each was on the page:

| When | Build | Note | "Running 2023 next." | "Running 2024 now." | Answer |
| --- | --- | --- | --- | --- | --- |
| after the reload, Claude still working | `main` | 0 | 1 | 1 | – |
| | this PR | 1 | 1 | 1 | – |
| job ended, no other reload | `main` | 0 | 1 | 1 | 1 |
| | this PR | 1 | 1 | 1 | 1 |
| after another reload | `main` | 0 | 1 | 1 | 1 |
| | this PR | 1 | 1 | 1 | 1 |

An earlier version of this change showed the texts after a note twice after a reload during the job. A regression test covers that now.

## Reasoning stays private

Claude Code set to send summarized reasoning (`--thinking-display summarized`):

| Run | Reasoning display in OpenClaw | Notes | Reasoning blocks |
| --- | --- | --- | --- |
| this PR | off | 1, shown once as text | 2, not shown |
| this PR | on | 2, each shown once as text | 2, shown as reasoning |
| `main` | on | 1, not shown while Claude works, then as a thought | 3, shown as reasoning |

A note is only known once it is complete, so it streams as reasoning first. That was read from the parser output and the code, not captured in a chat.

### A model that ignores the display setting (scripted model, real Claude Code)

Claude Code asked for the display mode `updates`. The server answered with reasoning text anyway, once without a signature and once with a signature that names reasoning. Claude Code printed the label `updates` on both. The web chat, while Claude worked, after the job and after a reload:

| Reasoning display in OpenClaw | Signature | `main` | this PR |
| --- | --- | --- | --- |
| off | none | not shown | not shown |
| on | names reasoning | shown as reasoning after the job, not as chat text | the same |

Recordings of the real Claude Code with four model names (glm-5, deepseek-reasoner, claude-sonnet-4-5, claude-opus-5-6) and unsigned reasoning gave the same output on both builds.

### What the signature says

Thinking blocks with text and a signature from the real API, read with the function this PR uses (counts only, no text kept):

| Where | Display mode | Named a note | Not a note |
| --- | --- | --- | --- |
| live rows | `updates` | 10 | 0 |
| live rows | `summarized` | 2 | 5 |
| saved rows of the test runs | `updates` | 61 | 0 |
| saved rows of the test runs | `summarized` | 22 | 36 |
| saved rows of the test runs, refused stream | not recorded | 8 | 0 |
| saved rows of everyday work | `updates` | 5489 | 0 |

With `updates`, Anthropic leaves reasoning empty, so every block with text should be a note. The signature named all of them.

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

After (this PR). Claude wrote 4 notes. 3 appear, shortened, in the progress message. The second ("The check covers both jpg photos and mp4 videos …") was replaced by the next line before the message was updated:

```text
  7s new message  I'm loading the command runner first, then I'll start with 2022.
 20s same message Whether videos are counted is still unclear, and the 2022 count is running without output yet while 2023 and 2024 wait…
 25s same message The 2022 run seems to have finished already, so I'm collecting its result.
 29s same message 2022 checks out: 812 photos and 3 videos in both the…no differences in names or sizes. Moving on to 2023 now.
 39s same message The 2023 backup is missing vid_0007.mp4 and vid_0019.mp4 (19 of 21 videos present, all 761 photos there), and I've…
 50s new message  2024 is also missing something: 76 of its 77 photos are in the backup, along with its only video. The missing photo is img_0044.jpg, about 2 MB. … (the final answer, shortened here)
```

The progress message is updated about every 4 to 5 seconds. It holds one line, so what comes between two updates is not seen there. That happened to the second note here, and in runs of earlier versions of this change to one note and twice to a line of normal text.

Three more runs on `main` with the `message` tool on had no notes: Claude answered in the group with that tool.

## Scheduled jobs (scripted model, real Claude Code)

Five jobs per build: three in a session of their own, two in an existing chat. The reports went to a test channel. A job wrote "note, answer", "text, note, text, answer" or, without a note, "text, answer".

| | `main` | this PR |
| --- | --- | --- |
| report sent | the texts, no note | the same in all five |
| the job's session, opened afterwards | the texts, no note | the same texts, and each note once |

Only a reply in a chat asks for the notes while it runs; the last section names the turns that do not. Without that request the stream parser gave the same output as `main` for 70 made-up sequences of notes, texts and tool calls, byte for byte.

## A chat written by an older version (scripted model, real Claude Code)

OpenClaw 2026.10.35 saves a whole reply as one row: "Checking the backup.", a note and "The backup is complete." became "Checking the backup. … The backup is complete." The chat history leaves such a row out when the texts in Claude Code's own record add up to it. A note between them must not get in the way. Two sessions written by that version, then opened:

| | `main` | this PR |
| --- | --- | --- |
| each text | once | once |
| the note | missing | once |

Without the part of this PR that takes care of this, every text there stood twice. A regression test covers it. A chat without any note, written by 2026.10.35 or 2026.12.23, gives the same history on both builds, byte for byte.

## Stop and restart (scripted model, real Claude Code)

The job was interrupted after "text, note" and after "note, text". The counts are the same for both orders:

| | `main` | this PR |
| --- | --- | --- |
| web chat, Stop | text twice, note missing | text twice, note twice |
| web chat, Gateway restarted during the job | text once, note missing | text once, note once |
| test channel, stopped | text once, note missing | text once, note once |

After Stop in the web chat, the history holds Claude Code's own record and the saved stopped reply. That doubling is on `main` too, and a note now shares it.

## When the API refuses to stream

A streamed response gives every block its own row: none of 196,636 saved assistant rows from everyday work, written by Claude Code 2.1.323 to 2.1.358, held two blocks. When the API refuses the stream, Claude Code asks again for the whole message and saves all its blocks as one row. This PR reads a note only from a row of its own, so such a saved row is shown as on `main`. In 5,696 saved messages with a note, from everyday work and the test runs, none also held normal text:

| Session | `main` | this PR |
| --- | --- | --- |
| written by OpenClaw 2026.12.23, text and note in one saved row | text and answer once, note missing | the same |
| new job, scripted model, text and note in one response | text and answer once, note missing | text, note and answer once; the note stands before the text |
| new job, real model, every stream refused, a question sent during the job | all 8 texts twice, its note missing (one run) | 7 of 8 texts twice and the final answer once, its note once (one run) |

In a new job the note is there because Claude Code still prints one row per block while it works, and OpenClaw saves the note from that. The second line is a made-up case: in the real runs with a refused stream, no response held both a normal text and a note. Texts are doubled there on both builds; this PR does not change how the saved replies are matched in that case. The final answer stands once in the second run because it was alone in its saved row; in the run on `main` it shared the row with an empty reasoning block.

## A response that is cut off (scripted model, real Claude Code)

When a response stops at the token limit, its last block can be the sentence "This part of the response was interrupted before it finished." Claude Code then asks the model again by itself. Its output was fed to the stream parser of both builds. The result is the same: the sentence stays reasoning, and the reader sees only the rest of the answer.

## Not covered

- A question asked while Claude handles the result of a finished background command or sub-agent, when Claude answers in a note. As on `main`, the note is not shown while Claude works. It is in the web chat once the chat is opened again, and does not come in a channel. The same goes for a job that OpenClaw resumes after a Gateway restart. This was read from the code and checked in parts, not in one live run.
- Discord and other channels, and a direct chat in Telegram. The test channel is OpenClaw's own channel for tests, not a real messenger.
- A real model in the sub-agent's place that writes notes. In one real run per build the sub-agent wrote none.
- The session browser for Claude Code sessions started outside OpenClaw has its own reader and still lists these notes as reasoning.
- The direct Anthropic API path on `main` turns every block with the note signature into text, so it can show the sentence about an interrupted response. That was read from the code, not run. This change does not touch that path.
