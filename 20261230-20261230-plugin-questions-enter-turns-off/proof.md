# How it was run

Base: `main` at 697423a6500. Head: this pull request at `d515d73937a39bb62184f0401a73031633374b76`. Both built from source and started as `node openclaw.mjs`, Ubuntu 24.04 (WSL2), Node 24.22.1. The head build prints another commit id (2a28b8f; 8a57a23, ed3be13 and dcf1726 for the earlier versions), because the change was applied there as a patch. The files are the same (git tree `b271c82d814`).

- The real wizard ran in a terminal (tmux). A script waited for each question, moved to the named answer and pressed Enter, or typed the named letter. The same cases ran on both sides. `after.txt` says which of them ran at the final commit and which on earlier versions of this change.
- Each case had its own empty home directory and config. "Plugin settings before" and "after" are read from `openclaw.json`.
- The Gateway case: a config saved by the wizard, a Gateway started on it, one turn through `openclaw agent` in which the model asks for 11 shell commands, then 40 seconds of waiting. The model is a scripted stand-in on localhost that answers in the OpenAI format and logs every request. A background review is a request that contains "Background skill review".
- Onboarding: `openclaw onboard --classic --flow manual` with the steps for channels, skills, search, health and the service skipped by flags, then Enter at every question; Skill Workshop chosen at the plugin step. It ran a second time to see whether the plugin is offered again.
- Three local plugins of my own stand in for third-party ones. The first has an optional `server` object that requires a choice and a yes/no, and three more optional settings, one with `default: true` in its schema. In the second, a host makes a choice (`if`/`then`) and a yes/no (`dependentRequired`) required. In the third, an optional `link` group has a host and a required group `server` with two optional settings.

`release.txt` holds the same wizard steps on the published 2026.12.23 from npm, in the same Ubuntu, and a Gateway run of that release in a Debian 12 container. That run's log keeps only the end of each message, so the background review is recognized there by its closing line. When nothing is saved, ACPX Runtime uses `approve-reads` (read in its code).

Not run: a real model, a real xAI account, and onboarding through a client other than the terminal.
