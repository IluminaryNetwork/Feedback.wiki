# 🧩 Game Design Document, Iluminary 1.1
`🎯 Target: Drastically increase replayability and late game content / difficulty. Capture the replayability of roguelites, the progression of shop sims, and the creativity of Minecraft.`

---

## 0. Preamble

This document is a draft - nothing here is final or set in stone. 
It’s meant to serve as a foundation for discussion, a shared starting point that helps us explore ideas, challenge assumptions, and build something truly fun and unique together. 
The goal isn’t perfection, but collaboration: shaping this concept into the best version it can be through open conversation and creative iteration.
<br><br>
`The roguelite mode isn't meant to replace the current one (at least in the near future), but to exist in addition to it (even though they probably have seperate characters).`

---

## 1. Overview

A **Roguelite** combining **action dungeon crawling** and **shop management**.  
Players explore procedurally generated [Dungeons](#3-dungeon-systems), collect loot, and return to their [Shop](#7-shop-system) on their personal island to craft, sell, and upgrade.  

---

## 2. Core Concept & Gameplay Loop
`🎯 Target: Introduce players to roguelite mechanics gradually, starting with exploration and culminating in full economic freedom and dungeon mastery.`

### 2.1 Core Loop
1. Enter [Dungeon](#3-dungeon-systems)  
2. Fight mobs, open chests → collect [Materials](#81-materials) & [Products](#82-products)  
3. Return to [Shop](#7-shop-system)  
4. Craft → sell → earn [Coins](#6-economy--resources)  
5. Buy upgrades ([Equipment](#91-equipment-upgrades), [Shop](#7-shop-system), [Workshop](#83-workshop))  
6. Progress to harder [Districts](#33-districts-initial)  

### 2.2 Starting Phase
- Start in **Lobby**  
- **Tutorial** introduces core systems  
- Early dungeons are easy (Tutorial District, no option to progress further)  
- Goal: Sell to [Pius](#7-shop-system) to earn enough money to buy your own [Shop](#7-shop-system)  
- Owning a [Shop](#7-shop-system) allows selling at better prices  
- Owning a [Shop](#7-shop-system) unlocks access to the **real roguelite**

---

## 3. Dungeon Systems
`🎯 Target: Create short, intense combat sessions with escalating difficulty and high-risk/high-reward choices.`

### 3.1 Structure
- Each **Run** = 4 floors  
- Boss after each floor  
- Pre-boss option:  
  , **Return home:** lose 50% of all found loot  
- Post-boss options:  
  , **Return home:** keep loot  
  , **Continue:** risk losing everything  
- Death = lose all loot  
- Difficulty and rewards increase per floor  
- No passive regeneration, health is a limited resource  

### 3.2 Districts (Initial)
- Castle II  
- Pyramid I  
- Castle III  
- Pyramid II  

### 3.3 Dungeon Room Rewards
**Out of run progression:**  
- Chests ([Materials](#81-materials) & [Products](#82-products))  
- [Rubies](#6-economy--resources)  
- [Artifacts](#94-artifacts) (rare)  

**In run progressions:**  
- [Souls](#6-economy--resources)    
- Heart Container (+max HP for run)  
- Energy Container (+max energy for run)  
- [Blessings](#43-blessing-passive)  
- [Blessing](#43-blessing-passive) Upgrades  
- [Abilities](#44-abilities-active)  
- [Ability](#44-abilities-active) Upgrades  

### 3.4 Dungeon Shop
- Mid-run shop using [Souls](#6-economy--resources)  
- Sells instant-healing and [Room Rewards](#33-dungeon-room-rewards)  

### 3.5 Mob Rewards
- [Materials](#81-materials)
- [Souls](#6-economy--resources)  

---

## 4. Combat Systems
`🎯 Target: Enable build diversity and player expression, rewarding both experimentation and skillful combat.`

### 4.1 Weapons
- There are several weapons: Dagger, Sword, Hammer/Axe, Bow, Gun, Staff  
- One of which is chosen pre-run  
- **Melee weapons:** have different counter abilities and attack speeds  
- **Ranged weapons:** have short teleport (in input direction) on left-click and different attack patterns  
- Upgradeable with [Coins](#6-economy--resources) and [Materials](#81-materials) → adds [Rune](#92-runes) slots  

### 4.2 Armor
- There are several armors: Berserker, Guardian, etc.  
- Unlocked via [Missions](#11-missions--achievements)  
- Each has a specific trait (e.g. 20% damage reduction, but -10% dealt damage, etc.)  
- Armor is only a single piece (since armor should share a single [Rune](#92-runes) slot pool and be upgradable the same way as a weapon)

### 4.3 Blessing (Passive)
- Temporary, found during [Run](#3-dungeon-systems)  
- Lost afterward  
- Examples:  
  , Enemies explode on death  
  , Poison cloud aura around the player  
  , +20% dealt / +10% received damage  
  , Frostbite, Burn, Crit bonus  

### 4.4 Abilities (Active)
- Initially unlocked via [Achievements](#12-missions--achievements), events, or [Dungeon Power](#11-dungeonpower)  
- Found and upgraded in runs  
- Lost afterward  

---

## 5. Bosses
`🎯 Target: Serve as progression checkpoints testing combat skill, resource management, and player builds.`

- Each district ends with a **Boss**  
- Option to leave before fight (lose 50% loot)  
- First boss defeat per [Dungeon Power](#11-dungeonpower) → [Rune Shard](#93-rune-shards)  
- Subsequent wins (on same or lower [Dungeon Power](#11-dungeonpower)) → [Coins](#6-economy--resources)  
- Drops rare loot chest  

---

## 6. Economy & Resources

| Currency | Use | Source | Persistence |
|-----------|-----|--------|-------------|
| **Coins** | Equipment-Upgrades, [Shop-Upgrades](#77-shop-upgrades) etc. | Selling [Materials](#81-materials), [Products](#82-products) | Persistent |
| **Souls** | In-run shop currency | Mobs, [Room Rewards](#33-dungeon-room-rewards) | Lost after run |
| **Rubies** | Cosmetic unlocks | Vases, Chests, Raffle | Persistent |
| **Tickets** | Raffle | Vases | Persistent |

**Scrap:** removed (legacy currency)  
**Fame:** removed (no progression in terms of districts) 

### 6.1 Raffle
- Uses [Tickets](#6-economy--resources)  
- Rewards: rare items, including [Artifacts](#94-artifacts)  

---

## 7. Shop System
`🎯 Target: Create a progression layer where players can express themselves and own something. Connect progression and personalization, rewarding creativity alongside efficiency.`

### 7.1 Overview
Each player owns a personal island with a shop  
- Players can sell [Materials](#81-materials) and [Products](#82-products) at [Shop Sales Slots](#73-shop-sales-slots)  
- NPCs offer [Quests](#74-npc-quests)  
- [Workshop](#83-workshop) ([Materials](#81-materials) → [Products](#82-products))  
- [Garden](#84-garden)  
- **Display cases** for showing off rare items (players can still use them)  
- **Storage**  
- [Decorations](#75-decorations) & [Customization](#76-customization)  

### 7.2 Sales Options

| Method | Value | Time | Location | Unlock |
|--------|--------|------|-----------|---------|
| **Pius** | 25% | Instant | Lobby | Default |
| **Shop** | 100% | Timed | Player island | Unlockable |
| **Pocket Mimic** | 10% | Instant | Dungeon | Unlockable |
| **Quest** | 500% | Instant | Shop | NPC-requested [Products](#82-products) only |

### 7.3 Shop Sales Slots
- Place item on table → auto-sells over time  
- Player sets price (50–200%) influencing sale speed  

### 7.4 NPC Quests
- NPC requests specific [Product](#82-products)  
- Example: “Sleeping Potion (≥1:00 duration)”  
- Can be found in dungeons or crafted at the [Workshop](#83-workshop)  
- Quest timer affected by [Shop-Decorations](#75-decorations)  

### 7.5 Decorations
- Functional & decorative  
- Placed in predesigned slots in shop  
- Provide bonuses:  
  , More [NPC Quests](#74-npc-quests)  
  , Longer patience timers  
  , Boosts for certain [Products](#82-products)  
- Found in [Dungeons](#3-dungeon-systems) or via [Missions](#11-missions--achievements)  

### 7.6 Customization
- Build freely on island (not in shop cuboid, fixed shop footprint)  
- Edit shop exterior (walls, design)  
- Unlockable blocks and models  

### 7.7 Shop Upgrades
- More sales slots  
- Slot quality (higher value multiplier)  
- More NPC waiting spots  
- Increased NPC patience (via decorations)  
- More display cases  
- Improve production stations  
- Increased storage capacity  

---

## 8. Crafting & Production
`🎯 Target: Add depth and long-term progression through planned production and resource management.`

### 8.1 Materials
- No attributes (e.g. spider eye, iron bar)  
- Used in [Workshop](#83-workshop)  
- Found in [Dungeons](#3-dungeon-systems) (dropped by mobs)

### 8.2 Products
- Items with attributes (duration, quality, effects)  
- Used for [Quests](#74-npc-quests) or sold for profit  
- Crafted at [Workshop](#83-workshop) or found in [Dungeons](#3-dungeon-systems) (chests)  

### 8.3 Workshop
- Converts [Materials](#81-materials) → [Products](#82-products)  
- Time-based crafting  
- Players can act (play dungeons etc.) while crafting  
- Workshop is upgradable:  
  , New recipes for [Products](#82-products)  
  , New Sub-stations: Alchemy, Magic, Smithing, Cooking  
  , Support for advanced materials  
- Crafting types:  
  , **Simple:** random attributes  
  , **Mastercrafted:** chosen attributes (extra cost/time)  

### 8.4 Garden
- Grow seeds into crafting ingredients  
- Upgrades:  
  , Multiple crop slots  
  , Faster growth  
  , Auto-watering  

---

## 9. Progression Systems
`🎯 Target: Provide meaningful permanent advancement complementing temporary in-run boosts.`

### 9.1 Equipment Upgrades
- Upgrade weapons/armor with [Coins](#6-economy--resources) & [Materials](#81-materials)  
- Upgrade adds [Rune](#92-runes) sockets  

### 9.2 Runes
- Socketable modifiers  
- Not direct damage boosts  
- Examples:  
  , +10% attack speed  
  , +20% HP regen after boss  
  , +25% pickup radius  
  , +5% legendary blessing chance  
- Some exclusive to weapons/armor  
- Require 1–4 sockets  
- Upgradable (I → II → III) with [Rune Shards](#93-rune-shards)  
- Unlocked via [Missions](#11-missions--achievements)  

### 9.3 Rune Shards
- First boss defeat per [Dungeon Power](#10-dungeonpower) → Rune Shard  
- Rune Shards are used to upgrade runes (better effects, same required amount of sockets)  

### 9.4 Artifacts
- Rare **Soulbound** items only found in later districts  
- Carry INTO [Dungeons](#3-dungeon-systems)  
- Either **Active:** one-time effects (e.g. revive all players instantly, lightning strike all mobs)  
- Or **Passive:** ongoing buffs  
- Upgradable (risk of destruction)  
- Stored in **Artifact Pouch**  

---

## 10. DungeonPower™
`🎯 Target: Increase replayability through self-imposed difficulty and competitive progression.`

- Unlocked after first full clear  
- Add and freely combine modifiers:  
  , +10% monster damage  
  , 7-minute limit per district  
  , Bosses gain abilities  
  , and many more
- **Personal Best** tracked per weapon type  
- Killing a [Boss](#5-bosses) for the first time on a DungeonPower™ grants [Rune Shards](#93-rune-shards)  
- Lobby Leaderboards for DungeonPower™ & speedrun at given DungeonPower™  

---

## 11. Missions & Achievements
`🎯 Target: Motivate engagement and reward mastery beyond grinding loops.`

- Example objectives:  
  , Kill 25 slimes in <30s  
  , Complete a dungeon with a friend  
- Unlock:  
  , Weapons, armor, [Runes](#92-runes), cosmetics  

---

## 12. Multiplayer & Preparation
`🎯 Target: Streamline cooperative play and reinforce team coordination.`

### 12.1 Preparation Room
- Party leader starts adventure  
- Group teleported to staging area  
- Select:  
  , Weapon  
  , Armor  
  , [Artifacts](#94-artifacts)  
- Set [Dungeon Power](#10-dungeonpower)  
- Dungeon generates when all ready  

### 12.2 Scaling
- Dungeon difficulty scales with player count  

---

## 13. Healing & Survival
`🎯 Target: Make health a strategic resource that reinforces tension and player skill.`

- No passive regeneration  
- No healing items  
- Occasional instant heals purchasable in [Dungeon Shop](#34-dungeon-shop)  

---

## 14. Cosmetics
`🎯 Target: Offer personal expression and long-term non-power rewards.`

- Weapon skins  
- Armor skins  
- Backpacks / Wings  
- Player skins  

---

## 15. Lobby

### 15.1 Lobby Crate
- Unlockable with keys found in [Dungeons](#3-dungeon-systems)  
- Contains random loot  

### 15.2 Storage
- Shared between [Shop](#7-shop-system) and Lobby  

### 15.3 Equipment Upgrades
- Bought in Lobby  

### 15.4 Staging area
- In Lobby  

---

## 16. Removed / Deprecated Systems
`🎯 Target: Simplify gameplay by removing redundant or unused mechanics.`

- **Scrap:** removed  
- **Fame:** removed  
- **Rings/Necklaces:** removed, slots used by other systems like  
  , **Spellbook** (active spells)  
  , **Artifact Pouch** (active [Artifacts](#94-artifacts))  

---

## 17. Notes

- Implement stackable items (each item in a stack has a unique UUID)  
- Trades only valid if equal value (anti-boosting)  
- Must follow upgrade paths  
- Selling time should never rely on AFK  
- A single [Run](#3-dungeon-systems) shouldn’t yield excessive permanent progress (lucky run or playing with a max level friend)  
- Enemy waves should be predesigned, not random  
- Helmet slot used for cosmetics (incl. admin rewards)
- Healing as run benefit for optional challenges (risk vs. reward)

---

## 18. TODO / Open Design Questions

- Visibility / Collection of room rewards?  
- Definition of “room” in Pyramid district?  
- Gemstones:  
  , Socket chance-based  
  , Break after X hits  
- Role of skill points / XP / perks?  
- Implementation of elemental damage types?  

---

## 19. Inspirations

- *Moonlighter*  
- *Hades*  
- *The Binding of Isaac*  
- *Dead Cells*  

---

## 20. Final words

- @Robby I hope this is a solid baseline for discussions and you are satisfied with my work. Thanks for holding me accountable <3

---
