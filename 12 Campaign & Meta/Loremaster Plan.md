# Loremaster Plan — phases P0–P10

> **Status**: Canonical (Plan)
> **Provenance**: Loremaster-invented-pending (process infrastructure — pending DM sign-off)

The vault build-out is organized as **phases P0–P10**, each executed as a card on the Hermes default Kanban board (`~/.hermes/kanban.db`, assignee `loremaster`). Conventions (badges, provenance, link rules, 4-pass process, quality bar) are in [[00 Welcome/Conventions]]; the hub is [[000_Index]].

## Kanban card registry

| Phase | Kanban card | Scope (files owned) |
|---|---|---|
| P0 — Vault foundations | `t_a2794230` | done — conventions, index, badges, link remap, reports |
| P1 — Narrative spine | `t_3c108366` | `01 World & Cosmology/Greenora.md`, `02 Continent & Geography/Chaturstahn.md`, `02 Continent & Geography/Geography of Chaturstahn.md`, `03 Nations & Politics/Horolon.md`, `04 History & Timeline/History of Chaturstahn.md` |
| P2 — Land & provinces | `t_4763a4a2` | `02 Continent & Geography/The Mont and the Spire.md`, `The Silver Stairs.md`, the four `Provinces/` pages |
| P3 — Government & law | `t_49271bf6` | all of `05 Government & Law/` + new pages (Constitution of Villiard I, The Cogs, The Faces, Law & Justice) |
| P4 — Economy & trade | `t_ad470bc6` | all of `06 Economy & Trade/` + new pages (Guilds, Trade Routes, Prices & Daily Life) |
| P5 — Society, culture, languages, species | `t_e563e55d` | all of `07 Society & Culture/` + NEW: `Aquan.md`, `Ignan.md`, `Terran.md`, `Auran.md`, `02 Continent & Geography/Provinces.md` |
| P6 — Religion & ideology | `t_668c340c` | `08 Religion & Ideology/` + new pages (Cult of Reversa, Heresies, Death Rites) |
| P7 — Technology & magic | `t_e81baef6` | all of `09 Technology & Magic/` + NEW: Magic System of Horolon (5e rules), Artifacts & Relics |
| P8 — Settlements & locations | `t_39bc1bbc` | all of `10 Settlements & Locations/` |
| P9 — People & figures | `t_c6f5c6bf` | all of `11 People & Figures/` + new NPC pages |
| P10 — Campaign meta & polish | `t_35633817` | `12 Campaign & Meta/` + whole-vault QA: Broken Links Report to zero, contradiction cleanup, final index sync |

**File-ownership rule:** each phase card owns exactly the files listed above. Do not edit another phase's files; if you need a fact from them, link to them. (One agreed exception: P8 owns the settlement of Tierwatch *content*, which lives in `10 Settlements & Locations/Minor Settlements.md`; P2 owns `The Silver Stairs.md` itself — do not both edit it.)

## v2 — postmortem & small-card decomposition (2026-11-23)

**Why v1 failed:** the eight big-scope phase cards (P1,P2,P3,P5,P6,P8,P9,P10) all died the same way — the NVIDIA provider stalled on individual model calls for hours ("unresponsive for 6 consecutive stale attempts… waiting for model response 32,879–35,960s" → exit 130), compounded by quota walls (exit 75) from ~8 concurrent workers and stale-lock reclaims while workers sat waiting on the model. The three cards that survived (P0, P4, P7) were the ones that finished fast. **Lesson: short worker runs with small file scopes finish before a provider stall can kill them, and partial progress lands in the vault incrementally (verified: P2/P3/P8 left good partial pages).**

