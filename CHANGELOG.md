# Changelog

## 1.2.3 (2026-12-05)

> **Artifacts go to war**: where your server allows PvP, every spell, special and passive now counts against other players too.

### ⚔️ PvP

- **Spells and specials hit players**: in a world where PvP is on (the same rule as normal weapon hits), your spells and your special now strike other players, never yourself, your allies or a player in creative mode.
- **Effects too**: bleeds, burns, slows, curses and stuns land on players. The Staff's freeze only shows its frost on a player, and taunts have no hold on players.
- **Passives too**: Hemorrhage, Marked Prey, Onyx Breaker, Provocation and damage reflection work against players as well.
- **No help for your foes**: heals and support zones (Prayer, Radiant Wave, Unbreakable Faith, Sanctuary, Devotion Aura) never help an enemy player.
- **Shadow Servant**: it now attacks enemy players too.
- **The Veil**: an Assassin in the Veil is unseen and **untouchable** by enemy players until they strike, like a guardian in its Veil.

### 🔊 Sound

- The Battleaxe's Earth Shatter explosion is **8 dB quieter**.

### ⚙️ Server admins

- PvP follows each world's `IsPvpEnabled` setting: turn it off in a world and nothing changes there.
- Who counts as an ally is decided by a companion server mod through `PowerTargets.Allies`. Without one, every other player in a PvP world is a foe.

## 1.2.2 (2026-12-05)

> **Every special plays fair**: the Battleaxe's special spends its charge again, and every weapon's special now waits its turn.

### ⚔️ Specials

- **Battleaxe**: Earth Shatter **empties the special's bar** again when you use it.
- **Every special has a cooldown**: the Shortbow (Arrow Rain), the Staff (Chain Lightning), the Sword and shield (Shield Throw) and the Daggers (Blade Dance) now wait **10 s** before the next one, like the other weapons. The seconds left show on the special's slot.

### ⚙️ Server admins

- `/spiretale weapon remove <player> [number]`: lists the artifacts an online player carries. With a number, it takes that one out of their inventory. The looks they unlocked stay.
- `/spiretale weapon charge`: fills your special's charge at once, to try the specials.

## 1.2.1 (2026-12-05)

> **The adventure flows on**: each tranche's boss hands you the metal of the next floors, and Farmer becomes a real job.

### 🏔️ The climb

- **The next tranche's core**: the first time you slay the boss that ends a tranche (floors 10, 20, 40, 60…), a core of the next tier falls at your feet. It is the metal of the floors ahead, so you can forge your artifact up to them. It drops on the ground because you carry one core at a time: keep the one you want. Your party members get theirs too.

### 🌾 Farmer

- **Tilling** with a hoe: **1 XP**.
- **Watering** with a watering can: **1 XP**.
- **Planting a seed**: **1 XP** for the Farmer, no longer for the Builder.
- **Farmer's bench**: each item crafted there gives **3 Farmer XP** instead of Artisan XP.
- **Harvest**: every ripe crop gives its XP, picked with **F** or with a **sickle**, including the ones you planted yourself.

### 🎨 Job icons

- A real felling axe for the Lumberjack.
- The Acrobatics speed lines now stay inside the badge.
- A small hammer above the Artisan's anvil.

### ⚙️ Server admins

- New `Jobs` settings in `SpireTale.json`: `TillXp`, `WaterXp`, `SeedXp`, `Seeds`, `FarmBenchXp`, `FarmBench`. Your file is updated on its own, and the values you changed are kept.
- The game sends nothing when a hoe tills, a watering can waters or a sickle harvests. SpireTale therefore overrides these vanilla interactions (`Hoe_Till`, `Watering_Can_Use`, `Watering_Can_Use_3x3`, `Sickle_Swing_Left_Selector`, `Sickle_Swing_Right_Selector`): same content, plus the Farmer XP step.

## 1.2.0 (2026-12-05)

A new ability bar, and an easier climb.

- New ability bar: with an artifact in hand, SpireTale's own bar replaces the game's. Your special is a round slot that fills as it charges and lights up once ready, with your class's picture. Your two rune spells show their cooldown and the seconds left. The staff's freeze and the spellbook's Void Wave get their own slot on the right, darkened when you lack the mana.
- Your weapon glows once its special is charged. Taking another slot in hand loses the charge, as with the game's weapons.
- Your keys on the bar: Hytale does not let a server read your key binds yet, so set them in your settings (the cogwheel of the artifact menu). Click a field, press your key, and it shows above its slot. X clears it.
- The staff's freeze and the spellbook's Void Wave now have a 5 s cooldown.
- Easier climb: monsters reach their full strength on floor 20 instead of 10, and reinforcements come every 30 s down to 15 s, instead of every 20 s down to 10 s.
- Doors: every bridge end now has a closed door. Open and close it yourself to shut yourself in a room instead of facing the whole floor. The way to the portal stays open, and the boss room keeps its own doors.
- More Exit Crystals: 8 % per floor chest instead of 4 %, 0.4 % per monster instead of 0.2 %, one mini-boss in two, and every boss.
- Acrobatics: a jump gives XP only once you moved 3 blocks and 2 seconds passed since the last one that did. No more levelling up by jumping in place.
- `SpireTale.json` is updated on its own: the values you changed are kept.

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
