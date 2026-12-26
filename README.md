
# 🌌 Pax Sporeana: Living Galaxy 4X — Spore Space Stage Grand Strategy Overhaul

![Pax Sporeana: Living Galaxy 4X — Preview](image.png)

**Platform:** Spore: Galactic Adventures  
**Requires:** Spore ModAPI Launcher Kit + UPE  
**Repository:** [GreenPerfectAlt/Pax-Sporeana-Living-Galaxy-4X](https://github.com/GreenPerfectAlt/Pax-Sporeana-Living-Galaxy-4X)

**Pax Sporeana: Living Galaxy 4X** is an all-in-one Space Stage grand strategy overhaul that unifies **AI Diplomacy & Frontline Warfare**, **Autonomous AI Colonization & Terraforming**, **Automated Player & AI Planetary Garrisons**, **Real Empire Treasuries & 3D Trade Convoys**, **Deep Philosophy Asymmetry**, and **Background Galactic Revolutions** into a single cohesive 4X simulation.

Designed with a **100% zero-hardcode architecture**, every economic weight, fleet soft-cap, rebellion timer, and ideological mechanic scales dynamically via external XML `.prop` presets and native engine spice values.

---

## ✨ Core 4X Overhaul Systems

### 1. Galactic Trade Network, Multi-Species Spaceports & 3D Plundering
* **Vanilla Blue-Line & AI Cluster Sync:** Hooks directly into Spore's native `mTradeRouteManager` alongside an autonomous AI-to-AI regional trade network driven by spice rarity arbitrage and diplomatic Affinity.
* **Multi-Species Spaceports & Two-Way Convoys:** Major hubs (**Homeworlds** and **T3** worlds) host guest cargo freighters from **all** active trade partners simultaneously. Your own Sporepedia ships visibly patrol allied trade partners' colonies, while allied convoys help defend your skies against pirates and mutineers.
* **Dynamic Tanker Scaling:** Convoy fleet sizes and hull armor scale dynamically with planet T-Score, cached **Unlimited-Colony** city counts, **Spice Storage** depots (`1.35x`), and logarithmic spice value (`log2(spiceRatio)`), highlighted by glowing orbital auras (`spc_rare_glow`).
* **Blockades, Trade Wars & 3D Convoy Plundering:**
  * Active sieges **blockade** star systems—freezing trade revenue and raising city strike unrest (`+25%`).
  * Declaring war shatters active trade contracts and inflicts immediate **Financial Shock** on both empires' treasuries.
  * Destroying enemy domestic or partner cargo freighters in 3D combat **plunders Sporebucks** directly from the enemy treasury into your wallet with native cash-register audio and rare-artifact visual bursts.

### 2. Real Empire Treasuries, Fleet Upkeep & Persistent AI Infrastructure
* **No Infinite AI Money:** Both you and AI empires earn revenue from spice production and trade routes (`mEmpireMoney`), pay periodic **Fleet Upkeep**, and fund invasion wings from real reserves.
* **Smooth S-Curve Economy & Dynamic Treasury Caps:** Treasury limits (`MaxCap`), ship construction costs, and upkeep scale smoothly with empire size, spice output, and **Spice Storage** facilities.
  * **Economic Boom (`>=80%` treasury cap):** Empires field reinforced elite ships (`1.20x` HP) and fund bonus invasion wings.
  * **Bankruptcy Crisis (`<15%` cap):** Empires suffer supply collapse (`0.75x` HP), halted invasions, slower shipyard repairs, and high colonial mutiny risk.
* **Persistent AI Construction (`cPersistenceState`):** Wealthy AI empires invest surplus funds into permanent **Spice Storage** depots, **Loyalty/Happiness Boosters**, **Bio-Protectors**, **Uber Turrets**, and foreign **Embassies**—all saved persistently across game sessions.

### 3. Autonomous AI Colonization & Terraforming
* **Organic Galactic Expansion:** AI empires actively evaluate nearby unclaimed systems based on homeworld distance, T-Score, orbit temperature, and dynamic spice prices—colonizing new stars, expanding within owned systems, and respecting pre-space rules for Tribes and Civilizations.
* **Smart Planetary Terraforming:** Empires capable of overcoming atmospheric and temperature obstacles gradually terraform promising worlds (`T0` → `T3`), dynamically reshaping galactic production and ecology.
* **Optimized Ecosystem Caching:** Pre-caches valid T3 creature food chains (`cEcosystemCreaturesCache`) to keep background colonization fast and stutter-free.

### 4. Automated Colony Defense Fleets, Shipyards & Citizen Strikes
* **Your Own Sporepedia Ships:** Every player and AI colony automatically deploys autonomous defense fleets matching its empire ship model (`mUFOKey`), smoothed by a square-root soft-cap to protect FPS on dense **Unlimited-Colony** worlds.
* **Orbital Shipyard Logistics:** Destroyed defenders rebuild over time rather than respawning instantly. Repair speed scales with T-Score, city count, spice wealth, and treasury health.
* **City Unhappiness & Factory Strikes:** Overloading colonies with factories without enough entertainment buildings causes unhappy citizens and **Factory Strikes**, slowing down shipyard output and fueling unrest.

### 5. Background Galactic Revolutions, SOS Alerts & Breakaway Republics
* **Live Galaxy-Map Uprisings:** Overextended superpowers (`6+` stars by default, configurable via XML) suffering bankruptcy or ideological collapse face real frontier revolutions in the background without requiring player visits.
* **Native SOS Distress Signals:** Triggers genuine Spore emergency alerts (`RaidPlunderEvent`) in the top-left HUD when allied or neighboring colonies erupt into revolt.
* **Secession & Breakaway Republics:** When a bankrupt giant fails to hold an unfortified frontier star (no **Loyalty Booster**), that system **secedes into a brand-new independent empire**! The breakaway republic keeps its parent species and ship model, adopts an opposing revolutionary philosophy, receives starting capital, and immediately fights a **War of Independence** against its former master *(small empires are protected from collapse)*.
* **Ideological Secession Matrix:**
  * **From Zealots *(Great Schism Heretics)*:** Reject dogma for science, freedom, or junta rule → **Scientist**, **Bard**, or **Warrior**.
  * **From Warriors *(Exhausted Garrisons)*:** Abandon endless war for commerce and peace → **Trader**, **Diplomat**, or **Shaman**.
  * **From Traders *(Worker & Mercenary Revolt)*:** Overthrow corporate oligarchs → **Warrior**, **Ecologist**, or **Zealot**.
  * **From Scientists *(Anti-Technocracy Uprising)*:** Turn toward nature and spirit → **Shaman**, **Ecologist**, or **Bard**.
  * **From Ecologists *(Industrialist Backlash)*:** Break free from strict eco-dogma → **Trader**, **Scientist**, or **Warrior**.
  * **From Peaceful Civs *(Diplomat / Bard / Shaman)*:** Radicalize during state collapse → **Warrior**, **Trader**, or **Zealot**.

---

## 🏛️ Complete Philosophy Asymmetry & Lore Counterplay (All 10 Archetypes)

Every archetype features distinct economic, naval, and ideological mechanics with built-in tactical counterplay:

| Philosophy | Trade & Expansion Doctrine | Combat & Garrison Mechanics | Signature Strength & Tactical Counterplay |
| :--- | :--- | :--- | :--- |
| **Zealot** | Closed sect (`50%` route slots), trades only with coreligionists & allies. | Massive **`2.5x` Swarms** (`+10%` HP), ignores trade losses (`0.35x`). | **Dogma Immunity (`0%` mutiny)** until shattered by a foreign **Embassy**, blockade **Factory Strikes**, or **Raider Rally**—triggering **The Great Schism (`55%` empire-wide heresy cascade)**! |
| **Shaman** | **`+25%` Rare-Spice Profit**, `1.65x` Astral Trade Range while Homeworld stands. | Summons an **Astral Warden (`1.85x` Boss)** in battle + **Phoenix Reincarnation** on `T1–T3` worlds. | **Return Ticket:** Unfazed by distance while connected to their Homeworld. Severing/blockading their Homeworld or using climate weapons collapses their astral link! |
| **Ecologist** | Prioritizes `T2/T3` hubs (`1.35x`), **`+25%` Convoys** on `T3`/Capitals. | **`2.0x` Fortress Garrisons** on `T3`, **Biosphere Photosynthesis** hull regen, spawns **Spore Swarms** if terra-bombed. | **Gaia Bastions:** Unstoppable on `T3` worlds, but weak on barren `T0` rocks (`0.55x` garrison, `-25%` HP), vulnerable to bio-weapons (**Toxic Necrosis**), and prone to eco-riots if parks are destroyed. |
| **Trader** | **`+3` Route Slots**, **`+45%` Trade Profit**, **`+35%` Convoy Ships**, trades with neutrals (`Affinity >= 0`). | `1.6x` Garrison, `1.75x` Treasury Cap, `2.0x` War Deterrence. | **Richest Banks:** Fields huge funded fleets, but mercenary garrisons mutiny rapidly (`40%`) if bankrupted. |
| **Diplomat** | **`+2` Route Slots**, `2.0x` War Deterrence, opens **Embassies** on player colonies. | Light hulls (`-20%` HP), small native garrison (`0.8x`). | **Federation Shield:** Guest partner convoys on Diplomat worlds gain **`+1` ship & `+35%` HP**. Suffers **`2.0x` Financial Shock** when war breaks trade. |
| **Scientist** | **`1.8x` Hyper-Relay Range**, `+1` Route Slot, **`+20%` Trade Profit**. | `+10%` Hull HP, `1.6x` Garrison, **`+35%` Turret HP**, **`+40%` Uber-Turret Shields**. | **Long-Range Relays:** `1.8x` anti-rebellion control radius, but suffers **`2.0x` Factory Strike unrest** under war/blockade. |
| **Bard** | **`+2` Route Slots**, **`+15%` Trade Profit**, **`+25%` Convoys**, open borders (`Affinity >= 0`). | Lightest hulls (`-20%` HP), `0.8x` garrison, loyal frontiers (`0.65x` unrest). | **Cosmopolitan Hubs:** Thriving multi-species ports, but fragile high-value convoys are prime targets for piracy. |
| **Warrior** | Focuses on internal military supply routes (`0.85x` internal yield). | **Heavy Armor (`+30%` HP)** & **`2.5x` Garrisons**, ignores war deterrence (`0.35x`). | **Relentless Aggressors:** Dominant in 1v1 wars, but constant military spending drains banks and sparks **`50%` frontier general mutinies**. |
| **Grox** | **Total Galactic Embargo** (`0` foreign routes), internal cyber-supply lines only. | **Maximum `+30%` Cyber-Armor**, `2.5x` Armadas, **`0%` Rebellions**. | Eternal machine war against all organic life; internal cyber-transports yield pure plunder. |
| **Knight / Wanderer** *(Player)* | **Knight:** Deploys **Honor Escorts** on allied worlds (`+20%` Convoys & `+15%` Shield HP). | **Knight:** `+30%` Heavy Garrison Armor.<br>**Wanderer:** Balanced adaptable baseline. | Gives player-exclusive archetypes distinct presence across allied spaceports. |

---

## 🛠️ Planetary Gadgets & Active 3D Ship Tools Synergy

| Planetary Gadget / Ship Tool | Tactical & Economic Effect |
| :--- | :--- |
| **Spice Storage** | **`+25%` Max Garrison Fleet Size**, `-50%` colony fleet upkeep, **`+40,000` Treasury Cap**, and **`1.35x` larger Trade Convoys**. |
| **Uber Turret** | Boosts defender hull armor (`+25%` HP, `+40%` for Scientists) and adds `+14` planetary turrets. **Spawns a `3.5x` HP Boss Dreadnought** on AI worlds! |
| **Loyalty Booster** | Suppresses rebellion chance by **`90%`** and prevents shipyard strike slowdowns. **Warning:** If destroyed in combat, half the garrison immediately mutinies! |
| **Happiness Booster** | Eliminates citizen unhappiness penalties (`0%` strike unrest) and accelerates shipyard repairs by **`+20%`**. |
| **Bio-Protector / Stabilizer** | Cuts industrial unrest by **`30%`** and grants bonus bio-hull armor to **Ecologists** (`+30%`) and **Shamans** (`+15%`). |
| **Embassy** *(AI & Player)* | Stabilizes peacetime allies (`-50%` unrest) and stations an allied **Diplomatic Cruiser** in orbit (which turns hostile if war breaks out!). Boosts enemy defection (`+25%`) during war. |
| **Static Cling / Soothing Song** | Jams NPC planetary hangars for `45s` (blocking defender respawns) and pacifies `50%` of player colony rebels. |
| **Mind Erase / Happy Ray / Fireworks** | Non-lethal riot control: converts rebellious defenders back into loyal patrol ships (`100%` with Mind Erase, `50%` with Happiness tools). |
| **Raider Rally** | Triggers `1.35x` orbital mutiny panic on enemy worlds and can ignite **The Great Schism** on Zealot colonies. |

---

## ⚙️ Modular XML Configuration (Zero-Hardcode Architecture)

All major systems are controlled through external `.prop` configuration files in the `.sporemod` package—setting any multiplier to `0.0` cleanly disables that subsystem without breaking saves:

* **`FleetConfig` (`0x07A1BC01`):** Scales planetary defender counts and dynamic soft-caps.
* **`RebellionConfig` (`0x07A1BC02`, `0x07A1BC0F`–`0x07A1BC11`):** Controls mutiny probability, **Zealot Schism** duration, background **Galactic Revolution** cooldowns, and minimum superpower star count for secession.
* **`UpkeepConfig` (`0x07A1BC03`, `0x07A1BC05`):** Controls fleet maintenance costs, payment intervals, and treasury boom/bankruptcy modifiers.
* **`UnrestConfig` (`0x07A1BC04`):** Controls factory strain and citizen strike sensitivity.
* **`GadgetConfig` (`0x07A1BC06`, `0x07A1BC12`–`0x07A1BC17`):** Scales planetary gadget bonuses, Shaman Astral Nexus & Reincarnation rates, and Ecologist Biosphere regeneration / Toxic Necrosis timers.
* **`TradeConfig` (`0x07A1BC07`–`0x07A1BC0E`):** Controls trade income, spice arbitrage weight, diplomatic war deterrence, route limits, and 3D convoy fleet density/scale.
* **`SaicConfig`:** Controls AI colonization speed, active simulation radius, intra-system colonization, pre-space Tribe/Civ rules, and terraforming rates.

---

## 📥 Installation & Compatibility

1. Requires **Spore: Galactic Adventures** (Steam, GOG, or EA App), **Spore ModAPI Launcher Kit**, and **UPE**.
2. Download the latest **`Pax-Sporeana-Living-Galaxy-4X.sporemod`** from **[Releases](../../releases)**.
3. Install via **Spore ModAPI Easy Installer** and choose your preferred configuration presets.
4. Launch the game via **Spore ModAPI Launcher**.
5. **Compatibility:** 100% save-game compatible, works alongside **Unlimited-Colony** mods, and automatically reads custom modded spice prices directly from game properties (`0x00B2CCCB`).

---

## 📜 Credits

* Original [*Space Diplomacy & Warfare Overhaul*](https://github.com/Sadicto/Space-Diplomacy-And-Warfare-Overhaul) foundation and UI assets by [**Sadicto**](https://github.com/Sadicto).
* [*Sensible AI Colonization*](https://github.com/Sadicto/Sensible-Ai-Colonization) AI expansion & terraforming foundation by [**Sadicto**](https://github.com/Sadicto).
* [*Defensive Ships in Player Colonies*](https://github.com/Sadicto/Defensive-Ships-In-Player-Colonies) player colony garrison foundation by [**Sadicto**](https://github.com/Sadicto).
* Unified 4X architecture, Treasury & Trade Network, 3D Convoys, Philosophy Asymmetry, Persistent Gadget AI, Shipyard & Rebellion Systems, and Galactic Revolutions by [**GreenPerfectAlt**](https://github.com/GreenPerfectAlt).


