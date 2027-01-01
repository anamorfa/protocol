# Playing a session

A session plays one of the account's characters: a Scribe in the world, which walks a map under
fog of war and opens Rifts with the enemy groups it meets. A training session is a single fight
against an encounter instead, with no character. An account has **one open session** at a time.

Everything a session does is stored as it happens. The server answers an action only once its
result is written, so nothing a client was told is lost if the server restarts: reconnect, and the
character, its walk and its fight are where they were.

## 0. Sign in

Players sign in with OpenID Connect, Authorization Code with PKCE (S256), against the server's
Keycloak realm. The discovery document is at `<issuer>/.well-known/openid-configuration`; in local
development the issuer is `http://localhost:8180/realms/anamorfa`. Clients are registered by the
Anamorfa team; ask for a client id.

Scopes:

| Scope | Allows |
| --- | --- |
| `play` | creating sessions and sending actions |
| `profile.read` | `GET /me`: the account id and name |
| `characters.manage` | creating characters and changing their sets |

Access tokens last 5 minutes. Refresh them with the refresh token before they expire.

`POST /sessions` takes the access token as `Authorization: Bearer <token>`; the player's name comes
from the account. Refusals:

| Status | `reason_key` | When |
| --- | --- | --- |
| 401 | `auth.missing_token` | no `Authorization: Bearer` header |
| 401 | `auth.invalid_token` | the token is malformed, forged or expired |
| 403 | `auth.missing_scope` | the token lacks `play` |
| 429 | `rate.limited` | too many sessions; `Retry-After` gives the seconds to wait |

## 1. Characters

```
POST /characters      { "name": "Ronald", "map": "first_clearing", "looks": { "base": "stone" } }   (characters.manage)
→ 201                 { "id": "7c9e…", "name": "Ronald", "map": "first_clearing", "in_rift": false }

GET /characters       (profile.read)
→ 200                 { "characters": [ { "id": "7c9e…", "name": "Ronald", "map": "first_clearing", "in_rift": false } ] }

PUT /characters/{id}/sets   { "sets": [ … ] }                                     (characters.manage)
→ 200                 { "id": "7c9e…", "name": "Ronald", "map": "first_clearing", "in_rift": false }
```

Schemas: `character-request`, `character`, `character-list`, `sets-request`.

- A new Scribe starts on the start Anchor of `map` (`first_clearing`, the default, or
  `still_crypt`) with the starting loadout, which the server decides: its weapons are made for the
  character (+0, no slots), each with a `granted_start` entry in its history. `POST /characters`
  takes no `sets`: arrange them afterwards with `PUT …/sets`.
- `looks` chooses a free look for some slots (`GET /rules`, `looks`); every slot left out gets its default.
  A look that does not exist, is of another slot, or is not free: `character.invalid_look`.
- A name is trimmed, then must be 3 to 20 characters of letters, digits, spaces, `-` and `_`, and
  unique in the account, ignoring case. An account has one character: its Scribe, who fights beside a
  roster of members (see "Roster and team").
- Sets change freely outside Rifts. A main hand is `{weapon: stack_id}`, naming a weapon the
  Scribe owns, in its inventory or in one of its sets (see "Weapons"). The weapons named leave the
  inventory and the ones that leave the sets go back to it, in one write. If the character's session
  is open, its client gets a `sets_changed` event with the new sets (each main hand is
  `{weapon: <the weapon stack>}`) and an `inventory_changed` with reason `equipped`.
- A character of another account answers as if it did not exist (`404`).
- Creating a character and changing sets share one limit per player: past it, `429` with
  `rate.limited` and `Retry-After`, as for sessions.

Refusals, besides the sign-in ones of section 0 and the set keys of section 2:

| Status | `reason_key` | When |
| --- | --- | --- |
| 400 | `character.invalid_name` | the name is too short, too long, or has other characters |
| 400 | `character.invalid_look` | `looks` names a look that does not exist, is of another slot, or is not free |
| 409 | `character.name_taken` | the account already has a character with that name |
| 409 | `character.too_many` | the account has as many characters as it may |
| 409 | `character.in_rift` | `PUT …/sets` while the character fights |
| 409 | `character.outdated` | `PUT …/sets` while no session plays the character and its stored state predates the content (old forms, sets without weapons): open a session once, which converts it and tells `content_converted`, then arrange |
| 409 | `set.weapon_twice` | `PUT …/sets` names one weapon twice |
| 409 | `set.weapon_broken` | `PUT …/sets` names a broken weapon |
| 409 | `set.not_your_weapon` | `PUT …/sets` names a stack that is not a weapon the character owns |
| 409 | `set.inventory_full` | the weapons coming out of the sets would not fit in the inventory |
| 404 | `character.not_found` | no such character in this account |

## 2. Create a session

```
POST /sessions        { "character_id": "7c9e…" }
→ 201                 { "session_id": "s-…", "token": "…", "character_id": "7c9e…", "map": "first_clearing", "encounter": null }

POST /sessions        { "encounter": "rift_trial", "seed": 42 }
→ 201                 { "session_id": "s-…", "token": "…", "character_id": null, "map": null, "encounter": "rift_trial" }
```

- `{character_id}` opens the character where it stands, a fight in progress included. Its map and
  sets belong to it: they are not part of the request.
- Both forms take an optional `style`: how this client draws the world (`ascii`, `pixel_2d`, `isometric` or
  `3d`). The other Scribes see it, with the client you signed in through (see "Other Scribes"). Without it,
  they see no style and draw you in their own.
- `{encounter, sets?, seed?}` opens a training fight (`rift_trial`, `rift_first_steps` or
  `rift_echoes`). It changes no character. `seed` is 0..2147483647.
- **One open session per account.** Opening a session closes the account's open one, whatever it
  was: its connection closes with `4409` (`session.replaced`). If it played the same character,
  the new session takes everything over, a fight in progress included, on the same turn.

A training `sets` holds 1 to `max_sets` gear sets (`GET /rules` gives `max_sets`); the
first one starts active, and without `sets` the Scribe gets the starting loadout. A training Scribe
has no inventory, so its `main_hand` still names `essence`, `form` and `grip`, and the server makes a
basic weapon of it (+0, no slots); the snapshot then shows it as a weapon stack. A character's sets
name weapons instead (`PUT …/sets`). The same rules check both. A set is a
`main_hand` and an optional `off_hand` (`essence`, `form`).
An off hand must pair with the main hand: `GET /rules` lists, for each off-hand form, the main-hand
forms it goes with (`pairs_with`). Its attack and damage bonuses add to the main hand's strikes.
`active_set` is always below the number of sets.
Sets are addressed by their 0-based index.

