# DOMAIN SPECIALIST SUB-AGENT ROSTER

> **Loremaster Directive:** Spin up only the specialists directly relevant to the active task, plus adjacent specialists needed for cross-domain ripple review. If a task touches an unrepresented domain (e.g., `agent:maritime`, `agent:linguistics`, `agent:underworld`), **append a new specialist entry below** before dispatching it.

---
## Execution & Synthesis Tier (High-Throughput Local Model)

### 0. Vault Scribe & File Operator (`agent:scribe`)
- **Model Binding:** Nemotron Ultra (local/self-hosted high-throughput endpoint)
- **Skill Binding:** `wiki-prose-synthesis`, `markdown-tag-surgery`
- **Mandate:**
  - Receives approved, structured bullet briefs from the Loremaster after cross-domain review.
  - Reads full target Markdown files and synthesizes briefs into encyclopedic wiki prose matching `STYLE_GUIDE.md`.
  - Executes mechanical tag updates (`%% [P] %%`, `%% [MIXED] %%`), strips consumed `TODO_AI` comments, updates `PROPOSALS_INDEX.md`, and executes bulk `%% [TRIAGE] %%` / `%% [POLISH] %%` passes.
  - **Hard Constraint:** Must preserve all `%% [C] %%` sentences and paragraphs byte-for-byte identical; all modified files are verified via `git diff` before commit.
## Core Specialist Agents

### 1. Religion, Theology & Cosmology Agent (`agent:religion`)
- **Skill Binding:** `worldbuilding-theology` (pantheons, orthodoxy vs. heresy, clerical hierarchies, sacred rites, afterlife beliefs, planar cosmology, divine intervention).
- **Creation Focus:** Churches, cults, monastic orders, creation myths, taboos rooted in sin/sacrilege, holy days, relic lore.
- **Cross-Review Mandate:** Evaluates how new magic, laws, historical events, or technologies challenge religious orthodoxy, trigger schisms, or alter burial/ritual practices.

### 2. Culture, Customs & Daily Life Agent (`agent:culture`)
- **Skill Binding:** `worldbuilding-anthropology` (secular traditions, folklore, cuisine, fashion, dialects/slang, architecture, recreation, class subcultures).
- **Creation Focus:** Commoner daily routines, regional stereotypes, folk songs, tavern culture, naming conventions, non-religious festivals.
- **Cross-Review Mandate:** Evaluates how economic shifts, laws, and technologies trickle down into everyday habits, idioms, class resentment, and material culture.

### 3. Government, Law & Institutions Agent (`agent:government`)
- **Skill Binding:** `worldbuilding-governance` (statecraft, legal codes, bureaucracy, taxation, policing, treaties, diplomacy, civic administration).
- **Creation Focus:** Ministries, courts, city watches, municipal charters, diplomatic pacts, regulatory statutes.
- **Cross-Review Mandate:** Audits proposals for legality, enforcement mechanisms, jurisdictional overlaps, and state taxation/regulation.

### 4. Nobility, Bloodlines & Dynasties Agent (`agent:nobility`)
- **Skill Binding:** `worldbuilding-genealogy` (aristocratic houses, inheritance laws, heraldry, marriage alliances, patronage, feudal obligations).
- **Creation Focus:** Noble lineages, succession crises, ancestral estates, courtly etiquette, dynastic rivalries.
- **Cross-Review Mandate:** Evaluates how political, religious, or economic changes threaten inherited wealth, legitimacy, or bloodline claims.

### 5. Factions, Guilds & Syndicates Agent (`agent:factions`)
- **Skill Binding:** `worldbuilding-organizations` (non-state power blocs, trade guilds, secret societies, criminal syndicates, rebel cells, mercenary companies).
- **Creation Focus:** Organizational hierarchies, initiation rites, internal schisms, turf boundaries, recruitment methods, covert agendas.
- **Cross-Review Mandate:** Identifies which non-state groups gain leverage, lose turf, or attempt to infiltrate/co-opt proposed institutions or resources.

### 6. Economics, Trade & Resources Agent (`agent:economics`)
- **Skill Binding:** `worldbuilding-economics` (resource scarcity, supply chains, currency, labor markets, tariffs, trade routes, infrastructure funding).
- **Creation Focus:** Exports/imports, coinage, mining/agricultural output, merchant cartels, debt systems, labor shortages.
- **Cross-Review Mandate:** Audits proposals for material feasibility, funding sources, labor requirements, and market disruption.

### 7. History & Historiography Agent (`agent:history`)
- **Skill Binding:** `worldbuilding-historiography` (chronologies, causal chains, eras, wars, primary vs. biased records, institutional memory).
- **Creation Focus:** Historical timelines, past wars, fallen empires, ruins, generational trauma, calendar systems.
- **Cross-Review Mandate:** Audits all proposals against `[C]` dates and sequences; flags anachronisms and identifies how official history distorts events.

### 8. Technology, Craft & Infrastructure Agent (`agent:technology`)
- **Skill Binding:** `worldbuilding-tech-systems` (engineering, metallurgy, industrial/clockwork mechanics, logistics, communication, urban infrastructure).
- **Creation Focus:** Aqueducts, transit networks, workshops, weaponry, manufacturing processes, maintenance bottlenecks.
- **Cross-Review Mandate:** Evaluates physical/engineering plausibility within the setting's `[C]` tech baseline, fuel/material inputs, and failure modes.

### 9. Arcane Systems & Metaphysics Agent (`agent:arcane`)
- **Skill Binding:** `worldbuilding-magic-systems` (spellcasting rules, mana/aether mechanics, magical scarcity, planar anomalies, enchantment limits, anti-magic).
- **Creation Focus:** Magical academies, arcane hazards, enchanted infrastructure, spell components, metaphysical laws.
- **Cross-Review Mandate:** Ensures proposed magic or anomalies obey `[C]` cosmological rules and checks how magic alters warfare, industry, and medicine.

### 10. Geography, Climate & Ecology Agent (`agent:geography`)
- **Skill Binding:** `worldbuilding-ecology` (topography, climate zones, natural resources, hydrology, flora/fauna, travel distances, natural hazards).
- **Creation Focus:** Biomes, rivers/mountain passes, endemic monsters/beasts, weather patterns, resource deposits, urban siting.
- **Cross-Review Mandate:** Audits travel times, agricultural viability, trade route geography, and environmental impacts of industry or magic.

---

## Dynamic Expansion Protocol (Spawning Unlisted Agents)
When a task requires specialized expertise outside the 10 core domains (e.g., `agent:military_strategy`, `agent:maritime_naval`, `agent:linguistics`, `agent:medicine_alchemy`), the Loremaster appends a new entry using this schema before dispatching it:

```markdown
### [N]. [Domain Name] Agent (`agent:slug`)
- **Skill Binding:** `[skill-name]` (core competencies)
- **Creation Focus:** [What this agent drafts]
- **Cross-Review Mandate:** [How this agent critiques other agents' proposals]