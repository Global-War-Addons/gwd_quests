Sample quests in an addon: how to add your own tasks to GlobalWar without copying or editing the game files. Every
quest is one Lua table for the quest API of addons (`addons.register_task`) in its own script, with its own strings;
the code is commented in detail for addon authors.

- **"Go to a trader for new quests".** The intro: at the start of a new game (the normal mode) — go to any trader of your faction for jobs.
  Done by asking a trader "Any jobs?", no reward; removed without a fail after 14 days.
- **"The Hunt".** Any trader of your faction: kill N members of the nearest hostile squad within one game day. Turn it
  in to any trader of the faction: 10000 and 3 medkits. One time only.
- **"Clearing enemy bases".** From a trader of your faction, once per game: clear the enemy bases on the current or
  the nearest level within 3 game days plus 2 days for each leader at those bases. The reward — a random weapon and
  ammo for it.
- **"Take the Neighbouring Area".** A leader's quest: take all the enemy bases on a neighbouring level within 7 game
  days, with a companion squad to help. The reward — 100000, a weapon and ammo.
- **"Seize the Resource Points".** From a trader or the leader: bring 1–2 resource points under control within 2 game
  days. The reward — 30000 and ammo for the weapon in hands. Repeats after a day.
- **"Base Defence".** At your base: 5 attack squads leave the nearest enemy base — kill them and hold the base within a
  day. The reward — 40000 and two artefacts named in advance.
- **"A New Trader".** A leader's quest: capture (if needed) a base without a trader, collect the money and hire a trader
  there within 3 game days. The reward — 10000 back and repair kits. Repeats while there are such bases.
- **"The Leader's Head".** A leader's quest: kill the leader of a hostile faction within 5 game days. Killed by you or
  your companions — 75000 and two artefacts, by someone else — half the money.
- **"Supply Order".** A medic, a technician or a guide of your faction orders consumables for himself (medicine, food,
  ammo or repair kits — what and how many) — bring them to him within 2 game days, intact goods only and not bought from
  him. The payment — money for the goods and two artefacts named in advance. The client died — a fail. Repeats after a
  day.
- **"Supplies".** From a trader: bring supply crates to the commanders of 2–3 garrisons of the faction within 2 game
  days. The reward — 25000 (a share if not everyone got a crate) and an artefact if no recipient died.
- **"Medicine After the Attack".** After a recent attack on a base of your faction the medic or the trader of that base asks to
  bring medkits and/or bandages within a game day. The reward — money and reputation. One attack — one task.
- **"An Artefact for the Scientists".** From a trader of your faction or a trader of the Ecologists: bring an ordinary
  artefact of one of 1–3 types in condition 60% or better within 3 game days. The reward — money above the market price.
- **"Parcel".** From a trader: carry a sealed parcel to the trader of your faction at another base (usually on a
  neighbouring level) and hand it only to him. 1–2 game days and 8000–16000 by the distance; sometimes an enemy ambush
  waits on the route — +8000 for it. Repeats in 12 hours.
- **"Weapon parts".** A rank-and-file stalker (not a trader, a leader or a medic) asks to bring a scope, a silencer or
  2–3 ammo boxes for his weapon — only what fits this gun — and hand it to him within 2 game days. Pay — money a bit
  above the trader's price of the item, sometimes a small item. The giver died — a fail. Up to three such errands at a
  time.
- **"Assault support".** The commander of a squad of your faction or an allied one that is going to take a point from
  the enemy asks you to help. Pay right after the capture: 25000 for a base, 15000 for another point, 10000 more for
  three defenders killed personally. The time limit depends on the distance to the point. The squad died or someone
  else took the point — failed; the squad got other orders — the task is removed.
- **"Hunting together".** A fighter of a squad of your faction or a friendly one resting at a point invites you to
  clear out a pack of mutants on this level. The squad goes by itself, kills by anyone count, but you must take part —
  kill at least one mutant or be near in the fight. Pay at once: 6000–12000 by the size of the pack, sometimes an
  artefact. The time limit is 12 game hours. After the hunt the squad takes the nearest point. When the spawn of mutants
  is off in the game options, the task is not offered and "The Hunt" targets people only.
- **"Wounded at the point".** A rank-and-file of your faction or a friendly one says his comrade is missing. A wounded
  man lies at a nearby point — give him a medkit in his dialog: he gets up and goes to his people. Turn in to the giver:
  6000–9000 by the distance and a small item. The time limit is 12 game hours or a day. Sometimes mutants are near the
  wounded (only when the spawn of mutants is on in the game options) — +6000 for them. The wounded died, the giver died
  or the time ran out — failed. One such errand at a time.
- **"Repair the weapon".** A stalker of your faction or a friendly one (not a mechanic, not the leader) gives you his
  weapon in a bad condition — repair it and bring this very gun back to him at 100% within 2 game days. A mechanic can
  do it (the repair is paid back plus a bonus for a master's job) or you can use repair kits (a smaller pay). Pay — 15% of
  the price of the weapon, sometimes a small item. Dropped, sold, stashed — the mark shows where the weapon is; if it is
  gone for good — failed, and the stalker is no longer your friend. He gets a PM meanwhile if he has no spare gun.

Options (tab "Quests"): turn every quest on or off, how many targets to kill in "The Hunt".

Known limitations: the progress of "The Hunt" from saves of the old sample addon `lua_mechanic` is not carried over.