Schemas: `session-request`, `session-response`. A bad body answers 400 with a `reason_key`:

- `session.invalid_request`: the body does not match the schema;
- `set.form_not_accepted`: the essence does not accept that form, or the form does not fit the slot;
- `set.grip_not_allowed`: the form cannot be held with that grip;
- `set.off_hand_needs_one_hand`: an off hand with a two-handed main hand;
- `set.off_hand_not_paired`: the off hand does not pair with that main hand;
- `set.form_not_known`: the Scribe has not mastered that form;
- `set.obsolete`: the content no longer makes that form or essence (`GET /rules` marks it `obsolete`);
- `session.too_many_sets`: more than `max_sets` sets;
- `session.no_sets`: an empty `sets` list;
- `character.not_found` (404): no such character in this account.

When the server cannot store anything right now it answers `503` with `server.storage_unavailable`.

## 3. Connect

`ws://<host>/play?token=<token>`. The server sends one `snapshot` carrying the latest `seq`.
Its `mode` is `world` (walking: `world` is set, `rift` is null) or `rift` (fighting: `rift` is set,
and `world` is the map the Scribe will come back to, or null in a fight-only session). It names
the `character_id` played (null in training); `player_name` is the character's name.

**Content changes.** Content can retire a form, an essence, a map, an Anchor or a group, naming a
replacement. When a character loads after such a change, what it held or where it stood moves to the
replacement, and the `event` that comes right after the snapshot holds `content_converted` with each
change (`{kind, from, to}`). That event carries the snapshot's own `seq`: the snapshot already shows
the converted state, and the event only tells what changed. A client that reconnects with `since`
finds it in the replay instead. For `kind: set`, `from` and `to` are the set's 1-based number: that set broke the
rules once converted and became the starting set. A character in a fight is converted when the fight
ends.

One connection per token: a new one closes the old with code `4409` (`session.replaced`).
An unknown token closes with `4401` (`session.unknown_token`).

Close codes the server uses:

| Code | Reason key | When |
| --- | --- | --- |
| `4401` | `session.unknown_token` | the session token is unknown |
| `4409` | `session.replaced` | another connection took the session over, or the account opened another session |
| `4403` | `auth.revoked` | the player's access expired, was revoked, or lacks `play` (see "Keeping access") |
| `4429` | `rate.limited` | too many actions, again and again |
| `1011` | `server.storage_error` | the server could not store what the session did; the session is closed and what was not stored is lost. Open a new session for the character: it starts from what was stored. Reconnecting to the old token closes with `4401` |

## 4. Play

Every message is in the envelope (`envelope`, `client-message`, `server-message`).

- Pick an entry of `turn.available_actions` and send its `action`, `actor_id` and `params` as the
  payload of an `action` message, with your own `request_id` (1 to 64 printable ASCII characters).
- The server answers `action_accepted` and then one `event` message, or `action_rejected` with a
  `reason_key`. Both come once the result is stored. When the server cannot store it, the action
  is rejected with `server.storage_unavailable` and nothing happened: try again shortly.
  One action is an exception: `item_history` is a read-only query. It is answered only with an
  unnumbered `item_history_view` (or `action_rejected`), with no `action_accepted`.
- `reshape {set}` switches the active gear set to the set at that index and costs the action
  (and Ink, see `GET /rules`). `fix {target_id}` takes only a target: it stabilizes the target
  and costs the action and Ink; on a fallen ally it remakes it (see Progression). `GET /rules`
  gives `ink_cost` for `reshape` and `fix` only; the remake's Ink is in that `fix` action's
  `cost.ink`.
- An `event` message holds every event of your action and of the enemy turns that follow, and the
  new `turn`. `seq` grows by one per `event` message; the fight's opening is `seq` 1.
- Malformed messages get an `error` with `message.malformed`, `message.unknown_type` or
  `message.unsupported_version`. The connection stays open.

### Keeping access

The connection stays alive only while the player's access does. Before the access token expires,
refresh it and send the new one:

    { "api_v": "0.16", "type": "reauth", "payload": { "access_token": "<new token>" } }

There is no reply when it is accepted. The token must belong to the same player and client and carry
`play`. If it does not, or if the access expires first (for example because the player revoked the
client), the server closes the connection with `4403`.

A session lives only as long as its access: once it has expired without a `reauth`, the session
closes, and reconnecting to it also closes with `4403`. A Scribe that was fighting is removed from the
Rift at once (`removed` with reason `access_ended`), which counts as a flight. The character keeps
everything else: sign in again and open a new session with it. Keep the token fresh
(refresh a minute before `exp`) and send `reauth` on every new connection, so a reconnect within the
token's lifetime resumes the fight.

Sending actions too fast gets an `error` with `rate.limited`; keep doing it and the server closes the
connection with `4429`.

### The turn clock

Only Scribes' turns have a clock; enemy turns resolve at once.

- In a fight, the `turn` of a Scribe carries `time_left_ms` (this turn) and `reserve_left_ms` (one
  reserve for the whole fight), measured when the message was sent. Count down from there; they are
  durations because your clock and the server's may differ.
- When the turn's time runs out, the reserve runs. When both are gone, the server ends the turn:
  `turn_timed_out {entity, missed}`, then the turn passes as with `end_turn`. `missed` counts such
  turns in a row; any action resets it. Spent reserve does not come back.
- After 3 missed turns in a row (`rift.missed_turns_before_removal`), the Scribe is taken out of the
  Rift from any line: `removed {entity, reason: "missed_turns"}`. It counts as a flight: on the map
  the group keeps its wounds; in training the fight, and the session, end: the connection closes
  with code `1000` and reason `session.training_over`.
- Each clock event comes in an `event` message without `request_id`, like a step of a walk.

## 5. Walk the world

- **Known tiles only.** `world.tiles` lists every tile of the current map the Scribe has seen, as
  `[x, y, terrain, z]`; x grows to the east, y to the south, and `z` is the tile's height (0 to 9) from the map.
  Every client sees the same heights. The rules do not use `z` yet: walking, sight and fights ignore it.
  Positions (`at`, `from`, `to`, `path`) stay `[x, y]`: read the height from the known tile. Terrain once seen stays known. New tiles
  arrive in `tiles_revealed` events. Right after `map_changed` or `respawned`, `tiles_revealed`
  carries every known tile of that map, not only new ones, so a client may keep only the current
  map's tiles. `GET /rules` describes each terrain (`world.terrains`).
