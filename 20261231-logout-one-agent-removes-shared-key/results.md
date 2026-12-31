# Proof: removing a shared key from one agent

Tested at `293192c45d7` (base `main` `9ccc5dc411d`), both built from source, on Ubuntu 22.04 with Node 24. These are real `openclaw` commands. Each case starts in a new home folder with the agents `main`, `ops` and `dev` and a custom provider `shop`. The keys are made up, and a local server stands in for the provider and records the key it receives.

`shop:manual` is the shared key unless a row says otherwise. "Lost by" was read with `openclaw models auth list --agent <id>` before and after, and was the same on both sides in every row.

| Starting point | Command | Lost by | Named before this change | Named after |
| --- | --- | --- | --- | --- |
| Shared key | `logout shop:manual --agent ops --yes` | main, ops, dev | ops | ops, main, dev |
| Shared key | `logout shop:manual --agent dev --yes` | main, ops, dev | dev | dev, main, ops |
| Shared key | `logout shop:manual --agent main --yes` | main, ops, dev | main | main, ops, dev |
| Shared token | `logout shop:manual --agent ops --yes` | main, ops, dev | ops | ops, main, dev |
| Shared OAuth sign-in | `logout shop:me --agent ops --yes` | main, ops, dev | ops | ops, main, dev |
| `ops` has its own key under the same name | `logout shop:manual --agent main --yes` | main, dev | main | main, dev |
| `ops` and `dev` each have a copy of the same OAuth sign-in, nothing is shared | `logout shop:me --agent ops --yes` | ops, dev | ops | ops, dev |
| `dev` has its own older OAuth sign-in to the same account, the shared one is newer | `logout shop:me --agent ops --yes` | main, ops (`dev` keeps its own) | ops | ops, main |
| The same | `logout shop:me --agent main --yes` | main, ops (`dev` keeps its own) | main | main, ops |
| `ops` has its own older OAuth sign-in to the same account, the shared one is newer | `logout shop:me --agent ops --yes` | main, ops, dev | ops | ops, main, dev |
| `main` is no longer in the agent list | `logout shop:manual --agent ops --yes` | ops, dev | ops | ops, dev |
| Shared key, in a terminal, answer Yes | `logout shop:manual --agent ops` | main, ops, dev | ops | ops, main, dev, already in the question |
| Shared key, in a terminal, answer No | `logout shop:manual --agent ops` | nobody | ops | ops, main, dev in the question |
| Shared key, no terminal | `logout shop:manual --agent ops` | nobody, refused | no agent | main, dev in the refusal |

The output is the same before and after in these cases:

| Starting point | Command | Result |
| --- | --- | --- |
| `ops` has its own key `shop:ops` | `logout shop:ops --agent ops --yes` | Only that key is removed |
| `ops` has its own key under the same name | `logout shop:manual --agent ops --yes` | Only its own key is removed; `main` and `dev` keep the shared one, and `ops` uses it again |
| Key only in config | `logout shop:manual --agent ops --yes` | "not found for agent" |
| One agent | `logout shop:manual --yes` | Removed |
| Several agents, no `--agent` | `logout shop:manual --yes` | Refused: "Pass --agent <id>" |
| `main` is no longer in the agent list | `logout shop:manual --agent main --yes` | Refused: "Unknown agent id" |
| Gateway running | `logout shop:manual --agent ops --yes` | Refused: the Gateway has to be stopped first |
| `dev`'s credential store is damaged | `logout shop:manual --agent ops --yes` | Refused: the store is unreadable |

Published 2026.12.25 gave the same results as `main` in the three cases tried there: a shared key with `--agent ops`, once with `--yes` and once answering Yes, and `main` missing from the agent list.

## Every combination

A generated test ran the logout command with its real credential stores and removal code. Only the config file, the Gateway refresh and the prompt were replaced. The shared credentials were stored in the folder of `main`. An agent "lost the credential" when its own stored one was deleted, or the shared one if it had none of its own. Agents `main`, `ops` and `dev` each held any of the credentials in one row below, or none, and the logout ran from each agent that could use one.

| Kind | Credentials | Cases |
| --- | --- | --- |
| API key | two different keys | 66 |
| Token | two different tokens | 66 |
| OAuth sign-in | one sign-in, an older and a newer one of the same account, one of another account | 340 |
| OAuth sign-in, special forms | one sign-in, the same marked for copying to agents, the same and an older one without an account ID, an expired one | 600 |
| Mixed | an API key, a token, an OAuth sign-in | 168 |

| | Result in 1,240 cases |
| --- | --- |
| Agents named after this change compared with the agents that lost the credential | the same in every case |
| Credentials removed after this change compared with `main` | the same in every case |
| Cases in which another agent lost the credential | 767 |
| Of those, cases in which `main` named another agent | 0 |

## Before

```text
main turn: KEY-OK | provider saw: sk-SHARED
dev turn: KEY-OK | provider saw: sk-SHARED
$ openclaw models auth logout shop:manual --agent ops --yes
Agent: ops
Removed auth profile: shop:manual (shop/api_key)
No auth profiles remain for shop. Run openclaw models auth login --provider shop to sign in again.
main turn: No API key found for provider "shop".
dev turn: No API key found for provider "shop".
```

## After

```text
main turn: KEY-OK | provider saw: sk-SHARED
dev turn: KEY-OK | provider saw: sk-SHARED
$ openclaw models auth logout shop:manual --agent ops --yes
Agent: ops
Removed auth profile: shop:manual (shop/api_key)
Also removed for: main, dev
No auth profiles remain for shop. Run openclaw models auth login --provider shop to sign in again.
main turn: No API key found for provider "shop".
dev turn: No API key found for provider "shop".
```

## Not covered

If `dev` has its own older OAuth sign-in to the same account, OpenClaw uses the newer shared one for `dev` as long as that one is valid. After the logout `dev` goes back to its own sign-in, so it isn't named. If that one has expired and can't be refreshed, `dev` has to sign in again. The `main` branch behaves the same way and doesn't mention `dev` either.

`openclaw infer model auth logout` and the Gateway's `models.authLogout`, which the Control UI calls, use the same removal. They are unchanged and still don't name the other agents. The Control UI warns in general words that other agents are affected when you remove a provider or disconnect an account, but not when you sign out.

A real provider and a real OAuth sign-in: the OAuth case uses made-up tokens written to the store through the plugin SDK. macOS and Windows were not tried.
