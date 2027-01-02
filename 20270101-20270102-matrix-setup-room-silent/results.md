# Proof

Tested with a build of this change at 4a53a53e4ad (base `main` 0576dc8878d).

Two builds from source, base and change, each in its own Debian 12 container with Node 24.24.0, a real Gateway service and its own Matrix server (Tuwunel 1.9.3). The accounts are made up. The model is a scripted local endpoint that answers every request with "ANSWER to" and the message's tag; its first message in a room is the bot's introduction ("ANSWER to ?").

## Channels setup in the Control UI

Chromium opened the Gateway's own Control UI and clicked through Channels, Matrix, Run setup to the end, with the same answers on both sides. Saved before: `#team` with `users` mxtest-friend-b2 and a tool limit, `#archive` with `enabled: false`. In the room list, `#project:mx.test` was added behind the two saved rooms. Three people are in all three rooms: mxtest-person-a1, mxtest-friend-b2 and mxtest-guest-c3. Invite auto-join was already on.

On the base, setup asked nothing about people. Afterwards:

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

The Matrix rooms in the saved settings (names instead of room IDs):

```text
before setup  team: users mxtest-friend-b2, tools deny exec | archive: enabled false
after setup   team: enabled true | archive: enabled true | project: enabled true
```

With the change, setup asked "The bot answers no one in #project:mx.test (ID) yet. Add people it answers there?". The answers were "Yes" and mxtest-person-a1. Afterwards:

```text
## project
06:49:37 mxtest-person-a1: Q-PROJECTPERSON-1 2+2?
06:49:38 mxtest-bot-d4: ANSWER to Q-PROJECTPERSON-1
06:49:40 mxtest-friend-b2: Q-PROJECTFRIEND-1 2+2?
06:49:42 mxtest-guest-c3: Q-PROJECTGUEST-1 2+2?
## team
06:48:31 mxtest-bot-d4: ANSWER to ?
06:48:45 mxtest-friend-b2: Q-TEAMFRIEND-0 2+2?
06:48:47 mxtest-bot-d4: ANSWER to Q-TEAMFRIEND-0
06:49:44 mxtest-person-a1: Q-TEAMPERSON-1 2+2?
06:49:46 mxtest-friend-b2: Q-TEAMFRIEND-1 2+2?
06:49:46 mxtest-bot-d4: ANSWER to Q-TEAMFRIEND-1
06:49:48 mxtest-guest-c3: Q-TEAMGUEST-1 2+2?
## archive
06:49:50 mxtest-person-a1: Q-ARCHIVEPERSON-1 2+2?
06:49:52 mxtest-friend-b2: Q-ARCHIVEFRIEND-1 2+2?
06:49:54 mxtest-guest-c3: Q-ARCHIVEGUEST-1 2+2?
```

```text
before setup  team: users mxtest-friend-b2, tools deny exec | archive: enabled false
after setup   team: users mxtest-friend-b2, tools deny exec | archive: enabled false | project: enabled true, users mxtest-person-a1
```

The introduction in `#team` and the first question and answer there are from before setup. The pictures and recordings show these runs.

## First setup in the terminal

`openclaw configure --section channels` in a pseudo-terminal: Matrix, the recommended room list with `#project:mx.test`, and invite auto-join for the same room. Base:

```text
## project
05:35:56 mxtest-bot-d4: ANSWER to ?
05:36:01 mxtest-person-a1: Q-PERSON-1 2+2?
05:36:07 mxtest-guest-c3: Q-GUEST-1 2+2?
```

Change, with "Yes" and mxtest-person-a1 at the new question:

```text
## project
06:51:05 mxtest-bot-d4: ANSWER to ?
06:51:10 mxtest-person-a1: Q-PERSON-1 2+2?
06:51:11 mxtest-bot-d4: ANSWER to Q-PERSON-1
06:51:16 mxtest-guest-c3: Q-GUEST-1 2+2?
```

Then a second, named account was added for the same room in a terminal of 80 columns, with mxtest-friend-b2 at the question. Both questions were readable there. The person was saved under the named account only; the room was not tried with that account.

## Starting points

