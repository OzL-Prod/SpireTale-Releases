# Changelog

## 2.0.3 (2026-12-15)

> **The Prisma floors, worth the fight.** Your characters, artifacts and levels are kept.

### 💎 Prisma floors

- **2.5 times the XP** from the common monsters and the sergeants: they had become much tougher, and did not pay for it. This comes with **SpireTale Artifacts 1.0.2**.
- **The aberrant zombie is gone.** Left to face: the **five golems**, the **Rex**, the **void spectre** and the **shadow knight**.

### 🛠️ For server admins

- Replace **two jars**: `SpireTale-2.0.3.jar` and `SpireTaleArtifacts-1.0.2.jar`. The other mods do not change.
- `SpireTale.json` is updated by itself, and the monster lists you changed are kept.
- New setting `PrismaFactor` (**2.5**) in `SpireTaleArtifacts.json`, section `Token`.
- Runs on Hytale **0.8** (`>=0.8.0 <0.9.0`).

## 2.0.2 (2026-12-14)

> **The monsters of the tower, reworked.** Your characters, artifacts and levels are kept.

### ⚔️ Sergeants

- **Lone elites**: about **1 room in 5** has one, and now and then one joins the fight later.
- **Much tougher**, with the powers of their kind: fighters **charge or slam**, shooters **take aim along a red line**, casters **blow up the ground under your feet**.
- Every power **shows on the ground before it strikes**. Dodge it, or lose about **a quarter of your health**, before armor.

### 💎 Prisma floors

- New monsters worth the climb: **earth, flame, frost, thunder and firesteel golems**, a **Rex**, an **aberrant zombie**, a **void spectre** and a **shadow knight**.

### 🤖 Ancient Constructs

- If the **Ancient Constructs** mod (by DanBagh) is installed, its constructs join the tower from **floor 21**, and its **Titan** guards about **1 floor in 5**. Without it, nothing changes.

### 🔧 Fixes

- **Chests** no longer stand behind the braziers.
- **Monsters** no longer appear stuck in the corners.
- **Guardians** can no longer hit you through their closed door.

### 🛠️ For server admins

- Replace **two jars together**: `SpireTale-2.0.2.jar` and `SpireTaleEnemies-1.0.1.jar`. The other mods do not change.
- `SpireTale.json` is updated by itself, and the monster lists you changed are kept. See `Sergeants` (chances, powers) and the new `ModMonsters` list (monsters of other mods).
- Runs on Hytale **0.8** (`>=0.8.0 <0.9.0`).

## 2.0.1 (2026-12-13)

> **A small fix for the guardian floors.** Your characters, artifacts and levels are kept.

### 🔧 Fix

- **Guardian floors** (every **5** floors): when a mini-boss or a boss left its room and died outside before anyone stepped in, the **door to the portal** stayed shut. Both doors now open **as soon as you enter the room**. Thanks to the player who reported it!

### 🛠️ For server admins

- **Only SpireTale changes**: replace `SpireTale-2.0.0.jar` with `SpireTale-2.0.1.jar`. The five other mods stay at **1.0.0**.
- Coming from **1.5.6 or older**? Read the **2.0.0** notes first: you need **all six mods**.
- Runs on Hytale **0.8** (`>=0.8.0 <0.9.0`).

## 2.0.0 (2026-12-13)

> **Preparing the future by rebuilding the project architecture. One tower, several mods**: SpireTale is now split into parts that work together, and Tinker's Trove joins the climb. Your characters, artifacts and levels are kept.

### 🧩 SpireTale is now several mods

- **SpireTale**: the tower, its floors and your character.
- **SpireTale Artifacts**: the ten weapons, their spells and their looks.
- **SpireTale Jobs**: miner, lumberjack, farmer, artisan, builder and acrobat.
- **SpireTale Enemies**: the fallen climbers, guardians of the tower.
- **SpireTale CrossLib**: the small library that links them.
- **Tinker's Trove**: our additions to Hytale, which also works without SpireTale.

You need **all six files**: they are together in `SpireTale-2.0.0-all.zip`. Unzip it into your mods folder.

### 🧰 New with Tinker's Trove

