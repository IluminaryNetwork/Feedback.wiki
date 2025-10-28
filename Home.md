# 🧩 Game Design Document (GDD)

## Title
**[WORKING TITLE] – Roguelite Shopkeeper: A Minecraft Server Experience**

---

## 1. Overview

A **Roguelite Minecraft server** combining **action dungeon crawling** and **shop management**.  
Players explore procedurally designed dungeons, collect loot and crafting materials, then return to their personal island to craft, sell, and upgrade their shops.  
Between runs, players engage in **economic progression**, **crafting**, and **creative customization**.  
Everything runs within Minecraft — leveraging its sandbox world, multiplayer persistence, and plugin-based systems.

**Genre:** Roguelite / Dungeon Crawler / Shop Simulation  
**Platform:** Minecraft Java Server (multiplayer)  
**Perspective:** First or third person  
**Core Systems:** Combat, Crafting, Economy, Player Island, Procedural Dungeons  

🎯 **Target:**  
To create a **persistent multiplayer roguelite** inside Minecraft where dungeon progression and creative shop management coexist — encouraging both **combat mastery** and **player creativity**.

---

## 2. Core Concept & Gameplay Loop

### 2.1 Core Loop
1. Enter dungeon  
2. Fight mobs, open chests → collect **materials** & **products**  
3. Return to your island shop  
4. Craft products → sell loot → earn **coins**  
5. Use coins to upgrade equipment, shop, and island  
6. Get stronger → progress deeper in harder dungeons → repeat  

### 2.2 Game Progression
- Players start in the **Lobby**  
- Complete tutorial districts  
- Sell loot to **Pius** for initial income  
- Earn enough coins to buy their **own shop**  
- Shop unlocks full gameplay loop and deeper dungeon access  

🎯 **Target:**  
To introduce players into the roguelite mechanics gradually — starting with exploration and culminating in full economic freedom and dungeon mastery.

---

## 3. Dungeon Systems

### 3.1 Structure
- A **run** consists of **4 floors**  
- Boss after each floor  
- After boss fight:
  - **Option 1:** Return home (keep loot)
  - **Option 2:** Continue deeper (risk loot)
- Dying means losing all materials/products  
- Difficulty and loot quality increase per floor  
- **Health is a limited resource** — no passive regeneration  

### 3.2 Dungeon Flow
- Procedurally generated **rooms** within each district  
- Contains:
  - **Combat rooms** (mobs in waves)
  - **Challenge rooms** (mini-bosses or puzzles)
  - **Treasure rooms** (reward choices)
- Each district features a distinct **theme** (terrain, mobs, bosses)

### 3.3 Districts (Initial)
- Castle II  
- Pyramid I  
- Castle III  
- Pyramid II  

### 3.4 Dungeon Shop
- Appears mid-run  
- Uses **Souls** (temporary currency)  
- Sells room rewards and temporary power-ups  

🎯 **Target:**  
To create **short, intense combat sessions** with escalating difficulty and clear high-risk/high-reward choices that maintain tension within Minecraft’s mechanics.

---

## 4. Combat & Player Systems

### 4.1 Weapons
- Types: **Dagger, Sword, Hammer/Axe, Bow, Gun, Staff**  
- Unlocked via **Missions**  
- Chosen before each run  
- **Melee weapons:** unique counter mechanic  
- **Ranged weapons:** short teleport in input direction  
- Upgradable with **coins/materials** to add rune slots  

### 4.2 Armor
- Types: **Berserker, Iron, etc.**  
- Unlocked through Missions  
- Worn before each run  
- Each provides unique pros/cons (e.g. reduced damage, higher risk scaling)  

### 4.3 Spells (Passive)
- Temporary build modifiers  
- Lost after each run  
- Examples:
  - Enemies explode on death  
  - Poison cloud orbit  
  - +20% damage dealt, +10% received  
  - Frostbite, Burn, Critical hits  

### 4.4 Abilities (Active)
- Unlock via **Achievements, Events, Dungeon Power**  
- Found and upgraded during runs  
- Lost after the run ends  

🎯 **Target:**  
To allow players to develop **diverse builds** and playstyles that feel powerful yet temporary, rewarding experimentation over grinding.

---

## 5. Bosses & Challenges

- Each district ends with a **unique boss fight**  
- Players can **exit before boss** (lose 50% loot)  
- After victory → free exit  
- First defeat at each **Dungeon Power level** grants **Rune Shard**  
- Subsequent defeats reward **Coins**  
- Bosses drop **rare loot chests**  

