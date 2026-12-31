# How it was run

Base: `main` at 697423a6500. Head: this pull request at `38109b72754624a8ac95f13b105653fd9e3da00b`. Both built from source at that commit and started as `node openclaw.mjs`, Ubuntu 24.04 (WSL2), Node 24.22.1. Each output file starts with the version, commit and environment, and each result names its commit and time.

All results in `after.txt` come from that one build. The last commit after it, `6b588a91603bc2a35979718bec45aabd7f78d8bf`, changes only a test file.

- The real wizard ran in a terminal (tmux). A script waited for each question, moved to the named answer and pressed Enter, or typed the named letter. The same cases ran on both sides. Where the new build asks for a setting again, the script pressed Enter there too, except in two cases that ran on the new build only, because `main` does not ask again: Yes at the second question of the list that accepts only Yes, and Ctrl-C at a second question.
- Each case had its own empty home directory and config. "Plugin settings before" and "after" are read from `openclaw.json`.
- Onboarding: `openclaw onboard --classic --flow manual` with the steps for channels, skills, search, health and the service skipped by flags, then Enter at every question; Skill Workshop chosen at the plugin step. It ran a second time to see whether the plugin is offered again.
- The Diffs case: `DIFFS_VIEWER_URL=https://viewer.example.com` is set for the wizard. It is a made-up address; nothing connects to it.
- The Gateway case: a config saved by the wizard, a Gateway started on it, one turn through `openclaw agent` in which the model asks for 11 shell commands, then 40 seconds of waiting. The model is a scripted stand-in on localhost that answers in the OpenAI format and logs every request. A background review is a request that contains "Background skill review".
- Eight small local plugins stand in for third-party ones, for schemas that no bundled plugin has: a required choice and yes/no inside an optional group, settings that a host makes required (`if`/`then`, `dependentRequired`), a required group inside an optional one, a list of accounts, two lists with gaps, a list whose entries accept only Yes, a text with a pattern, and a choice that may be null.

`release.txt` holds the same first steps on the published 2026.12.23 from npm, in the same Ubuntu, and a Gateway run of that release in a Debian 12 container. That run's log keeps only the end of each message, so the background review is recognized there by its closing line. When nothing is saved, ACPX Runtime uses `approve-reads` (read in its code).

Not run: a real model, a real xAI account, and onboarding through a client other than the terminal.