**v2 rules:** (1) every card owns 1–3 files max and instructs the worker to write each file immediately after finishing it; (2) cards are dispatched in waves of ~6, not 10 at once; (3) old big cards stay `blocked` and are marked SUPERSEDED in their comments — never rerun; (4) blocked-card partials are read and merged, never reverted; (5) **cards that share one file must be gate-serialized** (e.g. P8b-i→P8b-ii, P8c-i→P8c-ii on `The Arteries.md` / `Minor Settlements.md`) — parallel cards may only ever append a distinct new section to a shared file, never rewrite existing sections (P8c-i/P8d on `Minor Settlements.md` worked because P8d only appended); (6) **max 1–2 files per card for content-heavy domains** — the P5a/P5b failure loop (3–5 files, repeated exit-130 stalls) was fixed by blocking the looping cards as `transient` and completing them SUPERSEDED, then splitting into single-file cards (P5a-i/P5a-ii, P5b-i, P5b-d1..d4); (7) running cards cannot be force-completed from orchestrator tools — use `kanban_block(kind=transient)` first, then `kanban_complete`; `kanban_link` refuses to add parents to already-running children, so create gating links BEFORE the dispatcher claims a card; (8) **serial execution is ON** (user directive 2026-11-25): `kanban.max_in_progress=1`, `max_in_progress_per_profile=1`, `max_spawn=1`, `dispatch_interval_seconds=30`, `dispatch_stale_timeout_seconds=3600` in `~/.hermes/config.yaml` (gateway) and the loremaster profile config — exactly one worker runs at a time; never create parallel cards expecting concurrency; (9) **ROOT CAUSE of the P5a-i restart loop (2026-11-25 investigation)**: the NVIDIA NIM endpoint rate-limits the API key (live HTTP 429s) and drops streams mid-response; each worker call carried ~83k-token context, so after 5–6 stale streams the breaker aborted the call, the worker exited 75, and the dispatcher requeued it as "quota wall" WITHOUT counting a failure — an infinite loop that never reached the card's single write. Mitigations: serial dispatch (rule 8), `providers.nvidia.stale_timeout_seconds=120` in the loremaster profile config (abort stalled calls in ~2 min, verified), and **context-lean cards**: bodies must be self-contained and instruct the worker to read ONLY the target file(s) and write immediately (max ~3 tool calls before first write) — smaller context = less quota burn and a lower scaled stale threshold.

## ▶ RESUMED (2026-11-25, user directive after rate-limit reset — endpoint probed clean: 3x HTTP 200)
NVIDIA endpoint rate-limited → all kanban dispatch OFF (`kanban.dispatch_in_gateway=false` in `~/.hermes/config.yaml` + loremaster profile config). No cron jobs, no running workers. **Resume:** set `dispatch_in_gateway` back to `true` in both configs, then `kanban_unblock t_1e179af3` (orchestrator executes `Society and Culture.md` directly — 9 worker runs were killed by provider stalls before writing); P10a (`t_173417e0`) auto-promotes when that parent completes. Do NOT use `hermes pause` — it also holds gateway turns and would freeze this chat.

### v2 card registry (small-scope children of `t_a2794230`; old P1–P10 big cards completed as SUPERSEDED)