- The **Weapon Stele** now shows **any item**, not only artifacts.
- **Mithril, onyxium and Prisma armors** are stronger, and you can craft them all.
- At the **furnace**, **2 ingots** melt into **1** of the next metal, from adamantite to Prisma.

### 🗼 The tower

- **Legendary chest**: never empty any more. It holds a piece of armor of the floor's metal, or something rarer: an **Exit Crystal**, an **artifact core** or an **Artifact Tear**.
- **Artifacts are no longer found in the tower**: you craft them and level them up. The ones you have stay yours.

### 🔧 Fixes

- Crafting **several items at once** gives the XP of every item, not just one.
- The **Assassin's ring of blades** no longer breaks for a few seconds when you arrive on a floor.

### 🛠️ For server admins

- **Back up your world first**, then update **all six mods together**: the server does not start with a part missing or too old.
- Your settings move by themselves from `SpireTale.json` to `SpireTaleArtifacts.json`, `SpireTaleJobs.json` and `SpireTaleEnemies.json`, with your values.
- To find artifacts in the tower again: `ArtifactMiniBoss` and `ArtifactBoss`, in the `Loot` section of `SpireTale.json`.
- Runs on Hytale **0.8** (`>=0.8.0 <0.9.0`).

## 1.5.6 (2026-12-12)

> **The Assassin's blades**: crits fill a halo of blades on your back, and Blade Dance throws them as homing missiles.

### 🗡️ Blade Halo (new passive, replaces Backstab)

- **Every critical blow** of your daggers or of **Shadow Strike** adds a blade spinning in a ring on your back, with **your daggers' look and metal**.
- **3 blades** at copper, **one more per metal**, **10** at Prisma.
- Bleed ticks and other spells don't count, nor anything while **Blade Dance** cools down.
- The blades are lost when you **die**, **leave**, or **put the daggers away**.
- **Special bar**: only the blades charge it now (a third per crit at copper). In first person, a **row of daggers** over the stamina bar shows them, each one outlined in the special's blue once the ring is full.

### 🌀 Blade Dance (reworked)

- A **ninja seal**, then the ring's blades leave **one by one as homing missiles**.
- They fan out and **curve onto the foes** within **8 blocks** (**+1 per metal**), spread over them, **60%** of a hit each.
- They spin as they fly, with a **trail in your metal's colour** (a **rainbow** at Prisma).
- A blade whose target dies **flies on to the nearest foe**; with no foe around, the blades scatter and fade.

### 🌑 Veil

- A kill in the Veil now **starts it again for its full length on every monster**, not only the tower's.
- Your body's **dark tint stays** through it until the Veil ends.

### 🛠️ For server admins

- No config change.
- New operator command: `/spiretale daggers blades <player> <count>` sets the blades on a player's back.
- Runs on Hytale **0.8** (`>=0.8.0 <0.9.0`).

## 1.5.5 (2026-12-12)

> **A new welcome**: three illustrated pages to get started on SpireTale.

### 🏰 Welcome page

- **Three illustrated pages**, **Next** from one to the other:
  - **Welcome to SpireTale**: the jobs and their **bonuses**, the ever-changing **tower**, its **precious loot** and your **artifact**'s XP.
  - **Craft your artifact**: **Tessel, the Broken Climber** gives you your first **Copper Artifact Core**, then the **Artifact Bench** makes your artifact.
  - **Watch out, danger!**: die in the tower and you lose **your inventory**, but never **your artifact**.
- Key words in **gold**, in English and French.
- **"Don't show again"** is on the last page.
- **Everyone sees it again once**, even players who had hidden the old page.

### 🛠️ For server admins

- No config change.
- Runs on Hytale **0.8** (`>=0.8.0 <0.9.0`).

## 1.5.4 (2026-12-12)

> **The climb waits for you**: a crash on a floor no longer costs your climb, and every crop now gives the farmer its own XP.

### 🗼 Disconnected in the tower

- **Your run waits 5 minutes** after a disconnect (a game that crashed on a floor no longer ends the climb).
- **The floor's time is on hold** while one of its climbers is away; the others are told when it stops and when it runs again.
- **Back in time** on your floor: the climb goes on. **If your floor crumbled** meanwhile, you join your party on its highest floor, or leave the tower alive with everything you carry.
- **Never stuck again** on a floor where no portal works.

### 🌾 Farmer XP by crop

