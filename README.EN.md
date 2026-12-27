Русский: [README.md](README.md)

<img src="https://raw.githubusercontent.com/Global-War-Addons/gwd_quests/main/catalog/icon.webp" width="112" align="right" alt="Quests">

# gwd_quests — Quests

**Global-War-Dev** · [Player guide](https://github.com/Global-War-Addons/gwd_quests/blob/main/catalog/description.en.md) · [Latest release](https://github.com/Global-War-Addons/gwd_quests/releases/latest)

In the launcher, open **Addons → Catalog**, or download `gwd_quests-<version>.zip` and install it from **Addons → Installed**.

18 quests for GlobalWar, including base defence, joint hunts, supply runs and rescue missions. Ask your faction’s traders, leaders and squad members for work. The PDA tracks your objectives and your progress carries over between saves.

Each quest also serves as a worked example for addon authors. Its Lua module registers a task with `addons.register_task` and uses its own localisation strings. [Quest guide](https://globalwarmod.github.io/gw-site/en/wiki/addons/howto/quests/) · [Lua API for quests](https://globalwarmod.github.io/gw-site/en/wiki/addons/lua_api/#quests)

## Quests

| Quest | Module | Option (tab "Quests") |
|---|---|---|
| "Go to a trader for new quests" (the intro) | `gwd_quests_intro` | "Give the task "Go to a trader for new quests"" |
| "The Hunt" | `gwd_quests_hunt` | "Offer the task "The Hunt"", "Targets to kill" |
| "Clearing enemy bases" | `gwd_quests_clear` | "Offer the task "Clearing enemy bases"" |
| "Take the Neighbouring Area" | `gwd_quests_conquest` | "Offer the task "Take the Neighbouring Area"" |
| "Seize the Resource Points" | `gwd_quests_resources` | "Offer the task "Seize the Resource Points"" |
| "Base Defence" | `gwd_quests_defense` | "Offer the task "Base Defence"" |
| "A New Trader" | `gwd_quests_trader` | "Offer the task "A New Trader"" |
| "The Leader's Head" | `gwd_quests_leader` | "Offer the task "The Leader's Head"" |
| "Supply Order" | `gwd_quests_contract` | "Offer the task "Supply Order"" |
| "Supplies" | `gwd_quests_supply` | "Offer the "Supplies" task" |
| "Medicine After the Attack" | `gwd_quests_medicine` | "Offer the task "Medicine After the Attack"" |
| "An Artefact for the Scientists" | `gwd_quests_artefact` | "Offer the task "An Artefact for the Scientists"" |
| "Parcel" | `gwd_quests_parcel` | "Offer the "Parcel" task" |
| "Weapon parts" | `gwd_quests_parts` | "Offer the task "Weapon parts"" |
| "Assault support" | `gwd_quests_assault` | "Offer the task "Assault support"" |
| "Hunting together" | `gwd_quests_hunt_together` | "Offer the task "Hunting together"" |
| "Wounded at the point" | `gwd_quests_wounded` | "Offer the job "Wounded at the point"" |
| "Repair the weapon" | `gwd_quests_weapon_repair` | "Offer the task "Repair the weapon"" |

All the options are on by default.

**"The Hunt"** — a task of any trader of the player's faction (the standard dialog "Got any work?"): kill N members of
the nearest hostile squad on the player's level within one game day (N — the option "Targets to kill", 1–10, 3 by
default). The target squad is marked on the map and changes when it is wiped out. A squad of mutants is a target only
when the spawn of mutants is on in the game options (`utils.mutants_enabled()`): off — the hunt is for people only, and a
pack already chosen is replaced by a squad of people at the next check of the target. Only the player's kills count (kills
by companions do not; `addons.tasks.is_actor_side` would allow counting them). It can be declined at the offer, a taken
task can be cancelled at any trader of the faction. When done, turn it in to any trader of the faction (the mark is on
the nearest one, on any level): 10000 and 3 medkits. After a successful turn-in it is not offered again; after a fail
(time, the player's death) or a cancel it can be taken again. Shows the NPC rule `givers`, turn-in and cancel at any
trader (`turn_in` / `cancel = "givers"`), the "return" mark on the nearest one (`return_target = "nearest_any"`), an
objective with progress and a mark on the squad (`objectives`), counting kills by a bus event
(`events.squad_on_npc_death`), the search for a new target in `on_update` every 3 s and only until done
(`update_period`, `update_when = "active"`), the time limit and an own fail condition (`time_limit`, `fail`).

**"Go to a trader for new quests"** (the intro) — given by itself at the start of a new game in the normal mode (not the meat grinder, not
the survival, not "The Last Line" `vs_*`, not the empty Zone; not given when loading a save without a pending search or after `addon_reload` in an old save), once per game: "Go to
any trader of our faction for new jobs". The mark is on the nearest trader of the faction (online or a trader squad on
any level). It is done by asking "Any jobs?" at a trader of the own faction; no reward, no turn-in. Time limit — 14
game days, then the task is removed quietly: no "Task failed", no penalty. Shows `auto_give.on_start` with an
`available` condition (the game mode: `gw_game_modes.special()`, the sector `gw_game_state.get("sector")`; a new game or a pending trader search), an objective marked at `task:return_target()` (the `turn_in` rule only finds the nearest trader),
the bus event `actor_on_job_request` and `addons.tasks.npc_matches`, `task:complete()` without a turn-in, the quiet
removal by the time limit (`time_limit_action = "remove"`).
If the trader has not spawned yet, the addon retries every two seconds. A saved game resumes a pending search. The deadline starts when the task is issued.

**"Clearing enemy bases"** — a task of any trader of the player's faction (the standard dialog "Got any work?"): clear
the enemy bases on the current level, or, if there are none, on the nearest one by the transitions (no enemy bases
nearby — not offered). A base counts for good as soon as its owner is no longer an enemy of the player's faction (own
people, allies or neutrals took it, or it is empty). Bases where a pack of mutants stands are not targets. Bases not cleared yet are red marks with the name of the base, the
title shows "N of M". Time limit — 3 game days plus 2 days for each leader of a hostile faction at the target bases
(counted at the give; the offer and the description say "Leaders at the bases: N"; a leader who left or died later does
not cut the limit). Turn in and cancel — at any trader of the faction; after a successful turn-in it is not offered
again, after a cancel or a fail it can be taken again (as "The Hunt"). The player changed the faction before "ready" — a
fail (`fail_if.faction_changed`, `fail_when = "active"`, as in "Base Defence"). The reward — a random weapon of a list
(19 sections) and 5 boxes of ammo for it. Shows `givers` with an `available` that prepares the data for the offer
(`offer_text`), a function `time_limit` (called once at the give, kept in the save), counting the leaders at the bases
(`utils.enemy_leader_squads`, `smart_id` / `assigned_target_id` of the squad, the leader home
`sim_squad.get_leader_home_smart_id`), an objective of the kind `smarts` + `owner = "not_enemy"` (the
base polls the owners, remembers what counted, marks the bases not counted yet and keeps the progress), the bus event
`gw_eoc_smart_owner_changed` only as "check now" (`task:refresh()`), the news about a cleared base from `on_update`, the
hint function of a mark `hint`, `turn_in` by an NPC rule, `task:return_target()` (is there a trader on this level),
`reward.one_of` / `ammo` and `on_reward` (which weapon was given).

**"Take the Neighbouring Area"** — a quest of the leader of the own faction: bring all the enemy bases of the nearest
neighbouring level under control (offered only when there are such bases). On taking it — a companion squad of the
strength the faction attacks with (`utils.create_companion_squad`); it stays after the task. Marks on the target bases.
A base counts for good when its owner is the player's faction and the owner changed after the give (changing the
player's faction with a patch does not count the targets). Time limit — 7 game days. Turn in — to the leader, if
there is no NPC leader — to any trader of the faction (the rule "no leader — at a trader" below); not offered again after
a successful turn-in. The reward: 100000, a random
weapon of a list (10 sections) and 5 boxes of ammo. Shows a turn-in rule as a list of specs with a `when` condition (by
it the base itself puts the "return" mark on an offline leader or traders on another level too), a refusal in
`on_accept`, a companion squad and the data of the previous issue (`task.prev_data`), the objective `smarts` + an `owner`
function (`taken_by_us`: the player's faction, but not the owner of the base at the give) with "n/N" for one base too (`show_count`), news on behalf of the task (`task:news`, also in `on_give`), the bus
event as "check now" and polling in `on_update` for the news. The fallback smart for the squad (the giver has no smart)
— `utils.nearest_level_smart`.

**"Seize the Resource Points"** — from any trader or leader of the faction: bring under control up to 2 resource points
of the player's level nearest to him, held by an enemy or by nobody (none — on the nearest neighbouring level; none
anywhere — not offered). A point counts for good when its owner is the player's faction and the owner changed after the give (changing the
player's faction with a patch does not count the targets); there is news about every
point but the last. The description explains why the faction needs resources and shows their number now. Time limit —
2 game days. Turn in — to any trader of the faction (the leader does not take it, but can cancel it). The reward —
30000 and 3 boxes of ammo for the player's weapon at the turn-in (no weapon — the money only). Repeat — one game day
after any end. Shows `givers` with a list of roles, `cancel = "givers"`, `repeatable` + `cooldown`, picking the targets
with `utils.nearest_level` + `utils.level_resources` + `addons.tasks.nearest`, the objective `smarts` + an `owner`
function (`taken_by_us`), the reward `reward.ammo_for = "actor_weapon"` (`ammo_for_packs`), the faction statistics `utils.faction_stat`.

