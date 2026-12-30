# How it was run

Base: `main` at c48eb85f800. Head: this pull request at `b4746ecbc159e9371ffb079d940a493ecbc4e22e`. Both built from source and started as `node openclaw.mjs`, Ubuntu 24.04 (WSL2), Node 24.22.1.

- The real wizard ran in a pseudo-terminal. A script waited for each prompt and typed the keys.
- Each case had its own empty home directory and config. Paths in the output are shortened to `~`.
- Tokens, app secrets and saved credentials are made up; no real channel account was involved.

| Case | Config | Command and steps | Before | After |
| --- | --- | --- | --- | --- |
| remove | Discord, one server with 30 channel rules | `openclaw configure --section channels`: Remove channel config > Discord > Yes | refused | removed |
| remove, from the menu | same | `openclaw configure`: Local > Channels > Remove channel config > Discord > Yes > Done | refused | removed |
| declined | same | `openclaw configure --section channels`: Remove channel config > Discord > No > Done | kept | kept |
| a second channel added while the wizard is open | same | remove; while "Delete Discord configuration ...?" is open, a second terminal runs `openclaw config set` for `channels.slack`, `channels.defaults` and `plugins.entries.telegram`; then Yes | refused | Discord removed, all three kept |
| the same, with a small Discord config | Discord without channel rules | the same | Discord, Slack and `channels.defaults` gone | Discord removed, all three kept |
| a syntax error in the file while the wizard is open | Discord, 30 channel rules | remove; while the question is open, the file is saved with `agents`, `logging` and an extra comma; then Yes | refused, file unchanged | refused, file unchanged |
| channels and health together | same | `openclaw configure --section channels --section health`: Local, then remove; no Gateway was running | refused | removed; the health check then reports that it failed |
| two sections, with a changed web answer | same | `openclaw configure --section web --section channels`: web search No, web fetch Yes (neither was in the file), then remove | refused | refused, on purpose |
| `gateway.mode: remote` saved by another process while the wizard is open | same, without `gateway.mode` | `openclaw configure`: Local > Channels > remove; while the question is open, another process saves `gateway.mode: "remote"`; then Yes | refused, `remote` kept | refused, `remote` kept |
| delete config, one of three Feishu accounts | Feishu `default`, `work` (30 group rules) and `shop` | `openclaw configure --section channels`: Add or update channels > Feishu > Delete config > default > Yes > Finished | refused | refused, on purpose |
| Gateway running | Discord turned off, 30 channel rules | remove, with a Gateway running on the same config; then restart the Gateway | refused | removed, stays removed |

The Feishu case names one account, but the rejected save had none of the three left (https://github.com/openclaw/openclaw/issues/228852). That is why Delete config keeps the size check.

The published 2026.12.23 (npm, Debian 12 container) refused "remove" in the same way (`size-drop:7908->1835`).

Other changes to the file while the question is open, run in the same way with the large Discord config:

| The file becomes | Before | After |
| --- | --- | --- |
| cut off in the middle; one big array; `channels` as a string or an array; a `$include` to a missing file; an unknown key; not readable | refused, file unchanged | refused, file unchanged |
| empty; `channels: null` | saved over it | refused, file unchanged |
| a shorter valid config | saved | saved; a Slack entry in it is kept (before: gone) |
| deleted | created with what the wizard saves | the same |
| valid, with a `$include` for `tools` | refused | Discord removed, the `$include` kept |

Which saves may shrink the file, with the large Discord config and a confirmed removal:

| Run | Before | After |
| --- | --- | --- |
| menu, `gateway.mode` is `local`; `--section channels` alone, with `gateway.mode` unset, `local` or `remote` | refused | removed |
| `--section channels` alone or with `health`; `remote` is saved meanwhile | refused | removed, `remote` kept |
| `--section web --section channels`, the web answers are the ones in the file | refused | removed |
| the same, one web answer is different | refused | refused |
| menu, `gateway.mode` unset or `remote`, answer Local | refused | refused |
| a config that also has models, an environment variable and a `$include` | refused | removed, the rest kept |

With a syntax error saved while the question is open, the runs of the first five rows leave the file unchanged on both sides. With a small Discord config and a changed web answer, the file with the syntax error is saved over on both sides.

In one visit to the menu, Discord was removed and saved, and Delete config of the Feishu `default` account after it was refused; the other two accounts stayed. This was run on the pull request only.

After the last channel is removed, the file has no `channels` key, as on `main` after a small removal. With Matrix as the last channel and saved Matrix credentials, `openclaw doctor --non-interactive` and `openclaw config get channels` said the same on both sides after the removal. A `channels: {}` that was in the file before stays.

Not run: `--section daemon`, and `--section` combinations other than channels with web or health.