- A ripe harvest gives the XP of its crop's **Farmer Bench tier**: wheat and lettuce **2**, carrot and corn **3**, cauliflower and turnip **4**, aubergine and pumpkin **5**, tomato and chilli **6**, cotton and rice **7**, potato **8**, onion **10**. Other plants keep **3**.

### 🎨 Creative inventory

- The **SpireTale** tab shows the mod's icon.

### 🔧 Fixes

- **Stats after a reconnect**: the character's stats are put back on a player who comes back.

### 🛠️ For server admins

- Config version **42**: each crop gets its own XP line in `Jobs` (`Plant_Crop_<Crop>_*`), before the line of every crop; added on its own to an existing config.
- **For mod makers**: the artifact menu has three free slots (`Extra1` to `Extra3`, `MenuButtons`) for a mod built on SpireTale.
- Runs on Hytale **0.8** (`>=0.8.0 <0.9.0`).

## 1.5.3 (2026-12-11)

> **The Weapon Stele**: show off your artifact on a glowing pedestal of stone and gold.

### 🏛️ Weapon Stele

- **A new block**, three quarters of a block high, crafted at the **Workbench** (Tinkering): **10** stone bricks and **2** gold bars.
- **Put an artifact on it**: it lies on top exactly like an item dropped on the ground, turning with its beam.
- **It lights up** while it holds a weapon (glowing runes, a warm light), and goes dark once empty.
- **Same rules as the Weapon Hook**: artifacts only; only the one who put it there takes it back (empty-handed) or breaks the stele, and gets the weapon back in their inventory. Nobody picks it up, by walking over it or with **F**.

### 🛠️ For server admins

- No config change (still version **41**). Runs on Hytale **0.8** (`>=0.8.0 <0.9.0`).

## 1.5.2 (2026-12-11)

> **The Game Master's flip-flop**: the Game Master has arrived, and he brought his flip-flop.

### 🩴 The Super Flip-Flop

- **A hidden class**, only in the creative inventory: 8 metals, each at its metal's max level. Swung as a club, a slap on every hit.
- **Ultra Slap**: hold the wind-up, let go, and the foe flies about 100 blocks; every foe within 15 blocks is stunned and shakes.
- **Ultra Boost**: a giant ×4 for 30 s under a dark sky (health ×1,000,000, damage ×100), with its icon and time left by the hotbar.
- **Throw** (guard + left click): it ricochets on up to 8 foes like a shield, then comes back to the hand.
- **I Am the Game Master** (crouch + right click): teleport up to 50 blocks; the foe aimed at is stunned.
- **Game Master's Fury**: every kill explodes.
- **Slipper Comet**: a giant burning flip-flop falls from a sky on fire; every foe within 80 blocks dies.

### 🏃 Options

- **Dash on a double tap**: in the cogwheel of the artifact menu, the acrobat's dash can ask for two quick taps of Shift instead of one. Off by default.

### 🔧 Fixes

- **Sickle**: it no longer uproots unripe crops.
- **Artifact Bench**: every artifact's preview is framed whole and centred.
- **Icons**: the Artifact Bench's icon faces the same way as the game's benches.

### 🛠️ For server admins

- The Artisan's refund never gives an artifact back (a safeguard).
- No config change (still version **41**). Runs on Hytale **0.8** (`>=0.8.0 <0.9.0`).

## 1.5.1 (2026-12-10)

> **The samurai's strikes**: the katana's parry hits back for real, its Iaijutsu burns with blue fire, and its guard rings like steel.

### 🗡️ Perfect Parry

- A parried hit is now **sent back at its full strength** (it came back as nothing when the guard had already blocked it).
- The samurai **leaves the guard and cuts** a quarter of a second after the parry: the attacker takes the hit and flinches.

### 🔥 Iaijutsu

- While you hold the stance, **blue flames** run along the whole blade and **grow with each hit you take**, with a small burn at each step.
- At **full charge** the cut goes off by itself a moment after the last hit: you see the swing, with a **blue fire trail**.

### 🧘 Concentration

- Now also **+25 % critical damage**, on top of its **+10 %** critical chance.
- The Perfect Parry's window grows with the metal: **+0.1 s** at copper, **+0.05 s** more for each metal above (**0.45 s** at Prisma).

