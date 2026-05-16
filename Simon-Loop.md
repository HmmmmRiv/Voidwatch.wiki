# VOIDWATCH — Gameplay Plan

**Core gameplay loop design document**

| | |
|---|---|
| **Current version** | 0.1 |
| **Status** | Initial draft |
| **Parent document** | voidwatch_gdd.md (v0.1) |
| **Last updated** | April 2026 |

---

## Changelog

### v0.1 — April 2026
- First draft of the document
- Definition of the complete loop: call for bids → preparation → travel → POI exploration → return
- Three temporal resources system (fuel, energy, life-support consumables)
- Player-side free-pricing bidding system
- Main camera in Signalis/Aliens DD style with vicinity map overlay
- Ship configuration via module selection (no physical reconfiguration)
- Definition of two POI types: physical exploration and observational phenomenon
- Confirmation of the rogue-lite model (persistence between runs, no full reset)
- Three types of mission failure: partial, total, voluntary abort
- Open list of phenomenon POI types to be detailed later

---

## Table of Contents

1. [Core principles](#1-core-principles)
2. [Phase 1 — Call for bids and acceptance](#2-phase-1--call-for-bids-and-acceptance)
3. [Phase 2 — Mission preparation](#3-phase-2--mission-preparation)
4. [Phase 3 — Travel within the vicinity](#4-phase-3--travel-within-the-vicinity)
5. [Phase 4 — Physical POI exploration](#5-phase-4--physical-poi-exploration)
6. [Phase 5 — Interaction with a phenomenon POI](#6-phase-5--interaction-with-a-phenomenon-poi)
7. [Phase 6 — Return and debriefing](#7-phase-6--return-and-debriefing)
8. [Resource system](#8-resource-system)
9. [Failures and consequences](#9-failures-and-consequences)
10. [Open questions](#10-open-questions)

---

## 1. Core principles

### 1.1 Unified camera view

The entire active mission phase (from launch to return) uses the **same camera view**:

- **Main view**: ship interior, fixed camera per compartment, Signalis / Aliens: Dark Descent style. Isometric or slightly tilted top-down view. The camera changes compartment when the crew changes compartment.
- **Permanent overlay**: a panel displayed at the bottom or side of the screen showing the vicinity mini-map in real time. The player sees what the ship's scanners detect (active fog of war).
- **Full-screen map**: the player can zoom in or switch to full-screen on the vicinity map when planning a movement or analyzing the environment.

This camera unification allows complete emotional continuity: no mode transition between travel and POI exploration. When the crew disembarks into a POI, the camera follows naturally.

### 1.2 Rogue-lite model

Voidwatch is not a strict rogue-like. Persistence between missions is strong:

- The space station persists with its upgrades.
- The codex and discoveries persist.
- The agency's funds persist (except in cases of total bankruptcy).
- Surviving crew persists and retains their experience.
- Unlocked technologies persist.

Failure of an individual mission, even catastrophic, never resets the game. The player loses a ship, a crew, some budget — but they can always prepare the next mission with what remains. Only total agency bankruptcy represents a possible end-of-game, and even this mechanic remains to be refined to offer recovery paths.

### 1.3 One mission loop, six phases

Each mission follows the same structural cycle, regardless of narrative variations:

1. **Call for bids** — the company proposes, the player submits a price.
2. **Preparation** — selection of ship, modules, crew, loadout.
3. **Travel** — movement within the vicinity, free exploration, events.
4. **POI exploration** — physical (disembarking) or phenomenon (observation).
5. **Return** — return journey, sometimes under pressure.
6. **Debriefing** — outcome calculation, payment, consequences.

The overall pace of a complete mission is designed to fit within a reasonable play session (estimate: 45 minutes to 1h30 depending on the exploration depth chosen by the player).

---

## 2. Phase 1 — Call for bids and acceptance

### 2.1 Receiving a contract

From the space station, the player browses available contracts. Each contract displays:

- **The objective**: the nature of the mission (e.g., "Data recovery from the wreck of the *Helios IX*").
- **The location**: a vicinity of the solar system (e.g., "Outer asteroid belt, sector 14").
- **Preliminary information**: what the company already knows about the target and the area. Often partial, sometimes misleading (the company may not disclose everything), sometimes absent.
- **Deadline**: a time limit to deliver the result (in in-game days or weeks).

The company offering the contract **does not set a price**. It awaits an offer from the player.

### 2.2 The bidding system

The player submits the price at which they agree to carry out the mission. This is the amount the company will pay upon success.

**Before submitting their offer, the player can consult:**

- Their inventory of available modules and equipment.
- The state of their ships in the hangar.
- Available crew and their physical/psychological state.
- Codex data on the targeted region (previous missions, known anomalies).
- The estimated cost of major items (fuel to reach the area, standard crew salaries, expected wear and tear).

**The player cannot consult:**

- The exact contents of POIs within the vicinity (unless previously discovered in a prior mission).
- Random events that will occur en route.
- Mechanical contingencies (degradations, failures, encounters).

### 2.3 Consequences of the submitted price

The submitted price is automatically accepted by the company (no simulated competitors in v0.1). The mission can begin.

At the end of the mission, the submitted price is compared to actual costs:

- **Submitted price > actual costs**: profit for the agency. The player estimated well or protected themselves.
- **Submitted price = actual costs**: break-even operation. Mission completed at equilibrium.
- **Submitted price < actual costs**: net loss for the agency. Mission completed at a loss.

This mechanic is the main source of economic tension in the game. Submitting too low a price to win the contract (rationally short-sighted) can lead to repeated losses. Submitting too high a price might make the mission seem absurd and, eventually (potential mechanic to be confirmed in v0.2), degrade reputation with companies.

> **Design note**
> The absence of simulated competitors in v0.1 simplifies implementation. A v0.2 evolution could introduce competitors who also bid, creating genuine auction tension. To be discussed depending on scope.

---

## 3. Phase 2 — Mission preparation

Once the contract is accepted, the player configures their expedition from the station.

### 3.1 Ship selection

In v0.1, the player has a single ship chassis. Physical configuration (compartment layout) is not modifiable — this is an assumed scope choice for this version. Future evolutions (alternative physical configurations, multiple chassis) are possible but outside v0.1.

### 3.2 Module selection

The player chooses the modules to bring on the mission. Each module occupies a slot and has a cost (in energy, mass, or both). Modules are divided into categories:

- **Propulsion modules**: improve fuel efficiency, speed, maneuverability.
- **Life-support modules**: improve consumption of vital consumables, recycling, endurance.
- **Scanner modules**: extend detection range, reveal more information about distant POIs.
- **Medical and comfort modules**: improve psychological recovery, physical health of the crew during travel.
- **Workshop modules**: enable crafting of items during travel (consumables, repair kits, equipment).
- **Storage modules**: increase cargo capacity to bring back materials from POIs.
- **Resistance modules**: armor, radiation protection, thermal insulation for extreme environments.

The player makes trade-offs based on the mission. An expedition to Mercury prioritizes thermal insulation. A long expedition prioritizes life support. A recovery expedition prioritizes storage.

### 3.3 Crew selection

The player chooses the crew members who go on the mission, from the personnel available at the station. Each member has:

- One or more **roles** (pilot, engineer, medic, scientist, EVA operator).
- A current **physical state** (health, fatigue, cumulative radiation exposure).
- A current **psychological state** (stress, past trauma, relationships with other members).
- **Experience** accumulated from previous missions (skills improved over time).

The crew size is limited by the ship. In v0.1, the working hypothesis is a maximum of four members per mission, to be adjusted after prototyping.

### 3.4 Initial loadout

The player defines what is loaded at departure: rations, vital consumables, medical kits, tools, EVA equipment, weapons if applicable. Every loadout consumes budget and space.

> **Open question**
> Should there be a system of pre-saved loadout "templates" for recurring mission types, or does each mission require manual reloading? To be decided based on prototyping feedback.

### 3.5 Validation and launch

Once all choices are made, the player validates the mission. The ship leaves the station. The travel phase begins.

---

## 4. Phase 3 — Travel within the vicinity

### 4.1 The time unit system

Time during a mission is measured in **time units** (TU). One TU represents an abstract duration (to be calibrated through prototyping, hypothesis: 1 TU ≈ 1 fictional hour of in-game time).

**Time is consumed primarily by two actions:**

- **Movement**: each distance traveled by the ship consumes a number of TUs proportional to the distance. Working hypothesis: 10,000 km = 1 TU.
- **Voluntary waiting**: the player can choose to wait in place for X TUs.

**While time advances, all crew activities progress in parallel:**

- Ongoing crafts (a bandage that takes 5 TU is completed after 5 TU, regardless of whether the ship moved or not).
- Crew care and rest.
- Ongoing repairs.
- Research and analysis on collected data.

Travel is never wasted time: it is always a productive window that the player manages actively.

### 4.2 The vicinity map

The mission vicinity is a delimited, semi-procedural spatial area. The player knows from the start:

- The overall structure of the region (presence of asteroids, dwarf planets, debris bands, notable phenomena).
- The major POIs detected by the station's long-range scanners before departure.

The player does not know:

- Minor POIs (revealed by approaching within the ship's scanner range).
- Ongoing movements of mobile objects (orbiting asteroids, drifting debris).
- The actual contents of POIs (revealed only through exploration).

Mobile elements are only visible within scanner range. Outside this range, they exist in the simulation but are invisible to the player. This creates a dynamic fog of war.

### 4.3 Physics of mobile elements

Standard objects in the vicinity (asteroids, moons, debris) follow simplified real physics. They have orbits, velocities, trajectories. This physics:

- Gives a sense of a living world independent of the player.
- Creates **windows of opportunity**: a POI may be more accessible at certain times (orbital alignment, momentary proximity).
- Creates **passive threats**: an asteroid may cross the ship's position, forcing an evasion or movement.

### 4.4 Movement mechanics

Ship movement within the vicinity is inspired by Mass Effect 2 (space map), but with the ship's interior view always simultaneously visible.

The player opens the vicinity map (full-screen or via the overlay), selects a destination, and the ship heads there automatically. During the trip:

- Time advances TU by TU.
- The crew continues their activities inside (the player can switch attention to the interior view at any time).
- Resources are consumed (see Section 8).
- Events may trigger (see Section 4.6).

**The trip is automatically interrupted if:**

- An event requires the player's attention (encounter, anomaly, failure).
- A crew member completes a critical action requiring a decision.
- A critical resource drops below an alert threshold.
- The player interrupts it manually.

### 4.5 Docking at a POI

When the ship reaches a physical POI, docking is not instantaneous. The player must:

- Choose an approach point (main airlock, secondary airlock, existing hull breach, open surface).
- Perform an approach maneuver (consumes time and a bit of fine-tuned fuel).
- Stabilize relative position.

This maneuver is not a precision mini-game (trajectory calculation), but it takes into account the physical nature of docking: a mobile POI (drifting wreck) is more complex to dock with than a stationary POI (anchored station). The player may lose additional TUs in case of poor positioning.

### 4.6 Travel events

During movement phases, events may occur. They are designed to break monotony and create management dilemmas. Some examples (non-exhaustive list, to be expanded in v0.2):

- **Detection of a minor signal**: an unforeseen POI is spotted nearby. Detour possible.
- **Technical failure**: a system degrades, requires intervention.
- **Radiation storm**: opportunity to take shelter or continue while accumulating damage.
- **Crew conflict**: tension between two members, intervention requested.
- **Collision-bound asteroid**: trajectory to be modified urgently.
- **Chance discovery**: the crew spots something strange through a porthole.

The player decides each time: intervene, ignore, deviate, wait. No universal right answer.

### 4.7 Crew activities during travel

The crew can perform productive actions during travel. Some activity types:

- **Crafting**: fabricating useful items (medical kits, ammunition if applicable, replacement equipment, consumables). Requires a workshop module and raw materials.
- **Rest**: recovering from fatigue and stress.
- **Care**: a medic can treat the injured or monitor a psychological state.
- **Analysis**: a scientist can process collected data (codex, ongoing research).
- **Maintenance**: an engineer can preventively maintain systems (reduces random failures).
- **Training**: a member can train to gain experience in a role.

Each activity takes a defined number of TUs. The player plans activities, time flows during travel, and everything progresses in parallel.

---

## 5. Phase 4 — Physical POI exploration

Once docked with a physical POI (wreck, abandoned station, planetary base, etc.), the crew disembarks. The camera follows naturally — no transition.

### 5.1 Landing team selection

The player chooses who disembarks and who stays on board. At a minimum, one pilot ideally remains on the ship. The size of the landing team depends on the available suits and the mission.

Each landing team member has a **limited personal inventory** based on their suit. The player chooses individual equipment:

- Weapons (if applicable for the mission).
- Tools (cutter, scanner, drill).
- Consumables (medical kits, emergency oxygen).
- Containers for bringing back items.

### 5.2 EVA and transit

Depending on the docking point, the team transits via EVA (extra-vehicular activity) or directly through a pressurized airlock. EVA is more tense: limited oxygen, possible drift, vulnerable crew.

### 5.3 Compartment-by-compartment exploration

The interior of the POI is explored compartment by compartment. Each compartment only reveals its contents upon entry. Some characteristics per compartment:

- **Pressurization**: pressurized (the crew can remove their helmet, saving oxygen) or depressurized (oxygen consumed continuously).
- **Energy**: presence or absence of residual energy (lights, systems, electrical hazards).
- **Stability**: intact structure or risk of collapse, leaks, floating debris.
- **Contents**: resources, narrative clues (logs, bodies, personal items), equipment to recover.

### 5.4 Three possible registers per POI

Unpredictability is a central principle. A POI can belong to one of these three registers, without the player knowing before exploration:

- **Environmental only**: the threat is the environment (decompression, radiation, unstable structures, failing equipment). No creatures, no enemies. Outer Wilds register. Management and caution tension.
- **Ambiguous presences**: something exists, but it's unclear whether it's hostile, conscious, or just present. Avoidance and stealth mechanics. Signalis register without combat.
- **Active threats**: hostile creatures, aggressive intelligences, still-active automated defenses. Tactical combat mechanic. Aliens: Dark Descent register.

The player doesn't know what to expect before entering. A POI may be completely empty. Another, apparently similar, may be swarming. Preliminary information from the company may be misleading or incomplete.

> **Design note**
> This unpredictability must be balanced: if every POI is totally random, the player can never prepare. There must be subtle clues (scanner readings, company data, codex from previous missions) that guide without revealing.

### 5.5 Events and decisions in POIs

During exploration, the player makes constant tactical decisions:

- Force a locked door (consumes time and materials) or look for another way.
- Reactivate a console (reveals information but may alert things).
- Recover a heavy object (takes up inventory space and slows the carrier).
- Split the team to cover more ground (faster, riskier).
- Retreat from an uncertain situation or push further.

### 5.6 The central event

Each major POI contains a **pivot moment**, narrative or mechanical:

- Key discovery (contract objective achieved).
- Incident that changes the situation (leak, awakened threat, door that closes behind the team).
- Narrative revelation (link with the codex, hidden thread).

### 5.7 Extraction

The return to the ship's airlock is often more tense than entry:

- Resources are depleted.
- Crew stress has risen.
- Sometimes something follows the team.
- The compartments traversed may have changed state in the team's absence.

### 5.8 Exploration duration

Design estimate: 15 to 45 minutes of real time depending on the player's approach. A tactical "speedrun" player can exit in 15 minutes with the objective. A player who explores everything, reads everything, searches everything, can spend 45 minutes there.

---

## 6. Phase 5 — Interaction with a phenomenon POI

Some POIs are not physically explorable. The crew does not disembark. The ship itself becomes the instrument of exploration.

### 6.1 Phenomenon POI types (open list)

The following types are identified as relevant and will be detailed in future versions of the document. The list remains open to team discussion:

- **Black hole**: zone of extreme gravity, time dilation, hallucinations.
- **Gas giant**: atmospheric descent impossible, cloud exploration, storms.
- **Neutron star**: extreme radiation, distance observation, strange signals.
- **Dense asteroid field**: navigation as exploration, abundant resources, collision dangers.
- **Unknown gas cloud**: traversal as ordeal, possible contamination, optical phenomena.
- **Spacetime anomaly**: gameplay to invent (link with the hidden thread of the main GDD).

### 6.2 Common principles for phenomenon POIs

Without going into the specific details of each type (reserved for future versions), all phenomenon POIs share some principles:

- **The ship is the instrument**. No disembarking, no EVA. All interaction is done from inside the ship.
- **Positioning is critical**. The ship must place itself at precise distances, sometimes in narrow zones where too close = danger, too far = ineffective.
- **Resources and time are compressed**. Phenomena have limited observation windows, or impose particular temporal constraints (dilation, fluctuations).
- **The crew actively participates**. Instrument calibration, probe deployment, real-time analysis, management of phenomenon-induced failures.
- **Horror can come aboard**. Near a black hole, in an unknown cloud, the ship itself becomes the terrain of strange events (impossible readings, disturbed crew member behavior, sensory anomalies).

> **Design note**
> The detailed gameplay for each type of phenomenon POI will be added in v0.2 or later, after team discussion. The goal of v0.1 is to establish the general loop, not exhaustiveness by phenomenon type.

---

## 7. Phase 6 — Return and debriefing

### 7.1 Return journey

The return journey to the space station uses the same mechanics as the outbound journey (Section 4). Notable differences:

- Resources are depleted: the player has less margin.
- The crew may be injured or traumatized: certain activities are unavailable.
- The ship may be damaged: certain modules don't function at full capacity.
- Travel events may still occur.

The return is often more tense than the outbound, which creates a natural emotional arc.

### 7.2 Station arrival

Once at the station, the active mission phase ends. The camera and interface switch to station mode (classic management interface).

### 7.3 Automatic debriefing

The system calculates and presents:

- **Contractual objective**: succeeded, partially succeeded, failed, abandoned.
- **Payment received**: based on the submitted price and objective completion.
- **Actual costs**: fuel, consumables, damaged modules, salaries, etc.
- **Financial balance**: profit, break-even, or loss.
- **Discoveries**: new POIs in the codex, anomalies, scientific data, narrative clues.
- **Crew state**: physical health, psychological state, acquired trauma.
- **Reputation**: variation with concerned companies and institutions.

### 7.4 Integration into the station

Everything returning from the mission is integrated into the station:

- Returned materials → warehouses.
- Data → codex.
- Injured crew → infirmary.
- Traumatized crew → psychiatric wing.
- Damaged ship → repair docks.

The player can then prepare the next mission.

---

## 8. Resource system

Three distinct temporal resources structure mission management. All can be improved by modules or tactical choices, but none is infinite.

### 8.1 Fuel (delta-v)

- **Consumed by**: movement only (proportional to distance and speed).
- **Shortage effect**: the ship can no longer maneuver freely, must use economical (slow) trajectories, may not be able to return.
- **Refill**: at the station only (no in-mission refueling in v0.1).
- **Associated modules**: efficient engines, extended tanks.

### 8.2 Energy (reactor)

- **Consumed by**: passage of time, regardless of movement. Powers vital systems (oxygen, heating, gravity, scanners, communications, lights).
- **Shortage effect**: secondary systems gradually cut (lights first, then comfort, then vital). At zero = dead ship.
- **Refill**: at the station, or potentially through resource recovery from certain POIs (to be confirmed in v0.2).
- **Associated modules**: more efficient reactors, economical systems, solar panels (if close to the Sun).

### 8.3 Vital consumables (oxygen, food, water)

- **Consumed by**: passage of time, proportionally to crew size aboard. A crew of four consumes twice as much as two people.
- **Shortage effect**: physical health of the crew rapidly degrades. Death by suffocation, dehydration, or starvation in case of total depletion.
- **Refill**: at the station, by internal recycling (with adequate modules), by recovery from certain POIs.
- **Associated modules**: recycling, hydroponics, extended life support.

### 8.4 Interactions between resources

These three resources interact:

- Consumables recycling requires energy.
- Scanners (which detect POIs) consume energy.
- A long journey consumes fuel and energy.
- Waiting in place consumes energy and consumables, but no fuel.

The player must constantly arbitrate between these three dimensions.

---

## 9. Failures and consequences

### 9.1 Three types of mission failure

**Partial failure**: the crew returns alive, but the contractual objective is not met.
- No contractual payment.
- Materials and data recovered outside the objective are kept.
- Moderate reputation penalty.
- The player can attempt a new mission.

**Total failure**: the crew and/or the ship are lost.
- Loss of the ship (to be rebuilt or repurchased).
- Loss of the embarked crew (with narrative and emotional impact — see Wall of the Lost in the GDD).
- Loss of the embarked equipment.
- Heavy reputation penalty.
- The agency can continue if it has other ships and crews available.

**Voluntary abort**: the player returns before attempting the objective.
- No contractual payment.
- All equipment and crew return intact.
- Light reputation penalty (the company understands caution but doesn't like lack of results).
- No critical loss.

### 9.2 No game over per mission

In accordance with the rogue-lite model, no individual failure ends the game. Even a total failure leaves the agency with its station, remaining funds, other ships and crews, and its codex. The player can always resume.

### 9.3 Total agency bankruptcy (to be refined)

The only mechanic that could represent an end-of-game is total agency bankruptcy: no more funds, no more operational ship, no more crew. Even this situation should offer recovery paths (rescue contract, institutional loan, module sale, etc.) rather than a hard game over.

The precise design of this mechanic is to be defined in a future version.

---

## 10. Open questions

List of points identified but not decided in this version. Each point will be addressed in a future discussion and integrated into a later version of the document.

### 10.1 Competitive bidding system

Should simulated competitors be introduced who also bid on contracts? This adds auction tension but complicates implementation. To be discussed for v0.2.

### 10.2 Loadout templates

Should the player be allowed to pre-save standard loadout configurations, or does each mission require manual configuration? To be decided after prototyping.

### 10.3 Detailed gameplay for phenomenon POIs

The specific gameplay for each type of phenomenon POI (black hole, gas giant, neutron star, etc.) remains to be designed. To be addressed in open team discussions.

### 10.4 Enemies and hostilities

For now, no system of hostile enemies is defined. POIs can contain active threats, but their precise nature (creatures, automated defenses, others) and the associated combat system remain to be designed.

### 10.5 Total bankruptcy mechanic

Exact conditions, possible recovery paths, consequences on saved games. To be defined in a later version.

### 10.6 Time unit calibration

The hypothesis "1 TU ≈ 1 fictional hour, 10,000 km = 1 TU" is arbitrary and will need to be adjusted through prototyping according to the desired actual pace.

### 10.7 Crew size

The hypothesis of a maximum of four members per mission is to be confirmed or adjusted according to design and performance constraints.

### 10.8 Physical ship reconfiguration

Explicitly deferred to later. Could be reintegrated if scope allows in v0.3 or later.

---

*— End of document v0.1 —*