**"Base Defence"** — the player stands at his base (up to 150 m from the centre of the smart); any trader or leader of
the faction offers to beat off an attack: 5 attack squads leave the nearest enemy base of people of the same level (not a pack of
mutants; no such base — not offered) for our base
(`utils.spawn_attack_squad` — the same section as the attacks of that faction, without the game's attack news and the
extra squads of "Last line"). A squad counts when it is gone (killed by anyone or removed from the simulation). Marks:
red — on the squads, yellow `yellow_location` — on the own base. All squads counted and the base is still ours — ready
to be turned in to any trader of the faction. Fail (only until done, `fail_when = "active"`): the base is lost, the
player changed the faction (`fail_if.faction_changed`), a game day is over. Cancel — at a trader or a leader. After a
fail or a cancel it can be taken again (the alive squads of the previous try join the new one, new ones leave only up
to 5), after a turn-in — never. The reward — 40000 and two different ordinary artefacts of the middle rank, named in the
offer (`gwd_quests_rewards`, `addons.tasks.names_text`). Shows cancelling the issue from `on_give` (`task:cancel`, when
no squad left), `task.prev_data`, a stage with a counter objective (`count` — a function), a mark besides the objectives
(`spots` of the stage), `done` of the stage, a bus event and polling.

**"A New Trader"** — a quest of the leader: hire a trader for a base of the faction without one (on the player's level
or the nearest); no own bases without a trader — first take the nearest enemy or empty one. Stages "capture" (skipped
when the base is ours already) → "collect the money" → ready when the base is ours, it has no trader and the player has
the hire price (`utils.smart_trader_cost()`, 60000 now). The base or the money lost — the task goes back to the right
stage by itself ("the base is lost" — only when the owner of the base is known and not ours: a failure of the owners
state gives no rollback). Time limit — 3 game days for everything, the turn-in included (`time_limit_until = "turn_in"`). Turn
in — to the leader (no NPC leader — to any trader of the faction): the hire and the payment — `utils.hire_smart_trader`, a trader
mark on the base. The reward — 10000, a "Repair Kit" and a "Sewing Kit", only when the trader is hired. Repeatable while there are bases
without a trader; after a fail or a cancel — again at once. Shows stages without objectives with `done` and going back
(`task:set_stage`), skipping a stage in `on_give`, turn-in and cancel rules with `when` (they are also the rule of the
"return" mark), `spots` with a hint function, an own bus event handler outside the task (`on_game_start`: the trader mark
is removed when the base went to another faction).

**"The Leader's Head"** — a quest of the leader: kill the nearest alive leader of a hostile faction
(`utils.enemy_leader_squads` + `addons.tasks.nearest_by_level`: the nearest level by the transitions, on it — the
nearest squad). The mark is on the leader's squad and leads from another level. The leader is dead (the event
`faction_leader_on_death`) — the task is done: killed by the player or his companion (`addons.tasks.is_actor_side`) —
the full reward, by someone else — half the money, no artefacts. Time limit — 5 game days until the target's death. Turn
in — to the leader of the own faction (no NPC leader — to any trader). Fail until done: time, the player joined the target's
faction. A done task (the leader is dead already) fails with the reason `setup` when the player ends up in the faction
of the dead leader: the consequence "Frame-up" makes the player who killed the leader its leader before the death event
(or the player joined it himself) — the news "the clients consider you a traitor", no reward (otherwise it would be
turned in to the traders of that very faction). Repeat: after a fail or a cancel — at once, after a turn-in — in 2 game days, while the enemies have alive
leaders. The reward — 75000 and two different ordinary artefacts of the senior rank (half — 37500). Shows the reward in
one place and its text `addons.tasks.reward_text(..., {dot = false})` ("75000 RU, «Gravi» and «Eye»"), `reward` fields
as functions of the result, an object objective without a number (`done` + a `target` function, `spot = false`),
`cooldown = {completed = ...}`, `fail` + `fail_when = "active"`, a bus event and a safety poll.

**No leader — at a trader.** The quests of the leader ("Take the Neighbouring Area", "A New Trader", "The Leader's Head")
are offered, taken and cancelled by the NPC leader of the player's faction. When there is no alive NPC leader — the
leader is dead, the leaders are off in this game, or the leader is the player himself (bought the leadership, killed the
leader and took his place, started the game as the leader) — any trader of the faction offers, takes and cancels the
same task; the former NPC leader the player bought the leadership from gives no leader quests any more. The check — the
base helper `utils.faction_has_npc_leader("actor")` in the `when` condition of the `givers` / `turn_in` / `cancel`
rules (a list of specs "the leader while there is one; a trader when there is none"). The leader is gone in the middle
of a task — the news "any trader of the faction will accept it", the "return" mark moves to the nearest trader; a task
taken at a trader is turned in at a trader, the mark is on the giver.

**"I'll do it" - only on the named terms.** The quests with a random choice ("An Artefact for the Scientists", "Assault
support", "Hunting together", "Medicine After the Attack", "Parcel", "Weapon parts", "Wounded at the point") give exactly what the NPC named in the offer. If the terms do not fit any more by the
answer (the pack died, the recipient base is lost, the NPC has another weapon, the squad changed its target, a new
attack by another faction, the player changed the faction), the NPC says "Things have changed..."
(`st_gwd_quests_offer_changed`, a common string), the task is not given and leaves the list of this talk; the next talk
offers new terms. Before, such quests silently gave other terms. The common helper is
`gwd_quests_common.accept_draft`. The age of the draft (`DRAFT_TTL`, a minute) is not checked at "I'll do it": the
player may read the offer long. The quests that pick the nearest target by rules ("Take the Neighbouring Area", "Seize the
Resource Points", "The Leader's Head", "A New Trader", "Base Defence", "Supplies") and the ones with a draft per NPC ("Supply Order", "Repair the weapon") work as before.

**"Supply Order"** — from a medic, a technician (mechanic) or a guide of the player's faction (the common job dialog):
he orders consumables for himself — 1–2 positions of one category with a number: medicine (medkits, antirad), food,
ammo, repair kits (weapons and armour). The category is random, weighted by the role of the client (`ROLE_WEIGHTS`): a
medic almost never orders medicine, a mechanic — repair kits (weight 0.1), a guide orders food and ammo more often
(weight 1.5) and repair kits less often (0.5; medicine — 1). Story NPCs (`get_object_story_id`), wounded ones and
personal enemies of the player give no order (`gwd_quests_common.npc_eligible`, as in "Repair the weapon").
The sections come from the lists `CATEGORIES` of the module, only the ones in the game, with a price and not
quest items; the number is picked so that the base price of the order falls into the range of the category (2000–10000).
Bring the order to him: only intact goods count — full ammo boxes, untouched multi-use items (a toolkit for 3 repairs,
an energy drink); sold or used — the objective is not done again. What was bought from the client himself (both before
"I'll do it" and during the task) does not count. The mark is on the client. Time limit — 2 game days until ready. Turn
in and cancel — only at the one who gave it (other medics, technicians and guides of the faction say whom to bring it
to). Fail: the client died or is missing (also when the order is gathered), the player changed the faction, the time.
Repeat — a game day after any outcome. Payment — money for the goods and 2 artefacts. Shows `givers` with a list of
roles (`medic`, `mechanic`, `explorer`) and `check`, `turn_in = "giver"` / `cancel = "giver"`, `turn_in_refuse_text`,
`fail_if.giver_dead`, slot objectives `fetch` with the `accept` filter, an own subscription of the module to
`actor_on_trade_deal`.

**"Supplies"** — from any trader of the faction: bring supply crates to the commanders of 2–3 garrisons of the faction
(the current level, else a neighbouring one; not the base the player stands at). A crate is a quest item of the addon
(cannot be dropped, sold, given, used). Delivery — stand near the commander (up to 10 m, 30 game seconds ≈ 3 s): the
crate is taken by itself, the squad gets a power bonus. The recipients are held at their base during the task. The
garrison of a recipient packed when the player leaves the level is not lost: the slot waits, the mark is on the base,
after unpacking the crate is taken by the garrison of the same base. A killed recipient is lost — its crate is written
off, the task goes on; all died without getting
anything — fail. Time limit — 2 game days until done, a fail on a faction change too (`fail_when = "active"`). Turn in
and cancel — at any trader of the faction. Repeat — one game day after any outcome. The reward — 25000 (not everyone got
a crate — a share by the number of crates) and an ordinary artefact of the middle rank if no recipient died. Shows a
DLTX section from `gw_task_item` and `task:give_quest_item`, objective slots with the kinds `reach` (`stay`) + `fetch`
(`take = "done"`), `optional` / `hidden` of objectives as functions (a variable number of recipients),
`task:send_squad(id, smart, {restore = true})` and releasing with `send_squad(id, nil)` (the base restores the hold after
a load), `task:take_items`, `addons.tasks.names_text` / `join_text`.

**"Medicine After the Attack"** — a base of the player's faction was attacked recently (the bus event
`smart_terrain_on_attack`: an attacking squad left for a smart owned by the player's faction; the attack is not older
than 12 game hours, the base is still ours). The medic or the trader of THAT base offers it (the sim medics
`sim_default_*_medik` have no own work dialog — the base shows them its common work dialog, the trader has the
standard one). Bring one of the
sets: 4–6 medkits, 10–15 bandages or 2–3 medkits and 5–8 bandages; a medkit of any kind (ordinary, army, scientific);
only the medicine of the set counts and is taken at the turn-in (`fetch` + `accept = {category = "medical"}`); items in
the slots, on the belt, in the hands and quest items do not count (the behaviour of the base). Turn
in to the medic or the trader of the same base (the mark is on the medic, without him on the trader, without both on
the base); other traders of the faction say where to bring it. Time limit — a game day until ready. Reward —
(medkits × 1375 + bandages × 88) × 2 + 5000 RU (6760–21500) and +15 reputation. Repeat — one task per attack at most,
at one base not more often than once a day from the last issue. Fail: the base went to another faction, the faction
changed, the time. Shows an own subscription of the module to an event (`on_game_start`) and an own state in the save
(`save_state` / `load_state`, the time — `utils.CTime_to_table`), a `givers` rule with a list of roles and `check`.

**"An Artefact for the Scientists"** — from a trader of the player's faction or a trader of the Ecologists (when they
are not enemies): bring one ordinary artefact of one of 1–3 types (junior rank — 60%, middle — 40%) in condition 60%
or better. The list is the one of the rewards (`gwd_quests_rewards.random_artefacts`): no transmutations and uniques;
a transmutation (`af_baloon_2`) is another section and does not count. The filter is `accept = {category =
"artefact", min_condition = 0.6}`: only a fitting artefact is taken at the turn-in; an artefact on the belt, in a slot or a quest one does not
count and is not taken (the behaviour of the base). There is no scientist NPC with a
work dialog (the role `explorer` is a guide, rank-and-file Ecologists have no work dialog), so the "scientist" is a
trader. Turn in to the trader of the same base (after the garrison is unpacked — to the new one). Time limit — 3 game
days until ready. Reward — the highest price (`cost`) of the picked types × 1.5, rounded up to 500 (junior —
9000–13500, middle — 16500–25500): more than traders pay (×0.7, scientists ×1.1) and more than they sell for (×1.25).
Repeat — at one trader (his base) not more often than once in 2 game days. Fail: the base of the giver is lost, the
faction changed (own trader), the Ecologists became enemies (their trader), the time, the giver without a base died (an
own news); for a giver with a base the order is taken after his death by the new trader of that base.