| Card | Kanban id | Scope | Gate |
|---|---|---|---|
| P1a spine A | `t_fff1d519` | `03 Nations & Politics/Horolon.md`, `04 History & Timeline/History of Chaturstahn.md` | wave 1 (running) |
| P1b spine B | `t_8404ec61` | `01 World & Cosmology/Greenora.md`, `02 Continent & Geography/Chaturstahn.md` (gap-fill) | wave 1 (running) |
| P2a provinces | `t_3791d500` | 3 thin `02 .../Provinces/` pages + `Provinces.md` index | wave 1 (running) |
| P3a gov thin pages | `t_0db85c3e` | `05 .../Government of Horolon.md`, `Regnal Cycle.md`, `The Everbell.md`, `Casement Plaza and the Panopticon.md` | wave 1 (running) |
| P6a religion | `t_8c660963` | `08 .../Religion and Ideology.md` + NEW Cult of Reversa + Heresies/Death Rites | wave 1 (running) |
| P8a settlements | `t_dfb68a1b` | `10 .../Milonui.md`, `Celestis.md`, `The Vayudhara.md` | wave 1 (running) |
| P1c-i geography A | `t_76e9fb32` | `Geography of Chaturstahn.md`: Major Landforms + Waterways sections | ready |
| P1c-ii geography B | `t_b11c43a1` | `Geography of Chaturstahn.md`: Regions + Travel times + polish | gated on `t_76e9fb32` |
| P2b | `t_5ac371da` | `The Mont and the Spire.md` + `The Silver Stairs.md` polish/cross-links | done (2,670w / 2,036w) |
| P5a-i2 society (context-lean) | `t_1e179af3` | `07 .../Society and Culture.md` single file, ONE write, read only the target file | ready |
| P5a-ii species+arch | `t_bcac8f9d` | `07 .../Species of Chaturstahn.md` + `Architecture of Chaturstahn.md` | running |
| P5b-i primordial polish | `t_b5875ae1` | `07 .../Languages - Primordial.md` merge 2,053w partial + link dialect pages | running |
| P5b-d1 Aquan | `t_a1918d06` | NEW `07 .../Aquan.md` | running |
| P5b-d2 Ignan | `t_08cc5923` | NEW `07 .../Ignan.md` | running |
| P5b-d3 Terran | `t_dd462bf3` | NEW `07 .../Terran.md` | running |
| P5b-d4 Auran | `t_7abe2e68` | NEW `07 .../Auran.md` | gated on `t_a2a12263` (retired) |
| P8b-i arteries 1 | `t_683e98dc` | `The Arteries.md`: Function + first four arteries (half-scope, incremental writes) | running |
| P8b-ii arteries 2 | `t_4652875b` | `The Arteries.md`: last three arteries + Silver Stairs cross-section + rivers tables | gated on `t_683e98dc` |
| P8c-i minors A | `t_087bdaf6` | `Minor Settlements.md`: deepen Hinapuna, Lanipuna, Qalbqala, Klippeborg, Anilapuri stubs | running |
| P8c-ii minors B | `t_0f7fb0d3` | `Minor Settlements.md`: Vahryana, Pressure Reach & Overspill, add Tierwatch, page polish | gated on `t_087bdaf6` |
| P8d minors (gazetteer) | `t_6510a031` | `Minor Settlements.md` append: 13 unplaced gazetteer towns | gated on `t_dfb68a1b` |
| P9a people | `t_05af2e2f` | `11 .../Caeden Weirwell.md`, `Notable Figures.md` + NEW `The Cronarchs.md` | gated on `t_fff1d519` |
| P10a polish | `t_173417e0` | `12 .../Geopolitics.md`, link validation, contradiction sweep, in-world documents, final index sync | **done 2026-11-29** — Geopolitics 394w→1,792w; final scan 2,525 links / 0 red / 0 bad anchors; 8 in-world docs; OQ triage appended; contradiction #1 ⚠ left (no DM ruling), #2 verified swept; index + Home synced |

**Concurrency policy (DM-confirmed 2026-11-23: provider rate limit is fixed, will not change):** run in gated waves instead of many-at-once. Fewer concurrent workers = fewer simultaneous requests = fewer quota-wall exits (which requeue without counting as failures anyway); the fatal failure mode is a single model call stalling for hours, which concurrency cannot prevent — that is why every card is small-scope and writes each file immediately. If a card stalls and exhausts retries, it is completed as SUPERSEDED and replaced by smaller children; its vault partials are merged, never reverted.

## Phase table

