# Building a client

Anyone may build a client for Anamorfa, in any engine, for any platform, in any look. Every client plays in the
same world: the server holds the rules, the characters and the economy, and a client only shows them and sends the
player's intents. This page says what a client must do to play well with the others, and what it may leave out.
The details are in [session.md](session.md) and the schemas.

## Required

A client that skips one of these breaks the player's game or the other players'.

1. **Sign in with OIDC and PKCE.** The player never gives a client their password. Register your client
   (a `client_id` and its redirect URIs), send the player to the sign-in page with a PKCE challenge (S256),
   and exchange the code for tokens. Ask for the scopes you use (`play`, `profile.read`, `characters.manage`).
   A desktop client catches the code on a loopback address (`http://127.0.0.1:<port>/callback`).
2. **Keep access.** Refresh the access token before it expires and send `reauth` on the open connection, and on
   every new one. Without it, the session closes with `4403`.
3. **Declare your `style`** in `POST /sessions`: `ascii`, `pixel_2d`, `isometric` or `3d`. The other players see it.
4. **Play one session at a time.** Opening a session closes the account's other one (`4409`), in any client. The
   `snapshot` you get on connecting is the whole state: draw from it, not from anything you kept.
5. **Follow `seq`.** Keep the highest `seq` of the `event` messages you applied; `presence` and views have none. After
   a drop, reconnect with `since=<seq>` and apply the replay. Do not reconnect after `4409`, `4401` or `4403`.
6. **Show text from `text_key`s.** The server never sends translated text. Load `GET /i18n/{locale}` and render its
   ICU MessageFormat messages (arguments, `plural`, `select`). Official content has `en` and `pt` (pt-BR).
   A themed text pack may replace messages, the way a translation would.
7. **Ignore what you do not know.** New fields, events, content ids and tags arrive in new versions and new content.
   Skip an unknown event; draw an unknown id through the fallback below. Never fail on them.
8. **Draw anything through a fallback.** Look a thing up by its exact id, then by a combination of its tags, then by
   one of its tags alone, then use a generic of its category (terrain, item, creature, Scribe, ...). Tags come sorted,
   so no tag is "first": your own visuals decide which single tag wins. Every id the server sends must show as
   something.
9. **Send only what `available_actions` offers**, with its `actor_id` and `params`. The server refuses the rest with
   a `reason_key` you can show.

## Optional

Pick what your client plays. Each area is a section of [session.md](session.md).

| Area | What it adds |
| --- | --- |
| Walking the world | the map with its relief (`z`), moving, Anchors, passages, other Scribes |
| Fighting | Rifts: lines, turns, the turn clock, help, watching |
| Roster and team | companions, the team of 4, looks |
| Progression | levels, XP, Seals, fading |
| Quests and dialogues | NPCs, dialogue lines, quests |
| Economy | inventory, merchants, trade, the market, travel |
| Weapons | reinforcing, repairing, inscribing, history |
| Essence grades, talismans, Mastery, classes, affinities | the rest of a fighter's growth |

A client that leaves an area out should still show its events as text from their `text_key`s, so the player is never
left without knowing what happened.

## Looks and other styles

- The server names things by essence and form, never by era: `cut` + `polearm` is a spear in one client and a plasma
  staff in another. Choose what each looks like in your own visual pack.
- Other players may come from clients with other styles. Draw them your own way, or show them as they see themselves
  (for example a flat figure in a 3D world): `presence` tells you their `style` and `client`.