**"Parcel"** — from any trader of the player's faction: carry a sealed parcel to the trader of the faction at ANOTHER
base. The parcel is a quest item of the addon (0.5 kg; cannot be dropped, sold, given or used — it cannot be lost).
The recipient is picked at random at the give among the bases of the faction with a trader (alive or packed with the
garrison), by distance belts: the neighbouring levels first, else the own level (a base not nearer than 400 m to the
player), else the levels one further. The time and the pay depend on the belt: own level — 1 game day and 8000,
neighbouring — 1.5 days and 12000, one further — 2 days and 16000; the time runs until the turn-in
(`time_limit_until = "turn_in"`). Reaching the recipient trader (within 25 m) with the parcel — "ready"; turn in only to
him, the other traders say whom to bring it to. The base of the recipient is lost — a new recipient is picked from the
place of the player: by the belts of the give first, then the nearest base of ours with a trader at any distance, as a
last resort the base of the giver (news). The pay is by the belt of the original give. If the new base is farther, the
time is extended to the norm of its belt (news). No base of ours with a trader left on any level — a fail without a
penalty; in the first seconds after a load this fail does not fire (it waits for the simulation to be ready).
Ambush — in 35% of the issues: at a smart on the route (not a base, a resource or a lair; not nearer than 250 m to both
bases, with the smallest detour on the global map) a squad of the faction of the nearest enemy base waits — humans
only, no mutants. The squad appears when the player is on the level of the ambush not nearer than 200 m to the point;
it triggers at 80 m (or when the player shot one of them from 200 m): the squad pursues the player (`task:send_squad(id, "actor")`), a red mark, news,
+8000 to the pay. At the end of the task the squad, if alive, is removed (by the base — when it goes offline). Cancel —
at any trader of the faction, a ready task too. Repeat — 12 game hours after any end, one parcel at a time. Shows an
objective `reach` + `fetch` with `latch = true`, `turn_in` as a function, `task:spawn_squad` with the cleanup at the
end and `task:send_squad(id, "actor")`, `spots` as a function, `on_end`, `task:reset_objective`, `time_limit` as a function.

**"Weapon parts"** — from a rank-and-file stalker (not a trader, a leader, a medic or another service NPC; not an
enemy, not wounded, not zombified, not a story NPC): bring a part for HIS weapon — a scope, a silencer or 2–3 full ammo
boxes. The weapon is `npc:best_weapon()` (the one the NPC will fight with, also when it is on his back; none — the
active item). The variant is random among the ones possible for this gun: a scope — when the gun has detachable scopes
and none is on it (any scope that fits counts); a silencer — when it is detachable and not on the gun; ammo — the
fitting rounds without the grenades of the underbarrel launcher, full boxes only. No variant — no task. The weapon
section is fixed at the give: the NPC changed his gun — the part is still for the old one. Turn in and cancel — only at
the giver (`turn_in` / `cancel = "giver"`). Reward — money: the price of the item (of a scope — of the cheapest one that
fits) x2.2 for a scope or a silencer, x1.8 for ammo (a bit above the price at the own trader), sometimes (25%) also a
medkit, a bandage, an antirad or an energy drink. Up to three such tasks at a time (slots `gwd_quests_parts_1..3`), one
stalker — one at a time and not more often than once in 12 game hours. Time limit — 2 game days; out of time — the task is
removed quietly, with a news. The giver died or is missing — a fail (`fail_if.giver_dead = "fail"`) with a news, after
"ready" too: nobody to turn in to. Items in the equipment slots, on the belt and in the hands do not count and are not
taken (the behaviour of the base). The dialog of the jobs: the standard one at the rank-and-file
NPCs of the simulation, the common job dialog of the base at the others. Shows the role `"regular"`, `turn_in = "giver"`,
`fail_if.giver_dead = "fail"`, several tasks of one kind (slots and "the first free slot" in `check`), `fetch.accept`
on top of `utils.item_filter({for_weapon, kind})` and an own state in the save (who gave when).

**"Assault support"** — from the commander of a squad of the own or an allied faction (the role `"commander"`,
`relation = "friend"`; neutrals do not give it: the point would go to them, and the player would quarrel with its owner)
when the squad is going to take an enemy point RIGHT NOW. The squad is a plain squad of the simulation: not traders, not
the leader or other squads with a role, not a story one, not companions or hunters, without a script target, not in a
fight of the simulation, on its way (`current_action = 0`). The target of the squad is `assigned_target_id` (else
`current_target_id`): a smart, not a lair, its owner is known (`sim_smart.get_smart_owner_state`) and an enemy of both the
faction of the squad and the faction of the player; an empty smart, a point of neutrals or a point where a pack of mutants stands — no. The task: help to take
the point — it counts when it passes to the faction of the squad or of the player (another squad of the player's faction
took it — counts too). The reward comes at once (`turn_in = false`): a base — 25000, another point — 15000, three
defenders killed personally (fighters of the owner's faction within 120 m of the point, the event
`npc_on_death_callback`) — 10000 more. Marks — on the point and on the squad. Time limit — by the distance from the squad
to the point: 6 h + 3 h per kilometre (6–36 game hours). Failed: the squad died, someone else took the point (a pack of
mutants on an emptied point is not a capture), the time.
Removed quietly with a news: the squad changed its target and did not come back to it within 15 game minutes (a fight of
the simulation does not count — the target of the squad is the enemy then), the squad left the game without dying
(packed into a garrison), the faction of the squad is no longer an ally, the point is gone. Cancel — at the commander.
One task at a time; one commander and one squad — not more often than once in 12 game hours (the save of the module).
Shows the role `"commander"` with a check of the squad in `check`, the objective `smarts` with an `owner` function, an
optional counter objective, a mark on the squad by the field `spots`, `fail` with a quiet removal (`return reason,
"remove"`), `turn_in = false`.

