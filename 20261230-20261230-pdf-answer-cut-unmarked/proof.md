# Proof

Head: `84c64fef4f5ed3effa2413ac338c629c3326288e`. The runs were made at `528f0d81ffaac197ee35caa214db334e84654945`; since then one test case changed and no production code. Base: `main` at `c48eb85f800ea10fa2276562f9b13bf63a2de137`.

Both sides were built from source and run on one Linux machine with `openclaw agent --local`, each run with its own state and only the `pdf` tool allowed. A recorder between OpenClaw and the model provider passed everything through and noted why each answer ended. Every conversation: [before.txt](before.txt), [after.txt](after.txt).

The PDF is a made-up handbook: 12 pages, 132 numbered paragraphs.

> Call the pdf tool with pdf "handbook-12p.pdf" and the prompt "Translate the whole document into German. Keep every paragraph with its number. Output only the translation." When you have the text, do not repeat it. Tell me how many paragraphs the handbook has and quote the last one in German.

## Text extraction

Assistant: `nvidia/nemotron-3.5-super-vl:free` through OpenRouter. The number is what the assistant told the person; 132 is right.

| PDF model | main | this pull request |
| --- | --- | --- |
| `particle-ai/particle-1:free` | 35 | 132 |
| `particle-ai/particle-1:free` | 45 | 132 |
| `particle-ai/particle-1:free` | 132, the model noticed the broken sentence | 132 |
| `qwen2.5:7b` (Ollama) | 132, the model noticed the broken sentence | 132 |

The runs were made in pairs, before and after in turn. The free PDF model often refused a request because of its rate limit; those errors are in the output, and the assistant tried again on both sides.

## Direct path (Anthropic Messages API)

Same assistant and request, two runs on each side. The answer was 132 in all four: here too the text broke off inside a sentence, and on `main` the model noticed that by itself. What changed is the tool result. All three cut answers of this pull request start with the notice, none of the five on `main` does.

The assistant tried `pages` first in all four of these runs, which this path refuses on both sides, and then asked for a part in `prompt`.

There was no account for Anthropic or Google. For these runs the Anthropic base URL pointed at OpenRouter's endpoint for the same API, which answered with `nvidia/nemotron-3.5-super-vl:free`. That model takes no PDF there, so the recorder replaced the PDF in the request with its text and switched the model's reasoning off. The answers, the limit of 4,096 tokens and `stop_reason: "max_tokens"` came from that endpoint. The Google path has unit tests only.

## The notice and the end reason

In every successful tool result listed at the top of the two files, the notice is there exactly when the provider reported the limit (`length` or `max_tokens`) and this pull request was running. Answers that ended normally carry none.

## When the cut falls at the end of a sentence

There the text itself gives no hint. A recorded conversation was used, with a transcription cut cleanly after paragraph 60, and only the assistant's next step was asked of `nvidia/nemotron-3.5-super-vl:free`, five times each:

| Tool result | Next step |
| --- | --- |
| without the notice | "60 paragraphs", 5 of 5 |
| with the notice above the text | calls the tool again for later pages, 3 of 5; "60 paragraphs", 2 of 5 |

This is a replay of one step, not a whole run. The three calls used `pages`, which the direct path refuses; in the full runs on that path the assistant then went on with `prompt`. All ten answers: [replay.txt](replay.txt). An earlier replay, three times each, came out 3 of 3 against 3 of 3, but its output was not kept, so it is not counted.

## Other runs

Made while the steps were being worked out, with a transcription instead of a translation; all are in the two files.

| Run | Version | Told to the person |
| --- | --- | --- |
| `qwen2.5:7b` for both, text extraction | main | 77 |
| the same, 2 runs | 2026.12.23 from npm | 80, 80 |
| `qwen2.5:7b` as the assistant, direct path | main | 75 |
| the same, 2 runs | this pull request | 79, 79: the notice was there and was ignored |
| `particle-ai/particle-1:free` for both, text extraction | main | 132, the model noticed the broken sentence |
| direct path and text extraction, a model that reasons, 1 run each | this pull request | error, no text: the reasoning used the whole limit |

## Not covered

- An assistant model can ignore the notice. Besides the two `qwen2.5:7b` runs above and the 2 of 5 in the replay, `qwen2.5:14b` ignored it in a replay of one step: wrong in 2 of 2, as without it (replay.txt).
- When the reasoning spends the whole limit before any text is written, the tool reports an error ("returned no text"), as on `main`. This pull request does not change that.
- The real Anthropic and Google services.
- The `image` tool. From the code, it also asks for 4,096 output tokens and returns a cut answer without a notice; that was not run, and this pull request does not change it.
