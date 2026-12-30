# How it was run

Base: `main` at c48eb85f800. Head: this pull request at `bad1ae5797e5ad19485e0f485c4a2813ed36afa8`. Both built from source and started as `node openclaw.mjs`, Ubuntu 24.04 (WSL2), Node 24.22.1.

- The real wizard ran in a pseudo-terminal. A script waited for each prompt and typed the keys.
- Each case had its own empty home directory and config. Paths in the output are shortened to `~`.
- Tokens, app secrets and saved credentials are made up; no real channel account was involved.

| Case | Config | Command and steps | Before | After |
| --- | --- | --- | --- | --- |
| remove | Discord, one server with 30 channel rules | `openclaw configure --section channels`: Remove channel config > Discord > Yes | refused | removed |
| remove, from the menu | same | `openclaw configure`: Local > Channels > Remove channel config > Discord > Yes > Done | refused | removed |
| declined | same | `openclaw configure --section channels`: Remove channel config > Discord > No > Done | kept | kept |
| together with a changed web answer | same | `openclaw configure --section web --section channels`: web search No, web fetch Yes (neither was in the file), then remove | refused | both saved |
| channels and health together | same | `openclaw configure --section channels --section health`: Local, then remove; no Gateway was running | refused | removed; the health check then reports that it failed |
| another channel added while the wizard is open | same | remove; while "Delete Discord configuration ...?" is open, a second terminal runs `openclaw config set` for `channels.slack`, `channels.defaults` and `plugins.entries.telegram`; then Yes | refused | refused; the wizard says to run the command again |
| an account added to the removed channel while the wizard is open | same | channels and health; another process adds the Discord account `ops` | refused | the same |
| `gateway.port` saved by another process, then health | same, `gateway.port: 19001` | channels and health; another process saves 19002 | refused | the same |
| `gateway.mode: remote` saved by another process, then daemon | same | `--section channels --section daemon`; another process saves `remote` with a URL | refused | the same |
| `gateway.mode: remote` saved by another process, from the menu | same, without `gateway.mode` | `openclaw configure`: Local > Channels > remove; another process saves `remote` | refused | the same |
| `remote` and a Slack config larger than Discord, from the menu | same, without `gateway.mode` | `openclaw configure`: Local > Channels > remove; another process saves both | refused | the same |
| `remote` and a Slack config larger than Discord, then daemon | same | channels and daemon; another process saves both | refused | the same |
| `gateway.port` and a Slack config larger than Discord, then health | same | channels and health; another process saves both | refused | the same |
| a syntax error in the file while the wizard is open | same | the file is saved with `agents`, `logging` and an extra comma | refused | the same |
| another channel added while the wizard is open, small Discord config | Discord without channel rules | as in the case with the second terminal above | Discord, Slack and `channels.defaults` gone | the same; not fixed here |
| delete config, one of three Feishu accounts | Feishu `default`, `work` (30 group rules) and `shop` | `openclaw configure --section channels`: Add or update channels > Feishu > Delete config > default > Yes > Finished | refused | refused, on purpose |
| Gateway running | Discord turned off, 30 channel rules | remove, with a Gateway running on the same config; then restart the Gateway | refused | removed, stays removed |

In every refused case the file stays byte for byte as it was, or as the other process left it.

The Feishu case names one account, but the rejected save had none of the three left (https://github.com/openclaw/openclaw/issues/228852). That is why Delete config keeps the size check.

The published 2026.12.23 (npm, Debian 12 container) refused "remove" in the same way (`size-drop:7908->1835`).

## Nobody else changes the file

A large removal must not be refused by mistake. Each of these was saved after the change, and the wizard never said that the config had changed (Discord with 30 channel rules, 28 runs in all):

- alone, with a config file that is normal, without `meta`, JSON5 with a comment and a trailing comma, with Windows line ends, on one line, with `${ENV}` values, with `gateway` or `tools` in a `$include`, without a Gateway token;
- from the menu: directly, with `gateway.mode` not set yet, and as a later save in the same run, after another removal, a web answer, the Gateway section or the daemon section;
- `--section web`, `--section health`, and health with `gateway.mode` not set yet;
- with a Gateway running on the same config, also right after it had reloaded an earlier save of the same run.

With `channels` itself in a `$include`, both sides refuse with the same message: that file has to be edited directly.

## Somebody else changes the file while the question is open

On a changed file the result has to be the one of `main`. A script ran the same scene on both builds and compared exit code, the saved file (without time stamps), refusal, calls to the service manager and the lines about Gateway, health and service:

- four runs: `--section channels` alone, with `health`, with `daemon`, and the menu with no `gateway.mode` and the answer Local;
- thirteen changes: another `gateway.port`; `gateway.mode: remote`; the mode deleted; an account added to Discord; a small Slack config; a Slack config larger than Discord, alone and together with the port, `remote` or the deleted mode; a syntax error; an empty file; a file cut down to the Gateway part; the file deleted (in the menu runs, where the mode was never set, the two with the deleted mode are left out);
- a large and a small Discord config, and Discord as the last channel or with Telegram beside it.

200 of these runs had a changed file, and all 200 ended the same on both builds. The only addition is the note that says to run the command again if the save is refused; it also appears before a small removal that is then saved. In the other 16 runs nobody changed the file: the 8 large removals were refused before and are saved now, and the 8 small ones are the same.

The same script, run on the previous head of this pull request (`cea742daa9b`), did find the difference: with a larger Slack config and a new port or `remote`, the removal was saved there although `main` refuses it.

What stays as on `main` with that: a small removal of the last channel also drops a channel that was added meanwhile. In the menu, with `gateway.mode` not set and the answer Local, a save that is not refused writes `local` over a `remote` that was saved meanwhile.

In one visit to the menu, Discord was removed and saved, and Delete config of the Feishu `default` account after it was refused; the other two accounts stayed. This was run on the pull request only.

In the daemon runs, stand-ins for `systemctl`, `loginctl`, `busctl` and `sudo` came first in `PATH`; no service was installed on the machine.

After the last channel is removed, the file has no `channels` key, as on `main` after a small removal. With Matrix as the last channel and saved Matrix credentials, `openclaw doctor --non-interactive` and `openclaw config get channels` said the same on both sides after the removal. A `channels: {}` that was in the file before stays.

Not run: a real service installation, and `--section` combinations other than those above.