🎯 **Target:**  
To act as a **progression checkpoint** and difficulty spike that tests both combat skill and build efficiency before unlocking new content tiers.

---

## 6. Economy & Resources

| Currency | Use | Source | Persistence |
|-----------|-----|--------|-------------|
| **Coins (Taler)** | Main progression | Selling items | Persistent |
| **Souls** | In-run purchases | Mobs, rewards | Lost after run |
| **Rubies** | Cosmetic unlocks | Vases, chests | Persistent |
| **Tickets** | Raffle participation | Vases | Persistent |
| **Rune Shards** | Rune upgrades | Bosses | Persistent |

- **Scrap:** removed (legacy currency)

🎯 **Target:**  
To provide **three economic layers** — short-term (Souls), long-term (Coins), and cosmetic (Rubies) — ensuring motivation across all play phases.

---

## 7. Shop System

### 7.1 Overview
Each player owns a **personal island** featuring:
- A **Shop** (sell items to NPCs)  
- A **Production Station** (craft products)  
- A **Garden** (grow ingredients)  
- **Storage** (inventory system)  
- **Decorations** & **Customization** (creative freedom)

### 7.2 Sales Options

| Method | Value | Time | Location | Unlock |
|--------|--------|------|-----------|---------|
| **Pius** | 25% | Instant | Lobby | Default |
| **Shop** | 100% | Timed | Player island | Unlockable |
| **Pocket Mimic** | 10% | Instant | Dungeon | Unlockable |
| **Quest** | 500% | Instant | Shop | Requested product only |

### 7.3 Shop Sales Slots
- Each slot = space on a table  
- Item sells automatically to NPCs over time  
- Player can set price (50–200%) → affects sell speed  

### 7.4 NPC Quests
- NPCs visit shop and request specific items  
- Example: “Sleeping Potion (≥1:00 duration)”  
- Products can be crafted or found  
- Quests must be completed within a timer (extended by decorations)

### 7.5 Raffle
- Uses **Tickets** from vases  
- Rewards: rare items, e.g. **Artifacts**

🎯 **Target:**  
To create a **player-driven economy loop** that rewards efficiency, crafting, and smart pricing — while maintaining interactivity through NPC behavior.

---

## 8. Crafting & Production

### 8.1 Materials
- Items without attributes (e.g. spider eye, iron bar)  
- Used in crafting or sold for coins  
- Obtained from mobs or chests  

### 8.2 Products
- Items with attributes (duration, quality, effects)  
- Used in quests or sold for profit  
- Crafted in shop or found in dungeon chests  

### 8.3 Production Station
- Upgradeable facility converting materials → products  
- Crafting takes time (seconds → up to 30 minutes)  
- Players can perform other tasks while crafting  
- Upgrades unlock:
  - New products  
  - Sub-stations:
    - **Alchemy:** potions  
    - **Magic:** scrolls  
    - **Smithing:** weapons/shields  
    - **Cooking:** food  
- **Simple crafting:** random attributes  
- **Mastercrafted:** selectable attributes (extra cost, longer time)

### 8.4 Garden
- Upgradeable farming area for seeds → food ingredients  
- Upgrades allow:
  - Multiple crops  
  - Faster growth  
  - Auto-watering  

🎯 **Target:**  
To provide **depth in progression** through time-based crafting systems that simulate real production, rewarding planning and multi-tasking between runs.

---

## 9. Shop Customization & Decor

### 9.1 Decorations
- Decorative and functional shop items  
- Provide bonuses such as:
  - More NPC quests  
  - Increased patience timers  
  - Increased demand for certain products  
- Found in dungeons, missions, or events  

🎯 **Target:**  
To **reward exploration and aesthetic expression**, allowing players to merge progression with creative decoration.

### 9.2 Customization
- Decorations placed in slots  
- Shop exterior (walls, design) editable  
- Island terrain fully buildable  
- Shop footprint fixed  
- Unlockable blocks and custom models  

🎯 **Target:**  
To allow **creative freedom** while preserving mechanical fairness — fostering player identity and base-building pride.

---

## 10. Progression Systems

### 10.1 Equipment Upgrades
- Weapons and armor upgraded with coins/materials  
- Add **Rune Slots**  
- Armor shares a total rune pool  

### 10.2 Runes
- Modifiers socketed into equipment  
- Do not directly increase damage  
- Examples:
  - +10% attack speed  
  - +20% HP regen after boss  
  - +25% pickup radius  
  - +5% legendary spell chance  
- Some exclusive to armor/weapons  
- Upgrades (I → II → III) using Rune Shards + Coins  

