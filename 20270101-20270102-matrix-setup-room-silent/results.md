# Proof

Tested with a build of this change at 012a38ab9f3 (base `upstream/main` 0576dc8878d).

Two builds from source, base and change, each in its own Debian 12 container with Node 24.24.0, a real Gateway service and its own Matrix server (Tuwunel 1.9.3). The accounts are made up. The setup screens ran in a pseudo-terminal. The model is a scripted local endpoint that answers every request with "ANSWER to" and the message's tag; its first message in a room is the bot's introduction ("ANSWER to ?").

Invite auto-join was set to the same room during setup. Its default is off, and then the bot has to be let into the room another way.

## The room after setup

Same answers on both sides. @person ran setup, @guest is in the room. Setup does not ask for either of them.

Before (setup says nothing about allowed users):

```text
01:10:01.439 @bot join
01:10:03.546 @bot ANSWER to ?
01:10:05.956 @person Q-ROOM-1 what is 2+2?
01:10:12.008 @guest Q-GUEST-1 what is 2+2?
01:10:18.063 @person Q-ROOM-2 what is 2+2?
model requests: 0
```

After (setup shows the message):

```text
01:19:19.215 @bot join
01:19:20.649 @bot ANSWER to ?
01:19:23.829 @person Q-ROOM-1 what is 2+2?
01:19:29.899 @guest Q-GUEST-1 what is 2+2?
01:19:35.971 @person Q-ROOM-2 what is 2+2?
model requests: 0
```

@friend is a third person in the room. The command from the message with @person's ID, and the room after it:

```text
$ openclaw config set channels.matrix.groupAllowFrom "['@person:mx.test']"
01:20:12.866 @person Q-PERSON-11 what is 2+2?
01:20:14.082 @bot ANSWER to Q-PERSON-11
01:20:18.925 @friend Q-FRIEND-11 what is 2+2?
01:20:24.988 @guest Q-GUEST-11 what is 2+2?
```

The same command with two people:

```text
$ openclaw config set channels.matrix.groupAllowFrom "['@person:mx.test','@friend:mx.test']"
01:20:44.053 @person Q-PERSON-12 what is 2+2?
01:20:44.433 @bot ANSWER to Q-PERSON-12
01:20:50.128 @friend Q-FRIEND-12 what is 2+2?
01:20:50.459 @bot ANSWER to Q-FRIEND-12
01:20:56.197 @guest Q-GUEST-12 what is 2+2?
```

It replaces the whole list, so a second run with @friend alone would have removed @person.

At this commit the base ran once and the change twice, from new containers. Two earlier runs per side, with other words in the message, had the same result. The saved Matrix settings of both sides are the same after setup, apart from the room IDs, which each Matrix server makes itself. The pictures show the two runs above.

`openclaw channels status` said "connected" and "healthy" on both. On the base, the Gateway log has no line about the ignored messages, and `openclaw doctor` names the empty `groupAllowFrom`. Published 2026.12.27, run once the same way, behaves like the base.

On settings that already list a room without allowed users, `openclaw channels add`, the terminal chat (`openclaw setup`, then `connect matrix`) and the channel setup of the Control UI (through Gateway calls, not in the browser) each ran once per side. All of them finished. The message came up with the change and not on the base.

## Starting points

The setup function of both sides ran with the same answers against a small local server, with the real room lookup. "Same" means that the saved settings of both sides are equal byte for byte. Setup also asked the same questions and sent the same number of requests to the server.

R and N are two rooms. alice is a person in a room's own `users`, carol one in `groupAllowFrom`, and dm one allowed for direct messages.