| Phase | Goal | Definition of done |
|---|---|---|
| **P0** | Vault foundations: conventions, badges, provenance, repaired links, plan | All 7 P0 acceptance criteria met; every non-archive page badged; underscore links remapped; broken links reported; `000_Index` lists every page with status ✅ |
| **P1** | A reader understands the continent's shape, story, and central mystery (the 3554 Calamity) from the five spine pages alone | 4-pass complete per page; quality bar met; ecology/climate per region; era-by-era history with causes AND consequences; Calamity kept as open mystery with evidence + competing theories |
| **P2** | Every province is a place you could live in — own ecology, economy, politics, grievances | Each province page: geography+climate+ecology, government, culture (values/taboos/rites/food/dress/slang/prejudices), economy w/ prices, settlements table, history wounds, sensory detail; Mont geology + Heart-Engine; Silver Stairs engineering |
| **P3** | The Cronarchy is an institution with history, contradictions, and real costs | Cogs and Faces sections created (legislative/judicial structures); Dial incumbents named w/ desire/flaw/secret; full Rite of Prime history; Turns table; Constitution articles; law & justice incl. time-travel law enforcement; Clovis Coup rename applied |
| **P4** | Economy makes sense end-to-end — scarcity, value, labor, profit, underground economy | Supply chains, guild power blocs, concrete prices in Ticks, worked currency example, High Mint operations + repo protocol, trade routes (answers Open Q24), Amber/Porcelain contradiction proposed for resolution |
| **P5** | Culture with real depth + languages that feel constructed | Festivals/fashion/meals deepened w/ history; class, education, crime, daily life; six architecture styles w/ materials+costs; four dialect pages w/ phonology, grammar sketch, 40–60 lexicon entries, proverbs, taboo words; species canon list proposed; Provinces index created; dialect/Provinces links resolve |
| **P6** | Belief systems with real internal complexity | Sanctity of Motion as lived ideology; Cult of Reversa (who knows, rituals, goals); provincial folk rites w/ history; death rites & Deja soul pockets in practice; heresies (Stilled Gear, Rust Apostles, Celestis loyalists); what people believe that is wrong |
| **P7** | Magic/tech with hard rules, costs, stigma — systems reflect the society that built them | Arcanomechanics fields/materials/education/licensing; NGNE levels + Seraph ranks + COLLECT/COLLATE/CLINCH; CEASE classes + recorded strikes + safeguards; Codex custody chain; drones doctrine; Analytical Engine + Belman; Chronometer Protocols history; Clockwork Cant full phrasebook; NEW 5e magic rules page; NEW Artifacts & Relics page |
| **P8** | Settlements with layered spatial logic | Mainspring 12 tiers detailed; Milonui wedges + twin mouth-cities; Celestis ruins + Vayudhara behavior; each of 7 Arteries; EVERY Minor Settlements entry fleshed (incl. gazetteer towns: Kaiwailo, Naluwaile, Malaloko, Lahabsaray, Dukhandar, Zharduq, Sirajik, Steinholm, Malmfjall, Grundsted, Rødvik, Vyomashanti, Pranasthana, Tierwatch) |
| **P9** | NPCs with desires, flaws, secrets, relationships, debts | Caeden full deep-dive; Villiard I, Ana Bray, Clovis Bray bios; all 11 Dial Hands named; provincial rulers proposed (Open Q16); Kirin Cedric; new NPCs (guildmaster, merchant prince, Goblopolis handler, professor, Terran king, Ignan prince, Auran monk, Dregs criminal, Celestis pilgrim) |
| **P10** | Close out the world | Broken Links Report at zero (or DM-accepted exceptions); all 26 Open Questions triaged; ⏳ approvals proposed; Contradictions resolved or DM-flagged; 6–10 in-world documents (oblique voice); link-validation re-run; `000_Index` + Home final sync; every page badged |

## Subgoals per phase (all phases)

1. Read the existing page(s) and related pages first; mine `_archive_v1` for ideas (never copy wholesale).
2. Run the 4-pass process (draft → self-critique vs. quality bar → deepen → polish & cross-link) — see [[00 Welcome/Conventions]] §7.
3. Apply the quality bar (Conventions §9): all relevant of the 11 aspects; concrete over abstract; in-world voice; contradictions and mystery; anti-bland.
4. Keep badge + provenance correct; set `Active Development` while working; log any invented content as ⏳ in [[12 Campaign & Meta/Approvals Pending]].
5. Keep/extend the `## Open Questions` footer on lore pages; add page-specific gaps to [[12 Campaign & Meta/Open Questions]].
6. Repair/extend wikilinks; new broken links go to [[12 Campaign & Meta/Broken Links Report]].
7. Update [[000_Index]] TOC + status for every touched page.
8. Report changed files + decisions in the Kanban card completion metadata; spawn child cards for follow-ups instead of scope-creeping.

## Working agreements with the DM

- DM canon always wins; loremaster invention is ⏳ until approved ([[12 Campaign & Meta/Approvals Pending]]).
- Known contradictions are recorded, not silently fixed: see **Contradictions** in [[12 Campaign & Meta/Approvals Pending]].
- `_archive_v1` is never deleted and never edited for canon.

## Open Questions

See [[12 Campaign & Meta/Open Questions]].
