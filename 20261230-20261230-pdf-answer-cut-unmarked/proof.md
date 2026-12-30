# Proof

Head: `be22e332e10901712bdd6c71308e11417540e9c9`. The runs were made at `5ff6160167ab888b58a1f11bd7bcd128f7810d72`; only `docs/tools/pdf.md` changed since. Base: `main` at `c48eb85f800ea10fa2276562f9b13bf63a2de137`.

Both sides were built from source and run on one Linux machine with `openclaw agent --local`, each run with its own state and only the `pdf` tool allowed. Every run in after.txt comes from one build of `5ff6160167a` (`openclaw --version`: `OpenClaw 2026.12.23 (5ff6160)`). A recorder between OpenClaw and the model provider passed everything through unchanged and noted why each answer ended. Every conversation: [before.txt](before.txt), [after.txt](after.txt).

The PDFs are made up: a handbook with 12 pages and 132 numbered paragraphs, and a short one with 16 paragraphs.

> Call the pdf tool with pdf "handbook-12p.pdf" and the prompt "Translate the whole document into German. Keep every paragraph with its number. Output only the translation." When you have the text, do not repeat it. Tell me how many paragraphs the handbook has and quote the last one in German.

## Anthropic and Google, the PDF sent as a document

`api.anthropic.com` (Messages API) with `claude-haiku-4-5`, and `generativelanguage.googleapis.com` (`generateContent`) with `gemini-3.5-flash-lite`. The same model was the assistant and the PDF model.

| Request | Provider's reason | main | this pull request |
| --- | --- | --- | --- |
| Anthropic, 12 pages | `stop_reason: max_tokens`, 4,096 tokens | no notice, 3 of 3 | notice, 3 of 3 |
| Anthropic, short handbook | `stop_reason: end_turn` | not run | no notice |
| Google, 12 pages into ten languages | `finishReason: MAX_TOKENS`, 65,532 tokens | no notice | notice |
| Google, short handbook | `finishReason: STOP` | not run | no notice |

OpenClaw sends no output limit when it gives the PDF to Google directly, so that request asks for ten translations to reach the model's own limit of 65,536 tokens. It also asks the assistant to check with the person before a second call, because one answer takes almost two minutes.

What the assistant told the person about the 12-page handbook on Anthropic (132 is right):

| Run | main | this pull request |
| --- | --- | --- |
| 1 | 45 | at least 46, says that the answer is partial |
| 2 | 46 | 132, after two more calls that named the paragraphs in `prompt` and left out `pages` |
| 3 | 45 | 46: the notice was there and was ignored |

On `main` the assistant remarked each time that the last paragraph looked cut off, and still gave the wrong number as the answer.

On Google the assistant noticed the cut by itself on `main` too. There it counted French, Polish and Swedish among the translations it had received; with the notice it said that only German is complete.

## Text extraction

Assistant: `nvidia/nemotron-3.5-super-vl:free` through OpenRouter.

| PDF model | main | this pull request |
| --- | --- | --- |
| `particle-ai/particle-1:free` | 35 | 132 |
| `particle-ai/particle-1:free` | 45 | 132 |
| `particle-ai/particle-1:free` | 132, the model noticed the broken sentence | 132 |
| `qwen2.5:7b` (Ollama) | 132, the model noticed the broken sentence | 132 |

All cut answers of this pull request start with the notice, and no complete one does. The free PDF model often refused a request because of its rate limit; those errors are in the output.

The right number does not mean that the assistant read everything. In the second and third run it skipped parts of the handbook after the cut. In the third it then said that it had "the full German translation across all 12 pages", which was not so: paragraphs 20 to 99 were never in a result.

## When the cut falls at the end of a sentence

There the text itself gives no hint. A recorded conversation was used, with a transcription cut cleanly after paragraph 60, and only the assistant's next step was asked:

| Assistant model | without the notice | with the notice above the text |
| --- | --- | --- |
| `nvidia/nemotron-3.5-super-vl:free` | "60 paragraphs", 5 of 5 | calls the tool again for later pages, 4 of 5; "60 paragraphs", 1 of 5 |
| `qwen2.5:14b` (Ollama) | "60 paragraphs", 3 of 3 | "60 paragraphs", 3 of 3 |

This is a replay of one step, not a whole run. All answers: [replay.txt](replay.txt).

## Not covered

- An assistant model can ignore the notice, as the third Anthropic run and the replay show. A whole run with `qwen2.5:7b` for both roles, a transcription, ended with "80 paragraphs" although the notice was there; without it the same request gave 77 on `main` and 80 twice on 2026.12.23.
- When Anthropic reads the PDF directly, it can also end an answer because the model's context window is full (`model_context_window_exceeded`). That is not proven here and not part of this change; such an answer still comes without a notice, as on `main`.
- When the reasoning of a model spends the whole limit before any text is written, the tool reports an error ("returned no text"), as on `main`.
- The `image` tool. From the code, it also asks for 4,096 output tokens and returns a cut answer without a notice; that was not run, and this pull request does not change it.