### 🛡️ Katana guard

- Blocking with the katana now **sounds like steel**, not wood.

### 🛠️ For server admins

- No config change (still version **41**). Runs on Hytale **0.8** (`>=0.8.0 <0.9.0`).

## 1.5.0 (2026-12-10)

> **Hytale 0.8**: SpireTale now runs on the new version of the game.

### ⚙️ Hytale 0.8

- SpireTale **1.5.0 runs on Hytale 0.8** (and only on 0.8). Use 1.4.5 for a server still on 0.7.
- A basic port: **no game change**. Your towers, weapons, jobs and saves carry on as before.
- Other players' spells stay hidden for those who chose to hide them.

### 🛠️ For server admins

- Manifest range `>=0.8.0 <0.9.0`.
- No config change (still version **41**).

## 1.4.5 (2026-12-10)

> **The rainbow portal**: the way to the hub now swirls with every metal's colors, so you can't miss it.

### 🌈 Rainbow portal

- A new portal theme, **Rainbow**: the colors of all **8 metals** turn in a spiral round the disc, and each metal's sparks are drawn into it.
- The **entrance steles** (the way to the hub) take it by default, to tell them apart from the floor and tranche portals.

### 🛠️ For server admins

- New theme id `Rainbow` for `Portals.EntranceTheme` (and the tiers' `PortalTheme`).
- Config version **41**: an `EntranceTheme` still at the old default `Sky` becomes `Rainbow`; any other choice is kept.
- A stele already placed keeps its color: **break it and place it again** to light it in the rainbow.

## 1.4.4 (2026-12-10)

> **Weapons hung right**: your weapons sit properly on the Weapon Hook again.

### 🪝 Weapon Hook

- Since 1.4.3 the Default weapons are bound like the vanilla ones, which turned them a **quarter turn** on the hooks: every class hangs the right way again.
- The **battleaxe**, **sword**, **daggers**, **staff** and **katana** were re-tuned in game, so each sits neatly against the wall.

## 1.4.3 (2026-12-10)

> **The looks held right**: the Default weapons now sit properly in your hands, the spear flies straight, the tranche portals let you start higher, and weapons level up faster.

### 🗡️ Weapons held right

- The **Default looks** of every weapon now follow the animations like the vanilla weapons: no more weapon drifting out of the hands in guard, attacks or slams.
- The **Default spear** is held the right way when you throw it, and **flies straight** to its target (it flew upright).
- The **battleaxe** sits higher in its guard, both hands on the haft; the **daggers** keep their grip in guard.

### 🌀 Tranche portals: start higher

- Inside a metal tranche, a **start every 10 floors** opens once you slay the boss just before it.
- When you have more than one, the portal **asks where you want to climb from**: the tranche's first floor or the **two highest** starts open.

### 📈 Faster weapon levels

- The level curve is **gentler** (exponent **1.2**, was 1.5).
- Each metal of the floor's tranche gives **+25 % XP** per kill: nothing extra on copper, **+175 %** on Prisma floors.

### 🛠️ For server admins

- New key `XpPerMetal` (default **0.25**) in the `Token` section.
- Config version **40**: a file still at the old curve (`XpExponent` 1.5) takes **1.2**; an edited value is kept.

## 1.4.2 (2026-12-09)

> **The climb**: every metal brings its own monsters, the floors glow with warm light, XP keeps flowing as you climb, and the Samurai joins the tower.

### 👹 New monsters for every metal

- **Thorium**: the sands — sand skeletons and zombies, scorpions, cobras.
- **Cobalt**: the frost — frost skeletons and zombies, yetis, frost spirits.
- **Adamantite**: fire — burnt and incandescent skeletons, burnt zombies, Emberwulf.
- **Mithril**: the undead — wraiths, ghouls, the Shadow Knight, werewolves, pirates.
- **Onyxium**: creatures of the Void.
- **Prisma**: golems and mythic beasts.
- Iron keeps its Outlanders and Scaraks.

### 🔥 Warm light in the floors

- A **lantern** hangs in every part of the ceiling and a **brazier** burns at the foot of each corner column, next to the glow of the metal's meteorites.

### 📈 Fair XP

- A weapon starts again at level 1 on each new metal: it now gets **full XP** from stronger monsters. Only monsters **20 levels or more under** your weapon still give little.

### ⚔️ The Samurai in the tower

- Katanas can now be **found in chests**, and the **fallen samurai** guards some floors: Iaijutsu, Concentration, and Unleashed Blades flashing from player to player.
- The Pantheon now counts **10 classes**.
- The katana hangs on the **Weapon Hook** like the new greatswords.

### ⚖️ Balance

- **Cleric's mace**: its normal swings deal **65 %** of before (it out-damaged the katana); its spells are unchanged.

### 🛠️ For server admins

- Config version **39**: floor tiers still at their old defaults take the new monsters automatically; edited tiers are kept.

## 1.4.1 (2026-12-09)

> **Memory fix**: the server no longer keeps old tower floors in memory after a cancelled hit.

### 🧠 Memory

- A hit that is traced but never lands (a **Perfect Parry**, the **Veil**) no longer keeps its floor in memory. Long sessions in the tower stay light.

### 🛠️ For server admins

- New operator command `/spiretale floor stress <player> <floors> [--seconds=n]` (from the console too): the player climbs that many floors by themselves, then leaves the tower. Handy to check your server's memory after a climb.

### 💡 Good to know

- If your server runs **Alec's Tamework**, tower floors can stay in memory: up to 5.16.0, Tamework keeps every removed world it has seen. A daily restart keeps the memory in check until it is fixed.

## 1.4.0 (2026-12-09)

> **The Samurai**: a tenth class joins the tower. Draw the katana, read the blow, and strike first.

### ⚔️ A new weapon: the katana

- **Craft a Copper Katana** in the weapon bench's **Misc** tab (**6** copper ingots, **2** trunks, **4** fibres), then turn it into an artifact at the **Artifact Bench**.
- Its own look: a **red disc guard**, the gem set in the pommel, a fine curved blade, in all **8 metals** from Copper to Prisma (the Prisma one with its white glow).
- Stat tree: **Strength**, **Dexterity**, **crit chance** and **crit damage**, then **Health** and **special charge**.

### 🗡️ The Samurai's kit

- **Iaijutsu** (attack spell): hold it to take the stance, eyes closed, blade level. Hits taken meanwhile are **25 %** lighter (**50 %** at Prisma) and each one adds **+10 %** to the draw. Release for a flash slash on the foe you aim at. After **3** hits taken (**+1** per metal), it draws by itself.
- **Concentration** (boost spell): **+10** crit chance and a wider Perfect Parry, with blue flames on the arms and burning blue eyes.
- **Sharpened Blade** (passive): every hit in a row on the same target adds **+10 %** to the next (**+5 %** per metal), up to **3** times (**+1** per metal).
- **Perfect Parry** (passive): raise your guard just as a hit lands. You take **no damage**, and the hit goes back to the attacker.
- **Unleashed Blades** (special attack): hold **1 s** in guard, then flash from foe to foe for **3** strikes (**+1** per metal) within **5** blocks (**+1** per metal). Nothing can touch you meanwhile, and the last strike hits **×2.5**.

### 📝 Good to know

- The katana is **not found in the tower yet**: no fallen samurai for now. The Pantheon still counts the nine other classes.

## 1.3.2 (2026-12-08)

> **The Weapon Hook**: hang your artifact on a wall and admire it, in solo as on any server.

### 🪝 The Weapon Hook

- **A new block** to craft at the workbench (Tinkering: **6** trunks, **2** iron ingots): hung on a wall, it shows **one artifact**.
- **Hang it**: use the hook with an artifact in hand. **Take it back**: use it empty-handed.
- **Your weapon stays yours**: only its owner can take it or break the hook, and a hook broken some other way gives the weapon back. Nothing is ever lost.

### 🎨 Every look hangs right

- The **default looks** and the **prototypes** each have their own pose on the hook, tuned in game: blades, axes, maces, spears and staves hang across the wall, bows and spellbooks in their own way.

### ⚙️ For mod authors

- Mods can plug their own racks and looks into the hook's engine: `RackKind`, `RackExtension`, `RackLayout.withDesignPoses`.
- `ArtifactEvents` now takes **several listeners**.

## 1.3.1 (2026-12-08)

> **The Looks Bench**: every class gets a new default look, the first artifacts come back as free prototypes, and artifact cores drop a little more often.

### 🎨 The Looks Bench

- **A new bench** to craft at the workbench (**10** copper ingots, **4** trunks, **1** purple crystal): it shows the looks of the artifact in your hand and lets you switch between them.
- **A new default look** for every class, the one the Artifact Bench makes.
- **The prototype**: the very first look of the artifacts, kept as a second look. Both are **free for everyone**.
- **Prisma shine**: a faint white aura around the Prisma default looks, in hand.

### 📦 Cleaner item list

- The artifacts are now **in order** in the creative list: default look by metal, then the other looks, then the prototype; ready and thrown items at the end.
- **Nothing to do on your side**: an artifact made before takes its new item by itself in your inventory (the classic look becomes the default one), and racks and records still read the old ones.

### 💎 Artifact cores

- You can carry **one core of each metal** (was one in all).
- Cores drop **a little more often**: monsters **0.1 %**, chests **4 %**, mini-bosses **7 %**, bosses **20 %**.

### 🌾 Jobs and Awakenings

- **Farmer**: no more XP for watering a soil that is already wet.
- **Spirebound** now shows in the metal you reached, with the bonus it gives (**+x %** characteristics, **+x %** XP).
- **Weapon Mastery** and **Feats of Strength** keep their full height in the Awakenings window, even with one line or none.

### ⚙️ Server admins

- **Config version 38**: a core chance still at its old default takes the new value; a chance you changed is kept.
- Server mods can add their own looks and lock them behind their own price (`LookLocks`).

## 1.3.0 (2026-12-07)

> **The Awakenings reborn**: every class gets its own Weapon Mastery to earn, and the Feats of Strength are now always on.

### ✨ The Awakenings window

- **Three clear sections**: **Weapon Awakenings** (your tree's Path and Alliance, carried by the artifact), **Weapon Mastery** and **Feats of Strength** (yours, whatever you hold).
- No more toggles, counters or limit on active Awakenings: everything you earn works.

### ⚔️ Weapon Mastery: one trial per class

Each one stays hidden until you earn it, then works whenever you hold an artifact of that class.

- **Phantom** (Daggers): **20 kills** in a single Veil. The Veil lasts **50 %** longer.
- **Earthbreaker** (Battleaxe): **10 kills** with one Earth Shatter, **10 times**. The special charges **25 %** faster.
- **Unbowed** (Greatsword): survive Last Stand **100 times**. It lasts **2 s** longer.
- **Martyr** (Mace): heal an ally under **5 %** health **100 times**. Heals **+10 %**.
- **Hawkeye** (Shortbow): **1,000 kills** from more than **20 blocks**. Piercing Shot fires at once, without drawing the bow.
- **Stormreturn** (Spear): **2 kills** with one throw, **50 times**. The spear's way back drags the monsters it goes through.
- **Necrolord** (Spellbook): **1,000 kills** by your servants. **One more** servant.
- **Stormcaller** (Staff): Chain Lightning striking **5 monsters**, **100 times**. **3 more** jumps and a **25 %** shorter cooldown.
- **Bulwark** (Sword and shield): take **100,000 damage** from provoked monsters. Divine Shield **+30 %**.

### 🏆 Feats of Strength, always active

- **Tightrope**, **Giantslayer**, **Phoenix** and **Untouchable** as before.
- **Spirebound** (reach floor **11**): more characteristics and XP depending on the metal of the highest tranche you reached, up to **+5 %** and **+10 %** at Prisma.
- **Orvan's Bane** (slay Orvan) and **Prisma Pantheon** (every class at Prisma level **250**): prestige feats, no combat effect.
- The one-per-server uniques are gone (Chosen of the Spire, Onyx Breaker's damage, Prisma Heart).

### 🖼️ Menus

- The Config window has **Back** (to the artifact menu) and **Close** at the bottom.
- The artifact menu's bottom buttons are a little narrower, to make room for one more.

### ⚙️ Server admins

- `/spiretale ability sleep|progress|wakeall|reset <player>`: take back a Weapon Mastery or Feat, see a player's trials, wake everything or reset it all (to test).
- A companion server mod can decide which aura a player shows (`PlayerAuras`) and add a **Cosmetic** button to the artifact menu (`MenuButtons`).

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