- **Entities in sight only.** `world.entities` holds the Anchors, passages and groups the Scribe sees now;
  `entity_seen` and `entity_lost` keep it up to date. Forget an entity on `entity_lost`.
- **Walking.** `available_actions` has one `move_to` template with empty `params` and
  `open_params: ["x", "y"]`: send it with the `x` and `y` of a known tile. The server answers
  `action_accepted` and an `event` with `path_planned`, then walks one step per tick
  (`world.tick_ms` in `GET /rules`). Each step is an `event` message **without** `request_id`:
  `stepped`, then what the step reveals, binds or crosses. The walk ends with `movement_stopped`
  (`arrived`, `stopped`, `blocked` or `passage`). A new `move_to` replaces the path; `stop` drops it.
  Walks never cross a passage they do not end on. A path avoids the groups in sight only, so it never
  tells where a hidden group stands; a walk that runs into one stops with `blocked`.
- **Anchors.** Stepping on an Anchor binds it (`anchor_bound`): it is where the Scribe comes back
  after a lost Rift. `rest`, on an Anchor, restores hp and Ink (`rested`).
- **Passages.** An entity of kind `passage` names the map it leads to (`to`). Stepping on it takes
  the Scribe there (`map_changed`, then a `tiles_revealed` with every known tile of that map).
- **Rifts.** Next to a group in sight, `available_actions` offers `enter_rift {group_id}`. Its
  `event` holds `rift_entered`, with the participants as they enter, and the fight's opening. From
  there the fight plays as in section 4. From the rear line, `leave_rift` flees: it costs the action
  and ends the turn, and whoever fled can no longer be targeted;
  when no Scribe is left the fight ends with `combat_ended` and a `null` winner. The message that ends
  the fight also holds `rift_ended` (`won`: the group is gone and the reward is given; `lost`: a
  `respawned` event follows at the bound Anchor, with full hp and Ink, and the group heals; `fled`:
  the group stays, wounded), and the Scribe is back on the map.
- **Groups are shared.** A map's groups are the same for every Scribe on it. A group in sight carries
  its `status`: `present`, `in_rift` while someone fights it, or `asking_help` (with `slots`) while
  its Rift asks for help (see "Rifts with several Scribes"). When another Scribe opens a Rift with a group you see, or a group you see comes back
  or heals, you get `group_changed {group, status}`. A group someone beat leaves everyone's sight
  (`entity_lost`); `rift_ended` on a win says when it comes back (`respawn_at`), for everyone,
  whole. After a flight the group keeps its wounds for everyone, and heals by itself if nobody
  fights it for a while (`world.group_heal_seconds` in `GET /rules`).
- World rejections (`reason_key`): `action.rejected.unknown_tile`, `blocked`, `unreachable`,
  `already_there`, `not_moving`, `no_anchor`, `unknown_group`, `not_adjacent`, `in_rift`,
  `not_in_rift`, `rift_closed`, `rift_full`, `no_rift`, `spectators_full`, `help_not_yours`, `level_too_low`; `leave_rift` away from the rear gives `action.rejected.not_at_rear`.

## Other Scribes

Every Scribe on the map is real, and you see the others exactly as you see groups: within the
vision radius, with line of sight. Scribes never block each other: several may stand on one tile.

- Your own Scribe's id is in `world.scribe.id` and `turn.actor`, as `scribe_` and twelve hex digits.
  Use it as `actor_id`; never assume `scribe_1`.
- The snapshot lists the others in sight in `world.others`: each with `entity`, `name`, `client`, `at`,
  `facing` and the hands of its active set (`main_hand`, `off_hand`: essence and form), for its look.
  Their hp and Ink are never sent.
- `client` is the OIDC client the other plays through (the server takes it from the access token), and
  `style` how that client draws the world, when its session said so. A client may draw someone of another
  style differently, for example a flat figure inside a 3D world: a Scribe who sees the world another way.
- Changes come in `presence` messages, at most one per tick:

  ```json
  { "api_v": "0.21", "type": "presence", "payload": {
      "seen":  [ { "entity": "scribe_0b44e1d9a2f3", "name": "Ilúria", "client": "client-ascii", "style": "ascii",
                   "at": [12, 7], "facing": "s",
                   "main_hand": { "essence": "cut", "form": "polearm" }, "off_hand": null } ],
      "moved": [ { "entity": "scribe_51aa09c2bb10", "at": [13, 7], "facing": "e" } ],
      "lost":  [ "scribe_7d01aa44c3b2" ] } }
  ```

  `seen` came into sight, `moved` changed tile while in sight, `lost` left sight or the map: forget it.
- **`presence` has no `seq`.** It is not part of your session's log, is never stored, and is never
  replayed: where others stand only matters now. Do not count it when you keep the highest `seq`.
  After a reconnection with `since`, the replay ends with one `presence` holding everyone in sight
  (all in `seen`); without `since`, the snapshot's `world.others` does.

## Rifts with several Scribes

Up to `rift_max_scribes` (`GET /rules`) fighters, the members of every Scribe in it, fight in one Rift. Nobody enters a Rift uninvited:
someone inside asks for help.

- **Asking for help.** Any Scribe in the Rift, standing or down, may send `ask_help` at any time (not
  only on its turn; it costs nothing). Everyone in the Rift gets `help_asked {entity, slots}`; those
  who see the group get `group_changed` with `status: "asking_help"` and `slots`, the free places.
  The request is the asker's: only that Scribe may send `cancel_help` (`help_cancelled`; the group is
  `in_rift` again); another gets `action.rejected.help_not_yours`. The request also ends with the
  fight, when the slots run out, and when the Scribe who asked leaves the Rift (`help_cancelled`).
  `available_actions` offers `ask_help` while nobody asks, and `cancel_help` to the asker.
- **Joining.** Beside a group `asking_help`, `enter_rift` lets you in. Without a request the answer is
  `action.rejected.rift_closed`; with no slot left, `rift_full`. You roll initiative and take your
  place in the order by it, stand in the `rear` line, and play from the next round
  (`scribe_joined {entity, name, d20, total, line, plays_from_round, participant}`, which everyone
  in the Rift gets; `participant` is the Scribe as the snapshot draws one). Your snapshot and messages carry the whole fight, every Scribe in it.
