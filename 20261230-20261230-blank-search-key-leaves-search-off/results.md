# Proof

Tested at `684499003d59f91d243353c9c005527074d41dc9` (base `main` `c48eb85f800ea10fa2276562f9b13bf63a2de137`).

Both sides were built from source and ran on Ubuntu 24.04 (WSL2) with Node 24.22.1. The real wizard ran in a pseudo-terminal, with a new home directory for each case. Google, xAI, and Parallel Search (Free) are the real services. The Gemini and xAI keys are made up, so those services answer 400.

Saved settings below are `tools.web.search`. An empty `openaiCodex` object, which `configure` always writes, is left out.

## `openclaw configure --section web`: choose Gemini, leave the key blank

| Starting point | Saved before | Saved after | What the note says after |
| --- | --- | --- | --- |
| Nothing set | `{"enabled": false, "provider": "gemini"}` | `{}` | Your web search choice wasn’t saved. |
| Nothing set, Claude model | `{"enabled": false, "provider": "gemini"}` | `{}` | Your web search choice wasn’t saved. |
| Nothing set, xAI key in the config | `{"enabled": false, "provider": "gemini"}` | `{}` | Your web search provider is still Grok (xAI). |
| Parallel Search (Free) works | `{"enabled": false, "provider": "gemini"}` | `{"enabled": true, "provider": "parallel-free"}` | Your web search provider is still Parallel Search (Free). |
| Gemini set, no key | `{"enabled": false, "provider": "gemini"}` | `{"enabled": true, "provider": "gemini"}` | (no second sentence) |
| Grok set, no key | `{"enabled": false, "provider": "gemini"}` | `{"enabled": true, "provider": "grok"}` | Your web search provider is still Grok (xAI), but setup found no xAI API key for it. |
| Native Codex search accepted in the same wizard | `{"enabled": false, "provider": "gemini", "openaiCodex": {"enabled": true, "mode": "cached"}}` | `{"openaiCodex": {"enabled": true, "mode": "cached"}}` | Your web search choice wasn’t saved. |
| Search off, no provider | `{"enabled": false, "provider": "gemini"}` | `{"enabled": false, "provider": "gemini"}` | Your choice is saved, but web search is still off. |
| Search off, Parallel Search (Free) set | `{"enabled": false, "provider": "gemini"}` | `{"enabled": false, "provider": "parallel-free"}` | Web search is still off. |

In every row, the note after the change starts with "No Google Gemini API key entered, and setup found none. OpenClaw needs one to use Gemini (Google Search) for web search."

## Grok set, its key only in `models.providers.xai.apiKey`

Grok search uses that key, but setup does not look there. That is the same on `main`.

| Picked, key blank | Before | After |
| --- | --- | --- |
| Gemini | Saves `{"enabled": false, "provider": "gemini"}`. Search: `web_search provider "gemini" is selected, but its plugin is disabled or not loaded.` | Settings unchanged. The search still reaches xAI (400, made-up key). Note: "Your web search provider is still Grok (xAI), but setup found no xAI API key for it." |
| Grok | Saves `{"enabled": false, "provider": "grok"}`. Search: the same error for `grok` | Settings unchanged. The search still reaches xAI (400, made-up key). Note: "No xAI API key entered, and setup found none. OpenClaw needs one to use Grok (xAI) for web search." |

## Search after the wizard

`openclaw infer web search --query openclaw`:

| Starting point | Before | After |
| --- | --- | --- |
| Nothing set, key added later | `web_search provider "gemini" is selected, but its plugin is disabled or not loaded.` | Reaches Google: `Gemini API error (400): API key not valid.` |
| Parallel Search (Free) works | The same "disabled or not loaded" error | ok, `parallel-free`, 2 results |
| xAI key in the config | The same "disabled or not loaded" error | Reaches xAI: `xAI API error (400)`, as before the wizard |

For search built into the model, OpenClaw's own route choice was read with the saved settings. No model was called:

| Starting point | Before | After |
| --- | --- | --- |
| Claude model (native before the wizard) | disabled | native, `anthropic` |
| Native Codex search accepted in the same wizard | disabled | native, `openai` |

