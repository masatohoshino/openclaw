# Proof

Tested with a build of this change at 4c42a895b27 (base `main` 0576dc8878d).

Two builds from source, base and change, each in its own Debian 12 container with Node 24.24.0, a real Gateway service and its own Matrix server (Tuwunel 1.9.3). The accounts are made up. The model is a scripted local endpoint that answers every request with "ANSWER to" and the message's tag; its first message in a room is the bot's introduction ("ANSWER to ?").

## Channels setup in the Control UI

Chromium opened the Gateway's own Control UI and clicked through Channels, Matrix, Run setup to the end, with the same answers on both sides. Saved before: `#team` with `users` mxtest-friend-b2 and a tool limit, `#archive` with `enabled: false`. In the room list, `#project:mx.test` was added behind the two saved rooms. Three people are in all three rooms: mxtest-person-a1, mxtest-friend-b2 and mxtest-guest-c3. Invite auto-join was already on.

On the base, setup showed the resolved room IDs and said nothing about people. Afterwards:

```text
## project
05:34:29 mxtest-person-a1: Q-PROJECTPERSON-1 2+2?
05:34:31 mxtest-friend-b2: Q-PROJECTFRIEND-1 2+2?
05:34:34 mxtest-guest-c3: Q-PROJECTGUEST-1 2+2?
## team
05:33:25 mxtest-bot-d4: ANSWER to ?
05:33:40 mxtest-friend-b2: Q-TEAMFRIEND-0 2+2?
05:33:42 mxtest-bot-d4: ANSWER to Q-TEAMFRIEND-0
05:34:36 mxtest-person-a1: Q-TEAMPERSON-1 2+2?
05:34:38 mxtest-friend-b2: Q-TEAMFRIEND-1 2+2?
05:34:40 mxtest-guest-c3: Q-TEAMGUEST-1 2+2?
## archive
05:34:42 mxtest-person-a1: Q-ARCHIVEPERSON-1 2+2?
05:34:44 mxtest-friend-b2: Q-ARCHIVEFRIEND-1 2+2?
05:34:46 mxtest-guest-c3: Q-ARCHIVEGUEST-1 2+2?
```

With the change, setup showed this after the room list:

```text
These room entries allow no one yet: (the IDs of #team, #archive and #project)
The bot ignores everyone in a room where no one is allowed. How to allow people:
https://docs.openclaw.ai/channels/matrix/access-control#allow-room-users
```

The saved settings of the Matrix rooms, on both sides (names instead of room IDs):

```text
before setup  team: users mxtest-friend-b2, tools deny exec | archive: enabled false
after setup   team: enabled true | archive: enabled true | project: enabled true
```

Messages ending in 1 were sent after setup. Then mxtest-person-a1 was added to the `users` of `#project`, the setting that the new docs section shows, under the room ID, with `openclaw config set` and a Gateway restart. Messages ending in 2 were sent after that:

```text
## project
12:10:26 mxtest-person-a1: Q-PROJECTPERSON-1 2+2?
12:10:28 mxtest-friend-b2: Q-PROJECTFRIEND-1 2+2?
12:10:30 mxtest-guest-c3: Q-PROJECTGUEST-1 2+2?
12:11:24 mxtest-person-a1: Q-PROJECTPERSON-2 2+2?
12:11:26 mxtest-bot-d4: ANSWER to Q-PROJECTPERSON-2
12:11:26 mxtest-friend-b2: Q-PROJECTFRIEND-2 2+2?
12:11:28 mxtest-guest-c3: Q-PROJECTGUEST-2 2+2?
## team
12:09:19 mxtest-bot-d4: ANSWER to ?
12:09:34 mxtest-friend-b2: Q-TEAMFRIEND-0 2+2?
12:09:35 mxtest-bot-d4: ANSWER to Q-TEAMFRIEND-0
12:10:32 mxtest-person-a1: Q-TEAMPERSON-1 2+2?
12:10:34 mxtest-friend-b2: Q-TEAMFRIEND-1 2+2?
12:10:36 mxtest-guest-c3: Q-TEAMGUEST-1 2+2?
12:11:30 mxtest-person-a1: Q-TEAMPERSON-2 2+2?
12:11:32 mxtest-friend-b2: Q-TEAMFRIEND-2 2+2?
12:11:34 mxtest-guest-c3: Q-TEAMGUEST-2 2+2?
## archive
12:10:38 mxtest-person-a1: Q-ARCHIVEPERSON-1 2+2?
12:10:40 mxtest-friend-b2: Q-ARCHIVEFRIEND-1 2+2?
12:10:42 mxtest-guest-c3: Q-ARCHIVEGUEST-1 2+2?
12:11:36 mxtest-person-a1: Q-ARCHIVEPERSON-2 2+2?
12:11:38 mxtest-friend-b2: Q-ARCHIVEFRIEND-2 2+2?
12:11:41 mxtest-guest-c3: Q-ARCHIVEGUEST-2 2+2?
```