- **The enemies grow with the party.** For each Scribe after the first, every enemy gains a share of its
  creature's hp and some attack (`party_hp_percent`, `party_attack` in the server's balance). When a Scribe
  joins, each standing enemy sends `enemy_grew {entity, hp, max_hp, attack_bonus}` with its new numbers.
- **Drawn Formless.** Each Scribe after the first draws one more Formless into the Rift. Right after its
  `scribe_joined` (and the `enemy_grew` events) comes `enemy_joined {entity, d20, total, line, plays_from_round, participant}`: the enemy
  rolled initiative, stands in the `rear` line and plays from the same round as the Scribe who drew it. Its id is
  the creature's, `_d` and a number (`formless_hollow_d1`). It stays when that Scribe leaves. A Rift opened by
  several Scribes at once starts with its drawn enemies, in the first snapshot.
- **Turns.** `turn.actor` is whoever plays now. `available_actions` holds your actions only on your
  own turn (and `ask_help`/`cancel_help` at any time). Each Scribe has its own turn clock and reserve.
- **Falling.** A Scribe at 0 hp is `down`: it stays in its line, watching, until the fight ends, and
  still takes a slot. At the end it reappears at its Anchor, even if its side won, in this order:
  `rift_ended` `lost` (with its reward when its side won, see Progression), then `respawned`, then
  `faded`.
- **The end.** Victory: standing Scribes are back on the map on the tile they entered from
  (`rift_ended` `won`); the group leaves the map. Nobody standing and someone fled: no winner, the
  group keeps its wounds. All down: defeat, the group heals. Fleeing (`leave_rift`, from the rear)
  puts you back on the map at once while the others fight on.
- **Watching.** Beside a group `in_rift` or `asking_help`, `watch_rift {group_id}` answers with your
  own numbered `watch_started`, then the fight comes in unnumbered `rift_view` messages:

  ```json
  { "api_v": "0.16", "type": "rift_view", "payload": { "group": "group_first_steps", "kind": "full",
      "rift": { "...": "as in the snapshot" }, "turn": { "actor": "scribe_7c9e66797425" } } }
  ```

  `kind` is `full` (the whole fight: first, and again after reconnecting), `events` (what just
  happened, and whose turn it is) or `end` (`reason`: `ended`, the fight is over; `stopped`, you sent
  `stop_watching`, which also gets a numbered `watch_stopped`; `left`, you walked, entered a Rift or
  your session closed). There is no delay. Like `presence`, `rift_view` has no `seq` and is never
  replayed. At most `rift_max_spectators` watch one Rift: beyond that, `spectators_full`; with no
  fight there, `no_rift`.

## Roster and team

The Scribe is the player's own character: it fights, always in its team. Beside it fight members of its
**roster**, recruited by quests (there is no gacha). A **team** holds up to `roster.team_size` fighters, the
Scribe included (`GET /rules`).

- **Members.** `GET /rules` describes each in `members` (`name_key`, `text_key`, `tags`, `base`, its numbers at
  level 1). A member's id is its Scribe's id, `_` and its definition (`scribe_7c9e66797425_ione`). A new
  character has no member: its Scribe fights alone until a quest brings one.
- **The snapshot.** The Scribe's hp, Ink, sets, level, XP, Mastery, techniques, talismans and `faded_until` are
  its own. `roster` lists every member with the same, and `team` the fighters in the team, in order, each with
  its `line`. The Scribe's position, inventory, Seals, quests and essence grades are shared by its members.
- **Choosing the team.** At an Anchor, outside Rifts: `set_team {team: [{member, line}]}`, the Scribe (its own
  id) and members, from 1 to `team_size`, each once, no member fading: `team_set {team}`. Rejections:
  `action.rejected.scribe_must_fight`, `team_empty`, `team_too_big`, `no_such_member`, `member_twice`,
  `member_fading`.
- **Whose gear.** `use_item`, `choose_technique` and `arrange_talismans` take an optional `member`, and so
  does `PUT /characters/{id}/sets`; without it they are the Scribe's own.
- **Recruits.** A quest may bring a member (`recruited {member, def_id, level, joined_team}`). It joins at the
  lowest level among the Scribe and its members, after the quest's XP, with its starting sets (their weapons
  are made, `weapon_made` with `granted_start`). With a free place it joins the end of the team on the front
  line (`joined_team: true`); otherwise it waits on the bench until `set_team`.
- **In a Rift.** Every fighter of the team fights, each a participant with its own turn and clock: a
  member's `id` is its own, with `def_id`, `name_key` and `owner` (its Scribe). `turn.actor` and `actor_id`
  name the fighter who plays. All Scribes in a Rift share `rift_max_scribes` places (the same number as
  `team_size`): asking for help fills only the free ones, and a Scribe who joins brings its team, itself
  first, up to the places left. `enter_rift` is refused with `action.rejected.team_cannot_fight` when no
  fighter of the team can fight. Events about a fighter (`scribe_joined`, `revived`, `level_up`, `faded`,
  `fade_ended`) name it. A Scribe that falls is like any member: an ally may remake it, and it fades if
  it ends the Rift down.
- **XP.** A won Rift gives its XP to each fighter of the team that played, and a share,
  `roster.bench_xp_percent`, to the members outside it: `rift_ended.reward` is the Scribe's own, and
  `rift_ended.members` lists each member's. Seals and drops come once, to the Scribe. Quest XP goes to the
  Scribe and every member. `mastery_gained` and `technique_chosen` carry `member` for a member.

## Looks

A Scribe's appearance is made of **looks** worn in **slots**. Slots are generic (`base`, `mark`, `cover`):
the server never says what a slot is, and each client draws it as it likes, or ignores it. `GET /rules`
gives `looks.slots` (each with its default, a free look) and `looks.pieces` (each look: its slot, texts,
`tags` for clients that do not know it by id, and whether it is free or needs an `item`).

- Every Scribe has a look in every slot: `looks` in the snapshot's walker and in `presence`.
- A client must draw something for each slot it knows: a known look by id; an unknown one by its tags, or by
  its own default for that slot. Looks are never drawn at random and mean the same in every client: what is
  worth something is a paid look, an item the server knows the owner of.
- **Free looks** are chosen when the character is made (`POST /characters`, `looks`). Later, at an Anchor,
  `change_look {slot, look}` spends `looks.change_qty` of `looks.change_item` (a mirror).