### 10.3 Artifacts
- **Soulbound** (cannot be lost)  
- Usable in dungeons  
- **Active:** one-time effects (e.g. mass revive, lightning strike)  
- **Passive:** continuous buffs  
- Upgradable with destruction risk  
- Stored in **Artifact Pouch**

🎯 **Target:**  
To give players **meaningful, permanent progression** that complements temporary in-run systems, tying long-term growth to short-term risk.

---

## 11. Dungeon Power System

- Unlock after first full clear (4 districts)  
- Players activate modifiers for harder runs:
  - +10% monster damage  
  - 7:00 minute limit per district  
  - Bosses gain new abilities  
- Rewards scale with difficulty  
- **Personal Best (PB)** tracked per weapon type  
- Lobby Leaderboards for PB & speedruns  

🎯 **Target:**  
To extend endgame replayability through **self-chosen difficulty scaling** and competitive leaderboards.

---

## 12. Missions & Achievements

- Challenge-based objectives unlocking content  
  - Kill 25 slimes in under 10s  
  - Complete a dungeon with a friend  
- Unlock:
  - Weapons, armor, runes, cosmetics  

🎯 **Target:**  
To guide progression and reward engagement beyond raw farming — motivating exploration and mastery of systems.

---

## 13. Multiplayer & Preparation

### 13.1 Preparation Room
- Party leader starts adventure  
- Group teleported to staging area  
- Players select:
  - Weapons  
  - Armor  
  - Artifacts  
- Set Dungeon Power together  
- Dungeon generates after all confirm readiness  

### 13.2 Scaling
- Dungeon difficulty scales with player count  

🎯 **Target:**  
To streamline multiplayer coordination and reinforce cooperative strategy without unnecessary downtime.

---

## 14. Healing & Survival

- No passive regeneration  
- No healing items  
- Occasionally, instant heals available in dungeon shop  

🎯 **Target:**  
To make health a **strategic resource**, heightening tension and rewarding skillful play instead of passive recovery.

---

## 15. Cosmetics

- Weapon skins  
- Armor skins  
- Backpacks / Wings  
- Player skins  

🎯 **Target:**  
To encourage long-term engagement via **cosmetic progression**, celebrating player individuality and achievements.

---

## 16. Lobby & Storage

### 16.1 Lobby Crate
- Unlockable with **keys found in dungeons**  
- Contains random rewards  

### 16.2 Storage
- Shared access between **Lobby** and **Shop**

🎯 **Target:**  
To centralize reward access and simplify item management between combat and economy phases.

---

## 17. Removed / Deprecated Systems

- **Scrap:** removed (legacy currency)  
- **Rings / Necklaces:** removed; their slots repurposed for:
  - **Spellbook (active spells)**  
  - **Artifact Pouch (active artifacts)**  

🎯 **Target:**  
To streamline itemization and refocus the system on core mechanics without redundant item types.

---

## 18. Design Constraints & Notes

- Stackable items → each item has unique UUID  
- Trades valid only when both sides are equal value (anti-boosting)  
- Must follow upgrade paths (no skipping tiers)  
- Selling time shouldn’t rely on AFK/offline waiting  
- A single run shouldn’t provide major permanent progress  
- Enemy waves are **predesigned**, not random  

🎯 **Target:**  
To maintain **balance, fairness, and pacing** suitable for a multiplayer Minecraft environment.

---

## 19. TODO / Open Design Questions

- How are **room rewards** presented (visible beforehand)?  
- What defines a **“room”** in Pyramid District?  
- How do **admin rewards (helmets)** function?  
- How are **gemstones** handled?
  - Socket chance-based, break after X hits  
  - Not affected by quality  
- What role do **Skill Points / EXP / Perks** play?  
- How will **elemental damage** types be integrated?  

🎯 **Target:**  
To finalize unresolved systems and align development priorities for upcoming design sprints.

---

## 20. Inspirations

- *Moonlighter*  
- *Hades*  
- *The Binding of Isaac*  
- *Rogue Legacy*  

🎯 **Target:**  
To capture the **replayability of roguelites**, the **progression systems of shop sims**, and the **creativity of Minecraft**.

---

## 21. Author Notes

This GDD outlines the **complete design vision** for a Minecraft-based Roguelite experience.  
Future steps:
- Add balancing tables (e.g. crafting times, upgrade costs)  
- Define generation logic for dungeons  
- Outline NPC behaviors and AI  
- Add plugin architecture & data model specifications  

🎯 **Target:**  
To transition from concept to **technical documentation and prototype planning**.

---
