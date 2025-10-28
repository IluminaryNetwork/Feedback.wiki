# 🧩 Game Design Document (GDD)

## Title
**[WORKING TITLE] – Roguelite Shopkeeper: A Minecraft Server Experience**

---

## 1. Overview
🎯 **Target:**  
`To create a **persistent multiplayer roguelite** within Minecraft where dungeon progression and creative [Shop](#7-shop-system) management coexist — encouraging both **combat mastery** and **player creativity**.`

A **Roguelite Minecraft server** combining **action dungeon crawling** and **shop management**.  
Players explore procedurally designed [Dungeons](#3-dungeon-systems), collect loot and crafting materials, and return to their [Shop](#7-shop-system) on their personal island to craft, sell, and upgrade.  
Progression occurs through **crafting**, **selling**, and **upgrading equipment**, the shop, and production facilities.

**Genre:** Roguelite / Dungeon Crawler / Shop Simulation  
**Platform:** Minecraft Java Server  
**Perspective:** First or third person  
**Core Systems:** Combat, Crafting, Economy, Player Island, Procedural Dungeons

---

## 2. Core Concept & Gameplay Loop
🎯 **Target:**  
To introduce players into the roguelite mechanics gradually — starting with exploration and culminating in full economic freedom and dungeon mastery.

### 2.1 Core Loop
1. Enter [Dungeon](#3-dungeon-systems)  
2. Fight mobs, open chests → collect [Materials](#81-materials) & [Products](#82-products)  
3. Return to [Shop](#7-shop-system)  
4. Craft → sell → earn [Coins](#6-economy--resources)  
5. Buy upgrades ([Equipment](#101-equipment-upgrades), [Shop](#7-shop-system), [Production](#83-production-station))  
6. Progress to harder [Districts](#33-districts-initial)

### 2.2 Game Progression
- Start in **Lobby**  
- Tutorial district introduces systems  
- Earn coins by selling to **Pius**  
- Purchase and unlock personal [Shop](#7-shop-system) to continue progression  

---

## 3. Dungeon Systems
🎯 **Target:**  
To create **short, intense combat sessions** with escalating difficulty and high-risk/high-reward decisions within Minecraft’s mechanics.

### 3.1 Structure
- Each **Run** = 4 floors  
- Boss after each floor  
- Post-boss options:
  - **Return home:** keep loot  
  - **Continue:** risk losing everything  
- Death = lose all loot  
- Increasing difficulty and rewards per floor  
- No passive regeneration — **Health** is a core resource  

### 3.2 Dungeon Flow
- Procedurally generated rooms: combat, challenge, treasure  
- Some contain **Mini-Bosses** or special conditions  
- Rewards include [Souls](#6-economy--resources), [Artifacts](#103-artifacts), and [Runes](#102-runes)

### 3.3 Districts (Initial)
- Castle II  
- Pyramid I  
- Castle III  
- Pyramid II  

### 3.4 Dungeon Shop
- Mid-run shop using [Souls](#6-economy--resources)  
- Sells temporary boosts and rewards  

---

## 4. Combat & Player Systems
🎯 **Target:**  
To enable **build diversity and player expression**, rewarding both experimentation and skillful combat.

### 4.1 Weapons
- Types: Dagger, Sword, Hammer/Axe, Bow, Gun, Staff  
- Chosen pre-run  
- **Melee:** counter ability  
- **Ranged:** short teleport on attack  
- Upgradeable with [Coins](#6-economy--resources) and [Materials](#81-materials) → adds [Rune](#102-runes) slots  

### 4.2 Armor
- Types: Berserker, Iron, etc.  
- Unlocked via [Missions](#12-missions--achievements)  
- Each has specific traits (e.g. 20% damage reduction, -10% dealt damage)  
- Shares a [Rune](#102-runes) slot pool  

### 4.3 Spells (Passive)
- Temporary, found during [Run](#3-dungeon-systems)  
- Lost afterward  
- Examples:
  - Enemies explode on death  
  - Poison cloud aura  
  - +20% dealt / +10% received damage  
  - Frostbite, Burn, Crit bonus  

### 4.4 Abilities (Active)
- Unlocked via [Achievements](#12-missions--achievements), events, or [Dungeon Power](#11-dungeon-power-system)  
- Found and upgraded in runs  
- Lost afterward  

---

## 5. Bosses & Challenges
🎯 **Target:**  
To serve as **progression checkpoints** testing combat skill, resource management, and player builds.

- Each district ends with a **Boss**  
- Option to leave before fight (lose 50% loot)  
- First defeat per [Dungeon Power](#11-dungeon-power-system) → [Rune Shard](#6-economy--resources)  
- Subsequent wins → [Coins](#6-economy--resources)  
- Drop rare loot chest  

---

## 6. Economy & Resources
🎯 **Target:**  
To establish a **multi-layered economy** balancing short-term (Souls), long-term (Coins), and cosmetic (Rubies) motivation.

| Currency | Use | Source | Persistence |
|-----------|-----|--------|-------------|
| **Coins (Taler)** | Progression, upgrades | Selling loot | Persistent |
| **Souls** | In-run shop currency | Mobs, rooms | Lost after run |
| **Rubies** | Cosmetic unlocks | Vases, rewards | Persistent |
| **Tickets** | Raffle | Vases | Persistent |
| **Rune Shards** | Upgrade [Runes](#102-runes) | Bosses | Persistent |

**Scrap:** removed (legacy currency)

---

## 7. Shop System
🎯 **Target:**  
To create a **player-driven economy loop** combining crafting, selling, and creative management.

### 7.1 Overview
Each player owns a personal island with:
- **Shop** (NPC sales)
- [Production Station](#83-production-station)
- [Garden](#84-garden)
- **Storage**
- [Decorations](#91-decorations) & [Customization](#92-customization)

### 7.2 Sales Options

| Method | Value | Time | Location | Unlock |
|--------|--------|------|-----------|---------|
| **Pius** | 25% | Instant | Lobby | Default |
| **Shop** | 100% | Timed | Player island | Unlockable |
| **Pocket Mimic** | 10% | Instant | Dungeon | Unlockable |
| **Quest** | 500% | Instant | Shop | NPC-requested only |

### 7.3 Shop Sales Slots
- Place item on table → auto-sells over time  
- Player sets price (50–200%) influencing sale speed  

### 7.4 NPC Quests
- NPC requests specific [Product](#82-products)  
- Example: “Sleeping Potion (≥1:00 duration)”  
- Crafted or found items can complete requests  
- Timer affected by [Decorations](#91-decorations)

### 7.5 Raffle
- Uses [Tickets](#6-economy--resources)  
- Rewards: rare items, including [Artifacts](#103-artifacts)

---

## 8. Crafting & Production
🎯 **Target:**  
To add **depth and long-term progression** through planned production and resource management.

### 8.1 Materials
- No attributes (e.g. spider eye, iron bar)  
- Used in [Production Station](#83-production-station)  
- Found in [Dungeons](#3-dungeon-systems)

### 8.2 Products
- Items with attributes (duration, quality, effects)  
- Used for [Quests](#74-npc-quests) or sold for profit  
- Crafted or found in chests  

### 8.3 Production Station
- Converts [Materials](#81-materials) → [Products](#82-products)  
- Time-based crafting (seconds → minutes)  
- Players can act while crafting  
- Upgrades unlock:
  - New items  
  - Sub-stations: Alchemy, Magic, Smithing, Cooking  
  - Support for advanced materials  
- Crafting types:
  - **Simple:** random attributes  
  - **Mastercrafted:** chosen attributes (extra cost/time)

### 8.4 Garden
- Grow seeds into crafting ingredients  
- Upgrades:
  - Multiple crop slots  
  - Faster growth  
  - Auto-watering  

---

## 9. Shop Customization & Decor
🎯 **Target:**  
To connect **progression and personalization**, rewarding creativity alongside efficiency.

### 9.1 Decorations
- Functional & decorative  
- Provide bonuses:
  - More [NPC Quests](#74-npc-quests)  
  - Longer patience timers  
  - Boosts for certain [Products](#82-products)  
- Found in [Dungeons](#3-dungeon-systems) or via [Missions](#12-missions--achievements)

### 9.2 Customization
- Place decorations in slots  
- Edit shop exterior (walls, design)  
- Build freely on island (fixed shop footprint)  
- Unlockable blocks and models  

---

## 10. Progression Systems
🎯 **Target:**  
To give players meaningful permanent advancement complementing temporary in-run boosts.

### 10.1 Equipment Upgrades
- Upgrade weapons/armor with [Coins](#6-economy--resources) & [Materials](#81-materials)  
- Adds [Rune](#102-runes) slots  
- Armor uses shared slot pool  

### 10.2 Runes
- Socketable modifiers  
- Not direct damage boosts  
- Examples:
  - +10% attack speed  
  - +20% HP regen after boss  
  - +25% pickup radius  
  - +5% legendary spell chance  
- Some exclusive to weapons/armor  
- Require 1–4 slots  
- Upgradable (I → II → III) with [Rune Shards](#6-economy--resources)  

### 10.3 Artifacts
- **Soulbound** items  
- Carry into [Dungeons](#3-dungeon-systems)  
- **Active:** one-time effects (e.g. revive all players, lightning strike)  
- **Passive:** ongoing buffs  
- Upgradable (risk of destruction)  
- Stored in **Artifact Pouch**

---

## 11. Dungeon Power System
🎯 **Target:**  
To increase replayability through self-imposed difficulty and competition.

- Unlocked after first full clear  
- Add modifiers:
  - +10% monster damage  
  - 7-minute limit per district  
  - Bosses gain abilities  
- Rewards scale with difficulty  
- **PB** tracked per weapon type  
- Lobby Leaderboards for PB & speedruns  

---

## 12. Missions & Achievements
🎯 **Target:**  
To motivate engagement and reward mastery beyond grind loops.

- Example objectives:
  - Kill 25 slimes in <10s  
  - Complete a dungeon with a friend  
- Unlock:
  - Weapons, armor, [Runes](#102-runes), cosmetics  

---

## 13. Multiplayer & Preparation
🎯 **Target:**  
To streamline cooperative play and reinforce team planning.

### 13.1 Preparation Room
- Party leader starts adventure  
- All teleported to staging area  
- Select:
  - Weapon  
  - Armor  
  - [Artifacts](#103-artifacts)  
- Set [Dungeon Power](#11-dungeon-power-system)  
- Dungeon generates when all ready  

### 13.2 Scaling
- Dungeon difficulty scales with player count  

---

## 14. Healing & Survival
🎯 **Target:**  
To make health a **strategic resource** that reinforces tension and deliberate choices.

- No passive regeneration  
- No healing items  
- Occasional instant heals purchasable in [Dungeon Shop](#34-dungeon-shop)  

---

## 15. Cosmetics
🎯 **Target:**  
To offer **personal expression** and long-term, non-power-based rewards.

- Weapon skins  
- Armor skins  
- Backpacks / Wings  
- Player skins  

---

## 16. Lobby & Storage
🎯 **Target:**  
To centralize progression, rewards, and persistence between runs.

### 16.1 Lobby Crate
- Unlockable with keys found in [Dungeons](#3-dungeon-systems)  
- Contains random loot  

### 16.2 Storage
- Shared between [Shop](#7-shop-system) and Lobby  

---

## 17. Removed / Deprecated Systems
🎯 **Target:**  
To simplify gameplay by removing redundant or unused mechanics.

- **Scrap:** removed  
- **Rings/Necklaces:** replaced with:
  - **Spellbook** (active spells)  
  - **Artifact Pouch** (active [Artifacts](#103-artifacts))  

---

## 18. Design Constraints & Notes
🎯 **Target:**  
To maintain **fairness, pacing, and performance** on a multiplayer Minecraft server.

- Each item in a stack has a unique UUID  
- Trades only valid if equal value (anti-boosting)  
- Must follow upgrade paths  
- Selling time should never depend on AFK  
- One [Run](#3-dungeon-systems) shouldn’t provide excessive permanent progress  
- Enemy waves are predesigned, not random  

---

## 19. TODO / Open Design Questions
🎯 **Target:**  
To identify open systems for upcoming design sprints.

- Visibility of room rewards?  
- Definition of “room” in Pyramid district?  
- How do admin rewards (helmets) work?  
- [Gemstones](#6-economy--resources):  
  - Socket chance-based  
  - Break after X hits  
- Role of skill points / XP / perks?  
- Implementation of elemental damage types?  

---

## 20. Inspirations
🎯 **Target:**  
To draw design lessons from proven roguelite and management games.

- *Moonlighter*  
- *Hades*  
- *The Binding of Isaac*  
- *Rogue Legacy*  

---

## 21. Author Notes
🎯 **Target:**  
To finalize this GDD as a foundation for plugin development and server architecture.

Next Steps:
- Add balancing data (timers, costs, sell multipliers)  
- Define dungeon generation logic  
- Outline NPC AI and behaviors  
- Draft plugin structure and database schema  

---
