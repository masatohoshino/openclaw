# How it was run

Before: `main` at `00a02747b2cdc819fdb1ea7e70806a4cd165ec8c`. After: this pull request at `9815739ace85754a5f4efc60fc440467527a6fc1`; the one commit after it, `16c02c66174549744c70905cbe6f8b9204a636f6`, changes only the order in the gear menu of the Skill Workshop page; the pictures are from that commit. Both built from source and started as `node openclaw.mjs`, Ubuntu 24.04 (WSL2), Node 24.22.1. Each result in `before.txt` and `after.txt` names its commit and time.

- **Wizard:** the real `openclaw configure --section plugins` in a terminal (tmux). A script waited for each question and pressed Enter, or moved to the named answer first. The same nine cases ran on both sides, each with its own empty home directory. "Plugin settings before" and "after" are read from `openclaw.json`.
- **Onboarding:** `openclaw onboard --classic --flow manual`, with channels, skills, search, health and the service skipped by flags, then Enter at every question and Skill Workshop chosen at the plugin step. Run twice on each side.
- **Gateway, after only:** a Gateway on the config that the wizard saved for Skill Workshop, one turn in which the model asks for 11 shell commands, then 40 seconds of waiting. The model is a scripted stand-in on localhost. A background review is a request that contains "Background skill review".
- **Pictures of the web app:** a running Gateway of each build, `main` at `00a02747b2c` and this pull request at `16c02c66174`, no values saved. Headless Chromium 153, the same window (1100 x 800, scale 2) and the same crop on both. The script stopped unless the settings page showed the expected build (`git@00a0274`, `git@16c02c6`).
  - ACPX settings: a click opened the "Permission mode" list. "Select…" stands for no saved value.
  - Gear menu: the settings of Skill Workshop were opened first, then its page through the links of the app, then the gear. When the page is opened directly by its address, the menu does not show the three modes, on `main` as well.
  - The settings page of Skill Workshop lists the three modes in the same order as the gear menu on each build (read from the page, no picture).

Not run: a real model, and an ACP session that asks for a permission. That ACPX uses `approve-reads` and `fail` when nothing is saved is checked by the new test through the plugin's own config code.

`release.txt` is from the published 2026.12.23 and belongs to the issue.