## The next setup

| Starting point | Highlighted before | Highlighted after |
| --- | --- | --- |
| Nothing set, with or without a Claude model | Gemini | Skip for now |
| Search off, no provider | Gemini | Gemini |
| xAI key in the config | Gemini | Grok (xAI) |
| Parallel Search (Free) works | Gemini | Parallel Search (Free) |
| Gemini set, no key | Gemini | Gemini |
| Grok set, no key | Gemini | Grok (xAI) |

With nothing set, saving Gemini without a key was tried and dropped. OpenClaw then gives the agent a `web_search` tool that answers `web_search is not set up: provider "gemini" has no credentials on this Gateway.` It gives no such tool before or after this change (read from the tool setup with each saved config, no model called).

## A provider set and turned on, without a key

Read from OpenClaw's tool setup with the saved config, no model called. "Fails" means that the tool answers `web_search is not set up: provider "..." has no credentials on this Gateway.`

| Start and step | Before the change | After the change |
| --- | --- | --- |
| **Gemini set, no key.** Before the wizard | Agent has the tool, it fails | The same |
| Gemini picked, key blank | Agent has no tool | Agent has the tool, it fails |
| Gemini key added to the config later | Agent has no tool. `openclaw infer web search`: `web_search provider "gemini" is selected, but its plugin is disabled or not loaded.` | Agent has the tool, and it answers `Search failed (HTTP 400)` for the made-up key. `openclaw infer web search`: `Gemini API error (400): API key not valid.` |
| **Grok set, no key.** Before the wizard | Agent has the tool, it fails | The same |
| Gemini picked, key blank | Agent has no tool | Agent has the tool, it fails (Grok) |
| Gemini key added to the config later | Agent has no tool. `openclaw infer web search`: the same "disabled or not loaded" error | Grok is still set, so the tool still fails for the Grok key. Running the setup again selects Gemini |

With search off and no provider, the agent has no tool before the wizard or after it, on both sides.

## Other setup screens

- **Firecrawl, plugin installed, blank key:** `tools.web.search` is `{"enabled": false, "provider": "firecrawl"}` before and `{}` after. `tools.web.fetch` is `{"provider": "firecrawl", "enabled": true}` on both sides.
- **`openclaw onboard --flow quickstart`:** with nothing set, saves `{"enabled": false, "provider": "gemini"}` before and nothing after. The last screen after the change says "Web search was skipped. You can enable it later: openclaw configure --section web". With search off and no provider, both sides save `{"enabled": false, "provider": "gemini"}`, and the last screen says that Gemini is selected without a key.
- **Web search setup in the OpenClaw chat:** before, "Done — web search setup is complete." and the same settings as above. After, "Web search setup kept the current configuration. Nothing was changed." and no config write. With search off and no provider, both sides save the choice and say "Done — web search setup is complete." After the change, "Your choice is saved, but web search is still off." stands above it in the same message. This ran through the chat's wizard code with a real config file and without a chat window.

## Setup run again with the key (after the change)

From the settings that an earlier version saved, and after a blank key: both save `{"enabled": true, "provider": "gemini"}`, and the search reaches Google.

## Published 2026.12.23

`openclaw configure --section web`, choose Gemini, leave the key blank:

| Starting point | Saved | Search afterwards |
| --- | --- | --- |
| Nothing set, key added later | `{"enabled": false, "provider": "gemini"}` | `web_search provider "gemini" is selected, but its plugin is disabled or not loaded.` |
| Parallel Search (Free) works (ok, 2 results) | `{"enabled": false, "provider": "gemini"}` | The same error |
| Native Codex search accepted in the same wizard | `{"enabled": false, "provider": "gemini", "openaiCodex": {"enabled": true, "mode": "cached"}}` | Not run |
| "Skip for now", key added later | `{}` | Reaches Google: `Gemini API error (400): API key not valid.` |

## Not covered

- A search with a valid Gemini key.
- A model using its own search.
- The chat setup in a real chat window.
- `configure` also saves `enabled: false` when plugin rules leave no web search provider. This change does not touch that.