The introduction in `#team` and the first question and answer there are from before setup. The pictures show these runs, the recordings show the two setups.

## First setup in the terminal

`openclaw configure --section channels` in a pseudo-terminal: Matrix, the recommended room list with `#project:mx.test`, and invite auto-join for the same room. Base:

```text
## project
05:35:56 mxtest-bot-d4: ANSWER to ?
05:36:01 mxtest-person-a1: Q-PERSON-1 2+2?
05:36:07 mxtest-guest-c3: Q-GUEST-1 2+2?
```

With the change, setup showed the same note for `#project`. Messages ending in 2 were sent after mxtest-person-a1 was added to the `users` of that room:

```text
## project
12:12:50 mxtest-bot-d4: ANSWER to ?
12:12:55 mxtest-person-a1: Q-PERSON-1 2+2?
12:13:01 mxtest-guest-c3: Q-GUEST-1 2+2?
12:13:42 mxtest-person-a1: Q-PERSON-2 2+2?
12:13:44 mxtest-bot-d4: ANSWER to Q-PERSON-2
12:13:48 mxtest-guest-c3: Q-GUEST-2 2+2?
```

## Starting points

The setup function of both sides ran with the same answers against a small local server, with the real room lookup. Who is answered was then worked out with the code that resolves the rooms at Gateway start and decides whose messages are accepted. Messages from four people were tried: alice is a person in a room's own `users`, carol one in `groupAllowFrom`, dm one allowed for direct messages, and bob is in no list, except in the one row that says so. R and N are two rooms. "Nobody" means nobody in both rooms.

The saved settings were identical to those of `main` in every row, character by character, and setup sent the same number of requests. So the last column holds for `main` too.

