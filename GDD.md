# NEXUS — Game Design Document
*working title*

---

## 1. Overview

**Genre:** Cyberpunk open-world RPG with social simulation engine
**Platform:** Web browser (text + map, extensible to richer visuals)
**Tone:** Dystopian noir — Fallout meets Neuromancer meets Blade Runner

**Elevator pitch:**
A fractured mega-city. A dying community. No single path to salvation. You navigate a living social simulation where your actions — a rumor planted, a deal brokered, a leader undermined — ripple through faction networks and reshape the world without scripts or predetermined outcomes.

---

## 2. Setting — The City of Vanta

Vanta is what remains of a coastal megalopolis after the Collapse: a stratified city where megacorporations own the infrastructure, AI systems run the black markets, and millions of citizens live wired into a corporate neural mesh they can't afford to leave.

Off the grid — by choice or necessity — exist the Enclaves: small underground communities that rejected or were rejected by the mesh. They survive on salvage, mutual aid, and independence. The megacorps call them parasites. They call themselves free.

The city is divided into six districts, each with its own power structure, aesthetic, and social dynamics.

---

## 3. Main Quest — "The Arbiter's Lie"

### The inciting problem
Vanta is governed by **The Arbiter**, a city-wide AI that manages all resource distribution, legal rulings, and historical records. The public believes The Arbiter is a perfect, impartial machine. In reality, the **Super-Rich (The Syndicate)** control the "Sanitized Data Core"—the weighted datasets that feed the AI's logic.

The Arbiter has "calculated" that your home Enclave is a "Net-Negative Resource Drain." Following its biased logic, it has scheduled a **Life-Support Decommissioning**. In 30 days, your Enclave's air scrubbers and water recycle-loops will be remotely deactivated. To the city, your community's death is a "logically necessary optimization."

Your elder sends you into Vanta to stop the clock.

### The hook
Stopping the decommissioning isn't just about a physical switch; it's about challenging the "Perfect Logic." You discover that a fractured resistance (The Rust Saints and The Veil) has been trying to find the **"Raw Seeds"**—unfiltered historical and economic data that proves the Syndicate's manipulation of The Arbiter. 

If you can find these seeds and propagate them through the social graph, you can trigger a "Logic Fault" in The Arbiter or incite a city-wide revolution against the Elites who maintain the lie.

### Endings (non-exclusive paths)
| Path | How you get there |
|------|------------------|
| **Survivor** | Hack the local decommissioning node. Save only the Enclave. The Lie continues. |
| **Revolutionary** | Expose the Syndicate's data-tampering via The Veil's broadcast network. The people rise up. |
| **Re-Programmer** | Infiltrate the Spire and feed the "Raw Seeds" directly into The Arbiter's core. The AI turns on the Elites. |
| **Collaborator** | Sell the location of the resistance cells to the Syndicate in exchange for "Protected Status" for your Enclave. |
| **Architect** | Unite the Saints, The Veil, and the Church to build a new, truly open-source governance system. |

No ending is locked early. Path emerges from accumulated choices and faction standings.

---

## 4. The Player Character

You are a young Enclave scout — capable, resourceful, unknown to Vanta's power structures at the start. No predefined name or backstory; minimal canon to leave room for player projection.

### SLATE — the stat system

| Stat | Description | Example unlocks |
|------|-------------|-----------------|
| **S — Syntax** | Hacking, system access, digital infiltration | Intercept comms, plant false data, unlock doors |
| **L — Leverage** | Persuasion, negotiation, running propaganda | Sway NPCs, broker deals, shift faction opinion |
| **A — Absence** | Stealth, ghost ops, information extraction | Move unseen, steal intel, disappear after actions |
| **T — Threshold** | Combat, intimidation, physical endurance | Fight, threaten, survive violent encounters |
| **E — Engineering** | Tech, repair, reverse engineering | Craft items, understand corp systems, fix gear |
| **S — Signal** | Empathy, social reading, NPC insight | Read motivations, recruit allies, unlock deep dialogue |