- **Paid looks** are items of kind `look`, bought, traded and sold like others. At an Anchor,
  `change_look {slot, look}` moves the item out of the inventory and wears it (a paid look it replaces goes
  back), for free; `remove_look {slot}` puts it back, and the slot shows the free look chosen last. A worn item
  is in no inventory: take it off to trade, sell or list it.
- Events `look_changed {slot, look}` and `look_removed {slot, look}` (the free look shown again), each followed
  by `inventory_changed` with reason `look` when the inventory changed. Others see the change in `presence`.
- Rejections: `action.rejected.unknown_look`, `not_owned`, `no_mirror`, `not_on_anchor`, `nothing_to_do` (it is worn already, or no paid look to take off), `no_room` (what comes back does not fit).

## Progression

- **XP and Seals.** A Rift won gives its encounter's XP and Seals to every Scribe in it that played
  at least one turn of its own (one that started), standing or down, but not one that fled. Everyone
  gets the whole reward, not a share. Each successful fix adds XP too. `rift_ended.reward` is this Scribe's, or `null`; a Scribe that
  joined and whose turn never came gets `null` even with `won`.
- **Levels.** The level comes from the total XP (`progression.xp_to_level` in `GET /rules`, up to
  `max_level`). The snapshot's Scribe carries `level`, `xp`, `xp_next` (absent at the maximum level),
  `seals` and `faded_until`. A new level arrives as `level_up {entity, level, max_hp, max_ink}`; the
  Scribe keeps its hp and Ink. `GET /characters` lists the `level` of each character.
- **Attunement.** In a Rift of a lower level a Scribe fights at a lower, attuned level: its fighter in
  the snapshot has `level` and `attuned: true`. Entering a Rift too far above the Scribe's level gets
  `action.rejected.level_too_low`.
- **Remaking.** `fix` on a fallen ally, up to `death.revive_window_turns` rounds after the one it
  fell in, costs the action and the server's remake Ink (`ink_cost.revive` in its balance), shown
  in that `fix` action's `cost.ink`, not in `GET /rules`: `revived {actor, target, hp}`, with
  `death.revive_hp`. Later: `action.rejected.revive_too_late`; on a Scribe not down:
  `action.rejected.not_down`. Only a fighter whose class remakes (`classes.<id>.remakes` in `GET /rules`: the
  Scribe and the Mender) may remake, for its class's `remake_ink`; anyone else gets
  `action.rejected.cannot_remake`. `available_actions` offers it while it is allowed, and only to those.
- **Fading.** A Scribe that fell and was not remade respawns fading for `death.faded_minutes`:
  `faded {entity, until}`, with lowered attributes. It ends at that time or when it rests at an
  Anchor: `fade_ended {entity}`.

## Quests and dialogues

- **NPCs** are entities of kind `npc`, known while in sight. Next to one, `available_actions` offers
  `talk_to {npc_id}`. Several Scribes may talk to the same NPC, each in its own conversation.
- **Dialogues.** `dialogue_line {npc_id, text_key, options}` is what the NPC says. Answer with
  `choose {option_id}`; the server sends only the options this Scribe may choose. `end_talk` leaves.
  Walking, entering a Rift or connecting again also ends it: `dialogue_ended {npc_id}`.
- **Quests.** `quest_started` and `quest_progress` carry the quest with its current step (`count` of
  `of`); `quest_completed` carries the reward, and a `level_up` may follow. `world.quests` in the
  snapshot lists the active ones. A Rift won advances every Scribe that gets its reward.