**"Hunting together"** — from a fighter (a rank-and-file or the commander: the roles `"regular"` / `"commander"`) of a
squad resting at a point (`resting = true`) of the own or a friendly faction (`relation = "friend"`: you are invited to a
hunt by those you fight side by side with; a neutral will not invite a stranger to a common fight). The squad is a plain
squad of the simulation: without a role (not the leader, traders, medics), not a story one, not companions of the
player, without a script target, at least two fighters. There must be a pack of mutants on the level of the squad — a
squad of monsters of the simulation with members (at a lair too), not held by someone else's target; the nearest to the
squad is taken. The spawn of mutants is off in the game options — the task is not offered at all. "I'll do it" — the
squad goes to the pack by itself (held at its smart — `utils.send_squad_to_smart` with the hold of the base; the pack moved to another smart of the
level — follows it), it does not become the player's
companions; the mark is on the pack. The death of any mutant of the pack counts, whoever killed it, but the player must
take part: kill at least one mutant of the pack (himself or a companion) or be no farther than 60 m from a mutant when
it dies. The pack wiped out with the player — the task is done at once (`turn_in = false`): money 4000 + 1000 per head
(6000–12000) and with a 50% chance a junior ordinary artefact (named in the offer). Failed: the squad died, the pack was
wiped out without the player, the time limit of 12 game hours. The pack wiped out in an offline fight (gone without
members, the fight of the simulation sends no death events) counts as wiped out: the player took part before — done, not —
failed. The pack is gone without being wiped out (packed, removed) or left for another level (the squad does not follow) — a
quiet removal with a news. The squad left the game alive (a script, the smart limit of `gw_eoc`) — a quiet removal with
the news "the squad left". Cancel — at any fighter of the squad. After any end the squad goes to the point
nearest to it that the simulation lets it take (`target_precondition` of the smart: the properties, the population, the
time of day) and that is free or of its own faction; none — the simulation picks a target itself. One task at a time,
one squad — not more often than once a day (the save of the module). Shows an NPC rule with `resting` and a list of
roles, an own hold of a squad (`scripted_target`) with the release to the nearest point, counting by the event
`squad_on_npc_death` "whoever killed" with a condition of taking part, `cancel` as a function and the check of the
mutants option (`utils.mutants_enabled`).

**"Wounded at the point"** — from a rank-and-file (the role `"regular"`) of the own or a friendly faction (`relation =
"friend"`: the wounded is a comrade of the giver, the player has to talk to him, and a neutral does not ask a stranger to
pull out his people): not a story NPC, not wounded himself, not a companion, not a personal enemy. His comrade is missing
— a wounded man of his faction appears at a nearby point: a squad of one fighter (`task:spawn_squad` of a squad section
of the faction, the other fighters are removed at once). The point is a smart that is not a base, not a lair and not a
point of an enemy: on the level of the player 150–800 m away (12 game hours, 6000), else one of the three nearest on a
neighbour level not farther than 1500 m (a day, 9000). The mark is on the wounded. The wounded lies and asks for help
(the standard scheme `xr_wounded`: the quest sets his health to 0.1), does not get up and does not die by himself: until
the player helps he is invulnerable (no hit gets through: neither an enemy nor a mutant finishes him off in one frame)
and his health is held at 0.05–0.15 (old wounds do not kill him, regeneration does not lift him); the standard self-heal
after 90 s (`autoheal`) and the help of the NPCs nearby (`not_for_help`) are off. The protection is set on every poll and
at once when he comes online (`npc_on_net_spawn`). The objective is to give him a medkit in the standard dialog of the
wounded ("Here's a medkit."): the event `npc_on_item_take` counts it — a medkit of the player (common, army or
scientific) received by THIS NPC right after it left the player (its id came in `actor_on_item_drop`: the engine sends
`npc_on_item_take` for the own gear of an NPC too, every time he comes online — the own medkit of the wounded is not a
help). The wounded gets up (health 1), is not cleaned up any more (`task:track(id, {cleanup =
false})`) and goes to the nearest base of his faction (`task:send_squad`; none — to the smart of the squad of the giver),
there he is an ordinary squad of the simulation with its target at that base. Turn in to the giver (`turn_in = "giver"`:
he pays, and the wounded walks home meanwhile): money and always a small thank-you item (vodka, an energy drink, canned
food, a bandage or an antirad — named in the offer). Sometimes (30%) mutants are near the wounded — only when the spawn of
mutants is on in the game options (and on that level); off — no mutants and no people instead of them, the usual pay.
The mutants appear when the wounded is online and the player is not nearer than 80 m and not farther than 0.8 of the
online radius (the fight goes only online, where the wounded is invulnerable); the player goes from the mutants farther than 0.9 of the
radius — the mutants are removed at once, so that there is no offline fight with the wounded; back — they appear again.
A news and a red mark on them, +6000 to the pay. Failed: the wounded died before the help, the time, the giver died or is
missing (`fail_if.giver_dead = "fail"`, after "ready" too: nobody to turn in to) — with a news. Cancel — at the giver. One task at a time, one NPC — not more often than once a day (the save
of the module), after any end — a pause of 4 game hours. Shows the role `"regular"` + `relation = "friend"`, cutting a
`spawn_squad` squad down to one fighter, counting by a bus event in the field `events`, an objective with `done`,
`task:track` without cleanup and `send_squad` with the release to the simulation, the mutants option as a condition of a
variant.

**"Repair the weapon"** — from a stalker of the own or a friendly faction (`relation = "friend"`) of any role but a
mechanic (and a technician: `utils.get_npc_trade_role` — `"mechanic"`) and the leader: not a story NPC, alive, not
wounded, not a companion, not a personal enemy; he has a weapon that fits — the active one, the best one (`best_weapon`) or
in slot 3 / 2: a firearm with a price, not a quest one, without a story id, not one the mechanic does not repair (the
gauss rifle). "I'll do it" — the NPC gives the player THIS weapon (the same object, its id and name are kept) in a bad
condition: at most 50% — as it is, else a random 25–50%. The weapon is given unloaded: the rounds of the magazine (and
the grenade when the launcher is in the fire mode) stay with the NPC as boxes in his inventory (`alife():create_ammo`:
the script `unload_magazine` does not give the rounds back), the NPC loads the returned empty gun himself. An NPC without a spare gun with ammo gets a PM (`wpn_pm_bas`) and
two boxes of 9x18 (objects of the task). The objective — bring the same weapon back at 100% (condition ≥ 0.99: the engine
lets neither a mechanic nor a repair kit repair above it); another item of the same section does not count, upgrades at
the mechanic are fine. The objective is live: damaged after "ready" — the task is active again, and the turn-in checks the
weapon at the moment of the dialog (`turn_in` is a function). Where the weapon is — in the line of the objective, the mark
follows it by `parent_id` of the server object: on the ground — on the weapon itself (offline too), in a stash or a box —
on it, at an NPC (sold to a trader, given away, kept by a mechanic "in repair") — on the NPC, on a body — on the body;
bought back, picked up — the task goes on. The repair at a mechanic is caught so: the engine in
`CUIActorMenu::RepairEffect_CurItem` calls `inventory_upgrades.effect_repair_item`, it takes the money (`give_money(-price)`
→ the engine event `actor_on_money_change` comes at once), then the engine sets the condition of the item to 1.0; the
module in the window of the mechanic (`actor_menu.get_mode() == 3`) keeps the charge and on the next check of the task sees
the condition of THIS id grown to 1.0 — a repair at the mechanic for that money (an upgrade takes money too, but does not
repair — not counted). An engine without the event — by the difference of `db.actor:money()` between the checks. Growth
without a charge — a repair kit. Reward: money of 20% of the price of the weapon (2000–20000), sometimes a small item
(bread, canned food, a medkit, a bandage or a box of ammo for this weapon — named in the offer). The last repair to 100%
done by a mechanic — the reply "Wow, brand new! You can tell a master did it…", +50% master bonus and all the money paid
to mechanics for THIS weapon during the task back; done by himself — the reply "All done? Fine, thanks…", 85% of the money
(and the money back if part of the repair was at a mechanic). Either way the repair kits are paid back too: each growth of
the condition without a mechanic at the price of a kit per unit of condition (below 0.74 — a gunsmith kit at the trader's
markup, ~2400 RU for +25%; above — oil / solvent), in total not more than from the condition at the start to 100% — no
money from breaking and repairing it again. Turn in and cancel — only at the giver; the cancel — only
with the weapon on the player: it goes back to the NPC. At the turn-in and the cancel the weapon goes to the NPC, the PM
and its ammo are removed — the NPC fights with his own gun again. Failed: the object of the weapon is gone (released, a
trader dropped it at the restock, another object under the id) — "Weapon lost", the giver is no longer a friend (his
personal relation to the player goes down to neutral, `force_set_goodwill(0)`; an enemy or a neutral is not touched; an
offline NPC — when he comes online) and never offers this quest again; the giver died — failed, the weapon stays with the
player, the PM is on the body; the time of 2 game days — failed, the relation is not changed. One task at a time, after
any end — a pause of 3 game hours, one NPC — not more often than once in 2 game days (the save of the module). Shows the
rules `turn_in` / `cancel` as functions, an objective with `done`, `target` and `hint` functions (the mark follows an item),
an engine event in `events`, `complete_text` as a function, objects of the task with a conditional cleanup and the
personal relation of an NPC.