The setup function of both sides ran with the same answers against a small local server, with the real room lookup. Who is answered was then worked out with the code that resolves the rooms at Gateway start and decides whose messages are accepted. Messages from four people were tried: alice is a person in a room's own `users`, carol one in `groupAllowFrom`, dm one allowed for direct messages, and bob is the one entered at the new question. R and N are two rooms. "Nobody" means nobody in both rooms.

| State | Asks about | Says it could not confirm | Answered before setup | After setup on `main` | With the change, "No" or not asked | With the change, bob entered |
|---|---|---|---|---|---|---|
| New setup, R entered | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| New setup, no room entered | no | no | nobody | nobody | nobody | nobody |
| New setup, rooms question declined | no | no | nobody | nobody | nobody | nobody |
| New setup, rooms open | no | no | nobody | R: alice, bob, carol, dm; N: alice, bob, carol, dm | R: alice, bob, carol, dm; N: alice, bob, carol, dm | R: alice, bob, carol, dm; N: alice, bob, carol, dm |
| New setup, rooms disabled | no | no | nobody | nobody | nobody | nobody |
| New setup, dm allowed for direct messages | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| carol in `groupAllowFrom`, R entered again | no | no | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody |
| carol in `groupAllowFrom`, rooms kept | no | no | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody |
| R without users, rooms kept | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| R without users, entered again with N | R, N | no | nobody | nobody | nobody | R: bob; N: bob |
| R without users under the older `rooms` key, rooms kept | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| R has `users` alice, rooms kept | no | no | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: nobody |
| R has `users` alice, N has none, rooms kept | N | no | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: bob |
| R switched off, rooms kept | no | no | nobody | nobody | nobody | nobody |
| R switched off, N has no users, rooms kept | N | no | nobody | nobody | nobody | R: nobody; N: bob |
| Account inherits carol from the top level, R entered | no | no | nobody | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody |
| Second account added, R entered | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| `allowlistOnly` with open rooms, R listed, rooms kept | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| `allowlistOnly`, rooms set to open in setup, R listed | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| `allowlistOnly` with open rooms, no room listed | no | no | nobody | nobody | nobody | nobody |
| Rooms open by the default for all channels, R listed, rooms kept | no | no | R: alice, bob, carol, dm; N: alice, bob, carol, dm | R: alice, bob, carol, dm; N: alice, bob, carol, dm | R: alice, bob, carol, dm; N: alice, bob, carol, dm | R: alice, bob, carol, dm; N: alice, bob, carol, dm |
| R has `users` alice, entered again | no | no | R: alice; N: nobody | nobody | R: alice; N: nobody | R: alice; N: nobody |
| R has `users` alice, entered again with N | N | no | R: alice; N: nobody | nobody | R: alice; N: nobody | R: alice; N: bob |
| R has `users` alice, carol in `groupAllowFrom`, entered again | no | no | R: alice; N: nobody | R: carol; N: nobody | R: alice; N: nobody | R: alice; N: nobody |
| R has `users` alice under the older `rooms` key, entered again with N | N | no | R: alice; N: nobody | nobody | R: alice; N: nobody | R: alice; N: bob |
| R has only `tools`, entered again with N | R, N | no | nobody | nobody | nobody | R: bob; N: bob |
| R switched off, entered again with N | N | no | nobody | nobody | nobody | R: nobody; N: bob |
| R switched off with `users` alice, entered again with N | N | no | nobody | nobody | nobody | R: nobody; N: bob |
| R switched off with `users` alice, carol in `groupAllowFrom`, entered again with N | no | no | nobody | R: carol; N: carol | R: nobody; N: carol | R: nobody; N: carol |
| R switched off, carol in `groupAllowFrom`, entered again with N | no | no | nobody | R: carol; N: carol | R: nobody; N: carol | R: nobody; N: carol |
| `*` has `users` alice, R and N entered | R, N | no | R: alice; N: alice | nobody | nobody | R: bob; N: bob |
| Alias of R has `users` alice, R entered by ID with N | R, N | no | R: alice; N: nobody | nobody | nobody | R: bob; N: bob |
| R has `users` alice, entered by alias with N | N | no | R: alice; N: nobody | nobody | R: alice; N: nobody | R: alice; N: bob |
| Alias of R has `users` alice, alias and N entered | R, N | no | R: alice; N: nobody | nobody | nobody | R: bob; N: bob |
| Alias of R has `users` alice, R entered by ID with N, server error during setup | R, N | no | R: alice; N: nobody | nobody | nobody | R: bob; N: bob |
| R has `users` alice, entered by alias with N, server error during setup | N | alias of R | R: alice; N: nobody | nobody | nobody | R: nobody; N: bob |
| Alias of R has `users` alice, alias and N entered, server error during setup | N | alias of R | R: alice; N: nobody | nobody | nobody | R: nobody; N: bob |
| Alias of R has `users` alice, R entered by ID with N, server does not answer during setup | R, N | no | R: alice; N: nobody | nobody | nobody | R: bob; N: bob |
| R has `users` alice, entered by alias with N, server does not answer during setup | N | alias of R | R: alice; N: nobody | nobody | nobody | R: nobody; N: bob |
| Alias of R has `users` alice, alias and N entered, server does not answer during setup | N | alias of R | R: alice; N: nobody | nobody | nobody | R: nobody; N: bob |
| Alias of R has `users` alice, alias and ID of R entered, server error during setup | R | alias of R | R: alice; N: nobody | nobody | nobody | R: bob; N: nobody |
| Account inherits R with `users` alice, R entered again with N | N | no | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: bob |
| Account inherits an alias of R with `users` alice, R entered by ID with N, server error during setup | R, N | no | R: alice; N: nobody | nobody | nobody | R: bob; N: bob |
| The name "Ops" has `users` alice, R ("Ops Backup") entered by ID | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| R without users and its alias with `users` alice, rooms kept | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| R without users in `groups`, and `users` alice in the older `rooms` key that is not used next to `groups`, R entered again | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| `*` without users, alias of R with `users` alice, rooms kept | no | * | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: nobody |
| R has only `tools`, N has no users, rooms kept | R, N | no | nobody | nobody | nobody | R: bob; N: bob |
| Top level has an alias of R with `users` alice, the account switches inherited rooms off with empty `groups`, R entered by ID | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| Top level has R with `users` alice for another account only, R entered | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| R has an empty `users` list, rooms kept | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| R without users, rooms emptied in setup | no | no | nobody | nobody | nobody | nobody |
| Top level has `users` alice for `*`, the account has empty `groups`, R entered | R | no | nobody | R: nobody; N: alice | R: nobody; N: alice | R: bob; N: alice |
| Account saved as "Ops" with R without users, rooms kept | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| Default account next to a named one, R entered | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| R has `users` alice and its alias has none, rooms kept | no | alias of R | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: nobody |
| A room name that the server does not know entered | no | My Room | nobody | nobody | nobody | nobody |
| R listed by ID and N by nothing, blank entry in `groupAllowFrom`, rooms kept | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| R has only a blank user, rooms kept | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| Alias of R without users, rooms kept | no | alias of R | nobody | nobody | nobody | nobody |
| Alias of R without users, rooms kept, server error during setup | no | alias of R | nobody | nobody | nobody | nobody |
| Alias of R without users, rooms kept, server does not answer during setup | no | alias of R | nobody | nobody | nobody | nobody |
| Two aliases, one unknown to the server, without users, rooms kept | no | alias of R, unknown alias | nobody | nobody | nobody | nobody |
| R saved as `room:` and its ID with `users` alice, entered as shown with N | N | no | R: alice; N: nobody | nobody | R: alice; N: nobody | R: alice; N: bob |
| R saved with `users` alice, entered as `room:` and its ID with N | N | no | R: alice; N: nobody | nobody | R: alice; N: nobody | R: alice; N: bob |
| Plain name without users, rooms kept | no | Project Room | nobody | nobody | nobody | nobody |
| `*` without users, rooms kept | no | * | nobody | nobody | nobody | nobody |
| Account inherits a switched-off R, N entered | N | no | nobody | nobody | nobody | R: nobody; N: bob |
| Account inherits a switched-off R, kept in the list with N | N | no | nobody | nobody | nobody | R: nobody; N: bob |
| Account inherits R without users, rooms kept | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| Account inherits R without users under the older `rooms` key, rooms kept | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| Alias of R is switched off, R entered by ID with N | R, N | no | nobody | nobody | nobody | R: bob; N: bob |
| Alias of R is switched off, alias and ID of R entered | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| Alias of R is switched off, alias and ID of R entered, server error during setup | R | alias of R | nobody | nobody | nobody | R: bob; N: nobody |
| Saved room name, known now, list confirmed, carol allowed | no | no | nobody | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody |
| Saved room name, known now, N added, carol allowed | no | no | nobody | R: carol; N: carol | R: carol; N: carol | R: carol; N: carol |
| Saved room name, known now, list confirmed | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| Saved room name, known now, rooms question declined | no | Ops Backup | nobody | nobody | nobody | nobody |
| Saved room name with `users` alice, name matching off, list confirmed | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| Saved room name with `users` alice, name matching off, list confirmed, carol allowed | no | no | nobody | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody |
| Saved part of a room name with `users` alice, name matching off, list confirmed | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| Saved room name with `users` alice, name matching on, list confirmed | R | no | R: alice; N: nobody | nobody | nobody | R: bob; N: nobody |
| Unknown room name saved, list confirmed, carol allowed | no | no | nobody | nobody | nobody | nobody |
| ID and alias of R, ID taken off, carol allowed, server error during setup | no | no | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody |
| Two aliases of R, one taken off, carol allowed, server error during setup | no | no | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody |
| Dead alias, N, `*`; N taken off, carol allowed | no | no | R: carol; N: carol | R: carol; N: carol | R: carol; N: carol | R: carol; N: carol |
| `*`, R and a dead alias; R taken off, carol allowed | no | no | R: carol; N: carol | R: carol; N: carol | R: carol; N: carol | R: carol; N: carol |
| Dead alias and N switched off, list confirmed, carol allowed | no | no | nobody | R: nobody; N: carol | nobody | nobody |
| Top level has R switched off, the account has empty `groups`, R entered, carol allowed | no | no | nobody | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody |
| Top level has R switched off, the account has empty `groups`, R entered | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| R switched off by ID, its name with `users` alice, name matching on, ID taken off | no | no | nobody | nobody | nobody | nobody |
| R without users by ID, its name with `users` alice, name matching on, ID taken off | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| Three aliases, one without users, rooms question declined | no | alias of R | nobody | nobody | nobody | nobody |
| Three aliases, one without users, rooms question declined, server does not answer during setup | no | alias of R | nobody | nobody | nobody | nobody |
| R switched off and taken off, `*` with `users` alice kept | no | * | R: nobody; N: alice | nobody | nobody | nobody |
| Alias of R with `users` alice typed in capitals | no | alias in capitals | R: alice; N: nobody | nobody | nobody | nobody |
| ID of R and its alias, both without users, rooms question declined | R | alias of R | nobody | nobody | nobody | R: bob; N: nobody |
| Account adds `users` bob to the alias of a switched-off room, list confirmed | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| `ops`: alias of R switched off in the shared settings, list confirmed, carol allowed | no | no | nobody | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody |
| `ops`: alias of R switched off in the shared settings, list confirmed | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| `ops`: shared alias of R with `users` alice, N added | R, N | no | R: alice; N: nobody | nobody | nobody | R: bob; N: bob |
| `ops`: shared alias of R with `users` alice, list confirmed | R | no | R: alice; N: nobody | nobody | nobody | R: bob; N: nobody |
| `*` with `users` alice and N, N taken off | no | * | R: alice; N: nobody | nobody | nobody | nobody |
| `ops`: shared `room:` and its ID with `users` alice, list confirmed | no | no | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: nobody |
| `ops`: shared `room:` and its ID with `users` alice, N added | N | no | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: bob |
| `ops`: shared `room:` and its ID with `users` alice and own R, rooms question declined | no | no | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: nobody | R: alice; N: nobody |
| `ops`: shared `room:` and its ID without users, list confirmed | no | no | nobody | nobody | nobody | nobody |
| Second alias of R off, alias with `users` alice, list confirmed, lookup of the second alias fails | R | second alias of R | nobody | nobody | nobody | R: bob; N: nobody |
| Second alias of R off, alias with `users` alice, N added, lookup of the second alias fails | R, N | second alias of R | nobody | nobody | nobody | R: bob; N: bob |
| Second alias of R without users, alias with `users` alice, carol allowed, lookup of the second alias fails | no | no | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody | R: carol; N: nobody |
| Room name of R off, alias with `users` alice, name matching on, room name not readable | R | Ops Backup | nobody | nobody | nobody | R: bob; N: nobody |
| Second alias of R off, alias with `users` alice, list confirmed | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| Name `Ops` with `users` alice, name matching on, five more rooms with similar names, list confirmed | R | no | nobody | nobody | nobody | R: bob; N: nobody |
| Ignored room name without users, `*` and N with `users` alice, carol allowed, list confirmed, server error during setup | no | no | R: alice; N: alice | R: carol; N: carol | R: carol; N: alice | R: carol; N: alice |
| Ignored room name with `users` alice, `*` and N with `users` alice, carol allowed, list confirmed, server error during setup | no | no | R: alice; N: alice | R: carol; N: carol | R: carol; N: alice | R: carol; N: alice |
| Ignored room name switched off, `*` and N with `users` alice, carol allowed, list confirmed, server error during setup | no | no | R: alice; N: alice | R: carol; N: carol | R: carol; N: alice | R: carol; N: alice |

