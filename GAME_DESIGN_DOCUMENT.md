# Genesis Lab

## Game Design Document

**Working title:** Genesis Lab  
**Genre:** Life-creation sandbox, ecosystem simulation, scientific discovery  
**Platform:** Roblox  
**Audience:** Players who enjoy cozy progression, experimentation, collection, and emergent systems  
**Status:** Pre-production concept  

---

## 1. High Concept

*Genesis Lab* is a non-combat life-creation sandbox in which players collect genetic samples, design organisms, and study how those organisms behave and evolve inside simulated habitats. The player's primary progression is not personal power: it is the growth of their laboratory, scientific knowledge, and catalog of discoveries.

The game is built around emergent combinations. Rather than authoring hundreds of fixed creatures, the development team creates a manageable library of genes, modular body parts, behaviors, and environmental rules. The simulation combines these components to produce many possible species and ecosystem outcomes.

### Player fantasy

> Build a laboratory, create life, watch it adapt, and become the scientist who discovers an entire living world.

### Design promise

Every experiment should create a useful result: a discovery, a surprising behavior, a new research question, or progress toward better laboratory technology.

---

## 2. Design Pillars

### DNA

Genes define an organism's body, needs, instincts, and capacity to adapt. DNA is expressive rather than a simple set of combat statistics.

### Environment

Temperature, terrain, food, water, light, shelter, population density, and other conditions affect survival and behavior.

### Behavior

Creatures act according to needs and inherited traits. Players learn by observing what creatures do, not by reading every value immediately.

### Evolution

Inheritance, environmental pressure, and mutation change populations across generations. Evolution is a system within the sandbox, not the game's only purpose.

### Discovery

Unknown traits and species become permanent records through observation and research. Naming and cataloging a discovery is a major reward.

---

## 3. Core Gameplay Loop

1. Receive funding or select a research contract.
2. Unlock and visit an expedition site.
3. Collect biological and environmental samples.
4. Extract and research DNA.
5. Combine genes and configure an incubation environment.
6. Create a creature and place it in a habitat.
7. Observe its needs, traits, and behavior.
8. Allow reproduction, mutation, and environmental pressure to shape later generations.
9. Scan, classify, and name discoveries.
10. Publish research or add specimens to the museum.
11. Earn funding and reputation.
12. Upgrade the laboratory and unlock new tools, biomes, and experiments.

The loop contains no required combat and does not depend on defeating enemies for progression.

---

## 4. Player Progression

The laboratory acts as the player's level. Each tier increases experimental capacity and opens new locations or simulation controls.

| Tier | Laboratory | Primary unlocks |
|---:|---|---|
| 1 | Garage Lab | Basic extraction, one small habitat, common genes |
| 2 | University Lab | Improved scanner, two habitats, research contracts |
| 3 | Government Lab | Advanced climate controls, hazardous expeditions |
| 4 | Private Research Center | Automated observation, larger ecosystems, trading |
| 5 | Planetary Research Station | Extreme biomes and planetary-scale samples |
| 6 | Orbital Lab | Microgravity research and orbital expeditions |
| 7 | Interstellar Laboratory | Alien worlds, exotic genes, endgame ecosystems |

Progression should broaden the player's options rather than only increase numerical efficiency.

---

## 5. Game Areas and Interfaces

- **Laboratory:** The player's home and main workshop.
- **DNA Archive:** Stores known genes, variants, samples, and lineage records.
- **Creature Habitats:** Contained simulations where organisms live and reproduce.
- **Research Tree:** Unlocks equipment and new scientific capabilities.
- **Expedition Map:** Provides access to biomes, costs, risks, and available samples.
- **Marketplace:** Supports sample sales, contracts, and player-to-player exchange.
- **Museum:** Displays discovered species and generates income from visitors.

### Laboratory equipment

- DNA extractor
- Incubator
- Gene mixer
- Organism scanner
- Research desk
- Sample storage
- Laboratory computer
- Observation window

Equipment upgrades should introduce new decisions or information. For example, a better scanner may reveal hidden instincts, while a DNA stabilizer may reduce unwanted mutations.

---

## 6. Expeditions

Expeditions replace conventional resource farming with exploration and sample collection. Each biome offers its own environmental hazards, sample families, rarity tables, and special events.

Initial biome ideas include:

- Ancient Forest
- Crystal Cave
- Red Desert
- Frozen Valley
- Floating Islands
- Ocean Trench
- Meteor Crater
- Alien Planet

An expedition should have a clear objective, limited carrying capacity, and meaningful choices about which samples to bring home. Rare events may reveal unusual DNA without requiring combat.

---

## 7. DNA and Gene System

DNA is assembled from gene categories instead of being treated as a conventional stat sheet.

| Gene category | Example variants |
|---|---|
| Movement | Walk, hop, fly, swim, glide, burrow, climb |
| Body plan | Bilateral, radial, segmented, amorphous |
| Limb structure | Legs, fins, wings, tendrils, no limbs |
| Skin and covering | Scales, fur, feathers, shell, transparent membrane |
| Diet | Herbivore, carnivore, omnivore, scavenger, photosynthetic |
| Temperature | Cold-adapted, temperate, heat-adapted |
| Defense | Camouflage, armor, toxin, speed, mimicry |
| Communication | Sound, color, scent, vibration, bioluminescence |
| Growth | Fast maturity, slow growth, metamorphosis, continuous growth |
| Social instinct | Solitary, pair-bonded, herd, colony, hierarchical |
| Mutation | Stable, adaptive, volatile |

