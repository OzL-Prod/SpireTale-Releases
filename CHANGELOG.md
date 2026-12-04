# Changelog

## 1.1.5 (2026-12-04)

Smoother servers. Nothing changes in the game.

- Less work on every hit: a player's characteristics are no longer computed from scratch each time, only when the weapon in hand, a job level or the config changes.
- A slow world no longer piles up the checks of the artifacts and of the floors.
- Job XP is read when you arrive and saved in one go. Leaving and coming back right away no longer loses XP.
- The game never waits for the database.
- Server admins: `/spiretale perf start`, `stop` and `show` tell the time spent on the costliest parts of the mod.

## 1.1.4 (2026-12-04)

Two fixes.

- No more invincible players: after a dash (the Acrobatics dash, or the daggers' dash of the game), a player could stay invincible for good, every hit cancelled. A dash now protects only while it lasts.
- Artisan: a batch crafted at a bench counted its XP far too many times (33 bricks gave 33 times the XP of 33 bricks). Each item crafted now counts once, and gives 2 XP instead of 3.
- `SpireTale.json` is updated on its own: an Artisan XP you set to another value than 3 is kept.
- Server admins: `/spiretale player inspect` shows what the game reads on you (what cancels the hits you take, game mode, effects).

## 1.1.3 (2026-12-04)

More ways to level the Acrobatics and Miner jobs.

- Acrobatics: 1 XP for each jump from the ground, and 1 XP every 10 blocks you sprint. Nothing in creative mode, while flying or riding.
- Miner: dirt and grass blocks give 1 XP each.
- A new Acrobatics icon: a running shoe.
- `SpireTale.json` is updated on its own: the job XP lines you changed are kept.

## 1.1.2 (2026-12-04)

A cheaper Artifact Bench.

- The Artifact Bench is crafted with 5 copper ingots instead of 10, and a crystal of any colour instead of a cyan one.
- The Weapon Bench's Misc tab, where the copper greatsword, spear, staff and fire grimoire are, shows the word MISC.

## 1.1.1 (2026-12-03)

Softer first floors.

- First floors: monsters and guardians have half their health and damage on floor 1, growing to all of it on floor 10.
- On a floor, after 8 seconds without a hit taken or dealt, you slowly get health back (1% per second) until the floor
  crumbles.
- Floor chests: health potions are twice as likely (70% instead of 35%).
- `SpireTale.json` is updated on its own: the chances you changed are kept.

## 1.1.0 (2026-12-03)

First public release.

- The endless tower: random floors of floating islands, eight metal tranches, mini-bosses every five floors, bosses
  every ten, and Orvan on floor 250.
- Weapon artifacts that level up, evolve from copper to Prisma and follow you through death, with a stat tree and
  Awakenings.
- Nine classes, one per weapon: two spells, two passives and a special attack each.
- Jobs: miner, lumberjack, farmer, artisan, builder and acrobat; husbandry and fishing with optional mods.
- Tessel, the Broken Climber, gives your first artifact core near the world spawn.
- English and French.
