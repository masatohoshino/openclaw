# Proof

Tested at `1ef322164355a55420f85eb823c3aa9fb0d654b3` (base `main` `c48eb85f800ea10fa2276562f9b13bf63a2de137`).

Both sides were built from source and ran on Ubuntu 24.04 (WSL2) with Node 24.22.1. The real wizard ran in a pseudo-terminal, with a new home directory for each case. Google, xAI, and Parallel Search (Free) are the real services. The Gemini and xAI keys are made up, so those services answer 400.

Saved settings below are `tools.web.search`. An empty `openaiCodex` object, which `configure` always writes, is left out.

## `openclaw configure --section web`: choose Gemini, leave the key blank

| Starting point | Saved before | Saved after | Second line of the note after |
| --- | --- | --- | --- |
| Nothing set | `{"enabled": false, "provider": "gemini"}` | `{}` | Your web search provider setting wasn’t changed. |
| Nothing set, Claude model | `{"enabled": false, "provider": "gemini"}` | `{}` | Your web search provider setting wasn’t changed. |
| Nothing set, Claude model, Brave key in the config | `{"enabled": false, "provider": "gemini"}` | `{}` | Your web search provider setting wasn’t changed. |
| Nothing set, xAI key in the config | `{"enabled": false, "provider": "gemini"}` | `{}` | Your web search provider setting wasn’t changed. |
| Parallel Search (Free) works | `{"enabled": false, "provider": "gemini"}` | `{"enabled": true, "provider": "parallel-free"}` | Your web search provider setting wasn’t changed. |
| Gemini set, no key | `{"enabled": false, "provider": "gemini"}` | `{"enabled": true, "provider": "gemini"}` | Your web search provider setting wasn’t changed. |
| Grok set, no key | `{"enabled": false, "provider": "gemini"}` | `{"enabled": true, "provider": "grok"}` | Your web search provider setting wasn’t changed. |
| Native Codex search accepted in the same wizard | `{"enabled": false, "provider": "gemini", "openaiCodex": {"enabled": true, "mode": "cached"}}` | `{"openaiCodex": {"enabled": true, "mode": "cached"}}` | Your web search provider setting wasn’t changed. |
| Search off, no provider | `{"enabled": false, "provider": "gemini"}` | `{"enabled": false, "provider": "gemini"}` | Your choice is saved, but web search is still off. |
| Search off, Parallel Search (Free) set | `{"enabled": false, "provider": "gemini"}` | `{"enabled": false, "provider": "gemini"}` | Your choice is saved, but web search is still off. |

In every row, the note after the change starts with "No Google Gemini API key entered." and ends with where to get the key, `Then run: openclaw configure --section web`, and the docs link. It does not name the search in use, and it says nothing about keys elsewhere.

With search off and Gemini set, picking Grok with a blank key saves `{"enabled": false, "provider": "grok"}` on both sides.

With the Claude model and the Brave key, OpenClaw's own route choice is the search built into the model, before the wizard and after it. On `main` it is "disabled" after the wizard.

## Grok set, its key only in `models.providers.xai.apiKey`

Grok search uses that key, but setup does not look there. That is the same on `main`.

| Picked, key blank | Before | After |
| --- | --- | --- |
| Gemini | Saves `{"enabled": false, "provider": "gemini"}`. Search: `web_search provider "gemini" is selected, but its plugin is disabled or not loaded.` | Settings unchanged. The search still reaches xAI (400, made-up key). Note: "No Google Gemini API key entered. Your web search provider setting wasn’t changed." |
| Grok | Saves `{"enabled": false, "provider": "grok"}`. Search: the same error for `grok` | Settings unchanged. The search still reaches xAI (400, made-up key). Note: "No xAI API key entered. Your web search provider setting wasn’t changed." |

## Search after the wizard

`openclaw infer web search --query openclaw`:

| Starting point | Before | After |
| --- | --- | --- |
| Nothing set, key added later | `web_search provider "gemini" is selected, but its plugin is disabled or not loaded.` | Reaches Google: `Gemini API error (400): API key not valid.` |
| Parallel Search (Free) works | The same "disabled or not loaded" error | ok, `parallel-free`, 2 results |
| xAI key in the config | The same "disabled or not loaded" error | Reaches xAI: `xAI API error (400)`, as before the wizard |

### A provider whose plugin is off by default: Brave Search

Nothing set. In the wizard, choose Brave Search and leave the key blank. The Brave key is made up, so Brave answers 422 when the search reaches it.

| Step after the blank key | Before | After |
| --- | --- | --- |
| Saved | `{"enabled": false, "provider": "brave"}` | `{}` |
| Key added with `openclaw config set plugins.entries.brave.config.webSearch.apiKey <key>` | `web_search provider "brave" is selected, but its plugin is disabled or not loaded.` | `web_search is disabled or no provider is available.` The command warns that the plugin is disabled |
| Then `openclaw config set plugins.entries.brave.enabled true` | The same "disabled or not loaded" error | Reaches Brave: `Brave Search API error (422)` |
| Instead, setup run again with the key | Reaches Brave (422). The first question, "Enable the web_search tool?", starts at No | Reaches Brave (422). The question starts at Yes |

