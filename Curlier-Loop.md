# Curlier Loop

> **Status:** First-pass design proposal — high-level only. Each phase below is an initial sketch, not a full specification. Mechanics, numbers, and UI are all subject to change.

> **Relationship to the GDD:** This is an **alternative gameplay-loop proposal**, explored alongside the loop described in the [Game Design Document](Game-Design-Document) §02 (Outer / Middle / Inner loops). The GDD loop remains valid; the Curlier Loop is a parallel "what if" direction that reframes Voidwatch as a **space-mercenary** operation rather than a state space agency.

_[Game Design](Game-Design) → Gameplay Loop_

---

## Overview

The Curlier Loop structures play around **three phases**, each with its own genre touchstone, camera, and pace. The player runs a small mercenary outfit: they manage it from a home base, sail it through dangerous space sectors to fulfil contracts, and — when things get personal — send crew in on foot.

| Phase | Name | Inspiration | Camera / pace |
|-------|------|-------------|---------------|
| 1 | **The Hub** | Darkest Dungeon | Roster / management, time advances on action |
| 2 | **The Sector** | Mount & Blade map + FTL | Map exploration with fog of war |
| 3 | **The Boarding** | Signalis + XCOM | Turn-based tactical, atmospheric / horrific |

The three phases nest: the Hub sends you into a Sector; a Sector can pull you into a Boarding; resolving each step returns you up the chain.

```mermaid
flowchart LR
    A[Phase 1: The Hub] -->|Accept contract| B[Phase 2: The Sector]
    B -->|Board / explore / intrusion| C[Phase 3: The Boarding]
    C -->|Resolve encounter| B
    B -->|Contract resolved or failed| A
    A -->|Time keeps running| A
```

---

## Phase 1 — The Hub

![The Hub — mercenary station interior](images/curlier-loop-phase1-hub.png)

The Hub is the player's home base and the campaign's management layer. It plays like **Darkest Dungeon**: a roster of named crew, a set of facilities to invest in, and a constant low hum of financial pressure.

**The player is a mercenary company, not a government.** They take work from whoever pays.

### What the player does here

- **Accept faction contracts.** Contracts are offered by competing factions. Every contract has a reward, a **time limit**, and **consequences** — taking work for one faction shifts your standing with others. Reputation is a web, not a number.
- **Recruit crew.** Crew members are individuals with skills, traits, and limits. They are the resource that Phases 2 and 3 are built on.
- **Construct facilities.** Facilities provide passive bonuses — better repairs, training, medical care, intel, cheaper recruitment. They are long-term investments.
- **Buy ships & enhancements.** Acquire new hulls and bolt on upgrades. The ship is the vessel for Phase 2.

### The core tension: time and money

**Time only moves when the player acts.** Every meaningful action — accepting a contract, recruiting, building, buying — advances the clock. Because contracts carry deadlines, the player is constantly trading time against opportunity: prepare properly and risk a contract expiring, or launch under-equipped to make the window.

Income must be managed deliberately. Idle crew, facility upkeep, and ship maintenance all drain funds. A company that takes no contracts starves; a company that overcommits collapses.

```mermaid
flowchart TD
    Hub((The Hub))
    Hub --> Contracts[Accept faction contracts]
    Hub --> Recruit[Recruit crew]
    Hub --> Build[Construct facilities]
    Hub --> Ships[Buy ships and enhancements]
    Contracts -->|consumes time| Clock[/Time advances/]
    Recruit -->|consumes time| Clock
    Build -->|consumes time| Clock
    Ships -->|consumes time| Clock
    Clock --> Deadline{Contract deadline?}
    Deadline -->|expired| Penalty[Reputation and income loss]
    Deadline -->|still valid| Hub
    Contracts --> Consequence[Faction standing shifts]
```

---

## Phase 2 — The Sector

![The Sector — fog-of-war map exploration](images/curlier-loop-phase2-sector.png)

When the player commits to a contract, they take a **ship and a crew** into a space sector. This phase plays like the overworld map of **Mount & Blade**, but veiled by **fog of war** and textured with the event-driven uncertainty of **FTL**.

### The sector map

The sector is explored as a map. Locations, hazards, and other ships are hidden until scanned or reached. **Information is limited — and sometimes wrong.** Intel from the Hub or from contacts in the field can be incomplete, outdated, or a deliberate lie. The player plans around what they think is true.

### Contract archetypes

The contract accepted in Phase 1 defines the sector objective. First-pass archetypes:

- **Transport** — move cargo or a person safely from A to B.
- **Exploration** — chart an unknown region or locate a specific site.
- **Capture** — disable and seize a ship or asset.
- **Assassinate** — find and eliminate a target.
- **Buy** — reach a market and acquire something specific.
- **Collect** — gather a quantity of a resource or sample.

### Decisions, mystery, and risk