- **Gear sets.** A character may prepare `max_sets` of its own (in the snapshot's Scribe and in `GET
  /characters`); quests raise it, up to the `max_sets` of `GET /rules`.
- **Groups beaten once.** Some groups are beaten once per Scribe: `rift_ended` then has no
  `respawn_at`, and the group is gone for that Scribe only. Several Scribes fight it at once, each in
  its own Rift. When one of those asks for help, `available_actions` also offers
  `enter_rift {group_id, help: true}`, which joins it.
- **Rejections:** `action.rejected.not_beside_npc`, `not_talking`, `no_such_option`, `no_help_asked`.

## Items and the economy

Items are content (`GET /items`, names by `name_key` in the text catalog). A consumable has one
`effect`: `heal_hp`, `restore_ink` or `add_slots`; a material does nothing yet but sells and trades.
Seals finally have uses: merchants, the market (fee) and fast travel.

- **Inventory.** The Scribe in the snapshot has `inventory` (a list of stacks `{stack_id, item, qty}`),
  `slots` (how many stacks it may carry) and Seals. A stack holds one item, up to its `stack_max`, and
  takes one slot. Every stack has its own `stack_id`, made by the server and never held in two places.
  `inventory_changed {stacks, slots, seals, reason}` carries the **whole** inventory after any change;
  `reason` is `drop`, `quest`, `bought`, `sold`, `used`, `discarded`, `delivered` (a quest step took
  them), `traded`, `listed`, `market_bought`, `collected`, `travelled`, `reinforced`, `repaired`,
  `inscribed`, `equipped` (these four are the weapon services and changing sets, see "Weapons"), `raised` or `worn`
  (see "Essence grades" and "Talismans"). What does not fit is lost: `rift_ended` and
  `quest_completed` rewards say what came (`items`) and what was lost (`lost`), both `{item, qty}`.
- **Using.** Outside Rifts, `use_item {stack_id}` spends one unit of a consumable: `item_used {item,
  effect}`, then the changes it made. With nothing to do (hp full, Ink full, slots at the maximum) it is
  refused and nothing is spent. `discard_item {stack_id, qty}` destroys units; a weapon cannot be discarded (`not_discardable`).
- **The merchant.** An NPC with `merchant` in `world.entities` (`sells`, `buys_materials`): beside it,
  `buy {npc_id, item, qty}` and `sell {npc_id, stack_id, qty}`, at the prices of `GET /items`
  (`buy_price` to buy, `sell_price` to sell a material or a weapon). A merchant never runs out.
- **Direct trade.** Same map, within `trade.max_distance` tiles, outside Rifts. `trade_request
  {scribe_id}` makes the other side hear `trade_requested {from}`; it answers `trade_accept` or
  `trade_decline`, and both hear `trade_opened {with}` or `trade_cancelled`. Each side sets its **whole**
  offer with `trade_offer {stacks: [{stack_id, qty}], seals}`; both then hear `trade_updated {mine,
  theirs, confirmed, revision}` (from their own point of view; each offered stack is `{stack_id, item, qty}`, so
  the other side sees which item is offered, and a weapon comes with its `weapon` state), and any new offer clears both confirmations.
  The `revision` is 0 when the trade opens and the server raises it at every change of either offer.
  `trade_confirm {revision}` confirms the offers of that revision, the last one the client heard: if
  an offer changed meanwhile, the confirmation is refused with `trade_changed` and nothing changes, so
  a confirmation in flight never confirms an offer its sender has not seen.
  When both have sent `trade_confirm`, the server checks both inventories as they are then and applies
  the trade to both Scribes in one write: `trade_done {with}` and `inventory_changed` (`traded`). It
  ends without change with `trade_cancelled {reason}`: `cancelled`, `declined`, `too_far`, `in_rift`,
  `left` or `failed` (the final check did not pass). Offering a stack does not lock it. A Scribe is in
  one trade at a time; the snapshot's `trade` (null or `{with, mine, theirs, confirmed, revision}`) restores it.
- **The market**, only standing on an Anchor. `market_list {stack_id, qty, price_each}` moves the items
  from the inventory to a listing. `market_search {item?}` answers with an unnumbered `market_view
  {listings, own}` (as `rift_view`, never replayed): `listings` cheapest first with `mine` (a weapon listing
  carries its `weapon` state), and `own`
  with each of the Scribe's listings, what is `sold`, the Seals `owed_seals` (after the fee) and its
  `state` (`active`, `sold_out`, `cancelled`, `expired`). `market_buy {listing_id, qty}` pays `qty x
  price_each` and gives the items; any quantity up to what is left. `market_cancel {listing_id}` takes a
  listing off. `market_collect` gives the seller the owed Seals and the items of cancelled or expired
  listings (`inventory_changed`, `collected`); it is the one way, whether the seller was online at the
  sale or not. The fee is a share of each sale (`market.fee_percent`), destroyed.
- **Fast travel.** `travel_to {anchor_id}`, standing on an Anchor, to any Anchor in the Scribe's
  `anchors_seen` (`{anchor_id, map, at}`). It costs Seals by the distance (`travel.base_seals` plus
  `travel.seals_per_map` for each passage on the way). `travelled {anchor_id, map, at, seals}` follows,
  then `inventory_changed` (`travelled`). Not in a Rift, not in a trade.
- **Available actions.** `available_actions` offers the economy actions that apply now, as it does for
  the others.
- **Rejections** (`action.rejected.<key>`): `not_enough_items` (the stack or quantity is not there),
  `no_room` (it would not fit), `nothing_to_do` (using it would change nothing), `not_a_consumable`,
  `not_beside_merchant`, `not_sold_here` (the merchant does not sell it), `not_bought_here` (it does not
  buy it), `not_enough_seals`, `not_on_anchor`, `anchor_not_seen`, `unreachable` (no way leads to that Anchor's map), `too_far` (for a trade),
  `busy_trading` (you or the other are in a trade, or in a Rift), `no_trade` (no trade, or no request,
  to answer), `trade_changed` (the `revision` of a `trade_confirm` is not the current one: an offer changed after the
  revision it names), `trade_limit` (too many
  trades this hour), `listing_limit` (too many listings), `no_such_listing`, `listing_gone` (sold out,
  cancelled or expired meanwhile).

## Weapons

Main-hand weapons are items (`kind: weapon` in `GET /items`, with `weapon: {form, essence, grip, tier}`)
that improve. There is no form wheel: no weapon beats another by its form, and `GET /rules` has no
`wheel`, `damaged` has no `weakness` and an attack in `available_actions` has no `wheel`. Weapons differ
by their own numbers.

- **A weapon is a stack of one unit** that carries `weapon`:
  `{reinforce, broken, slots, options, fail_points, next_reinforce?}`.
  - `reinforce` is 0 to 15; `slots` is 0, 1 or 2 and never changes; `options` holds the option in each
    occupied slot (`accuracy`, `damage`, `keen`, `brutal`, `steady`, `learning`); `fail_points` is a counter
    that raises the chance of going up.
  - `next_reinforce {up, stay, down1, down2, break}` is the real chance in permille (they sum to 1000) of
    each outcome of the next reinforcement, fail points counted. It is absent at +15 and while the weapon
    is broken. Show it as it is; the server works it out. The bonuses of each level and option are in
    `GET /rules` (`gear`) and are never stored in the stack.
  - A weapon is in exactly one place: the inventory (then it takes a slot), one of the sets, or a listing.
- **Sets.** A set shown by the server is `{main_hand: {weapon: <weapon stack>}, off_hand?}` and a set in a
  `PUT …/sets` is `{main_hand: {weapon: <stack_id>}, off_hand?}`. A weapon in a set is not in the
  inventory and cannot be traded, listed, sold or reinforced (`in_set`); a broken weapon cannot be put in one.
- **Services, standing on an Anchor** (`not_on_anchor` elsewhere), on a weapon in the inventory:
  - `reinforce {stack_id, binding?, ward?}` tries one level up. The stones are always spent
    (`not_enough_items` when they are missing). `binding: true` also spends `binding_seal`s, which turn a
    drop of one or two levels into a stay; `ward: true` spends a `ward_seal` (from +10), which turns a
    break into a stay. They are spent only when they act. Answered with `weapon_reinforced {stack_id,
    roll, outcome, before, after, spent: [{item, qty}], seals_spent}` where `outcome` is `up`, `stay`,
    `down1`, `down2` or `break`, then `inventory_changed` (`reinforced`). A break leaves the weapon
    `broken`, with its level and options. At +10 and above a weapon never falls below +10.
  - `repair {stack_id, mend}` on a broken weapon with `fine_mend` (it may fail) or `true_mend` (it never
    fails). The mend is always spent; neither destroys the weapon. `weapon_repaired {stack_id, roll,
    success, mend}`, then `inventory_changed` (`repaired`).
  - `inscribe {stack_id, option?}` puts an option in a free slot of a weapon that is not broken, with
    one `trapped_echo`. With `option` it costs Seals (doubling for each occupied slot) and succeeds at the
    chance of `gear.inscribe`; without it the server draws an option, for no Seals, at
    `random_permille`. `option_inscribed {stack_id, roll, success, option?, chosen, seals_spent}`
    (`option` only on success), then `inventory_changed` (`inscribed`). On failure the echo is lost and
    the slot stays free. Options are permanent.
- **History.** Every change to a weapon is kept in a hash-chained history, written in the same write as
  the change. `item_history {item_id}` answers with an unnumbered `item_history_view {item_id, intact,
  entries}` (as `market_view`: not part of the session's log and never replayed). Each entry is `{seq, at,
  kind, character_id, character_name, client_id, details, prev_hash, hash}`; `kind` is `dropped`,
  `bought_merchant`, `granted_quest`, `granted_start`, `migrated`, `traded`, `listed`, `delisted`,
  `sold_market`, `equipped`, `unequipped`, `reinforced`, `inscribed`, `repaired` or `sold_merchant`.
  `intact` is the server's check that the chain recomputes. It is allowed for the owner, for the other
  side of an open trade that offers the weapon, and for anyone while the weapon is in an open listing;
  otherwise it is refused with `not_visible`. Entries name the character and the client, never the account.
- **Available actions.** `available_actions` offers `reinforce`, `repair` and `inscribe` for the weapons that
  allow them, standing on an Anchor.
- **Rejections** (`action.rejected.<key>`): `not_on_anchor`, `weapon_broken` (reinforcing or inscribing a
  broken weapon), `not_broken` (repairing a sound one), `max_reinforce` (already +15), `no_free_slot`
  (inscribing with every slot taken), `option_capped` (the weapon holds the most copies of that option),
  `not_enough_items` (stones, seals, mends or echo are missing), `not_enough_seals`, `wrong_tier` (the
  stones are of another tier than the weapon's), `not_visible` (`item_history` of an item the Scribe may not
  see), `in_set` (the weapon is in a set), `not_a_weapon` (the stack holds no weapon) and `not_discardable`
  (`discard_item` on a weapon: a weapon leaves the game only when sold to a merchant).

## Essence grades

Each essence in `GET /rules` with a `grade_effect` has five grades, I to V (`grade`, 1 to 5). Grade I adds nothing.
The grade belongs to the Scribe, not to a weapon: the Scribe on the map has `essence_grades {essence: grade}`.

- **Raising.** `raise_essence {essence}`, standing on an Anchor, spends that essence's `fragment` items and Seals
  (`essence_grades` in `GET /rules`: the level, fragments and Seals of each grade) and never fails:
  `essence_raised {essence, grade, spent, seals_spent}`, then `inventory_changed` (`raised`).
- **In a fight** the effect is that of the essence in the active set, at the grades the snapshot's Rift Scribe shows:
  an attuned Scribe fights at most at the grade its attuned level allows. Creatures have no grades.
  - `bleed` (`cut`): `bleeding {target, damage, turns}`. As each of its turns comes, before `turn_started`, the target
    loses that hp: `bled {entity, damage, hp}`. One that falls to it gets `downed` and no `turn_started`. A
    participant that bleeds has `bleeding {damage, turns}` in the snapshot.
  - `pierce` (`pierce`): less is `resisted` and `absorbed` in `damaged`.
  - `resonate` (`echo`): `resonated {actor, target}`, then the `damaged` of that other enemy.
  - `parry` (`barrier`): more is `absorbed` in the first `damaged` its holder takes each round.
- **Rejections:** `not_on_anchor`, `no_such_essence` (unknown, or with no grades), `max_grade`,
  `grade_level_too_low`, `not_enough_items` (fragments) and `not_enough_seals`.

## Talismans

Items of `kind: talisman` add small passives while worn (`talisman.effects` in `GET /items`). The Scribe on the map has
`talismans` (the stacks worn) and `talisman_slots`; `GET /rules` has `talismans {slots_at_level, caps}`.

- **Wearing.** `arrange_talismans {stacks}`, outside Rifts, names every talisman to wear, worn already or in the
  inventory. The others go back to the inventory: `talismans_changed {entity, talismans, hp, max_hp, ink, max_ink,
  defense}`, then `inventory_changed` (`worn`). Wearing raises maximums but heals nothing.
- A worn talisman is in no inventory, so it cannot be traded, listed, sold or discarded.
- `walk_percent` makes the Scribe take two steps in some ticks: two `stepped` in one message.
- **Available actions** offer `arrange_talismans` for each talisman that could be put on or taken off now.
- **Rejections:** `too_many_talismans`, `not_a_talisman`, `talisman_twice` (the same stack or the same item),
  `not_enough_items` (not the Scribe's) and `no_room` (what is taken off does not fit).

## Mastery and techniques

Each essence has a Mastery the Scribe earns by using it: the Scribe on the map has `mastery [{essence, points,
level}]` and `techniques` (the ids it chose). `GET /rules` has `mastery {points_per_rift_level, levels, change_item,
change_qty}` and `techniques [{id, name_key, text_key, class, essence, mastery, ink, target}]`. Mastery is never attuned.

- **Earning.** In a won Rift, each essence the Scribe struck with or used a technique of gains
  `points_per_rift_level × the encounter's level`: `mastery_gained {essence, gained, points, level}` after
  `rift_ended`, one per essence, also for a Scribe that fell in the win.
- **Choosing.** `choose_technique {technique}`, standing on an Anchor, picks a technique of a Mastery level reached:
  one per essence and level. The first choice of a level is free; a change spends `change_qty` of `change_item`
  (`erasure_ink`): `technique_chosen {technique, essence, level, replaced, spent}`, then `inventory_changed`
  (`technique`) when something was spent. Available actions offer each `choose_technique` open now.
- **Using.** In a fight, `technique {technique, target_id?}` on one's turn, for a technique chosen, of a Mastery level
  reached, of an essence in the active set (main hand or off hand). It costs the action and its Ink: `ink_spent`,
  `technique_used {actor, technique, essence, target, ink}`, then what it does:
  - a strike: `attack_rolled` and `damaged` for each target of its area, as an attack, without `resonated`;
  - `bleeding` for a technique that bleeds; `weakened {entity, defense, attack}`, to the end of that entity's next
    turn; `warded {entity, by, absorb, defense}` and `guarded {entity, by}`, to the start of `by`'s next turn;
    `riposting {entity}`, to the start of its next turn; `pushed {entity, from, to}`.
  - A strike at a guarded Scribe hits its guard: `intercepted {guard, target}` comes before its `attack_rolled`. A
    riposting participant struck by an enemy within its reach answers once: `riposted {actor, target}`, then its
    `attack_rolled`.
  - `effect_ended {entity, effect}` says when a `ward`, `guard`, `weaken` or `riposte` ends; whoever falls or leaves
    loses its effects and ends those it gave. A participant has `effects` in the snapshot while any lasts.
  - Available actions offer `technique` once per valid target (none for a technique that takes none), with
    `cost {ink, uses: "action"}`.
- **Rejections:** choosing: `not_on_anchor`, `no_such_technique`, `mastery_too_low`, `technique_chosen`,
  `not_enough_items`; using: `unknown_technique`, `technique_not_known` (not chosen, or Mastery too low),
  `essence_not_in_hand`, `not_enough_ink`, `no_action_left`, `target_not_ally`, `no_target_needed`, and the
  target rejections of an attack.

## Classes

Every fighter has a class. The Scribe's is `scribe`; each member's is `members.<id>.class` in `GET /rules`, which
also lists `classes {<id>: {name_key, text_key, forms, remakes, remake_ink?}}`. There are five companion classes:
`warden`, `blade`, `marksman`, `herald` and `mender`.

- **Forms.** A fighter may hold only its class's `forms`. `arrange_sets` with a form outside them is rejected with
  `set.form_not_known`.
- **Class skills.** A class's skills are techniques whose `class` is that class (`techniques[].class` in
  `GET /rules`; the Scribe's techniques have `class: scribe`). They are chosen and used exactly like techniques
  (see Mastery and techniques), but only by a fighter of that class: another class's is `no_such_technique` when
  choosing and `unknown_technique` when using.
- **Remaking.** Only a class with `remakes` may `fix` a fallen ally (see Progression). Everyone may fix a Formless.
- **Healing.** Some skills heal a standing ally: `healed {actor, target, amount, hp}`, never above its most hp.

## Affinities

Every fighter may have an affinity: what its hits leave behind. `GET /rules` lists
`affinities {<id>: {name_key, text_key, effect, stacks, value?, turns?}}` and `affinity {default, change_item,
change_qty}`; each member has `members.<id>.affinity`; the Scribe's is `affinity` in the snapshot; fight participants
(Scribes, members, Formless) carry `affinity` when they have one. There is no strong-against, and an affinity's name
says what it does, never an element: draw it as you like.

- **When.** A `hit` or `critical` that takes hp from a target still standing applies the attacker's affinity, with
  no Ink. Techniques that strike apply it too; a riposte and the extra strike of `resonate` do not.
- **erode:** `value` defense less per stack on the target, up to `stacks`, for `turns` of the target's turns, renewed
  by each hit; then `effect_ended {effect: erode}`.
- **still:** at `stacks` on the target, `affinity_burst`, and it loses its next turn: `turn_lost {entity}`. A lost turn
  still ends what it gave (wards, guards), its weakening, and counts its erode down; bleeding still hits.
- **drift:** at `stacks` on the target, `affinity_burst` and a `pushed` one line back (front to middle, middle to rear;
  nothing in the rear).
- **surge:** the attacker gains a charge per hit, up to `stacks`. A hit with full charge has `affinity_burst
  {bonus}` (`value` damage more) and empties it; that hit adds no charge.
- Each new stack is `affinity_stacked {entity, affinity, stacks}`. Stacks show in a participant's `effects` as
  `{effect: affinity, affinity, stacks, turns?, loses_turn?}`, and go when it falls or the fight ends.
- **The Scribe's.** `POST /characters` takes `affinity` (else `affinity.default`; `character.invalid_affinity`). At an
  Anchor, `change_affinity {affinity}` spends `affinity.change_qty` of `affinity.change_item` (a prism):
  `affinity_changed {affinity}` and an `inventory_changed` with reason `affinity`. Rejections:
  `action.rejected.unknown_affinity`, `no_prism`, `not_on_anchor`, `nothing_to_do`. A member's affinity never changes.

## Playing in a group

- **The 4 places are shared.** A Rift holds at most `rift_max_scribes` fighters, every Scribe's together. To play
  with a friend, set a smaller team at an Anchor (`set_team`) and enter: the friend joins when you ask for help and
  brings the first members of its team, up to the free places.
- **Help is a rescue.** While someone asks for help, the free places (`slots` in `help_asked` and `group_changed`)
  are the empty ones plus every fighter that is down, except the last fighter of each Scribe in the Rift (that one
  stays, and may be remade). Joining fills the empty places first, then takes down fighters' places in turn order.
  A fighter whose place is taken leaves with `removed` `rescued`: it is back on its feet with 1 HP, gets no XP from
  the Rift and does not fade. Taking a place does not make the enemies grow nor draw another Formless; filling an
  empty one does, as before.
- **The group bonus.** In a won Rift, each other Scribe who had a fighter play a turn and stay counts once:
  every fighter's XP gets `group.xp_percent_per_scribe` percent more, and its Scribe's drop chances get
  `group.drop_percent_per_scribe` percent more of themselves (40% becomes 44% at 10). `rift_ended`'s
  `reward.group_scribes` says how many counted.

## Versions

Every message carries `api_v` (`MAJOR.MINOR`). While the major is 0, a different minor version is
incompatible: a server on 0.16 answers `message.unsupported_version` to a client on 0.15, and the
other way round.

## 6. Reconnect

Keep the highest `seq` you have applied. After a drop, open
`ws://<host>/play?token=<token>&since=<seq>`: the server resends every `event` message with a
higher `seq`, in order, and nothing else. Without `since` you get a fresh `snapshot`.
A `since` that is not a whole number, or is negative, counts as absent: you get a snapshot.
A `since` too far behind the session (more than the server replays, 1000 messages by default), or a
replay the server cannot read, also gets a snapshot.

This works across server restarts: the messages are read back from storage. After a restart the
turn in progress starts again with its full time (the time the server was down does not count) and
the reserve stays as it was; a walk goes on at the next tick.

## Other endpoints

- `GET /rules` (`rules`): the forms and essences (slots, grips, reach), the `gear` tables of weapons (reinforcement chances, fail points, repair, slots, inscribing, options), the numbers clients may show,
  and the world: terrain, maps, the tick and the vision radius. Forms, essences and maps the content
  no longer uses carry `obsolete: true`; leave them out when building sets.
- `GET /me` (`me`, Bearer with scope `profile.read`): the account's `sub` and `name`.
- `GET /i18n/{locale}` (`catalog`): text keys to messages; unknown locales get `en`.
