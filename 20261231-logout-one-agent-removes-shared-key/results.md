# Proof: removing a shared key from one agent

Tested at `0d3ae0ded3c` (base `main` `9ccc5dc411d`), both built from source, on Ubuntu 22.04 with Node 24. These are real `openclaw` commands. Each case starts in a new home folder with the agents `main`, `ops` and `dev` and a custom provider `shop`. The keys are made up, and a local server stands in for the provider and records the key it receives. The head `a0ef299a987` differs from the tested commit only in one unit test.

`shop:manual` is the shared key unless a row says otherwise. "Lost by" was read with `openclaw models auth list --agent <id>` before and after, and was the same on both sides in every row.

| Starting point | Command | Lost by | Named before this change | Named after | Also removed from |
| --- | --- | --- | --- | --- | --- |
| Shared key | `logout shop:manual --agent ops --yes` | main, ops, dev | ops | ops, main, dev | shared credentials, auth settings in the config file |
| Shared key | `logout shop:manual --agent dev --yes` | main, ops, dev | dev | dev, main, ops | shared credentials, auth settings in the config file |
| Shared key | `logout shop:manual --agent main --yes` | main, ops, dev | main | main, ops, dev | shared credentials, auth settings in the config file |
| Shared token | `logout shop:manual --agent ops --yes` | main, ops, dev | ops | ops, main, dev | shared credentials, auth settings in the config file |
| Shared OAuth sign-in | `logout shop:me --agent ops --yes` | main, ops, dev | ops | ops, main, dev | shared credentials |
| `ops` has its own key under the same name | `logout shop:manual --agent main --yes` | main, dev | main | main, dev | shared credentials, auth settings in the config file |
| `ops` and `dev` each have a copy of the same OAuth sign-in, nothing is shared | `logout shop:me --agent ops --yes` | ops, dev | ops | ops, dev | nothing |
| `dev` has its own older OAuth sign-in to the same account, the shared one is newer | `logout shop:me --agent ops --yes` | main, ops (`dev` keeps its own) | ops | ops, main | shared credentials |
| The same | `logout shop:me --agent main --yes` | main, ops (`dev` keeps its own) | main | main, ops | shared credentials |
| `ops` has its own older OAuth sign-in to the same account, the shared one is newer | `logout shop:me --agent ops --yes` | main, ops, dev | ops | ops, main, dev | shared credentials |
| `main` is no longer in the agent list | `logout shop:manual --agent ops --yes` | ops, dev | ops | ops, dev | shared credentials, auth settings in the config file |
| Shared key, in a terminal, answer Yes | `logout shop:manual --agent ops` | main, ops, dev | ops | ops, main, dev, already in the question | shared credentials, auth settings in the config file |
| Shared key, in a terminal, answer No | `logout shop:manual --agent ops` | nobody | ops | ops, main, dev in the question | shared credentials, auth settings in the config file |
| Shared key, no terminal | `logout shop:manual --agent ops` | nobody, refused | no agent | main, dev in the refusal | the same two, in the refusal |

In these cases only `ops` loses a key. The command names no other agent, and adds "Also removed from: auth settings in the config file":

| Starting point | Command | Result |
| --- | --- | --- |
| `ops` has its own key `shop:ops` | `logout shop:ops --agent ops --yes` | Only that key is removed |
| `ops` has its own key under the same name | `logout shop:manual --agent ops --yes` | Only its own key is removed. `main` and `dev` keep the shared one, and `ops` uses it again |

The output is the same before and after in these cases:

| Starting point | Command | Result |
| --- | --- | --- |
| Key only in config | `logout shop:manual --agent ops --yes` | "not found for agent" |
| One agent | `logout shop:manual --yes` | Removed |
| Several agents, no `--agent` | `logout shop:manual --yes` | Refused: "Pass --agent <id>" |
| `main` is no longer in the agent list | `logout shop:manual --agent main --yes` | Refused: "Unknown agent id" |
| Gateway running | `logout shop:manual --agent ops --yes` | Refused: the Gateway has to be stopped first |
| `dev`'s credential store is damaged | `logout shop:manual --agent ops --yes` | Refused: the store is unreadable |

Published 2026.12.25 gave the same results as `main` in the three cases tried there: a shared key with `--agent ops`, once with `--yes` and once answering Yes, and `main` missing from the agent list.

## Agents that keep the profile

The command doesn't say which agents will use another account after the logout, as on `main`. It says what was deleted: the credential of which agents, and whether the profile was taken out of the shared credentials or the auth settings in the config file.

Each row shows the key the local server received in a message from that agent, before and after the logout. The same commands on `main` led to the same keys in every row.