- **Crew and ship abilities shape the options.** A skilled navigator reveals more map; a strong sensor suite cuts through false intel; a weak hull narrows your choices.
- **Space mysteries** are a core flavour layer: derelicts, anomalous signals, silent wrecks, things that should not be where they are. They are encounters and atmosphere both — and the gateway into Phase 3.
- **Combat is auto-resolved** in this phase. The player positions, chooses engagements, and equips beforehand — they do not micro the fight itself.
- **You are a single ship.** There is no fleet to absorb mistakes. The central discipline of this phase is **not biting off more than you can chew** — knowing when to scan, when to run, and when a contract is not worth the hull.

```mermaid
flowchart TD
    Enter[Enter sector with ship and crew] --> Map[Fog-of-war sector map]
    Map --> Move[Move / scan / investigate]
    Move --> Reveal{Discovery}
    Reveal -->|Hostile ship| Combat[Auto-resolved combat]
    Reveal -->|Anomaly or signal| Mystery[Space mystery event]
    Reveal -->|Objective site| Boarding[Trigger Phase 3]
    Combat --> Outcome[Damage / loot / loss]
    Mystery --> Choice[Decision under limited info]
    Outcome --> Map
    Choice --> Map
    Boarding --> Map
    Map --> Done{Objective met?}
    Done -->|yes| Return[Return to Hub]
    Done -->|ship lost| Fail[Run-threatening failure]
```

---

## Phase 3 — The Boarding

![The Boarding — tactical squad in a derelict corridor](images/curlier-loop-phase3-boarding.png)

Some situations cannot be resolved from the bridge. When the player must **board another ship, explore a ruin, or confront something that has gotten inside their own ship**, the game drops into a turn-based tactical phase — a blend of **Signalis** (heavy atmosphere, retro-horror dread, cosmic mystery) and **XCOM** (deliberate, turn-based squad tactics).

### Sending in the crew

The player picks **up to 3 crew members** as fighters for the encounter. This is a real decision: the chosen crew bring their skills and weaknesses, and — crucially — they can be **hurt or lost**. Phase 3 is where the named individuals from the Hub stop being stats and start being stakes.

### Feel and focus

- **Atmosphere first.** Cramped corridors, failing lights, scarce information. Tension is built through what the player cannot see.
- **Cosmic mystery.** Phase 3 is where the deeper, stranger threads of the setting surface — discoveries here feed the campaign's larger questions.
- **Horror, dialled to the situation.** Not every boarding is a horror set-piece. Some are clean tactical jobs; others tip into the genuinely frightening, depending on what is aboard.
- **Turn-based and deliberate.** Positioning, line of sight, action economy. Every move is a commitment.

```mermaid
flowchart TD
    Trigger[Boarding / ruin / intrusion] --> Select[Select up to 3 crew fighters]
    Select --> Deploy[Deploy into the space]
    Deploy --> Turn[Turn-based tactical actions]
    Turn --> Event{Encounter}
    Event -->|Hostiles| Fight[XCOM-style combat]
    Event -->|Environment| Atmos[Atmosphere and dread events]
    Event -->|Discovery| Lore[Cosmic mystery clue]
    Fight --> Turn
    Atmos --> Turn
    Lore --> Turn
    Turn --> Resolve{Objective met or crew wiped?}
    Resolve -->|objective met| Extract[Extract crew and rewards]
    Resolve -->|crew lost| Casualties[Permanent crew loss]
    Extract --> Sector[Return to Phase 2]
    Casualties --> Sector
```

---

## Worked Example — The Cassiver Drift Survey

A single contract followed from start to finish, to show how the three phases interlock into one continuous system. This is an **Exploration** contract that goes **partly wrong** — the kind of near-miss the loop is designed to produce.

_Crew featured: **Cpt. Vance** (commander — leadership), **Lt. Chen** (technician — systems), **Sgt. Reed** (soldier — breaching)._

### Phase 1 — The Hub

**1. The contract arrives.**
The Halden Reach Consortium posts a survey contract: *chart the Cassiver Drift, an uncharted sector, and log anything of value.* The reward is modest; the deadline is 30 days.
> **Mechanics:** Contracts are offered by **factions**, each carrying a **reward** and a **time limit**. Accepting Halden Reach work nudges the player's standing **down** with the rival Free Captains — the **consequence web** is live before the player has left the dock.

**2. Reading the brief.**
The brief claims the Drift is "astrographically quiet — no known hazards, no traffic." It is a cheap contract because it looks safe.
> **Mechanics:** Intel starts here, and **intel can be wrong**. The player cannot verify the "quiet" claim from the Hub. The low reward is the game signalling: *cheap contracts are cheap for a reason.*

**3. Crewing and outfitting.**
The player assigns Vance, Chen, and Reed, and fits the ship with an upgraded **sensor suite** from the market — exploration leans on sensors.
> **Mechanics:** **Assign crew** and **buy ship enhancements**. The med-bay **facility** is noted — it will matter if anyone gets hurt. Every one of these actions **advances the clock**: outfitting alone burns 4 of the 30 days.

**4. The launch decision.**
The player could spend more days drilling the crew at the Barracks for a combat bonus, or launch now with 26 days of margin. They launch now.
> **Mechanics:** The **time-vs-readiness tension**. Preparation is real power, but the deadline is real too. Idle days would also drain **income** through upkeep — sitting still is never free.