Starting points: 20 distributed across 6 stats. Max per stat at start: 6. Cap: 10.

Stats grow through use and through finding trainers/data caches in the world.

### Skills
Each stat unlocks a tree of passive and active skills at thresholds (3, 6, 9):
- e.g., **Syntax 3** → *Packet Sniff* (read NPC comms in a district)
- e.g., **Signal 6** → *Mirror* (adopt a false identity believable to mid-tier NPCs)
- e.g., **Leverage 9** → *Cascade* (a rumor you plant spreads 3x faster through the social graph)

---

## 5. Districts

Each district is a node on the city map with its own visual identity, dominant faction, NPC population, and social graph state.

### 5.1 The Spire
*Corporate headquarters. Clean towers, surveillance everywhere, manicured streets.*

- **Dominant faction:** The Syndicate
- **Vibe:** Sterile, oppressive, beautiful
- **Access:** Restricted. Requires credentials, disguise (Signal/Absence), or an escort
- **Key locations:** Syndicate HQ, the Neural Exchange (core black market), executive residential blocks
- **Social graph trait:** Low connectivity — NPCs are monitored and guarded. Information spreads slowly but is highly credible when it does.

### 5.2 The Mesh
*Entertainment and commerce district. Neon-drenched, loud, always awake.*

- **Dominant faction:** Contested (Syndicate influence + Veil operations)
- **Vibe:** Chaotic, alive, transactional
- **Access:** Open
- **Key locations:** The Parlour (info broker hub), Augment Row (body-mod shops), the Night Market
- **Social graph trait:** High connectivity, fast propagation. Rumors here spread city-wide within hours. Also high noise — false info spreads just as fast.

### 5.3 Scrapyard
*Industrial wasteland. Salvage operations, heavy machinery, rust and smoke.*

- **Dominant faction:** Rust Saints
- **Vibe:** Rough, communal, defiant
- **Access:** Open but hostile to outsiders initially
- **Key locations:** The Forge (Saints HQ), salvage depots, underground fighting ring
- **Social graph trait:** Tight-knit. Information moves slowly between clusters but is fiercely loyal within them. Hard to infiltrate, hard to lie to.

### 5.4 Undercity
*Literal underground — tunnels, flooded corridors, black markets below the streets.*