| Starting point | Command | `main` | `ops` | `dev` | Also removed for | Also removed from |
| --- | --- | --- | --- | --- | --- | --- |
| `dev` has an older OAuth sign-in of its own, the shared one is newer | `logout shop:me --agent ops` | newer → nothing | newer → nothing | newer → older | main | shared credentials |
| `ops` has its own `shop:manual`; `auth.order` is `shop:manual`, `shop:backup` | `logout shop:manual --agent ops` | shared → backup | own → backup | shared → backup | nobody | auth settings in the config file |
| The same without `auth.order`, only the `auth.profiles` entries that `paste-api-key` writes | `logout shop:manual --agent ops` | shared → backup | own → backup | shared → backup | nobody | auth settings in the config file |
| `auth.order` lists `shop:login` and `shop:manual`; `ops` has both, `dev` only its own `shop:manual` | `logout shop:manual --agent ops` | nothing → nothing | login → login | own → nothing | nobody | auth settings in the config file |
| `ops` and `dev` each saved one key under the same name | `logout shop:manual --agent ops` | nothing → nothing | own → nothing | own → own | nobody | auth settings in the config file |
| `main`, `ops` and `dev` each saved one key under the same name | `logout shop:manual --agent ops` | shared → shared | own → shared | own → own | nobody | auth settings in the config file |
| No auth settings; the default model is `shop/m1@shop:manual` | `logout shop:manual --agent ops` | shared → nothing | shared → nothing | shared → nothing | main, dev | shared credentials |

- In the first row `dev` goes back to its older sign-in. It isn't named.
- In the second and third row `main` and `dev` move to the other account because the auth settings change. They aren't named.
- In the fourth row `dev` still has its key saved, but can't use it any more. It isn't named.
- In the fifth and sixth row the other agents aren't affected. The command still says that the auth settings change, because they do.
- In the last row the logout also takes the profile off the default model. The output doesn't say that. It names the agents that lose the key.

The logout also takes the profile off the models of agents that lose the credential. The output doesn't mention this. Those agents are named, or the output says that the shared credentials are deleted.

The first two rows also ran in a terminal. The question says the same as the result:

```text
$ openclaw models auth logout shop:me --agent ops
│
◆  Remove auth profile shop:me (shop/oauth) from agent ops? It will also be removed for: main. It will also be removed from: shared credentials.
│  ○ Yes / ● No
└
◇  Remove auth profile shop:me (shop/oauth) from agent ops? It will also be removed for: main. It will also be removed from: shared credentials.
│  Yes
Agent: ops
Removed auth profile: shop:me (shop/oauth)
Also removed for: main
Also removed from: shared credentials
```

```text
$ openclaw models auth logout shop:manual --agent ops
│
◆  Remove auth profile shop:manual (shop/api_key) from agent ops? It will also be removed from: auth settings in the config file.
│  ○ Yes / ● No
└
◇  Remove auth profile shop:manual (shop/api_key) from agent ops? It will also be removed from: auth settings in the config file.
│  Yes
Agent: ops
Removed auth profile: shop:manual (shop/api_key)
Also removed from: auth settings in the config file
```

## Every combination

A generated test ran the logout command with its real credential stores and removal code, 6,236 times. Only the config file, the Gateway refresh and the prompt were replaced. It logged out each agent that could use the profile, half of the time with `--yes` and half with the question. All credentials are made up.

| Part | What varies | Cases |
| --- | --- | --- |
| Config | 21 config files: no auth settings, `auth.profiles`, `auth.order` with and without `auth.profiles`, an order with an account only some agents have, provider entries that use the profile as their key, a profile fixed to a model; an own key or none for each agent; where the second account is saved | 2,016 |
| OAuth | one sign-in, an older and a newer one of the same account, another account's, an expired one, or none for each agent | 1,200 |
| Special forms | sign-ins marked for copying to agents, without an account ID, and tokens | 1,200 |
| `main` has a row of its own | the shared credentials are in the state database and the folder of `main` holds another credential under the same name | 1,472 |
| Key in the environment | API keys and tokens, a config entry of type `token`, and a key in an environment variable | 264 |
| One agent | the same config files with one agent | 84 |

All parts except the fourth ran with the shared credentials in the folder of `main` and in the state database. The test compared the output with the saved credentials and the config file before and after each logout:

| Question | Wrong cases |
| --- | --- |
| Are the agents named exactly the ones whose credential was deleted? | 0 |
| Does it say "shared credentials" exactly when the shared credential was deleted? | 0 |
| Does it say "auth settings in the config file" exactly when the profile was taken out of `auth.profiles`, `auth.order` or a provider entry? | 0 |
| With one agent, is the output as before? | 0 |
| Does the question say the same as the result? | 0 |

"Whose credential was deleted" means the one the agent had: its own, or the shared one if it had none of its own. An agent whose own copy was deleted is named also when a shared credential under the same name is left.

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
Also removed from: shared credentials, auth settings in the config file
No auth profiles remain for shop. Run openclaw models auth login --provider shop to sign in again.
main turn: No API key found for provider "shop".
dev turn: No API key found for provider "shop".
```

## Not covered

Agents that are no longer in the agent list aren't named.

With `--yes` the other agents are named in the result only. If the logout fails halfway, for example because the model catalog can't be cleaned up, the error doesn't name them. In that case copies of the same OAuth sign-in that other agents hold are already deleted and aren't restored. `main` does the same.

`openclaw models auth login --force` removes saved profiles too and names no other agent, as on `main`. Read in the code, not run.

`openclaw infer model auth logout` and the Gateway's `models.authLogout`, which the Control UI calls, use the same removal. They are unchanged and still don't name the other agents. The Control UI warns in general words that other agents are affected when you remove a provider or disconnect an account, but not when you sign out.

A real provider and a real OAuth sign-in: the OAuth case uses made-up tokens written to the store through the plugin SDK. macOS and Windows were not tried.