### Phase 2 — The Sector

**5. Entering the Drift.**
The ship arrives. The sector map is almost entirely **fog of war** — only the entry point is known.
> **Mechanics:** Phase 2 begins with **ship + crew** on a **fog-of-war map**. The objective — *chart the region* — is the Exploration archetype: progress is measured in map revealed, not enemies destroyed.

**6. The intel was wrong.**
Chen's sensor sweep reveals what the brief denied: a slow-drifting **debris field** threading the entire Drift. Not "quiet" — cluttered and dangerous.
> **Mechanics:** **False intel** resolves into truth through play. Chen's technician skill plus the sensor enhancement surface it **early** — a worse-equipped crew would have learned it by colliding with it.

**7. A choice under pressure.**
Two routes onward: a long, safe arc around the debris (costs days), or a tight passage straight through (fast, risks the hull). The player threads the passage.
> **Mechanics:** **Decision under limited information** and **single-ship risk** — there is no second hull to absorb a mistake. The passage triggers an **auto-resolved** hazard check; the ship takes light hull damage. The player chose the risk and paid a small, known price.

**8. The discovery.**
Deep in the Drift, sensors catch a **space mystery**: a derelict vessel, generations old, fused to an asteroid — and it matches no registry. This is the contract's "anything of value."
> **Mechanics:** **Space mysteries** are the texture of Phase 2 and the **gateway into Phase 3**. The player could log the derelict from range and leave — the contract is already satisfied — or board it for the real prize. Curiosity, and the thin reward, push them aboard.

### Phase 3 — The Boarding

**9. Choosing the boarding team.**
The player sends all three: Reed (breaching), Chen (systems), Vance (lead).
> **Mechanics:** **Select up to 3 crew.** These named people now carry **stakes** — they can be hurt or lost. The view drops to **turn-based tactical**.

**10. Into the derelict.**
The lights are dead. The team advances room by room on the action economy — flashlights, line of sight, scarce information.
> **Mechanics:** **Turn-based tactics** and **atmosphere-first** design. No enemy need be present; the tension is in what the dark withholds.

**11. The complication.**
Chen forces a sealed bay to reach the ship's core data. A pressure fault blows the hatch — Chen is **injured**, and the team is split for several turns.
> **Mechanics:** The **near-miss**. Not a combat loss — an environmental consequence of a reasonable action. The injury is **persistent**: Chen will need med-bay time back at the Hub.

**12. The cosmic-mystery clue.**
Vance recovers a fragment of the core log. It decodes partially — enough to confirm the derelict pre-dates human registry, and to raise a question the contract never asked.
> **Mechanics:** Phase 3 is where the **deeper threads** surface. The clue is a reward in its own right — campaign knowledge, not cash.

**13. Extraction.**
The player pulls the team out rather than pressing deeper for more salvage. Reed carries Chen.
> **Mechanics:** **Knowing when to stop.** Pressing on risked turning an injury into a death — a **permanent crew loss**. The player banks a partial haul and leaves.

### Resolution & Consequences

**14. Back up the chain.**
The team returns to the ship (Phase 2), clears the Drift, and flies home (Phase 1).

**15. Settling the contract.**

- The survey is delivered **on time** — full reward, plus a salvage bonus for the derelict.
- **Reputation** rises with Halden Reach and has **fallen** with the Free Captains.
- **Income:** the reward clears upkeep and hull repairs with a thin surplus — a typically tight margin.
- Chen is **out of action**, occupying the med-bay for several days — days the next contract's clock will feel.
- The decoded fragment is logged as a **campaign thread** the player may choose to chase later.

> **The loop closes.** A "successful" contract still cost a hull dent, an injured crew member, and ground lost with a faction — while opening a mystery worth more than the fee. That ledger of gain against cost, contract after contract, *is* the Curlier Loop.

### Mechanics covered by this example

| Phase | Mechanics demonstrated |
|-------|------------------------|
| **Hub** | Faction contracts · consequence web · deadlines · crew assignment · ship enhancements · facilities (med-bay) · time-advances-on-action · income & upkeep |
| **Sector** | Fog of war · Exploration archetype · false / limited intel · crew & ship abilities · decision under uncertainty · auto-resolved hazard · single-ship risk · space mystery |
| **Boarding** | 3-crew selection · turn-based tactics · atmosphere · environmental complication · persistent injury · cosmic-mystery clue · knowing when to extract |

---

## Open threads

To be resolved in later passes:

- How meta-progression carries between runs (crew, ships, reputation, intel).
- Failure states — what ends a run, and what is permanent.
- The faction-standing model: how consequences propagate across the web.
- How "wrong information" is generated and surfaced fairly to the player.
- Triggers and rules that decide when Phase 2 escalates into Phase 3.
- How this loop reconciles with — or replaces — the GDD §02 loop.

---

_See also: [Game Design](Game-Design) · [Game Design Document](Game-Design-Document)_