## The common reward module

`gwd_quests_rewards.script` — "N different ordinary artefacts" as a reward (the base API has a list of items, one random
item and a random weapon, but not "N different of a list"). Used by "Base Defence" (2 middle), "The Leader's Head"
(2 senior), "Supply Order" (2 junior or 2 middle — by the price of the order), "Supplies" (1 middle), "Hunting
together" (1 junior with a 50% chance). The same
list — the order of "An Artefact for the Scientists" (`random_artefacts`).

- `artefacts(opts)` — the ordinary artefacts present in the game under a filter (`rank`, `rank_min` / `rank_max`,
  `cost_min` / `cost_max`, `exclude`); `random_artefacts(n, opts)` — n different random ones; `task_artefacts(task, n,
  opts)` — picks them once into `task.data.reward_artefacts` (before the issue — in the draft, so the NPC names them in
  the offer and the turn-in gives the same). Ranks — `RANK_JUNIOR` / `RANK_MIDDLE` / `RANK_SENIOR` (the `af_rank` values).
- Names and the reward text — by the base helpers: `addons.tasks.names_text(list)` («Medusa» and «Soul»),
  `addons.tasks.reward_text(nil, task, {dot = false})` (the money and the items of `reward` in one string). The module has
  no name functions of its own.
- **The rule of "ordinary artefacts"**: only those born in the anomalies of the Zone (a section from `af_base` /
  `af_base_1`, in the `artefacts` lists of anomalies, sold by traders) — 31 artefacts: 23 of `artefacts.ltx` and 8 SoC
  artefacts of `artefacts_soc.ltx`. Not taken: Sakharov's transmutation results (`artefacts_new.ltx`: `af_baloon_2..4`
  and the like), service sections (`af_base`, `af_*_absorbation`, `af_activation_*`), story ones (`jup_b1_half_artifact`,
  `af_quest_b14_twisted`), unique ones (`af_compass`, `af_oasis_heart`, `af_blood_flower`, `af_dummy_pellicle`).
- Sections missing in the game (or without `inv_name`) are skipped with one warning per section; `on_game_start` checks
  the whole list at the start (`rewards: 31 of 31 artefacts are in the game`).

## The common helper module

`gwd_quests_common.script` — what was repeated word for word in several quests. Not a quest: it has no `register(ctx)`,
no subscriptions and no state of its own, it is not in the list `QUESTS`; the quest modules take its functions into
local names when they load (`local base_owner = gwd_quests_common.base_owner`).

- Bases and levels: `base_owner` (the owner of a smart and whether it is known; without `get_smart_owner_state` —
  `get_smart_owner`), `base_title` / `faction_title` / `level_title` (the names for the player, "?" — no object),
  `level_of`, `actor_place`, `squad_base`, `npc_base`.
- The trader of the faction at a base: `trader_base_ok` ("a base with a trader of the faction", alive or packed with the
  garrison), `base_trader_squad` (the live squad of the base trader with a rare search for a new one), `is_base_trader`
  ("this NPC is the trader of the base"). Used by "Parcel".
- The NPC that gives a task: `npc_eligible(npc, opts)` — not a story one, alive, not wounded, not a personal enemy of
  the player; `opts.excluded` (usually `EXCLUDED_FACTIONS`: the zombified and the trader-barmen), `opts.no_companions`.
- The history of the issues by NPC or squad in the save of the module: `new_history(save key, cooldown)` — `get` /
  `on_cooldown` / `remember` / `save` / `load` / `skipped` / `clear`; the quest module subscribes to `save_state` /
  `load_state` / `on_save_objects_skipped` itself with its own functions. Used by "Weapon parts", "Assault support",
  "Hunting together", "Wounded at the point", "Repair the weapon".
- `draft_fresh(data)` — the draft is picked in this talk (`DRAFT_TTL`); `reward_text(task)` — the reward as text for the
  replies; `seconds_since` / `now_table` / `seconds_since_table` — time (CTime or a table of `utils.CTime_to_table`).

## Layout

```
gwd_quests\
  addon.ltx                                      manifest: [addon] (id, version, type = script, api_min), [lua] entry
  catalog\                                       the launcher catalog card: catalog.ltx, description.md, description.en.md
  .github\workflows\                             CI of the addon repo: validate.yml (package check), release.yml (release by tag)
  README.md, README.EN.md                        the Russian readme and this file
  gamedata\
    scripts\gwd_quests_main.script               entry point: on_load(ctx) - the options tab, register(ctx) of the quests
    scripts\gwd_quests_intro.script              "Go to a trader for new quests" (the intro); on_game_start() - subscribes to load_state
    scripts\gwd_quests_hunt.script               "The Hunt": register(ctx) - options and the task
    scripts\gwd_quests_clear.script              "Clearing enemy bases"
    scripts\gwd_quests_conquest.script           "Take the Neighbouring Area"; on_game_start() - reward check
    scripts\gwd_quests_resources.script          "Seize the Resource Points"
    scripts\gwd_quests_defense.script            "Base Defence"
    scripts\gwd_quests_trader.script             "A New Trader"; on_game_start() - the marks of hired traders
    scripts\gwd_quests_leader.script             "The Leader's Head"
    scripts\gwd_quests_contract.script           "Supply Order"
    scripts\gwd_quests_supply.script             "Supplies"
    scripts\gwd_quests_medicine.script           "Medicine After the Attack"; on_game_start() - attack subscription, save
    scripts\gwd_quests_artefact.script           "An Artefact for the Scientists"; on_game_start() - save of the trader pause
    scripts\gwd_quests_parcel.script             "Parcel"
    scripts\gwd_quests_parts.script              "Weapon parts"; on_game_start() - the save of the gives by NPC
    scripts\gwd_quests_assault.script            "Assault support"; on_game_start() - the save of the gives by commander and squad
    scripts\gwd_quests_hunt_together.script      "Hunting together"; on_game_start() - the save of the gives by squad
    scripts\gwd_quests_wounded.script            "Wounded at the point"; on_game_start() - the save of the gives by NPC
    scripts\gwd_quests_weapon_repair.script      "Repair the weapon"; on_game_start() - the save of the gives and of the NPCs who lost the weapon
    scripts\gwd_quests_rewards.script            the common reward module (ordinary artefacts); on_game_start() - list check
    scripts\gwd_quests_common.script             the common helpers of the quests (bases, the base trader, the giver NPC, the issue history)
    configs\mod_system_gwd_quests_supply.ltx     DLTX patch of system.ltx: the item [gwd_quests_supply_box]:gw_task_item
    configs\mod_system_gwd_quests_parcel.ltx     DLTX patch of system.ltx: the item [gwd_quests_parcel]:gw_task_item
    configs\text\rus\st_gwd_quests.xml           common strings of the addon (the options tab caption), Russian
    configs\text\rus\st_gwd_quests_<quest>.xml   strings of a quest, Russian
    configs\text\eng\...                         the same files and ids, English
```

## How it works

- **Entry point** — `gwd_quests_main.script`: the engine calls only its `on_load(ctx)`. It registers the options tab
  `gwd_quests` and calls `register(ctx)` of every quest module of the list `QUESTS`. The registrations (tasks, options)
  happen during `on_load`, so their owner is the addon `gwd_quests`, and `addon_reload gwd_quests` removes them itself.
- **A quest is one table.** `register(ctx)` of a quest module registers the options and calls
  `addons.register_task("gwd_quests_<quest>", def)`. The table `def` describes everything: who offers, whom to turn in
  to, stages, objectives and marks, the time limit, fail conditions, the reward, callbacks. The base does the rest
  (`gamedata\scripts\gw_tasks.script`): offers the task in the standard work dialogs (at an NPC without them - in the common job dialog of the base) (or gives it
  by itself — `auto_give`), handles the decline, the cancel and the turn-in, keeps the objectives and the marks (also the
  objectives it checks itself: `smarts`, `reach`, `fetch`), checks the time limit, gives the reward. The quests have no
  sections in `misc\task_manager.ltx`, no own functors, conditions, timers or `save_state` / `load_state` (except "Medicine", "Artefact", "Weapon parts", "Assault support", "Hunting together" and "Wounded at the point": the attack records, the trader pause and the gives by NPC, commander and squad); the DLTX
  patches are only the sections of the quest items ("Supplies", "Parcel").