Setup sent the same number of requests to the server as `main` in every row, and saved the same room keys.

The same comparison with `main` also ran over 191,192 generated combinations. R is saved by ID, as `room:` and its ID, by one or two aliases or by name, next to an alias that no longer exists and `*`, each with or without `users` or switched off, and in different orders. The settings belong to the account, are shared, or both. `groupAllowFrom` and name matching are on or off. The list is confirmed, changed, or the question is declined. The server answers, fails, or fails for a single alias or room name, and some servers have several rooms with similar names. 72,000 of the combinations are random mixes of all this.

In all of them the requests and the room keys are those of `main`, and wherever the question named a room, the person entered there is answered. Apart from that person, who is answered differs in two ways only:

- Someone is answered whom `main` shuts out, in a room saved by its ID. That person was answered there before setup, or is in the saved `users` of a room that setup switches back on from Disabled. The second case is not among the combinations above, because none of them starts from Disabled; it came up in a separate check.
- Someone is not answered whom `main` lets in, because a saved rule of a room listed by its ID still holds: its `users`, `enabled: false`, or empty `users` with which an account replaces the shared ones. That person was not answered before setup either.

## Still the same as on `main`

- A room listed by alias or name gets a new entry without its earlier settings, and so does `*`. A switched-off room that is listed by alias is switched on again, and people allowed through `groupAllowFrom` are answered there.
- In a named account, a room that the shared settings list by alias or name gets a new entry as well. It replaces the shared settings of that room for this account.
- A newly listed room gets its own entry, so people allowed through `*` are not answered there.
- If the shared settings write a room as `room:!id`, that entry alone decides for a named account after the list is confirmed. What the account had added under `room:!id` is lost. If the shared entry allows nobody, the room stays silent, and setup does not ask.
- An account whose own room list is empty hides the shared rooms. As soon as setup adds a room to it, the shared rooms apply again.
- Some rooms stay silent without a message about them. This came up in 4,009 of the combinations; 1,321 of these were sorted by cause, and `main` answers nobody there either. The kinds found:
  - The `room:!id` case above.
  - A room that is listed only by a name or alias which setup does not look up or cannot match, while `groupAllowFrom` holds someone or the entry itself has `users` or is switched off.
  - A room listed by name, when setup matches another room with a similar name, as `main` does. The question is then about that other room and shows its ID.

## Not covered

- Encrypted rooms, federation, and `openclaw onboard`, which uses the same Matrix questions.
- `openclaw channels add` and the terminal chat were not run at this commit. They call the same setup function.