"Skip for now" and then the key in the config gives the same `web_search is disabled or no provider is available.` on both sides. So for Brave, a key added to the config by hand is not enough; setup run again is.

### Search built into the model

One real turn before the wizard and one after it, each in a new session, with `anthropic/claude-haiku-5-5` and `openclaw agent --local`. The question was "Search the web for the newest Node.js release." The wizard ran in between: choose Gemini, leave the key blank. The searches are counted in the saved session. This ran on Ubuntu 22.04 with Node 24.24.0 and the same two builds.

| Turn | Before the change | After the change |
| --- | --- | --- |
| Before the wizard | 1 Anthropic web search, 10 results | 1 Anthropic web search, 9 results |
| After the blank key | No search. The model opened `https://nodejs.org/dist/index.json` with `web_fetch` instead | 1 Anthropic web search, 10 results |

For the native Codex search, OpenClaw's own route choice was read with the saved settings and no model was called. The Claude route was read the same way:

| Starting point | Before | After |
| --- | --- | --- |
| Claude model (native before the wizard) | disabled | native, `anthropic` |
| Native Codex search accepted in the same wizard | disabled | native, `openai` |

## The next setup

| Starting point | Highlighted before | Highlighted after |
| --- | --- | --- |
| Nothing set, with or without a Claude model | Gemini | Skip for now |
| Search off, no provider | Gemini | Gemini |
| Search off, Parallel Search (Free) set | Gemini | Gemini |
| Search off, Gemini set, Grok picked | Grok (xAI) | Grok (xAI) |
| xAI key in the config | Gemini | Grok (xAI) |
| Claude model, Brave key in the config | Gemini | Brave Search |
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

## Keyless page fetch with Firecrawl after a blank key

Firecrawl plugin installed, no Firecrawl key. In `openclaw configure --section web`, choose Firecrawl and leave the key blank. Then `openclaw infer web fetch --url https://quotes.toscrape.com/js/` with no provider named, so that OpenClaw chooses. The page builds its ten quotes with JavaScript, so a direct fetch does not see them.

| Start and step | Before the change | After the change |
| --- | --- | --- |
| **Nothing set.** Fetch before the wizard | Direct, 0 quotes | Direct, 0 quotes |
| Saved `tools.web.fetch` | `{"enabled": true, "provider": "firecrawl"}` | The same |
| Fetch after the blank key | Through Firecrawl, 10 quotes | Through Firecrawl, 10 quotes |
| **Parallel Search (Free) works.** Fetch before the wizard | Direct, 0 quotes | Direct, 0 quotes |
| Saved `tools.web.fetch` | `{"enabled": true, "provider": "firecrawl"}` | The same |
| Fetch after the blank key | Through Firecrawl, 10 quotes | Through Firecrawl, 10 quotes |
| Search after the blank key | `web_search provider "firecrawl" is selected, but its plugin is disabled or not loaded.` | ok, `parallel-free`, 2 results |

## Other setup screens

- **Firecrawl, plugin installed, blank key:** `tools.web.search` is `{"enabled": false, "provider": "firecrawl"}` before and `{}` after. `tools.web.fetch` is `{"provider": "firecrawl", "enabled": true}` on both sides.
- **`openclaw onboard --flow quickstart`:** with nothing set, saves `{"enabled": false, "provider": "gemini"}` before and nothing after. The last screen after the change says "Web search was skipped. You can enable it later: openclaw configure --section web". With search off and no provider, both sides save `{"enabled": false, "provider": "gemini"}`, and the last screen says that Gemini is selected without a key.
- **Settings → Ask OpenClaw in the browser**, a real isolated Gateway with `anthropic/claude-haiku-5-5` (Ubuntu 22.04, Node 24.24.0, Chromium), starting with Parallel Search (Free) set and on. "configure search", Gemini, blank key:

| | Before | After |
| --- | --- | --- |
| The chat answers | "Done — web search setup is complete." | "Web search setup kept the current configuration. Nothing was changed." |
| Saved `tools.web.search` | `{"enabled": false, "provider": "gemini"}` | `{"enabled": true, "provider": "parallel-free"}`, the file is the same as before the setup |

- **The same chat setup with search off and no provider** ran through the chat's wizard code with a real config file, without a browser. Both sides save the choice and say "Done — web search setup is complete." After the change, "Your choice is saved, but web search is still off." stands above it in the same message.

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

- A search with a valid Gemini or Brave key. Of the providers whose plugin is off by default, only Brave Search was run for the later key.
- A real turn with the search built into OpenAI models or Codex. Only the route was read.
- The chat setup in the browser from other starting points than Parallel Search (Free).
- `configure` also saves `enabled: false` when plugin rules leave no web search provider. This change does not touch that.