- **`remote_ok = true`** — a field of the task table: the task may be turned in remotely (without going to the NPC). Set only for the quests without an item handover and special turn-in logic: "The Hunt", "Hunting together", "Clearing enemy bases", "Assault support", "Take the Neighbouring Area", "Base Defence".
- **Issue data** — `task.data` (targets, picked artefacts, the result of "The Leader's Head" and so on): the base saves
  it with the task in `m_data.gw_tasks` (the actor state). There too — what the base keeps itself: the stage, the
  progress, the counted smarts of `smarts` objectives, quest items, held squads. Time — `task:mark_time` /
  `task:since`. The history (how many times given, turned in, failed) is there too: one-time quests, repeats and
  cooldowns rest on it.
- **Event subscriptions** — the field `events` of the task: the base subscribes itself and calls the handler only while
  the task is active. An own `on_game_start()` is in "Take the Neighbouring Area" (the reward list check), "A New Trader"
  (the marks of hired traders outside the task), "Go to a trader for new quests" (subscribes to `load_state`: tells a loaded save from a
  new game) the reward module (the artefact list check), "Medicine" (the subscription to `smart_terrain_on_attack`, `save_state` /
  `load_state`), "Artefact", "Weapon parts", "Assault support", "Hunting together" and "Wounded at the point"
  (`save_state` / `load_state`, the last four also `on_save_objects_skipped`).
- **Errors.** The base calls all the functions of `def` protected: a Lua error is a line `! [addon:gwd_quests] task
  '...' ... failed:` with the stack in the log and a safe value, the task and the game go on.
- **Names.** Everything other scripts and the save see starts with `gwd_quests_<quest>`: the task id, the string ids
  `st_gwd_quests_<quest>_*` and `ui_mm_gwd_quests_<quest>_*`, the item sections `gwd_quests_supply_box` and
  `gwd_quests_parcel`.
- **Options** — tab "Quests", in `appdata\axr_options.ltx` the section `[gwd_quests]`:
  `enable_gwd_quests_<quest>_enabled` for each quest (`intro`, `hunt`, `clear`, `conquest`, `resources`, `defense`, `trader`, `leader`,
  `contract`, `supply`, `medicine`, `artefact`, `parcel`, `parts`, `assault`, `hunt_together`, `wounded`) and `gwd_quests_hunt_kills`.

**A new quest** — a module `gamedata\scripts\gwd_quests_<quest>.script` with a function `register(ctx)` (options +
`addons.register_task`), strings `configs\text\{rus,eng}\st_gwd_quests_<quest>.xml` and a line in the list `QUESTS` of
`gwd_quests_main.script` (details — in the header of that file).

**Saves of the old sample.** "The Hunt" was moved from the tutorial addon `lua_mechanic` (it was in
`GlobalWar\addons\examples\lua_mechanic`). The keys changed: the save `m_data.lua_mechanic` → the state of the task
`gwd_quests_hunt` in `m_data.gw_tasks` (the addon has no save key of its own any more; the intermediate key
`m_data.gwd_quests.hunt` is gone too), the task section `lua_mechanic_hunt` → the task `gwd_quests_hunt` without a
section, the timer `lua_mechanic/offer` is gone (traders offer the task), the options `[lua_mechanic]` → `[gwd_quests]`.
The progress of "The Hunt" from such saves is not carried over: the sample was never released, its saves are not
supported. Tasks of "Clearing", "Take the Neighbouring Area" and "Resource Points" taken before the move to the
`smarts` objective (what counted was kept in `task.data`) are recounted by the current owners after the update.

## How to run

The engine looks for `addon.ltx` one level below the search root, so `-addon_dir` points at the **parent** folder:

```
xrEngine.exe -addon_dir "C:\Games\stalker\GW\addons_gwd" -logs
```

- `-logs` shows the `utils.debug` lines of the addon (`DEBUG: [addon:gwd_quests] ...`).
- Addons from `-addon_dir` work without the launcher list and without the player's consent — the development mode.
- The neighbouring addons of `addons_gwd` load too. To load only this one, copy the folder `gwd_quests` into an own
  folder (for example `D:\my_addons\gwd_quests`) and pass `-addon_dir "D:\my_addons"`.
- The scripts can be reloaded without a restart: `addon_reload gwd_quests` — the running tasks go on.

Package check (from the workspace root):

```bash
python catalog/validator/gw_addon_tool.py check addons_gwd/gwd_quests
```

## How to check in the game

By items 12.38–12.50 and 12.53 of `plans\addons_api_support\18-ingame-verification.md` in the workspace. In all the quests: the
time and the money in descriptions, replies and news have no double dot (no "min.." in English, no "мин..", "руб.." in
Russian); no lines `! [addon:gwd_quests] task '...' ... failed:`, `attempt to`, no crashes.

Common (12.38):

1. Console `addon_list` — `gwd_quests` is `active`, `lua=gwd_quests_main`. The log has `[addon:gwd_quests] on_load:
   version ...`, a line `<quest>: register: version ...` for every module of the list `QUESTS`, `rewards: 31 of 31
   artefacts are in the game`; no
   `failed`, `no weapon section`, `has no ammo_class`, `rewards: no section` lines.
2. "Options" → tab "Quests": all the options of the table above.
3. The base tasks of sim traders (take, cancel, turn in) — as before. A save at every stage of any quest → load: the
   stage, the progress, the marks, the time limit are in place. `addon_reload gwd_quests` with an active task — it goes on.
4. Switch the addon off and load a save with its active task — the game loads, the task is failed in the PDA, the log
   has `has no registration and no section in task_manager.ltx`.

"Go to a trader for new quests" (12.53, a new game):

1. A new game in the normal mode — once a trader spawns, the task "Go to a trader for new quests", the mark on the nearest trader of the
   faction, "Time left: 14 d. …" (one dot). The meat grinder, the survival, "The Last Line", the empty Zone, a loaded
   save without a pending search — not given.
2. "Any jobs?" at a trader of another faction, a fighter, a medic — the task goes on; at a trader of the own faction —
   at once "Task completed", no reward, the jobs list has the tasks of the addon. Not given again (after a load too).
3. Skip > 14 days — the task disappears from the PDA without the news "Task failed"; the log has `the time is out -
   removed quietly`.

"Clearing enemy bases" (12.39):

1. Not given by itself at the start. A trader of the own faction ("Any jobs?") — an offer with the level, the number of
   bases, the time limit "3 d. 0 h. 0 min" and the reward; not at other traders and non-traders. No enemy bases nearby —
   not offered. "I'll do it" — "Clearing bases: 0 of N"; the log has `clear: targets: level … (ring …)`. The targets
   are the enemy bases of the current level, else of the nearest; no own, allied, neutral, empty bases. Enemy leaders
   at the target bases — the offer and the description say "Leaders at the bases: N (+2 days …)", the limit is
   3 + 2·N days; a leader who left or died later keeps the limit, after a save → load too.
2. Red marks with the hint `Enemy base "<name>": clear it`, the task mark on the nearest.
3. A base is no longer an enemy one — within ~1 s the news "An enemy base is cleared: n of N" (several bases in one check
   — one news with the final n), the title and the line "Enemy bases: n/N" grow, the mark is removed. The enemy came back
   — still counted. The plugin `gw_eoc` does not answer (the owner is unknown) — not counted.
4. All bases — "done" at once, the mark on the nearest trader of the faction (not on this level — an extra line about
   it). Turn in to any trader — a weapon of the list and 5 boxes of ammo. Not offered again; after a cancel or a
   fail — offered again.
5. The limit (3 days + 2 per leader) fails it only until done. The option off — the traders do not offer it.

"The Hunt" (12.40):

1. A trader of the own faction — the reply "… kill 3 of them within 24 h. …"; no offer at other traders and non-traders.
2. "I'll do it" — "The Hunt: 0 of 3", "Time left: …" (one dot at the end), "- Members of the target squad: 0/3", a mark
   on the squad. Cancel at another trader of the faction — removed, offered again.
3. A kill of a target member — "Target down: 1 of 3"; kills not by the player (by companions too) do not count. The
   squad wiped out — within ~3 s "New target: …".
4. Done — the mark on the nearest trader of the faction, no cancel, no new targets. Turn in — 10000 and 3 medkits, not
   offered again. Sleep a day — fail, offered again.

"Take the Neighbouring Area" (12.41):

1. The leader of the own faction — the reply about the neighbouring level and the number of bases; no offer at traders
   and other leaders.
2. "I'll do it" — a companion squad near the leader (the news "The faction gave you a squad, fighters: K…"), "- Bases taken: 0/N"
   (and "0/1"), red marks `Conquest target: enemy base "<name>"`.
3. A base is held by the own faction — the news "The base is under the control of the faction. Bases taken: n of N".
   Retaken by the enemy — counted; an ally's or empty base — not. Going to another level and save → load — the
   progress, the marks, the squad are in place.
4. All bases — the mark on the leader (on another level — on his squad). Turn in — 100000, a weapon and 5 boxes, the
   squad stays. The leader is dead — turn in to any trader. Cancel and take again — no new squad while the old one lives.
