# Proof

Head: `2b7423d300ec2c89cccb6979c5e98128ec9f2e09`. Base: `main` at `2110a99ac44e32433c1b6de4902bdb91c3fcf8a9`.

Both sides were built from source (`pnpm build`), packed, and run side by side on one Linux machine as isolated Gateways with their own state (Node 24.24, web chat sessions through the CLI). The packed files used the dependencies of the source checkout. The two tables below come from an earlier commit of this pull request (`bf2dd47d063`). After it, the answer to a direct call changed, and with it the code that settles a run. So the head was built and packed again (installed with npm, on the same machine) and checked again: the real model 4 of 4, 6 more sub-agents with the scripted model, and the direct call. That is at the end of [after.txt](after.txt).

What the person reads was taken from `chat.history`. A run counts as reported when the assistant writes about the sub-agent after it promised to. Every conversation: [before.txt](before.txt), [after.txt](after.txt).

## Real model

Ollama 0.40.21 with `qwen3.5:9b`, `agents.defaults.subagents.runTimeoutSeconds` set to 60, the runs one after another, before and after in turn.

> Call sessions_spawn with the task "Write a detailed 3000-word travel guide to Kyoto". Do not wait for it. Tell me when it is done or if it fails, and do not start it again.

| Run | main | this pull request |
| --- | --- | --- |
| 1 | nothing | told of the timeout |
| 2 | nothing | told of the timeout |
| 3 | nothing | told of the timeout |
| 4 | nothing | told of the timeout |

"Nothing" means that only the row "Task update saved." was added. The four conversations were read again at the end, 2 to 20 minutes after that row: still no report.

Two tools, `sessions_create` and `ask_user`, were switched off on both sides. In earlier tries this small model sometimes used them and started no sub-agent; those runs say nothing about the change and are not counted. In run 3 with the change, the model started a second sub-agent on its own, and that one was reported once too. At the head the same request was made four more times: told of the timeout in 4 of 4, one message each. In two of them the report came later than the 100 seconds that were watched, because the model was slow; it was found when the conversations were read again.

In runs 1 and 3 of the table the assistant wrote two messages after the timeout. Both belong to one turn: the Gateway handed over the timeout once, and the model wrote again after another tool call.

## Scripted model

A local OpenAI-compatible stand-in gives the same answers on both sides. The sub-agent gets a limit of 5 s and a job that takes 100 s or more.

| Case | main | this pull request |
| --- | --- | --- |
| One sub-agent, limit during a model answer | 0 of 5 reported | 5 of 5 |
| One sub-agent that had already written text and used a tool | 0 of 1 | 1 of 1 |
| Three at once, limit during a model answer | 1 of 3 | 3 of 3 |
| Three at once, limit during a command | 1 of 3 | 3 of 3 |
| The assistant is still working when the limit is reached | 0 of 1 | 1 of 1 |
| The assistant waits with `sessions_yield` | woken 65 s after the message | answer after 30 s |
| The sub-agent finishes (two at once) | 2 of 2 | 2 of 2 |
| The sub-agent fails (two at once) | 2 of 2 | 2 of 2 |
| The assistant waits, the sub-agent finishes | 1 of 1 | 1 of 1 |

Every reported sub-agent was handed to the assistant once. After the change the assistant was given the status `timed out` in all cases with a limit. On `main` the two that came through said `failed`. How often each status was given to the assistant, counted in the requests that reached the scripted model, for the ten conversations with two or three at once:

```text
main                4  status: failed          (2 of them from the sub-agents that really failed)
                    2  status: completed; ready for parent review
this pull request   6  status: timed out
                    2  status: failed
                    2  status: completed; ready for parent review
```

11 of the silent conversations on `main` were read again 3 to 14 minutes later: still no report.

## Published versions

Same scripted model, npm packages in Debian 12 containers, one sub-agent, limit 5 s.

| Version | Reported |
| --- | --- |
| 2026.12.20 | 3 of 3, `timed out` |
| 2026.12.23 | 0 of 3 |

## A direct Gateway call

`openclaw gateway call agent --expect-final` with `lane: "subagent"` and `timeout: 5`, scripted model:

| Version | Exit code | Answer |
| --- | --- | --- |
| 2026.12.20 | 0 | `status: "timeout"`, `summary: "aborted"` |
| 2026.12.23 | 1 | error `Subagent run timed out \| 23` |
| this pull request | 1 | error `Subagent run timed out` |

One call each for the published versions; four at the head of this pull request, two with `--json` and two without. The exit code stays as in the current release. `23` was the numeric code of the exception. The Gateway now records the run as `timeout` (read with `agent.wait` after each call); that record is what the report to the assistant uses.

Without `lane`, both published versions and this pull request answer `status: "timeout"` with exit code 0 (one call each).

## Why the report was dropped

Measured on 2026.12.23 with added log lines, two sub-agents, the same order in both:

1. At the limit: the sub-agent is recorded as failed (`Subagent run timed out`).
2. 15 seconds later the run's end event replaces that with "timed out".
3. The report prepared for the first record is found out of date and dropped.

## Not covered

- Other models and providers. One small local model was used.
- Command-line backends such as Claude CLI were not run for real. In the regression test the CLI runner is a mock, with one model and across a fallback; no process is started.
- Delivery to a chat channel was not observed. All runs used web chat sessions.
