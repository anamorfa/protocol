# Anamorfa Protocol

The open protocol of **Anamorfa**, a turn-based RPG with an authoritative server and
free-form clients. The server only speaks in essences, forms, tags and text keys; each
client decides how the world looks — ASCII, pixel art, isometric or realistic 3D.

This repository holds the contract between the server and any client:

| Path | Contents |
| --- | --- |
| `schemas/` | JSON Schema (draft 2020-12) for every message |
| `asyncapi.yaml` | AsyncAPI description of the real-time channel |
| `docs/` | Human-readable protocol documentation |

## Principles

- **The server decides everything.** Clients send intents; the server validates them and
  publishes ordered events.
- **No visuals and no translated text on the wire.** The server sends IDs, tags and
  `text_key`s with parameters. Clients render and localize.
- **Every message carries `api_v`.** New fields are optional; breaking changes only in a
  major version.

## Status

Protocol 0.21 — Styles and relief: a session may declare its `style` (`ascii`, `pixel_2d`, `isometric`, `3d`), and
the other Scribes see it with the `client` it plays through; every known tile carries its height, `[x, y, terrain, z]`.
A short guide for whoever builds a client: [docs/clients.md](docs/clients.md).

Protocol 0.20 — Playing in a group: a Rift's 4 places are shared between the Scribes in it; help may take the place
of a fighter that is down (never a Scribe's last one), which leaves with `removed` `rescued`; a won Rift with other
Scribes gives more XP and drops (`GET /rules` `group`, `reward.group_scribes` in `rift_ended`). See "Playing in a
group" in [docs/session.md](docs/session.md).

Protocol 0.19 — Affinities: every fighter may have an affinity (`erode`, `still`, `drift`, `surge`) that its hits
leave as stacks (`affinity_stacked`, `affinity_burst`, `turn_lost`, an `affinity` effect); `GET /rules` `affinities`
and `affinity`, `affinity` on members, the Scribe and fight participants; the Scribe chooses its own when made and
changes it with a prism (`change_affinity`, `affinity_changed`). See "Affinities" in [docs/session.md](docs/session.md).

Protocol 0.18 — Classes: members have a class (`warden`, `blade`, `marksman`, `herald`, `mender`; the Scribe's
is `scribe`), which limits their forms and gives them class skills, chosen through Mastery like techniques
(`GET /rules` `classes`, `class` on techniques and members); only a class that remakes may `fix` a fallen ally
(`cannot_remake`); `healed`.

Protocol 0.17 — The Scribe: the Scribe fights again, always in its team, beside members of its roster; looks
worn in generic slots (`change_look`, `remove_look`, `looks` in the snapshot and `presence`, `GET /rules`
`looks`); `recruited.joined_team`; `roster.starter` removed.

Protocol 0.16 — The team: a Scribe leads a roster of members, from quests (`recruited`), and takes a team of
up to four into a Rift (`set_team`, `team_set`); the snapshot carries `roster` and `team`, each participant
is a member (`def_id`, `owner`), `rift_ended.members` lists the XP of each, and `GET /rules` carries `roster` and
`members`. Accounts hold one character. See "Roster and team" in [docs/session.md](docs/session.md).
On top of 0.15, Mastery and techniques: a won Rift gives Mastery to each essence the Scribe used (`mastery_gained`);
at an Anchor, `choose_technique` picks one of two techniques per essence and Mastery level (changing a choice spends
`erasure_ink`), and in a fight `technique` uses it (`technique_used`, then `warded`, `guarded`, `intercepted`,
`weakened`, `riposting`, `riposted`, `pushed`, `effect_ended`). The snapshot carries `mastery`, `techniques` and each
participant's `effects`; `GET /rules` carries `mastery` and `techniques`.
On top of 0.14, parties make Rifts harder: each Scribe who joins a Rift makes its enemies grow (`enemy_grew`) and
draws one more Formless in (`enemy_joined`).
On top of 0.13, essence grades and talismans: `raise_essence` spends fragments and Seals to give an essence an
effect of its own (`bleeding`, `bled`, `resonated`), and `arrange_talismans` wears items with small passives. On top of
0.12, weapons that improve: main-hand weapons are items (stacks with a `weapon` state: level
+0 to +15, slots, options, fail points and the real `next_reinforce` chances), placed in sets by stack id
(`PUT /characters/{id}/sets`; `POST /characters` takes no sets), improved at an Anchor with `reinforce`,
`repair` and `inscribe` (events `weapon_reinforced`, `weapon_repaired`, `option_inscribed`), and followed by
a hash-chained history read with `item_history` (the unnumbered `item_history_view`). `GET /rules` carries
the `gear` tables. The form wheel is gone: no `wheel`, no `weakness`. On top of 0.11, items and the economy: an inventory of stacks, consumables and materials (`GET /items`),
merchants (`buy`, `sell`), direct trade between Scribes, a market used at Anchors (the unnumbered
`market_view`) and fast travel (`travel_to`), with `inventory_changed` and the trade events, and items in
the rewards of Rifts and quests. On top of 0.10, quests and dialogues: NPCs, conversations (`talk_to`, `choose`, `end_talk`), quests with
steps, groups beaten once per Scribe, and gear sets that a character earns. On top of 0.9, progression and death: levels, XP and Seals (`level`, `xp`, `xp_next`, `seals` on the
Scribe), attunement in fights, remaking a fallen ally with `fix`, fading, and the events `level_up`,
`revived`, `faded` and `fade_ended`. On top of 0.8, Rifts with several Scribes: asking for help (`ask_help`, `cancel_help`, groups
`asking_help` with `slots`), joining a fight in progress (`scribe_joined`), and watching a Rift
(`watch_rift`, `stop_watching`, unnumbered `rift_view` messages). On top of 0.7, the shared world:
other Scribes on the map in unnumbered `presence` messages, unique Scribe ids, and groups shared by every Scribe on a map (`status`, `group_changed`, respawn and
heal). On top of 0.6, persistence: characters that outlive sessions (`/characters`), one open session per
account, answers sent once stored, a turn clock in fights (`turn_timed_out`, `removed`), and content
that retires definitions (`content_converted`). On top of 0.5, accounts: OIDC sign-in with PKCE,
scopes and `reauth`. And 0.4, the world:
maps under fog of war, walking one step per tick, Anchors, passages and Rifts opened with enemy
groups, fled from the rear. And before that: forms as content, gear sets, off-hand pairing and the
five-form wheel, over REST and the `/play` WebSocket with numbered events, snapshots and
reconnection. Start with [docs/session.md](docs/session.md).

## License

[MIT](LICENSE). Build any client you like.