5. No free ids — the task without a squad, the news "The faction has nobody to spare…".
6. No NPC leader (buy the leadership from the leader; or the leader is dead; or a game without leaders) — any trader of
   the own faction offers the task, the former leader does not; turn-in and cancel at traders, the "return" mark on the
   giver trader. Buy the leadership in the middle of a task taken at the leader — the news "From now on you can report
   the task to any trader of the faction.", the mark moves to a trader.

"Seize the Resource Points" (12.42):

1. A trader or the leader of the own faction — the reply with the level, the number of points (1–2), the time "2 d. 0 h.
   0 min", "30000 and 3 boxes of ammo". No enemy or empty resource points around — not offered.
2. "I'll do it" — "Resource points: <level>", the description has "Resource points the faction holds now: K" ("?" — no
   statistics), "- Resource points under control: 0/N", red marks `Capture target: resource point "<name>"`.
3. The own faction took a point — within ~1 s the news "… Points taken: 1 of 2" (no news about the last point), the mark
   is removed. Retaken — counted; taken by an ally — not.
4. Done — turn in to any trader (the leader does not take it, can cancel): 30000 and 3 boxes for the weapon in hands (a
   knife — for the main weapon, none — for the pistol; no weapon — the money only). Repeat — a game day after any end.

"Base Defence" (12.43; at the own base, an enemy base on the level):

1. Up to 150 m from the own base — a trader or the leader offers: 5 squads, "40000" and two artefacts by name. Farther
   from the base or no enemy base — not offered.
2. "I'll do it" — five `defense: attacking squad …` lines in the log, the news "Attack squads are on the move: 5…",
   "Defend "<base>": 0 of 5". Red marks `Attack squad: …` on the squads, yellow `yellow_location` `Hold the base
   "<base>"` on the own base (PDA map and minimap, normal and wide screen). No game attack news, no extra "Last line"
   squads.
3. A squad killed by anyone — "An attack squad is destroyed: n of 5".
4. Done — the yellow mark is removed, turn in to any trader — 40000 and the two named artefacts. Not offered again.
5. Fail: the base is taken ("The base … is lost"), a faction change until done (not after), a day. The squads stay in
   the simulation; taking it again at the same base — the alive squads join the new issue. No free ids — not given.

"A New Trader" (12.44):

1. The leader of the own faction — the reply about a base without a trader, the hire price (60000) and the reward; no
   such own bases — an offer to take another one. A base with a trader and a lair are never targets.
2. Another faction's base: the stage "capture" (the task mark on the base) → the base is ours — news, the stage "collect
   the money" (the green mark "A trader will be hired here…", the description "Hiring a trader costs 60000 RU, you
   have N RU"). An own base — "collect the money" at once.
3. Money ≥ the price — "ready", the mark on the leader. Spend the money — back to "collect the money"; the base retaken —
   back to "capture".
4. Turn in to the leader: −60000 (one money news), +10000, the two kits, the news "A trader is hired…", the trader
   mark on the base; the trader squad appears as after a hire via the squad commander. The quest is offered again —
   with another base. The base went to another faction — the trader mark is removed.
5. The leader is dead — turn in and cancel at traders. A trader hired bypassing the task — "already has a trader: the
   task is withdrawn". The 3-day limit runs in "ready" too.
6. No NPC leader (the leadership bought, the leader is dead, a game without leaders) — any trader of the own faction
   offers, takes and cancels the task, the former leader does not; the "ready" description — "Any trader of the faction
   will take the … RU".

"The Leader's Head" (12.47; leaders on):

1. The leader of the own faction — the reply: the leader of the nearest hostile faction, the level of his squad,
   "5 days", the rewards "75000 RU, «A» and «B»" and "37500 RU". No offer at traders; no alive enemy leaders — not
   offered.
2. The mark on the target leader's squad (leads from another level), the line "Kill the leader".
3. Kill him yourself or by companions — the news "… is killed by you. Task done, reward: 75000 RU, «A» and «B».", turn
   in to the own leader — 75000 and two artefacts; the next offer — in 2 game days, with another leader.
4. Death by others — the news "is dead, but not by your hand…", the turn-in — 37500 without artefacts.
5. Fail: 5 days, joining the target's faction before its death (not after); after a fail and a cancel — again at once.
   The own leader is dead — turn in to any trader.
6. No NPC leader (the leadership bought, the own leader is dead) — any trader of the own faction offers the task, the
   former leader does not; turn-in and cancel at traders, the "return" mark on the giver trader. Buy the leadership in
   the middle of the task — the news "From now on any trader of the faction will accept the task.".

"Supply Order" (12.48, 12.76; a medic, a mechanic or a guide of the own faction):

1. A medic, a mechanic, a technician or a guide of the own faction — "Got any work?" → "Supply Order": the reply with
   the order "<item> xN and <item> xM" (medicine, food, ammo or repair kits; no weapons, armour, artefacts), the time "2
   d. 0 h. 0 min" and the payment "<money> RU, «<artefact>» and «<artefact>»". Again at the same NPC — the same order,
   at another one — a new order. A trader does not offer this task.
2. The mark is on the client, the description has a line "<item>: 0/N" for every position.
3. Buy or find the items — the lines grow; an opened ammo box / a used toolkit do not count. What was bought from the
   client himself does not count (the news "The client will not take back his own goods…"). All gathered — "ready to
   turn in", the mark on the client. Sell or eat an item — the task is active again.
4. Another medic, technician or guide of the faction answers "I did the job" with "That is not my order…", the task is
   not turned in. The client — turn-in: exactly N intact items go to him (the opened ones stay with the player), the
   money and the 2 artefacts of the offer. Repeat — a game day after any outcome.
5. Cancel — only at the client, the items stay with the player. The client died (after "ready" too) — a fail: "Task
   failed" and the news "<name> is dead or gone - the order is off…". A fail on a faction change and by the time too.

"Supplies" (12.49, 12.50):

1. A trader of the own faction — the reply: 2–3 own smarts (not the one the player stands at), the number of crates, the
   time limit, 25000 and an artefact. No offer at the leader and other traders.
2. "I'll do it" — N "Supply crates": cannot be dropped, sold, given, put into a box or a corpse; "use" — the news "This is
   a task item…". Green marks `Deliver supplies: garrison of "…"`, a line per garrison.
3. Stand near the commander (10 m, ~3 s) — the crate disappears, "Supplies delivered to the garrison of …: n of N", the
   squad stays at its smart. The commander (search the corpse) has no crate.
4. Go to a neighbouring level and come back — the recipients are in place (not packed). Save → load from the main menu —
   the log has `gw_tasks: task gwd_quests_supply: squad N is held at <smart> again after the load`, the recipients do
   not run away.
5. A recipient died — "The garrison of … was killed - its crate is written off", the task goes on; the turn-in — a
   share of the money (2 of 3 — 16700) without the artefact. All died — fail, the crates are removed.
6. Delivered to all — 25000 and the artefact of the offer. After any end the player has no crates, the remaining
   recipients go to their smarts. Repeat — a game day later.

"Medicine After the Attack" (12.63; an own base under attack):

1. No attack — no task at the trader of the base. Wait for an attack on an own base (or buy an enemy attack in the
   PDA) — the log (`-dbg`) has `medicine: attack on the base <id> (<base>) by <faction>`; the trader of that base
   offers: who attacked, the set "medkits (any) xN and/or bandages xM", "1 d. 0 h. 0 min", the reward. A trader of
   another base — no.
2. The mark is on the medic of the base (no medic — on the trader), the description has "Medkits (any): 0/N",
   "Bandages: 0/M".
3. Antirad and food do not count; any medkits do. Collected — "ready"; use a bandage — active again.
4. A trader of another base on "I have done the task" — "The medicine is needed at the base …". The trader (medic) of
   the base — the turn-in: exactly N medkits and M bandages go, money and reputation +15.
5. Right after the turn-in (and after a cancel) no task at this base, even after a new attack — for a day from the
   issue; an attack on another base — the task there. 12 h after an attack without an issue — no task.
6. Fail: the base is lost, the faction changed, a day. Save → load within 12 h of an attack — the task is still
   offered.

"An Artefact for the Scientists" (12.64):

1. A trader of the own faction or a trader of the Ecologists (not enemies) — the offer: 1–3 types "A, B or C",
   "condition 60% or better", "3 d. 0 h. 0 min", a reward above the market price. A bandit trader (enemy) — no.
2. An artefact of a wanted type below 60%, a transmuted one (`_2`/`_3`), a unique one — do not count; a wanted one at
   60% or better — "ready", the mark on the trader.
3. Another trader on "I have done the task" — "Take it to the trader of the base …". The trader of the base — the
   turn-in: one fitting artefact goes, the others stay; money.
4. At this trader (base) no task for 2 game days, at others — yes.
5. Fail: the base of the trader is lost, the faction changed (own trader), the Ecologists became enemies (their
   trader), 3 days.

"Parcel" (12.66; two bases of the faction with traders, better on neighbouring levels):