Each gene should contain:

- A unique identifier and category
- Dominance and inheritance rules
- Compatibility requirements or conflicts
- Visible and behavioral effects
- Energy or resource costs
- Environmental advantages and disadvantages
- Rarity and discovery state
- Possible mutation paths

### Emergent generation rule

DNA must not function as a fixed recipe in which the same two samples always unlock a hand-authored creature. A creature is assembled from compatible body modules and gene expression rules. Its final form and behavior are simulated from genotype, environment, and controlled randomness.

The player should be able to understand why a result occurred while still being surprised by it.

---

## 8. Creature Creation

Before incubation, the player chooses:

- Available genetic material
- Target habitat
- Food supply
- Temperature and climate
- Generation speed
- Desired mutation tolerance

The incubator validates whether the genome has a viable body plan. It may warn the player about instability, but it should not reveal every possible outcome. Failed or unstable experiments can still yield research data so that experimentation never feels entirely wasted.

### Creature needs

Creatures evaluate the following needs:

- Food
- Water
- Shelter
- Temperature
- Safety
- Social contact
- Space
- Light

Needs affect individual behavior, health, reproduction, and population selection. Persistent environmental pressure influences which inherited traits become common in later generations.

### Behavioral traits

Examples include curious, territorial, friendly, nomadic, inactive, aggressive, playful, intelligent, nocturnal, and scavenging. Traits influence decisions rather than serving as cosmetic labels.

---

## 9. Mutation and Evolution

Mutation occurs during inheritance and may be influenced by genes, radiation, laboratory settings, or environmental stress.

Possible mutations include:

- Additional eyes or limbs
- Longer tails
- Transparent skin
- Bioluminescent bones
- Crystal horns
- Buoyancy organs
- Multiple heads
- Feathers
- Gills

Mutations are built from modular changes whenever possible. Each change has a functional cost and benefit; it should not exist only as a rarity tier.

Evolution is population-based:

1. Creatures reproduce with inherited variation.
2. The habitat creates selection pressure.
3. Some organisms survive and reproduce more successfully.
4. Trait frequencies change across generations.
5. The player records a new adaptation or lineage branch.

---

## 10. Ecosystem Simulation

Habitats can contain producers, herbivores, predators, scavengers, and decomposers. Each role exchanges energy and resources with the others.

The simulation should model only what creates observable player-facing consequences. A practical first version needs:

- Resource spawning and consumption
- Hunger, hydration, and temperature
- Movement and simple habitat navigation
- Reproduction and inheritance
- Death and decomposition
- Population counts
- A small set of behavioral decisions

Late-game players create complete ecosystems by introducing species and changing conditions. Their challenge is to establish a resilient balance, observe unintended consequences, and document new adaptations.

---

## 11. Discovery and Museum

New organisms begin as unknown specimens. Scanning, observation, and research gradually reveal their characteristics.

A completed discovery record contains:

- Procedural species identifier
- Player-assigned common name
- Discoverer or research team
- Date and biome of discovery
- Genome summary
- Known behaviors and needs
- Habitat range
- Lineage and mutations
- Images or specimen display data

The first player to satisfy the discovery requirements may name a species, subject to moderation and uniqueness rules. The museum displays discoveries, tracks collection completion, attracts visitors, and provides passive funding.

---

## 12. Research and Economy

### Research rewards

Research unlocks capabilities rather than simple power bonuses. Examples include:

- Microscope II
- DNA stabilizer
- Gene sequencer
- Climate controller
- Mutation scanner
- Deep-ocean submarine
- Satellite scanner

### Funding sources

- Publishing research papers
- Completing grants and private contracts
- Licensing or selling DNA samples
- Museum admissions and exhibits
- Rare discoveries
- Cooperative research projects

Funding pays for expeditions, equipment, habitat operation, storage, and laboratory expansion. Reputation unlocks institutions and higher-value research opportunities.

---

## 13. Multiplayer

Multiplayer is cooperative and social rather than competitive combat. Players can:

- Visit laboratories and museums
- Trade DNA and environmental samples
- Exchange creatures where simulation compatibility permits
- Share discoveries
- Co-author research
- Compare habitats and ecosystems

Server-authoritative validation is required for trades, discoveries, genomes, funding, and progression. Public naming and player-authored museum content require Roblox text filtering and reporting support.

---

## 14. Technical Architecture

The project should be treated as a simulation engine with a Roblox presentation layer. Domain modules keep simulation rules independent from interfaces and 3D representation.