| State | Message shown | Saved settings |
|---|---|---|
| New setup, R entered | yes | same |
| New setup, no room entered | no | same |
| New setup, rooms question declined | no | same |
| New setup, rooms open | no | same |
| New setup, rooms disabled | no | same |
| New setup, dm allowed for direct messages | yes | same |
| carol in `groupAllowFrom`, R entered again | no | same |
| carol in `groupAllowFrom`, rooms kept | no | same |
| R without users, rooms kept | yes | same |
| R without users, entered again with N | yes | same |
| R without users under the older `rooms` key, rooms kept | yes | same |
| R has `users` alice, rooms kept | no | same |
| R has `users` alice, N has none, rooms kept | yes | same |
| R switched off, rooms kept | no | same |
| R switched off, N has no users, rooms kept | yes | same |
| Account inherits carol from the top level, R entered | no | same |
| Second account added, R entered | yes | same |
| `allowlistOnly` with open rooms, R listed, rooms kept | yes | same |
| `allowlistOnly`, rooms set to open in setup, R listed | yes | same |
| `allowlistOnly` with open rooms, no room listed | no | same |
| Rooms open by the default for all channels, R listed, rooms kept | no | same |
| R has `users` alice, entered again | yes | same |
| R has `users` alice, entered again with N | yes | same |
| R has `users` alice, carol in `groupAllowFrom`, entered again | no | same |
| R has `users` alice under the older `rooms` key, entered again with N | yes | same |
| R has only `tools`, entered again with N | yes | same |
| R switched off, entered again with N | yes | same |
| R switched off with `users` alice, entered again with N | yes | same |
| R switched off with `users` alice, carol in `groupAllowFrom`, entered again with N | no | same |
| R switched off, carol in `groupAllowFrom`, entered again with N | no | same |
| `*` has `users` alice, R and N entered | yes | same |
| Alias of R has `users` alice, R entered by ID with N | yes | same |
| R has `users` alice, entered by alias with N | yes | same |
| Alias of R has `users` alice, alias and N entered | yes | same |
| Alias of R has `users` alice, R entered by ID with N, server error during setup | yes | same |
| R has `users` alice, entered by alias with N, server error during setup | yes | same |
| Alias of R has `users` alice, alias and N entered, server error during setup | yes | same |
| Alias of R has `users` alice, R entered by ID with N, server does not answer during setup | yes | same |
| R has `users` alice, entered by alias with N, server does not answer during setup | yes | same |
| Alias of R has `users` alice, alias and N entered, server does not answer during setup | yes | same |
| Alias of R has `users` alice, alias and ID of R entered, server error during setup | yes | same |
| Account inherits R with `users` alice, R entered again with N | yes | same |
| Account inherits an alias of R with `users` alice, R entered by ID with N, server error during setup | yes | same |
| The name "Ops" has `users` alice, R ("Ops Backup") entered by ID | yes | same |
| R without users and its alias with `users` alice, rooms kept | yes | same |
| R without users in `groups`, and `users` alice in the older `rooms` key that is not used next to `groups`, R entered again | yes | same |
| `*` without users, alias of R with `users` alice, rooms kept | yes | same |
| R has only `tools`, N has no users, rooms kept | yes | same |
| Top level has an alias of R with `users` alice, the account switches inherited rooms off with empty `groups`, R entered by ID | yes | same |
| Top level has R with `users` alice for another account only, R entered | yes | same |
| R has an empty `users` list, rooms kept | yes | same |
| R without users, rooms emptied in setup | no | same |
| Top level has `users` alice for `*`, the account has empty `groups`, R entered | yes | same |
| Account saved as "Ops" with R without users, rooms kept | yes | same |
| Default account next to a named one, R entered | yes | same |
| R has `users` alice and its alias has none, rooms kept | yes | same |
| A room name that the server does not know entered | yes | same |

In every row with the message except the last two, the command from it, with another person's ID, let that person into a room that answered no one before. In the last two it changes nothing: alice is answered in R already, and the bot ignores a room name that it cannot look up. This was checked with the code that resolves the rooms at Gateway start and decides whose messages are accepted.

## Not covered

- Encrypted rooms, federation, and `openclaw onboard`, which uses the same Matrix questions.
- The Control UI in a browser.
- The command in a Windows shell.
- In a terminal of 80 columns the command for a named account wraps inside the box, at a space. Copied from there, it takes the border along.
- Entering rooms again still drops their other settings, such as `users`, `requireMention`, `tools`, `systemPrompt` and `enabled: false`, as on `main`. When a room loses `users` or `enabled: false` that way and no allowed users are saved for the account, the message comes up, and its command also opens that room to the people named in it. `openclaw doctor` gives the same advice on `main`.