1. A trader of the own faction — the offer: the base and the level of the recipient, the time ("1 d. 12 h. 0 min" for a
   neighbouring level), the pay. "Any work?" again in the same talk — the same recipient.
2. "I'll do it" — a "Sealed Parcel" in the inventory (0.5 kg): cannot be dropped, sold or put into a box; the mark on
   the recipient trader (a packed garrison — on the base). In the log (`-dbg`) `parcel: given: ... ambush <smart|no>`.
3. The recipient on "I have done the task" before reaching him — nothing; reach him — "ready". Another trader — "That
   is not for me…". The recipient — the turn-in: the parcel goes, money. Repeat — in 12 game hours.
4. Ambush (in the log `ambush planned`; take the task again until it comes up): on the level of the ambush the log has
   `ambush squad N`, an enemy squad waits at the point; come within 80 m — news "Ambush!", a red mark, the squad goes
   for the player; the turn-in — +8000. Save → load after the trigger — the squad goes for the player again. Leave the
   level after the turn-in — the ambush squad is gone.
5. The base of the recipient is taken — news "The base … is not ours any more. The trader of the base … is waiting…",
   the mark on the new recipient. Cancel at any trader — the parcel is removed.

"Weapon parts" (12.62; rank-and-file stalkers of the own faction with firearms, better in a camp):

1. A rank-and-file stalker — "Got any work?": a line with the NPC's weapon and the part (a scope, a silencer or ammo
   boxes), the time "2 d. 0 h. 0 min" and the pay. Asking again — the same line. A trader, a leader, a medic, a wounded
   NPC, an enemy — no such offer.
2. "I'll do it" — the task "Weapon parts: <weapon>"; in the log (`-dbg`) `parts: given gwd_quests_parts_1: <variant>
   for <weapon section>`. Another rank-and-file NPC — the next slot, the same NPC — no new offer.
3. Bring the part (a scope that does not fit or a partial box does not count) — "ready", the mark on the giver. Another
   NPC on "I did the job" — nothing; the giver — the turn-in: the part goes to him, money.
4. Kill the giver (after "ready" too) — a fail: "Task failed" and a news "... is dead or gone ...". Wait out the time —
   the task is removed without "Task failed", a news "Time is up ...".

"Assault support" (12.67; a squad of the own faction on its way to an enemy point — the hint of the squad on the PDA map
"State: moving", the target — an enemy point):

1. The commander of such a squad — "Got any work?": a line with the owner of the point, the point, the pay
   (25000 / 15000), the bonus for three defenders and the time. A rank-and-file fighter of the same squad, the commander
   of a resting squad, of a squad going to an empty smart or a lair, a commander of neutrals — no offer.
2. "I'll do it" — marks on the point and on the squad (green); in the log (`-dbg`) `assault: given: squad ... -> ...`.
3. The point passed to the faction of the squad or of the player — the task is done at once, money. Kill three defenders
   personally — a news of the bonus, +10000 to the pay.
4. Failed: the squad is wiped out; someone else took the point; the time. The squad changed its target for 15 game
   minutes — the task is removed without "Task failed", a news "The squad got other orders…". The same commander or squad
   — not again earlier than in 12 game hours.

"Hunting together" (12.68; a squad of the own faction of two or more fighters resting at a point — the hint of the squad
on the PDA map "resting"; a squad of mutants on the same level; the spawn of mutants is on in the game options):

1. A fighter of such a squad (a rank-and-file or the commander) — "Got any work?": a line with the point of the pack,
   the number of heads, the time "12 h 0 min" and the pay (sometimes with an artefact). A squad on its way, a trader, the
   leader, neutrals — no offer. Switch the spawn of mutants off in the game options — no offer from anyone.
2. "I'll do it" — a mark on the pack, the squad leaves its point and goes to it by itself (not as companions); in the log
   (`-dbg`) `hunt_together: given by ...: the squad ... goes to the mutants ...`. Save → load — the squad goes to the
   pack again.
3. Come to the fight (no farther than 60 m from a dying mutant) or kill a mutant yourself — a news "…we see you!". The
   pack is wiped out — the task is done at once, money (and the artefact if it was named); the squad goes to the nearest
   free or own point (log: `the squad ... is released: the nearest point ...`).
4. Failed: stay far away — the pack was wiped out without the player ("managed without you"); the squad died; the time.
   The same squad — not again earlier than in a day. "The Hunt" with the spawn of mutants off — only squads of people
   are targets.

"Wounded at the point" (12.69; a rank-and-file stalker of the own or a friendly faction, a medkit in the pocket):

1. A rank-and-file — "Got any work?": "a comrade is missing", the point, the level, the time ("12 h 0 min" or
   "1 d 0 h 0 min") and the pay with an item. A trader, the leader, a medic, a wounded, a neutral, an enemy, a companion —
   no offer.
2. "I'll do it" — the task "Wounded at the point: <name>", a mark on the wounded; in the log (`-dbg`) `wounded: given: the
   wounded ...`.
3. Get there: the wounded lies and moans, does not get up, does not die (shooting him does not work). Wait near him for
   more than 90 s — he does not get up by himself. "Here's a medkit." in his dialog — he gets up, a news "Thanks,
   brother!", the task is "ready to turn in"; the wounded goes to the nearest base of his faction (log: `the rescued squad
   ... is at the base ...: back to the simulation`).
4. Turn in to the giver — money and the item. Another NPC on "I've done the job" — nothing.
5. Mutants (in the give line of the log `mutants simulation_...` instead of `mutants no`; take the task until it comes
   up): on the way — a news "Mutants near the wounded", a red mark, they do not kill the wounded; turn-in — +6000. Go far
   away — the mutants vanish, come back — they are there again. Switch the spawn of mutants off in the game options — no
   mutants ever.
6. Failed: the wounded cannot be killed (invulnerable) — check it by the time ("You did not make it to the wounded") and by
   the death of the giver (failed: "Task failed" and a news "… is dead or missing - the job about the wounded has
   failed …"). The task is not "ready" before the medkit of the player, even when the wounded has a medkit of his own;
   the mark is on the wounded, on the giver only when "ready". The same NPC — not again
   earlier than in a day.

"Repair the weapon" (12.77; a stalker of the own or a friendly faction with a weapon in his hands, money for the repair on
the player; a mechanic at the base; a couple of repair kits):

1. The stalker — "Any jobs?": "my gun is falling apart", the name of the weapon, the time "2 d. 0 h. 0 min" and the pay
   (sometimes with a small item). A mechanic, a technician, the leader, a wounded, a neutral, a companion, a stalker with
   a knife — no offer.
2. "I'll do it" — the weapon of the NPC is with the player (the very one: the log `weapon_repair: given: <id> (<section>)
   of <NPC id>, condition 0.xx, unloaded N`), condition 25–50%, an empty magazine; the NPC has N rounds of this weapon as
   boxes in his inventory (not on the ground). No spare gun — the NPC has a PM in his hands (the log `the giver ...
   got wpn_pm_bas and 2 box(es)`). The task "Repair the weapon: <weapon>", the line "condition N% of 100%".
3. The mechanic: first an upgrade of this weapon — nothing is counted; then the repair — a news "A mechanic repaired …
   for N RU", the log `repaired by a mechanic: ... for N, spent N`, the task is "ready". Turn in to the giver — the reply
   "a master did it", money = the pay + 50% + the price of the repair; the weapon is in the hands of the NPC (he loads it himself), his PM
   is gone.
4. Repair kits (another task): bring it to 100% yourself — the log `repaired by the player: ... kits N`, the reply "All
   done? Fine, thanks…", 85% of the pay plus the kits paid back. Mixed: the mechanic, then shoot (the task is active
   again), finish with a kit — a plain reply, but the repair at the mechanic and the kits are paid back.
5. Drop the weapon — the line "lying on the ground", the mark on the weapon; pick it up — the mark is gone. Put it into a
   box / stash, sell it to a trader — the mark is on them ("in a stash", "with <name>"); buy it back — the task goes on.
   "I want to abandon" — only with the weapon on the player (it goes to the NPC, the PM vanishes).
6. Failed: sell it to a trader and wait for the restock (or release the weapon from the console) — "Weapon lost", the
   stalker is neutral now (the log `... is not a friend of the player any more`) and never offers the quest again; kill the
   giver — failed, the weapon stays with the player, the PM is on the body; 2 game days — failed by the time, the relation
   is the same. The same NPC — not again earlier than in 2 game days, anyone — 3 hours after the end of the last one.

## Reference

- [Quest guide](https://globalwarmod.github.io/gw-site/en/wiki/addons/howto/quests/)
- [Lua API for quests](https://globalwarmod.github.io/gw-site/en/wiki/addons/lua_api/#quests)
- [Entry point](https://globalwarmod.github.io/gw-site/en/wiki/addons/lua/)
- [Options](https://globalwarmod.github.io/gw-site/en/wiki/addons/howto/ui/)
- [DLTX patches](https://globalwarmod.github.io/gw-site/en/wiki/addons/patches/)