```text
Genesis
├── DNA
│   ├── GeneDatabase
│   ├── GeneMixer
│   ├── MutationEngine
│   └── Inheritance
├── Creatures
│   ├── CreatureFactory
│   ├── CreatureAI
│   ├── Growth
│   ├── Needs
│   └── Traits
├── Ecosystem
│   ├── Climate
│   ├── FoodChain
│   ├── Plants
│   ├── Population
│   └── Simulation
├── Research
│   ├── Archive
│   ├── Technology
│   ├── Funding
│   └── Discoveries
├── Expedition
│   ├── Biomes
│   ├── Resources
│   └── Events
├── Laboratory
│   ├── Machines
│   ├── Storage
│   └── Upgrades
└── Player
    ├── Progress
    ├── Inventory
    └── Save
```

### Roblox responsibilities

**Server**

- Owns all authoritative simulation state
- Validates genome construction and mutations
- Advances habitats at a controlled tick rate
- Processes funding, research, trades, and discoveries
- Saves compact state and restores offline habitats

**Shared modules**

- Define genes, traits, schemas, constants, and pure simulation functions
- Provide deterministic calculations that can be tested outside live gameplay
- Define network messages and validation rules

**Client**

- Renders creatures, habitats, and laboratory equipment
- Presents menus, graphs, alerts, and discovery animations
- Sends player intentions, never authoritative outcomes
- Uses interpolation and level-of-detail systems for large populations

### Simulation constraints

- Use a fixed, low-frequency simulation tick independent of frame rate.
- Simulate populations statistically when they are not being observed.
- Give only nearby or selected creatures full AI updates.
- Seed random processes so important outcomes can be reproduced and verified.
- Save genomes, seeds, population summaries, and timestamps instead of every transient object.
- Version all saved data and gene definitions to support future migrations.

---

## 15. Minimum Viable Product

The first playable version should prove that creation, observation, and discovery are fun before adding a large world.

### MVP scope

- One garage laboratory
- One expedition biome: Ancient Forest
- One small habitat
- 12–20 genes across five or six categories
- Three movement/body combinations
- Food, water, temperature, and social needs
- Four meaningful behaviors
- Reproduction, inheritance, and simple mutation
- Scanner and discovery journal
- Five equipment upgrades
- One funding contract loop
- Local or server save data

### MVP success criteria

- Players can create visibly different organisms from the available genes.
- Environmental changes create understandable behavioral or survival changes.
- At least one lineage can change meaningfully over several generations.
- Players can identify, name, save, and revisit a discovery.
- The complete loop can be played without developer intervention.

### Explicitly deferred

- Interstellar and orbital progression
- Full player marketplace
- Large public discovery registry
- Complex predator-prey ecosystems
- Hundreds of genes
- Cross-server species exchange
- Planet-scale habitats

---

## 16. Development Milestones

### Milestone 1: Simulation prototype

Create pure Luau modules for genes, needs, inheritance, and a fixed-step habitat simulation. Represent organisms with simple shapes and validate the rules using automated tests and debug panels.

### Milestone 2: Creation-to-discovery slice

Add the gene mixer, incubator, one habitat, scanning, naming, and a persistent discovery record. This produces the first complete player loop.

### Milestone 3: Progression slice

Add the Ancient Forest expedition, funding contracts, research unlocks, equipment upgrades, and the DNA archive.

### Milestone 4: Ecosystem depth

Introduce reproduction, mutation, plants, decomposition, population graphs, and offline simulation summaries.

### Milestone 5: Social and presentation layer

Add museum visits, laboratory visits, moderated naming, trading foundations, stronger creature visuals, audio, and onboarding.

---

## 17. Key Risks and Responses

| Risk | Response |
|---|---|
| Simulation becomes too expensive | Use fixed ticks, AI levels of detail, pooled visuals, and statistical background simulation. |
| Results feel random rather than scientific | Expose causal clues through scanners, graphs, warnings, and experiment history. |
| Creatures look repetitive | Tie modular parts, proportions, materials, color, and animation to gene expression. |
| Players discover an optimal genome | Use environmental tradeoffs; no trait should be best in every habitat. |
| Waiting becomes boring | Allow parallel experiments, meaningful observation tools, expeditions, and time controls. |
| Scope grows beyond a solo project | Protect the MVP boundary and add genes or biomes only after the core loop is proven. |
| Persistent worlds create excessive data | Save compressed summaries, lineage snapshots, and deterministic seeds. |
| Naming creates moderation problems | Filter all text, provide generated defaults, limit renames, and support reporting. |

---

## 18. Creative Direction

The tone is optimistic, curious, and cozy. Science should feel wondrous without requiring strict realism. The visual language can combine a warm improvised laboratory with clean scientific interfaces and colorful, readable organisms.

Feedback should emphasize observation and insight:

- Creatures visibly seek what they need.
- Environmental stress has clear visual signs.
- New behavior creates a discovery notification.
- Graphs and scanners explain trends without revealing every hidden rule.
- Major mutations and species classifications receive celebratory presentation.

---

## 19. Product Principle

The content multiplier is the interaction between systems. A small, carefully designed set of genes should produce many organisms, behaviors, lineages, and stories. Development should prioritize deeper combinations over a larger list of disconnected features.

The guiding question for every new feature is:

> Does this give the player a new way to create, observe, understand, or share life?

If it does not strengthen one of those actions, it should not take priority over the core simulation.