| State | Entries named in the note | Answered after setup |
|---|---|---|
| New setup, R entered | R | nobody |
| New setup, no room entered | none | nobody |
| New setup, rooms question declined | none | nobody |
| New setup, rooms open | none | R: alice, bob, carol, dm; N: alice, bob, carol, dm |
| New setup, rooms disabled | none | nobody |
| New setup, dm allowed for direct messages | R | nobody |
| carol in `groupAllowFrom`, R entered again | none | R: carol; N: nobody |
| carol in `groupAllowFrom`, rooms kept | none | R: carol; N: nobody |
| R without users, rooms kept | R | nobody |
| R without users, entered again with N | R, N | nobody |
| R without users under the older `rooms` key, rooms kept | R | nobody |
| R has `users` alice, rooms kept | none | R: alice; N: nobody |
| R has `users` alice, N has none, rooms kept | N | R: alice; N: nobody |
| R switched off, rooms kept | none | nobody |
| R switched off, N has no users, rooms kept | N | nobody |
| Account inherits carol from the top level, R entered | none | R: carol; N: nobody |
| Second account added, R entered | R | nobody |
| `allowlistOnly` with open rooms, R listed, rooms kept | R | nobody |
| `allowlistOnly`, rooms set to open in setup, R listed | R | nobody |
| `allowlistOnly` with open rooms, no room listed | none | nobody |
| Rooms open by the default for all channels, R listed, rooms kept | none | R: alice, bob, carol, dm; N: alice, bob, carol, dm |
| R has `users` alice, entered again | R | nobody |
| R has `users` alice, entered again with N | R, N | nobody |
| R has `users` alice, carol in `groupAllowFrom`, entered again | none | R: carol; N: nobody |
| R has `users` alice under the older `rooms` key, entered again with N | R, N | nobody |
| R has only `tools`, entered again with N | R, N | nobody |
| R switched off, entered again with N | R, N | nobody |
| R switched off with `users` alice, entered again with N | R, N | nobody |
| R switched off with `users` alice, carol in `groupAllowFrom`, entered again with N | none | R: carol; N: carol |
| R switched off, carol in `groupAllowFrom`, entered again with N | none | R: carol; N: carol |
| `*` has `users` alice, R and N entered | R, N | nobody |
| Alias of R has `users` alice, R entered by ID with N | R, N | nobody |
| R has `users` alice, entered by alias with N | R, N | nobody |
| Alias of R has `users` alice, alias and N entered | R, N | nobody |
| Alias of R has `users` alice, R entered by ID with N, server error during setup | R, N | nobody |
| R has `users` alice, entered by alias with N, server error during setup | N, alias of R | nobody |
| Alias of R has `users` alice, alias and N entered, server error during setup | N, alias of R | nobody |
| Alias of R has `users` alice, R entered by ID with N, server does not answer during setup | R, N | nobody |
| R has `users` alice, entered by alias with N, server does not answer during setup | N, alias of R | nobody |
| Alias of R has `users` alice, alias and N entered, server does not answer during setup | N, alias of R | nobody |
| Alias of R has `users` alice, alias and ID of R entered, server error during setup | R, alias of R | nobody |
| Account inherits R with `users` alice, R entered again with N | N | R: alice; N: nobody |
| Account inherits an alias of R with `users` alice, R entered by ID with N, server error during setup | R, N | nobody |
| The name "Ops" has `users` alice, R ("Ops Backup") entered by ID | R | nobody |
| R without users and its alias with `users` alice, rooms kept | R | nobody |
| R without users in `groups`, and `users` alice in the older `rooms` key that is not used next to `groups`, R entered again | R | nobody |
| `*` without users, alias of R with `users` alice, rooms kept | `*` | R: alice; N: nobody |
| R has only `tools`, N has no users, rooms kept | R, N | nobody |
| Top level has an alias of R with `users` alice, the account switches inherited rooms off with empty `groups`, R entered by ID | R | nobody |
| Top level has R with `users` alice for another account only, R entered | R | nobody |
| R has an empty `users` list, rooms kept | R | nobody |
| R without users, rooms emptied in setup | none | nobody |
| Top level has `users` alice for `*`, the account has empty `groups`, R entered | R | R: nobody; N: alice |
| Account saved as "Ops" with R without users, rooms kept | R | nobody |
| Default account next to a named one, R entered | R | nobody |
| R has `users` alice and its alias has none, rooms kept | alias of R | R: alice; N: nobody |
| A room name that the server does not know entered | My Room | nobody |
| R listed by ID and N by nothing, blank entry in `groupAllowFrom`, rooms kept | R | nobody |
| R has only a blank user, rooms kept | R | nobody |
| Alias of R without users, rooms kept | alias of R | nobody |
| Alias of R without users, rooms kept, server error during setup | alias of R | nobody |
| Alias of R without users, rooms kept, server does not answer during setup | alias of R | nobody |
| Two aliases, one unknown to the server, without users, rooms kept | alias of R, unknown alias | nobody |
| R saved as `room:` and its ID with `users` alice, entered as shown with N | R, N | nobody |
| R saved with `users` alice, entered as `room:` and its ID with N | R, N | nobody |
| Plain name without users, rooms kept | Project Room | nobody |
| `*` without users, rooms kept | `*` | nobody |
| Account inherits a switched-off R, N entered | N | nobody |
| Account inherits a switched-off R, kept in the list with N | R, N | nobody |
| Account inherits R without users, rooms kept | R | nobody |
| Account inherits R without users under the older `rooms` key, rooms kept | R | nobody |
| Alias of R is switched off, R entered by ID with N | R, N | nobody |
| Alias of R is switched off, alias and ID of R entered | R | nobody |
| Alias of R is switched off, alias and ID of R entered, server error during setup | R, alias of R | nobody |
| Saved room name, known now, list confirmed, carol allowed | none | R: carol; N: nobody |
| Saved room name, known now, N added, carol allowed | none | R: carol; N: carol |
| Saved room name, known now, list confirmed | R | nobody |
| Saved room name, known now, rooms question declined | Ops Backup | nobody |
| Saved room name with `users` alice, name matching off, list confirmed | R | nobody |
| Saved room name with `users` alice, name matching off, list confirmed, carol allowed | none | R: carol; N: nobody |
| Saved part of a room name with `users` alice, name matching off, list confirmed | R | nobody |
| Saved room name with `users` alice, name matching on, list confirmed | R | nobody |
| Unknown room name saved, list confirmed, carol allowed | none | nobody |
| ID and alias of R, ID taken off, carol allowed, server error during setup | none | R: carol; N: nobody |
| Two aliases of R, one taken off, carol allowed, server error during setup | none | R: carol; N: nobody |
| Dead alias, N, `*`; N taken off, carol allowed | none | R: carol; N: carol |
| `*`, R and a dead alias; R taken off, carol allowed | none | R: carol; N: carol |
| Dead alias and N switched off, list confirmed, carol allowed | none | R: nobody; N: carol |
| Top level has R switched off, the account has empty `groups`, R entered, carol allowed | none | R: carol; N: nobody |
| Top level has R switched off, the account has empty `groups`, R entered | R | nobody |
| R switched off by ID, its name with `users` alice, name matching on, ID taken off | R | nobody |
| R without users by ID, its name with `users` alice, name matching on, ID taken off | R | nobody |
| Three aliases, one without users, rooms question declined | alias of R | nobody |
| Three aliases, one without users, rooms question declined, server does not answer during setup | alias of R | nobody |
| R switched off and taken off, `*` with `users` alice kept | `*` | nobody |
| Alias of R with `users` alice typed in capitals | alias in capitals | nobody |
| ID of R and its alias, both without users, rooms question declined | R, alias of R | nobody |
| Account adds `users` bob to the alias of a switched-off room, list confirmed | R | nobody |
| `ops`: alias of R switched off in the shared settings, list confirmed, carol allowed | none | R: carol; N: nobody |
| `ops`: alias of R switched off in the shared settings, list confirmed | R | nobody |
| `ops`: shared alias of R with `users` alice, N added | R, N | nobody |
| `ops`: shared alias of R with `users` alice, list confirmed | R | nobody |
| `*` with `users` alice and N, N taken off | `*` | nobody |
| `ops`: shared `room:` and its ID with `users` alice, list confirmed | none | R: alice; N: nobody |
| `ops`: shared `room:` and its ID with `users` alice, N added | N | R: alice; N: nobody |
| `ops`: shared `room:` and its ID with `users` alice and own R, rooms question declined | none | R: alice; N: nobody |
| `ops`: shared `room:` and its ID without users, list confirmed | `room:` and its ID | nobody |
| Second alias of R off, alias with `users` alice, list confirmed, lookup of the second alias fails | R, second alias of R | nobody |
| Second alias of R off, alias with `users` alice, N added, lookup of the second alias fails | R, N, second alias of R | nobody |
| Second alias of R without users, alias with `users` alice, carol allowed, lookup of the second alias fails | none | R: carol; N: nobody |
| Room name of R off, alias with `users` alice, name matching on, room name not readable | R, Ops Backup | nobody |
| Second alias of R off, alias with `users` alice, list confirmed | R | nobody |
| Name `Ops` with `users` alice, name matching on, five more rooms with similar names, list confirmed | R | nobody |
| Ignored room name without users, `*` and N with `users` alice, carol allowed, list confirmed, server error during setup | none | R: carol; N: carol |
| Ignored room name with `users` alice, `*` and N with `users` alice, carol allowed, list confirmed, server error during setup | none | R: carol; N: carol |
| Ignored room name switched off, `*` and N with `users` alice, carol allowed, list confirmed, server error during setup | none | R: carol; N: carol |
| New setup, a room name that the server does not know entered | My Room | nobody |
| New setup, name of R entered, server error during setup | Ops Backup | nobody |
| The name of R has `users` alice, name matching off, rooms kept | none | nobody |
| carol in `groupAllowFrom`, name of R entered, server error during setup | none | nobody |
| `*` with `users` alice, name of R without, rooms kept | Ops Backup | R: alice; N: alice |
| New setup, R and its alias entered, server error during setup | R, alias of R | nobody |
| R has `users` alice, its alias has none, both entered by setup before, rooms kept | alias of R | R: alice; N: nobody |
| `ops`: shared `room:` and its ID switched off, own R without users, rooms kept | none | nobody |

