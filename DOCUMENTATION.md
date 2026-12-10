# Scales of The Realm — Core Design Doc (MVP)

A turn-based sandbox CLI fantasy RPG built in **Go**, driven by **Utility AI**, probabilistic decision-making, and systemic world consequences.

> Every choice carries weight. Every faction shapes the realm.

---

## 1. Core Loop (Year & Action Points)
- **Time Progression:** **1 Year = 3 Seasons (Milestones)**. Each Season grants **5 Action Points (AP)** to spend freely before ending the turn.
- **Zero-to-Hero Progression:** You start at age 10–13 in a random city with no titles, rusty gear, and base stats—growing through training, trade, combat, or politics.
- **Autonomous World:** When you end a Season/Year, all factions and key NPCs evaluate the world state and execute actions via **Utility AI** (Softmax probability).

---

## 2. Character Attributes

### 2.1 Political Attributes (Social & Systemic Leverage)
- **Crown:** Institutional authority. Scales the global impact ($\Delta W$) of your decrees, leadership, and governance.
- **Whisper:** Intrigue and perception. Reveals hidden NPC motives and lets you alter faction utility weights quietly.
- **Coin:** Liquid wealth and economic leverage. Funds bribes, businesses, mercenaries, and trade monopolies.
- **Devotion:** Popular faith and ideological pull. Draws followers, inspires uprisings, and stabilizes communities.

### 2.2 Physical Attributes (Combat & Survival)
- **Grit:** Endurance and resilience. Determines max HP, physical defense, and resistance to harsh travel or injuries.
- **Edge:** Martial precision and lethality. Scales melee/ranged weapon damage, critical hits, and armor penetration.
- **Stride:** Speed and reflexes. Governs turn order (initiative), dodge chance, and travel efficiency across the map.
- **Spark:** Vital/arcane willpower. Governs Stamina/Mana pool for combat skills, magic, and learning rare arts.

### 2.3 Relational & Identity Stats
- **Reputation (Fame/Infamy):** Tracked individually per faction, city, and major NPC on a **-5 (Nemesis)** to **+5 (Revered)** scale.
- **Identity:** Name, Surname, Age, Race, Profession/Study, Family ties, and Current Settlement.

---

## 3. MVP World Scope (Valenreach)
- **Age:** `Age of Scales [y476]` — Low fantasy ruled by 9 Dragon Tamers across land, water, and sky.
- **Kingdom:** `Valenreach` — A connected node-graph of **5–6 locations** (cities, villages, ruins, and a dragon's lair).
- **Factions:**
  - **The Drake-Sworn Regency:** Militaristic aristocracy and ground-drake tamers enforcing strict law, heavy taxes, and centralized order (`Crown`).
  - **The River-Weavers Guild:** Merchants, smugglers, and river-barons controlling trade routes, supply lines, and black markets (`Coin` / `Whisper`).
  - **The Cinder-Keepers:** Grassroots movement of smiths, peasants, and fire-mystics fighting noble monopolies and hoarding of sacred flame (`Devotion`).

---

## 4. Game Workflow (Startup to Gameplay Loop)

```text
[Startup Menu] -> [World Spawn] -> [Season Loop (5 AP)] -> [AI World Tick] -> [Next Season/Year]
```

## Phase 1 : Startup & Character Seed
1. **Language**: [1] English | [2] Português (BR) (loaded via locales/*.json).
2. **Age & Kingdom**: Select Age of Scales [y476] -> Valenreach
3. **Origin**: Pick a humble background (+1 to one starting stat + basic starter item).
4. **Spawn**: Randomly placed at age 10–13 in one of Valenreach's starting settlements.

## Phase 2 : Main CLI Interfaces & Action Loop (5AP p/season)
- [1] Profile: View Identity, Family, Physical/Political stats, Inventory, Learned Skills, and Faction/NPC Reputation (-5 to +5).
- [2] Actions (Costs 1–2 AP each):
  - Talk / Mingle (1 AP): Interact with NPCs in the current city—gather rumors, build relationships, train under mentors, or take contracts.
  - Train / Study (1 AP): Spend time at training yards, guilds, or temples to raise Physical/Political stats or unlock combat/intrigue Skills.
  - Income / Work (1–2 AP): Work local jobs, trade goods between cities, or invest Gold to open businesses/workshops for passive yearly income.
  - Explore / Hunt (2 AP): Enter nearby ruins, forests, or dragon lairs—triggering turn-based tactical combat (Strike, Guard, Skills, Flee).
  - Politics (1-2 AP): Bribe officials, spread rumors, lead rallies, or—once requirements are met—found a village, cult, or faction.
- [3] Map & Travel (1 AP): View Valenreach as an ASCII node-graph showing connected settlements, danger levels, and faction control; move to neighboring nodes.
- [4] End Season: Consumes remaining AP and advances the simulation.

## Phase 3 : End-of-Season Resolution
- Faction & NPC Turns: Every faction and major NPC calculates utility scores for available actions (taxing, raiding, trading, recruiting) and acts via Softmax distribution.
- World Propagation: City prosperity, danger levels, and faction control update dynamically; a concise event log summarizes major shifts in the realm.
- Aging & Milestones: Every 3 Seasons advances the character's Age +1 Year, unlocking age-gated opportunities (apprenticeships, adult contracts, marriages, faction leadership).

## Phase 4 : Inventory and Abilities
- Some abilities have the power to increase some attributes or concede powerfull skills.
- Some itens can also increase player attributes