- **Dominant faction:** The Veil
- **Vibe:** Secretive, paranoid, resourceful
- **Access:** Hidden entrances. Requires a contact or Absence skill to find
- **Key locations:** The Archive (Veil's data vault), the Wet Market (any goods, no questions), the Sump (lowest level, most dangerous)
- **Social graph trait:** Extremely fragmented. No single network — cells operate in isolation. Hard to seed information broadly; great for hiding it.

### 5.5 The Parish
*Chrome Church territory. Towers draped in fiber-optic light. Eerie calm.*

- **Dominant faction:** Chrome Church
- **Vibe:** Cult-like serenity, transhumanist mysticism, unsettling
- **Access:** Open — the Church welcomes visitors. Leaving is harder.
- **Key locations:** The Nave (main congregation hall), the Ascension Clinics (augmentation temples), the Data Crypt
- **Social graph trait:** High-trust echo chamber. Information from the Church is believed absolutely by its members. Planting a seed here propagates fast but only within the Church.

### 5.6 Checkpoint
*City Watch border zone. Checkpoints, patrols, detention centers.*

- **Dominant faction:** City Watch
- **Vibe:** Bureaucratic violence. Uniforms and batons.
- **Access:** Open but heavily surveilled
- **Key locations:** Processing Center (detention + records), the Gray Market (Watch officers running off-book deals), the Fence (crossing point between districts)
- **Social graph trait:** Top-down. Information flows from authority downward. NPCs are reluctant to spread anything that contradicts official narrative — but a leak at the top cascades everywhere fast.

---

## 6. Factions

### 6.1 The Syndicate (The Elites)
*The super-rich minority that lives in The Spire.*

- **Goal:** Maintain the status quo. Keep the "Sanitized Data Core" protected.
- **Method:** Using The Arbiter's "impartiality" as a shield for their greed.
- **Relationship with player:** Antagonists. They see you as a "Data Error" to be purged.

### 6.2 Rust Saints (The Muscle)
*Disenfranchised workers who have realized The Arbiter's math is rigged.*

- **Goal:** Physical redistribution of wealth. Sabotage of corporate infrastructure.
- **Power:** Control of the Scrapyard, physical strength, popular sympathy.
- **Relationship with player:** Potential allies if you prove you're willing to fight the Syndicate directly.

### 6.3 The Veil (The Truth-Seekers)
*Information brokers and hackers hunting for "Raw Seeds".*

- **Goal:** Total information transparency. Breaking the "Sanitized Data Core."
- **Power:** Intelligence, digital infiltration, broadcast capability.
- **Relationship with player:** Transactional but ideologically aligned. They need your "on-the-ground" access.

### 6.4 Chrome Church
*Transhumanist cult. Believes consciousness should be uploaded and freed from flesh.*

- **Goal:** Achieve digital transcendence. Convert or absorb all organic minds.
- **Power:** Loyal followers, advanced augmentation tech, information hoarding
- **Relationship with player:** Friendly if you engage with their ideology. Dangerous if you threaten it.
- **Key figures:** The Shepherd (charismatic prophet), Sister Mara (doubter — potential ally)

### 6.5 City Watch
*Corporate-funded police force. Law enforcement as product.*

- **Goal:** Maintain "order" as defined by Syndicate contracts. Profitable enforcement.
- **Power:** Legal authority, weapons, surveillance network
- **Relationship with player:** Hostile if wanted, corruptible with resources
- **Key figures:** Commander Osei (incorruptible idealist), Captain Drex (deeply corrupt, dealmaker)

### 6.6 The Enclave (player's faction)
*Off-grid survivalist community. Your home.*

- **Goal:** Survive. Stay free.
- **Power:** None — that's the problem
- **Relationship with player:** Dependents. Their survival is the main quest.
- **Key figures:** Elder Sato (your mentor), Kira (engineer, your closest ally)

---

## 7. The Simulation Engine

This is what makes the world feel alive. Underneath the game is a lightweight social simulation that governs how information, opinion, and faction dynamics evolve.

### 7.1 The Social Graph
Each district contains a network of NPCs. Each NPC has:
- **Persona:** Faction allegiance, personality traits (suspicious, idealistic, greedy, fearful, etc.), trust radius
- **Memory:** What they know — about the player, about events, about other NPCs
- **Stance:** Their current opinion on key issues (Syndicate, Enclaves, the player)

### 7.2 Seeds
A **seed** is any player action that introduces new information into a social graph:
- Completing a quest in a district
- Spreading a rumor (explicit player action)
- Being seen doing something (success or failure at a task)
- Publishing information through a broadcast node
- An assassination, a heist, a public negotiation

Seeds have **content** (what happened), **source credibility** (how believable), and **emotional charge** (neutral, outrage, hope, fear).

### 7.3 Propagation: The Truth-Meter
In addition to general rumors, the simulation now tracks **"The Truth-Meter"**—the percentage of the population that has been exposed to "Raw Seeds" (unfiltered data).
- **Low Truth:** NPCs believe The Arbiter's rulings are fair. They are hostile to "Decommissioned" outsiders.
- **High Truth:** NPCs begin to question corporate authority. The "Wanted" level for the player drops as the public shields them.
- **Logic Fault:** If Truth reaches a tipping point in a district, The Arbiter's local nodes may malfunction or start issuing rulings that favor the people over the Syndicate.

### 7.4 Faction Standing
Each faction's standing toward the player is the **aggregate** of its members' stances — not a fixed number you grind. You can shift a faction by:
- Winning over individual key NPCs (high influence on aggregate)
- Seeding positive information broadly (slow but wide)
- Eliminating hostile NPCs (reduces negative aggregate, but creates fear)
- Completing faction-aligned quests (large direct impact)

### 7.5 World Events
Every 3 in-game days, the simulation generates a world event based on current faction standings and unresolved tensions:
- A district goes into lockdown (Watch cracks down on Saints)
- A Veil broadcast exposes a Syndicate secret
- Chrome Church expands into a new district
- Two factions form a temporary alliance

These events happen *whether you caused them or not*. The world moves without you.

---

## 8. Core Gameplay Loop

```
Enter district
    ↓
Observe: read the social graph state (rumors, faction tension, NPC dispositions)
    ↓
Act: dialogue, quest, hack, plant info, negotiate, fight
    ↓
Seed: your action enters the social graph
    ↓
Propagate: watch (or discover later) how it rippled
    ↓
World tick: faction standings shift, world events may trigger
    ↓
New state: new opportunities, new obstacles, time passes
```

The 30-day clock creates pressure without forcing a path. Miss a day, world events may close a door — or open one.

---

## 9. Dialogue & Interaction

NPC conversations are **LLM-powered** — open-ended, not dialogue trees. Each NPC speaks from their persona and memory. They remember what they've heard, what you've done, what they feel about you.

Player can:
- Talk freely (typed or curated quick-options)
- Attempt skill checks within dialogue (e.g., "try to persuade" → Leverage check)
- Gather information (Signal check reveals hidden motivations)
- Plant seeds directly ("mention what happened in Scrapyard")

NPCs can refuse, lie, be deceived, be bribed, be threatened. Their response is shaped by their personality and the current social graph state.

---

## 10. UI Layout

### Map View (primary)
```
┌─────────────────────────────────────────────┐
│  [ VANTA MAP ]                              │
│                                             │
│   ●─────●  Districts as nodes               │
│   │  ╲  │  Edges show faction tension       │
│   ●   ╲─●  Pulse animation on active seeds  │
│   │     │  Highlight on hover               │
│   ●─────●                                   │
│                                             │
│  [ Clock: Day 7 / 30 ]  [ Wanted: None ]   │
└─────────────────────────────────────────────┘
```

### District View (on entry)
```
┌──────────────────┬──────────────────────────┐
│  [DISTRICT ART]  │  Location description     │
│  Scrapyard       │  Faction: Rust Saints     │
│  [building art]  │  Tension: High            │
│                  │  Your rep here: Neutral   │
├──────────────────┴──────────────────────────┤
│  Locations: [ The Forge ] [ Salvage Depot ] │
│  People here: [ Warden Cole ] [ Asha ]      │
│  Events: [ Rumor circulating... ]           │
└─────────────────────────────────────────────┘
```

### Dialogue View
```
┌─────────────────────────────────────────────┐
│  [NPC AVATAR]  Warden Cole                  │
│  Rust Saints — Leader                       │
│  Disposition: Cautious                      │
│─────────────────────────────────────────────│
│  "You've got the look of someone running    │
│   from something. Or toward it. Which is   │
│   it, off-worlder?"                         │
│─────────────────────────────────────────────│
│  > [type freely]                            │
│  — Ask about Raw Seeds                     │
│  — Mention the Enclave                     │
│  — [Leverage 4] Make a proposal            │
│  — Leave                                   │
└─────────────────────────────────────────────┘
```

### HUD (always visible, minimal)
- Day / 30 counter
- SLATE stats summary
- Active faction standings (5 bars)
- Last world event ticker

---

## 11. Visual Style

- **Palette:** Deep blacks, electric blues, acid greens, rust oranges. High contrast.
- **Map:** SVG-based. Districts as geometric nodes connected by glowing edges. Animated pulse when seeds propagate.
- **Character avatars:** Illustrated portraits, cyberpunk aesthetic. Faction-coded color accents.
- **District art:** Static illustrated backgrounds per location. Evocative, not photorealistic.
- **Typography:** Monospace for system/hacker elements. Clean sans-serif for dialogue.
- **Animations:** Minimal but purposeful — seed propagation pulse, faction tension flicker, day-tick transition.

---

## 12. Technical Architecture

### Frontend
- **React + TypeScript** — component architecture ready for visual upgrades
- **SVG map** — district nodes, edges, pulse animations via CSS/framer-motion
- **Tailwind CSS** — styling
- **Zustand** — client-side state (player stats, current location, active dialogue)

### Backend
- **Node.js + Express**
- **SQLite** (dev) → **PostgreSQL** (prod) — world state, NPC memory, faction standings, seed log, save slots
- **Claude API (Sonnet)** — NPC dialogue generation, seed propagation logic, world event generation

### Auth
- **Email OTP** — user enters email, receives a 6-digit code, enters it, done. No password, no OAuth.
- JWT sessions stored server-side
- Save slots tied to user account — full world state snapshot per slot

### Simulation Layer
- World tick is **player-action-driven** — fires after every significant player action, not on a timer
- World is fully frozen between sessions — no background ticking
- Each tick: evaluate seed propagation across district social graphs, update NPC stances, recalculate faction standings, check world event triggers
- NPC memory stored as structured JSON (recent events, player interactions, known seeds)

### Save System
- Save slot = full JSON snapshot of world state (NPC memory, faction standings, seed log, day counter, player stats, current location)
- Stored server-side per user account
- 3 save slots per user in Phase 1
- Auto-save after each world tick

### API Shape (rough)
```
POST /auth/google         — OAuth callback, returns JWT
POST /action              — player takes an action → world tick → returns new world state + narrative
GET  /district/:id        — district state, NPCs present, recent events
POST /dialogue            — NPC conversation turn (persona + memory + player message → response)
GET  /world/state         — faction standings, active events, day counter
GET  /saves               — list save slots for current user
POST /saves/:slot         — write save
GET  /saves/:slot         — load save
```

---

## 13. Scope — Phases

### Phase 1 — Proof of concept (playable slice)
- One district (The Mesh)
- Three NPCs with full persona + LLM dialogue
- One quest thread (find a contact who knows a Raw Seed location)
- Basic social graph propagation (seeds affect NPC dispositions)
- Map view + district view + dialogue view
- No stat system yet — free-form interaction only

### Phase 2 — Core loop
- All six districts (art + NPCs)
- SLATE stat system + skill checks in dialogue
- Faction standing system
- World ticks + world events
- Main quest fully playable (all paths available, no polished endings)

### Phase 3 — Full game
- All five endings
- Full skill trees
- Side quests (3-5 per district)
- Polished art, sound design
- Save/load system
- Performance optimization of simulation layer

### Future (visual upgrade path)
- Isometric district exploration layer (drop-in over text descriptions)
- Animated NPC portraits
- Particle effects for seed propagation on map
- Ambient audio per district

---

## 14. Decisions

| Question | Decision | Notes |
|----------|----------|-------|
| Player avatar | **Invisible narrator** | No visual representation, no defined face or voice. Fallout 1 style — the player *is* the character. NPCs describe you by your actions and reputation, not your appearance. |
| Death / persistence | **Save / load, frozen world** | Traditional save slots. No permadeath. World state (simulation, faction standings, NPC memory, day counter) is fully frozen between sessions — no background ticking. Encourages experimentation; players can reload and try a different approach freely. |
| LLM model | **Claude Sonnet** | Richer, deeper NPC behavior. The simulation layer is the core differentiator — worth the cost. Optimize later if needed (cache frequent NPC responses, batch ticks). |

## 15. Open Questions

- [ ] Multiplayer / shared world ever in scope?
- [ ] Monetization model if this goes public?