The same comparison ran over 191,192 generated combinations. R is saved by ID, as `room:` and its ID, by one or two aliases or by name, next to an alias that no longer exists and `*`, each with or without `users` or switched off, and in different orders. The settings belong to the account, are shared, or both. `groupAllowFrom` and name matching are on or off. The list is confirmed, changed, or the question is declined. The server answers, fails, or fails for a single alias or room name.

- Saved settings and requests: identical to `main` in all of them.
- The note came up in 81,828. For R and N, the entry that the Gateway uses for the room was never named while someone was answered there, and never left out while the allowlist refused everyone there.
- In 4,500 of the combinations the note names an alias or a name without `users`, while another entry of the same room, or `*`, lets someone in. Setup does not look saved aliases and names up, so it cannot tell. The note speaks about the entry, which does allow no one, and the docs section says which entry counts.
- In 1,478 of the combinations nobody is answered because the Gateway has no entry for the room: a name or alias was not matched, or its lookup failed. Adding `users` under such an entry changes nothing. Setup does not say that; the docs section says to use the room ID.

## Still the same as on `main`

- When you enter the room list again, each room gets a new entry without its earlier settings: its `users`, its tool limits, and whether it was switched off. The docs now say so. Setup names such an entry if it allows no one any more. If `groupAllowFrom` holds someone, that person is answered there, and no note comes up.
- A user list that holds only display names counts as filled. The Gateway ignores such names unless `dangerouslyAllowNameMatching` is on, so the room can stay silent without a note.

## Not covered

- Encrypted rooms, federation, and `openclaw onboard`, which uses the same Matrix questions.
- `openclaw channels add` and the terminal chat were not run at this commit. They call the same setup function.
- A named account was checked by tests and by the comparison above, not in a real run.
