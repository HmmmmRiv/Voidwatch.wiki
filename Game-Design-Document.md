# VOIDWATCH

**A Solar System Mission Planner & Survival Roguelike**

| | |
|---|---|
| **Version** | 0.1 — Concept Draft |
| **Status** | Pre-production |
| **Date** | April 2026 |
| **Genre** | Strategy / Roguelike / Sci-Fi Simulation |

> *"In the entirety of the universe, either someone is out there and we don't know — or there is no one, and we are alone in this vastness. Both possibilities are terrifying."*

---

## Table of Contents

1. [Vision & Pillars](#01--vision--pillars)
2. [Gameplay Systems](#02--gameplay-systems)
3. [Budget & Economy](#03--budget--economy)
4. [Exploration & Discovery](#04--exploration--discovery)
5. [Narrative & Endings](#05--narrative--endings)
6. [Technical Direction](#06--technical-direction)
7. [Tone & Feel](#07--tone--feel)

---

## 01 — Vision & Pillars

*What this game is, and why it matters*

### 1. Vision Statement

Voidwatch is a realistic solar system mission planner and management roguelike where the player acts as a mission architect — planning, funding, and executing space exploration campaigns. The game is grounded in real orbital mechanics, driven by a layered narrative, and haunted by the possibility that humanity is not alone.

The player wins by saving humanity. They lose by bankruptcy, catastrophic failure, or something they never saw coming. Every run teaches them something real about space.

### 1.1 Design Pillars

> **PILLAR 1 — CURIOSITY IS REWARDED**
> The player who follows every thread, chases every anomaly, and explores beyond their contracts will unlock a deeper, darker, richer version of the game.

> **PILLAR 2 — PHYSICS TEACHES THE PLAYER**
> Orbital mechanics, delta-v budgets, launch windows, and gravity assists are not obstacles — they are the game's core language. Understanding them is the skill progression.

> **PILLAR 3 — COMMITMENT HAS WEIGHT**
> Bidding a budget before knowing the full cost, launching a probe you cannot recall, signing a contract for a mission you haven't fully planned — every decision is permanent. Space does not forgive.

> **PILLAR 4 — THE UNIVERSE IS INDIFFERENT — OR IS IT?**
> Strange signals, perfect geometric debris fields, probes that go dark one by one. The game never tells you what it means. You have to decide.

> **PILLAR 5 — ENDINGS ARE VERDICTS, NOT REWARDS**
> There is no Good Ending label. The universe reflects back what you chose across the entire run. The civilization ending, the wormhole ending, the colony ending — each is a mirror.

### 1.2 High Concept

You are the director of humanity's last great space agency. Earth is deteriorating. Resources are thinning. Governments are fractured. You have a budget, a team, and a solar system full of unknowns.

Plan missions. Bid on contracts. Launch probes. Discover anomalies. Manage your solvency. And try not to notice that something, somewhere out there, has been noticing you back.

---

## 02 — Gameplay Systems

*How the game works, loop by loop*

### 2. Core Gameplay Loop

The game operates across three nested loops, each with its own rhythm and emotional register.

### 2.1 The Outer Loop — Campaign

This is the run. The player manages a space agency across years of in-game time, pursuing contracts, making discoveries, and trying to stay financially solvent. The run ends in one of three ways:

- **Bankruptcy:** debt exceeds the agency's recovery threshold. Game over — new run begins.
- **Catastrophic failure:** a mission-critical event destroys the agency's credibility. Rare, dramatic, always the player's fault in retrospect.
- **Endgame:** the player reaches one of the multiple narrative endings described in Section 5.

Each run carries meta-progression: discovered anomaly locations are logged in a persistent codex, one unlocked technology persists, and the player's reputation score influences starting contract quality on the next run.

### 2.2 The Middle Loop — Mission Cycle

Within each campaign, the player executes individual missions. Each mission follows this structure:

1. **Contract arrival:** a mission objective is offered with a deadline and a reward value.
2. **Budget bid:** the player estimates their total mission cost before planning. This bid is binding — the player can exceed it (going red) but at reputation cost.
3. **Planning phase:** God-view of the solar system. The player designs trajectories, selects hardware, calculates launch windows, and reviews delta-v margins.
4. **Launch commit:** once launched, the mission is live. No recall.
5. **Cruise phase:** time-compressed. The spacecraft follows its trajectory. Anomalies, events, and system failures can interrupt.
6. **Arrival sequence:** the player executes pre-programmed maneuvers — orbital insertion, flyby, landing — as a focused active moment.
7. **Outcome and discovery:** objectives are scored, science data is collected, and sometimes something unexpected is found.

### 2.3 The Inner Loop — Planning & Physics

The planning phase is where the game's intellectual depth lives. The player works with:

- **Orbital mechanics:** Keplerian trajectories rendered in 3D. The player places maneuver nodes and observes trajectory changes in real time.
- **Delta-v budget:** every spacecraft has a fuel reserve expressed in delta-v (meters per second of velocity change). Every burn costs delta-v. Running out means mission failure.
- **Launch windows:** orbital alignment between Earth and target body. Miss the window, wait months or years.
- **Gravity assists:** fly close to a planet to steal velocity for free. Dramatically extends range but requires precise timing.
- **Hohmann transfers:** the most fuel-efficient two-burn path between orbits. The game teaches this by making it the obvious correct choice.

> **DESIGN NOTE**
> The player does not need to understand the physics before playing. They learn it by playing. The game surfaces just enough feedback that the player feels competent, not confused.

### 2.4 Time Compression

Most missions involve weeks or months of cruise phase. The game uses aggressive time compression (up to 10,000x speed) with meaningful interruption events. The rhythm this creates — burst of planning, quiet drift, tense arrival — mirrors the actual emotional texture of real mission control.

Time compression automatically pauses when an event requires player input: a system anomaly, an unexpected signal, a discovered object, or an arrival burn window opening.

---

## 03 — Budget & Economy

*The commitment system that makes everything matter*

### 3. The Budget Bidding System

Before the player can plan a mission in detail, they must submit a budget bid. This bid represents the agency's promise to execute the mission within a cost estimate. It is the game's primary source of tension.

### 3.1 How Bidding Works

1. A contract arrives describing the objective and the reward (e.g., *"Orbital survey of Venus — reward: $340M"*).
2. The player submits their budget estimate before opening the planning interface.
3. The planning interface opens. The player builds the mission.
4. Running costs accumulate: spacecraft manufacturing, fuel, tracking time, staff hours.
5. If total cost exceeds the bid: the agency goes into deficit on this mission. Reputation decreases. Interest accrues.
6. If total cost is under the bid: surplus becomes agency operating capital.

### 3.2 Why This Is Interesting

The bid is made under genuine uncertainty. Early in the game, the player does not know how much a Mars orbit insertion costs. They guess. They learn. Over runs, their estimates tighten.

This creates a natural skill progression that feels earned: not "I unlocked the budget skill," but "I actually understand now why that mission costs what it costs." The game teaches orbital economics through consequence.

### 3.3 Financial Failure and Roguelike Reset

Going into the red is not instant death. It is pressure. The player can recover from a single bad mission. They cannot recover from a pattern of poor estimation, overambitious commitments, and compounding debt.

When debt exceeds the recovery threshold — a value that scales with run length and meta-progression — the agency is liquidated. The run ends. A new run begins.

The new run is not a restart from zero. The player retains:

- **The anomaly codex:** locations of discovered objects and signals from previous runs.
- **One technology unlock:** chosen at run-end from a list of what was researched.
- **Reputation modifier:** a starting boost or penalty based on the previous run's performance.

This means each run is a more knowledgeable version of the last. The player gets better at the physics, better at the bids, and more aware of what the solar system is hiding.

---

## 04 — Exploration & Discovery

*The contract path, and what lies beyond it*

### 4. The Two-Track Discovery System

The game has two distinct modes of progression running simultaneously. They use different emotional registers and reward different player behaviors.

### 4.1 Contract Track — Directed Progress

Contracts drive the story forward. They arrive from governments, research institutions, and private entities. Each contract is a structured objective with a reward, a deadline, and hidden potential to unlock the next contract in a chain.

The contract chain is the game's narrative spine. It escalates naturally:

- **Early contracts:** Low Earth Orbit insertion. Satellite deployment. Basic Earth observation.
- **Mid contracts:** Lunar surface operations. Mars atmospheric sampling. Asteroid interception.
- **Late contracts:** Jovian system survey. Titan landing. Deep space relay network.
- **Endgame contracts:** triggered by accumulated discoveries. Colony ship logistics. Wormhole reconnaissance.

Each contract completion can generate follow-up contracts based on what was discovered. The methane signature on Mars generates *"Investigate methane source — deploy surface lander near Olympus Mons."* The lander generates *"Subsurface anomaly detected — drill probe mission."* This chain eventually leads to Europa, and Europa opens the outer solar system.

### 4.2 Freeform Track — Undirected Discovery

Beyond contracts, the solar system contains objects and phenomena that exist with no associated mission. They generate no immediate reward. They are found by going places contracts don't send you.

Freeform discoveries provide things that cannot be bought: rare technology fragments, lore codex entries, and the deepest narrative threads. The player who only follows contracts has a complete game. The player who wanders has a richer one.

Examples of freeform discoveries:

- A gravitational anomaly near the outer asteroid belt. No explanation. Consistent across runs.
- A geometric debris field between Jupiter and Saturn that is too regular to be natural.
- A communication relay deployed in a previous mission that receives an unprompted, structured signal — 47 years after humanity's Voyager golden record was launched.
- A region of space where instruments behave incorrectly in a consistent, non-random pattern.

> **DESIGN NOTE**
> Every freeform anomaly must be explainable as natural space phenomena. The game never confirms or denies what they mean. The player builds the picture alone.

### 4.3 The Progression Ladder

The solar system unlocks progressively. The player does not start with a map of all destinations. New targets become reachable as the player develops the technology and knowledge to reach them.

| Tier | Destinations | Core concept learned | Hidden layer |
|------|--------------|---------------------|--------------|
| **1 — Near Earth** | LEO, GEO, Moon | Orbital insertion, delta-v | Old debris field (too orderly) |
| **2 — Inner System** | Venus, Mars, asteroid belt | Launch windows, Hohmann | Mars methane chain begins |
| **3 — Outer System** | Jupiter, Saturn, Titan, Europa | Gravity assists, radiation | Signal received. Probe 7 dark. |
| **4 — Deep Space** | Uranus, Neptune, Kuiper belt | Multi-body trajectories, comms delay | Silence is not natural |
| **5 — Beyond** | Anomalies, wormhole, endgame | Everything. And questions. | **Don't look further.** |

---

## 05 — Narrative & Endings

*The universe reflects back what you chose*

### 5. Narrative Architecture

Voidwatch has no cutscenes. No dialogue trees. No narrator. The story is told entirely through mission briefs, anomaly descriptions, codex entries, and the consequences of player decisions. The player constructs the narrative from fragments.

Two narrative threads run simultaneously throughout the game. One is visible. One is not.

### 5.1 The Visible Thread — Earth is Dying

Early game, the tone is professional. Contracts are scientific, commercial, exploratory. But over time, the mission briefs change. Resource depletion accelerators. Climate thresholds crossed. Government contracts shift from "explore" to "evaluate habitability elsewhere." The player builds the picture without a single line of exposition. By mid-game, the weight of what humanity faces is clear, even though nothing has been stated directly.

This visible thread creates the game's stakes. It explains why every mission matters. It makes the budget system feel meaningful. The player is not playing a space simulator. They are playing humanity's last card.

### 5.2 The Hidden Thread — Something is Watching

From the very first mission, something else is happening. It is not announced. It has no UI indicator. It will not be confirmed until the player earns the confirmation, and even then, it will not be explained.

The hidden thread works by planting deniable anomalies throughout every tier of exploration. Each anomaly can be rationalized as natural phenomena. But the pattern, accumulated across an entire run, cannot be rationalized. And on a second run, knowing what to look for, the player sees it from the start.

Key hidden thread events, in rough chronological order:

- **Tier 1:** A debris field near L4 that is slightly too regular. No contract. No flag. Just there.
- **Tier 1-2:** Communication relay deployed near Jupiter begins receiving a structured signal. The signal is dated to 1977 — a response to the Voyager golden record. 47 years later. The signal contains one thing: a mathematically precise description of our solar system, with Earth marked.
- **Tier 2:** On Mars, the methane anomaly contract chain eventually reveals a subsurface structure. Not geological. Manufactured. Ancient beyond dating. The game does not say by whom.
- **Tier 3:** Probes begin going dark. Not malfunctioning — dark. In order of distance from Earth. Working inward.
- **Tier 4:** The player deploys a deep-space signal scanner. The universe should be noisy with electromagnetic signals from millions of potential civilizations across billions of years. It is completely silent. Not naturally silent. Mathematically, impossibly silent. Something is suppressing every signal before it propagates — and has been since before humanity existed.
- **Tier 4:** In the Kuiper belt, the player can find the debris of a civilization that preceded humanity. Their technology is recognizable — we would have built the same things. One transmission survives, corrupted except for three decoded words: *"don't look further."*
- **Tier 5:** The entity — if it is an entity — makes its decision. The nature of that decision depends on what the player has done across the entire run.

### 5.3 The Entity — Observation and Verdict

The hidden civilization does not have a name in the game. It does not have a visual design. It will never be shown. What the player knows about it is only what can be inferred from its behavior:

- It has been aware of humanity for at least 47 years, possibly much longer.
- It has been watching the player's agency specifically — every mission, every decision, every choice about who benefits from what was discovered.
- It is capable of suppressing signals on a cosmic scale.
- It can reach probes in the outer solar system.
- It has not acted yet. It is deciding.

Its verdict is not based on the player's intentions. It is based on observed behavior: Did you share technology or hoard it? Did you save everyone the colony ships could carry, or did financial pressure mean only the wealthy had seats? Did you pursue the wormhole for all of humanity or for survival of the agency? The entity has been watching all of it.

> **DESIGN PRINCIPLE**
> The entity's decision is a moral verdict on the player's run — not a challenge to overcome, but a consequence to receive. The player earned their ending across the entire campaign.

### 6. The Endings

There are no "Good" or "Bad" labels on endings. Each ending is a state of the world resulting from the player's accumulated choices. The game presents them without editorializing.

All endings require that the player has survived financially — reached the endgame threshold without going bankrupt. Financial failure always produces the same outcome: a new run.

### 6.1 The Colony Ending — Survival

**Trigger:** Earth's habitability index drops below the critical threshold. An emergency contract arrives: coordinate the largest logistical operation in human history. Fill colony ships. Launch. Find somewhere to go.

This is the "safe" human answer. It is not a happy ending. It is a continuation. The question the game leaves hanging: who got a seat? The player's budget decisions across the entire run determined the colony ship capacity. The player's reputation determined which contracts offered better terms. Someone didn't make it. The ending doesn't say who.

The entity's response to this ending depends on what it observed. In most variations, it does nothing. Humanity leaves. Whether that is mercy, indifference, or something else is not stated.

**Post-credits:** a single line of text. *"Colony Ship Ares — Year 47. All well. We are not alone out here. They seem friendly."* The ship never transmits again.

### 6.2 The Wormhole Ending — Transcendence

**Trigger:** the player must have explored extensively enough to discover the wormhole anomaly in deep space — a freeform discovery unavailable to players who only follow contracts. They must then commission and complete a reconnaissance mission.

The wormhole leads somewhere. The recon mission returns data. The technology it implies is real, functional, and transformative. The player then makes a choice: share this with all of humanity, or use it exclusively.

**If shared:** Earth's crisis becomes solvable. Everyone goes. This is the most hopeful ending — and it requires the most curiosity, the most risk, the most time spent wandering beyond the contract path. The most hopeful outcome is earned by wonder.

The entity's response: silence. Prolonged, complete silence. The player does not know if this is approval or if something worse is being prepared. The game ends before the silence breaks.

**If not shared:** see the grey branch in 6.3.

### 6.3 The Civilization Ending — Contact

**Trigger:** the hidden thread reaches its conclusion. The entity makes contact. Not hostile, not welcoming — informational. They offer something. The player must decide what to do with it.

This ending branches more than any other, and every branch is morally ambiguous:

- **Accept and share broadly:** humanity is changed. Not saved in a clean sense. Changed. The entity does not explain what they are offering or why. The civilization that emerges from contact is not quite the one that existed before. You made this choice for everyone.
- **Accept and restrict access:** only those with resources, influence, or proximity to the agency benefit. Humanity survives, technically. But the player has defined what humanity is now — and the game lets that land without comment.
- **Refuse:** the entity withdraws. No hostility. No further contact. Earth continues on its trajectory. The player chose to face the end on humanity's own terms. The game doesn't say if that was brave or foolish.
- **Ignore:** possible only if the player never engaged with the hidden thread. The entity makes its decision anyway, based entirely on observed behavior. The player receives an ending they didn't choose. This is the intended experience for first-time players.

> **THE DARKEST BRANCH**
> The entity decides to do nothing. Not hostility, not help — just withdrawal. Humanity is left entirely alone with its own ending. You never know if that was mercy or if they simply concluded we weren't worth the cost of intervention.

### 6.4 The Silence Ending — What We Earned

This ending is only accessible if the player discovered the dead civilization in the Kuiper belt, decoded *"don't look further,"* and then continued looking anyway.

The player finds what the previous civilization found. The game does not show it. The screen goes dark. One line of text: *"Signal transmission terminated. Source: unknown. Duration: 0.003 seconds. Estimated range of effect: 1 AU."*

No further text. No credits. The main menu reloads. A new run can begin.

Whether this is a death, a transformation, a warning, or something else entirely is never explained. The player who reached this ending did so by choosing curiosity over caution, repeatedly, across the entire game. The game does not judge that choice. It simply shows the consequence.

---

## 06 — Technical Direction

*What needs to be built*

### 7. Technical Architecture

Voidwatch is built on a custom 3D engine already in development by the team. The engine handles rendering; the following systems require new development.

### 7.1 Orbital Simulation

The simulation layer computes spacecraft and planetary positions using Keplerian orbital mechanics for predictive trajectories, with N-body perturbation applied selectively for anomaly gameplay.

- Each celestial body is defined by six Keplerian elements: semi-major axis, eccentricity, inclination, longitude of ascending node, argument of periapsis, and mean anomaly.
- Spacecraft trajectories are computed as conic sections (ellipses, hyperbolas, parabolas) with maneuver nodes applied as instantaneous velocity changes.
- Transfer computation: Hohmann transfers and bi-elliptic transfers are calculated analytically. Gravity assists use patched conic approximations.
- Time propagation: the simulation runs at variable speed. At maximum compression (10,000x), 1 second of real time = 2.7 in-game hours.

### 7.2 Scale Management

The solar system operates at scales that break standard floating-point precision. A spacecraft near Earth and the Sun in the same scene requires coordinates spanning 150 billion meters.

- **Camera-relative coordinate system:** all positions are stored as double-precision values but rendered relative to the camera's current position in single-precision to avoid z-fighting and precision artifacts.
- **Logarithmic zoom:** the UI implements a seamless zoom from planetary surface level to full solar system view, with level-of-detail transitions at defined scale thresholds.
- **Trajectory rendering:** orbital paths are rendered as 3D curves updated each simulation tick, with a forward-projection line extending from the current spacecraft position.

### 7.3 The Anomaly System

Anomalies are game objects with two states: natural-explanation state (visible to all players) and confirmed state (visible only after specific conditions are met). The system is designed so that no anomaly looks like a UI element — everything looks like science data.

### 7.4 Spacecraft Designer

A modular assembly interface where the player selects components from an unlockable catalog. Each component has mass, power draw, and functional properties. The system computes the Tsiolkovsky rocket equation automatically to display delta-v margins as the player builds.

---

## 07 — Tone & Feel

*What it should feel like to play*

### 8. Tone

Voidwatch is not a dark game. It is a quiet game. There is a difference.

The aesthetic register is scientific restraint. Mission briefs read like actual mission documentation. Anomaly descriptions use the language of instrument readings, not the language of horror. The terrifying things in this game are terrifying because they are described neutrally, the way a geologist describes an unusual rock formation — and then you realize what you're looking at.

The emotional arc of a full run should feel like: **competence → expansion → unease → awe → consequence.** Not fear. Consequence. There is a significant difference.

### 8.1 Reference Points

- **Gameplay feel:** Kerbal Space Program (orbital mechanics intuition), FTL (run structure and tension), Into the Breach (decision weight with perfect information).
- **Narrative feel:** Arrival (first contact without sensationalism), Annihilation (something wrong that you cannot name), The Martian (competence under pressure, real physics as drama).
- **Tonal register:** the mission logs of real deep space probes. Voyager telemetry. Cassini final transmissions. Things that are factual and therefore devastating.

### 8.2 What This Game Should Never Be

- Jump scares, monster reveals, or anything that makes the alien threat feel like a game mechanic to defeat.
- Exposition dumps. The player earns every piece of information.
- A happy ending labeled as such. The endings are states of the world. The player decides what they mean.
- Easy. Challenging without being unfair. The physics is real. The budget is real. The consequences are real.

---

*— End of Document v0.1 —*
