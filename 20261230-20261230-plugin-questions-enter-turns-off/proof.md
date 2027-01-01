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

# Repeated after the merge of `main`

`main` at `72918e64a650a7b5a3cfe906b438e8b7ab20a889` was merged into this pull request (`f40f8dbc4ce08f94c73b8afbe9c5a5a01c594941`). Both were built from source again and run on Ubuntu 22.04.5, Node 24.24.0, each case in its own empty home directory.

| Real wizard, `openclaw configure --section plugins` | `main` 72918e64a65 saves | This pull request f40f8dbc4ce saves |
| --- | --- | --- |
| ACPX, Enter at every question | `approve-all`, `deny` | `approve-reads`, `fail` |
| ACPX, `approve-all` chosen, Enter at the rest | `approve-all`, `deny` | `approve-all`, `fail` |
| ACPX, `deny-all` and `deny` saved before, Enter at every question | `deny-all`, `deny` | `deny-all`, `deny` |
| Skill Workshop, Enter at both questions | `off` | `auto` |
| Skill Workshop, Enter at the mode, Yes to channel notices | `off`, notices on | `auto`, notices on |
| Skill Workshop, `off` chosen on purpose | `off` | `off` |
| Skill Workshop, `propose` saved before, Enter at both questions | `propose` | `propose` |
| xAI, Enter at all 14 questions | the same on both sides | the same on both sides |

The four pictures were taken again after the merge before this one, from running Gateways of `main` 1fd44eea918 and this pull request 761b98d74b0. They are byte for byte the same as the ones above.

The output is at the end of `before.txt` and `after.txt`.

Not repeated after the merge: classic onboarding, and the Gateway run with a scripted model. The control case of Diffs could not be repeated: the wizard did not offer that plugin in its list, on either build.
