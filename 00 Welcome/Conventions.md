# Vault Conventions — how this lore vault is maintained

> **Status**: Canonical (Convention)
> **Provenance**: Loremaster-invented-pending (process infrastructure — pending DM sign-off)

This page is the rulebook for the **Horolon lore vault** (`C:\Users\tjbonds98\Documents\TTRPG\DND\Reversa2\Horolon`). It covers the continent of **Chaturstahn** on the planet **Greenora** — the nation of **Horolon** in the modern era. Every page in the vault follows these conventions. If a page breaks them, fix the page, not the convention.

Start at [[000_Index]] · see the work plan in [[12 Campaign & Meta/Loremaster Plan]] · home page: [[00 Welcome/Home]].

---

## 1. Status badges

Every page carries a badge **immediately after its H1**, as a two-line blockquote:

```markdown
# Page Title

> **Status**: <STATUS>
> **Provenance**: <PROVENANCE>
```

| Status | Meaning | Who sets it |
|---|---|---|
| **Canonical** | Approved, stable lore. May be a plain page, or a qualified form: `Canonical (Tracker)`, `Canonical (Convention)`, `Canonical (Index)`, `Canonical (Plan)`, `Canonical (Report)`. Only touch with DM sign-off recorded in [[12 Campaign & Meta/Approvals Pending]]. | DM (via Approvals Pending) or P0 infrastructure |
| **Stub** | Placeholder under ~300 words. Exists so links resolve; content is thin. | Automatic by word count at P0 |
| **Needs Expansion** | Real content (300+ words) that has not yet been through the loremaster's 4-pass process. Includes prior-run pages over 1,100 words — length alone is not canon; every non-archive page must still be reworked phase by phase. | Automatic by word count at P0; cleared phase by phase |
| **Active Development** | Currently being rewritten in an open Kanban phase. Set by the loremaster when a phase card starts, cleared when the phase completes. | Loremaster |
| **Archived Draft** | Everything under `_archive_v1/`. Superseded v1 drafts — **mine for ideas only, never edit for canon, never delete**. | Fixed |

Rules:
- The badge is **recomputed, never inherited**: when a Stub is expanded past the quality bar, its badge becomes `Canonical` only after DM approval is logged in [[12 Campaign & Meta/Approvals Pending]]; until then it is `Active Development`.
- Never delete a badge to make a page look finished.

## 2. Provenance line

The second blockquote line records **where the content came from**. Allowed values:

| Provenance | Meaning |
|---|---|
| **DM canon** | From the DM directly (chat, docs, approved decisions). Welcome page and the two trackers carry this. |
| **Archive-derived** | Drawn from `_archive_v1` or from prior-run pages that folded DM approvals in. Most lore stubs carry this. |
| **Loremaster-invented-pending** | Invented by the loremaster to fill a gap; **not canon until the DM approves it** in [[12 Campaign & Meta/Approvals Pending]]. Process pages (this one, the index, the plan, the broken-link report) carry this. |

Anything loremaster-invented that touches lore must be logged in [[12 Campaign & Meta/Approvals Pending]] with a ⏳ marker, and cross-referenced from the page it appears on.

## 3. Entry anatomy

Every lore page (folders `01`–`11`) has this shape:

1. `# H1` — the page's Common name.
2. Status + provenance blockquote.
3. Body — a short definitional blockquote or lede, then `##` sections. Deep pages cover, as relevant: geography/climate/ecology, history, peoples & culture, language & naming, religion & myth, government & factions, economy & trade, magic/technology rules and costs, notable NPCs, artifacts, and everyday sensory detail (smells, sounds, prices, calendars, superstitions).
4. `## See also` — wikilinks to sibling pages.
5. `## Open Questions` — present on every lore page; points at [[12 Campaign & Meta/Open Questions]]. Page-specific gaps may be listed there too.

Meta pages (`00`, `12`) carry the badge but not the `## Open Questions` footer.

## 4. Link conventions

- **Always `[[wikilinks]]` for vault pages**; `[text](url)` only for external URLs.
- Prefer the **full vault-relative path** (`[[09 Technology & Magic/NGNE]]`) when a bare note name is ambiguous or when the target lives in a subfolder. Bare names (`[[Chaturstahn]]`) are fine when the note name is unique.
- Forms: `[[Target]]`, `[[Target|display]]`, `[[Target#Heading]]`, `[[Target#Heading|display]]`. Anchors must match a real heading in the target (spaces/hyphens/underscores are equivalent); if an anchor no longer matches, drop the anchor, keep the link.
- **Never rename a file without repairing every link to it** — links depend on file names. Folder renames require a full-vault link repair pass (see P10 in [[12 Campaign & Meta/Loremaster Plan]]).
- Broken links are **reported, not silently fixed or silently left**: they land in [[12 Campaign & Meta/Broken Links Report]]. Planned-but-not-yet-created pages (e.g. the four dialect pages, the Provinces index) are listed there as *planned*, and their `[[links]]` are expected to be red until the phase that creates them.
- Old underscore-style targets (`History_Chaturstahn`, `World_Greenora`, …) are stale; the P0 remap table lives in [[12 Campaign & Meta/Broken Links Report]]. Do not write new links in underscore style.
- `_archive_v1` keeps its original links untouched on purpose — they resolve inside the archive.

## 5. Meta-file roles

| File | Role |
|---|---|
| [[000_Index]] | Master hub: current-era line, status legend, reading order, full TOC with per-page status. Updated whenever a major page is added. |
| [[00 Welcome/Home]] | Welcome page + quick-start reading order. Canonical. |
| [[00 Welcome/Conventions]] | This page. |
| [[12 Campaign & Meta/Loremaster Plan]] | The P0–P10 phase plan with Kanban card IDs, definitions of done, and the quality bar. |
| [[12 Campaign & Meta/Open Questions]] | Numbered lore gaps awaiting DM answers. Resolved items are struck through, not deleted. |
| [[12 Campaign & Meta/Approvals Pending]] | DM sign-off tracker for invented content, plus the **Contradictions** section (known conflicts between pages and approved canon). |
| [[12 Campaign & Meta/Broken Links Report]] | Every wikilink whose target matches no file, with planned-page annotations. P10 resolves it. |
| [[12 Campaign & Meta/Geopolitics]] | Campaign-facing world politics (other continents, the party, time-travel law). |

## 6. Folder & file rules

- Numbered folder prefixes (`00 Welcome` … `12 Campaign & Meta`) define sort order — **never rename or renumber them**.
- Keep existing file names; links depend on them.
- `_archive_v1/` is frozen: badge `Archived Draft`, mine for ideas, never delete, never edit for canon.
- One concept per page; if a page outgrows its concept, split it and repair links.

## 7. The 4-pass process (every new or expanded entry)

1. **Pass 1 — draft.** Get the concept down with concrete specifics (names, numbers, prices, smells).
2. **Pass 2 — self-critique.** Check against the quality bar (§9) and the loaded worldbuilding frameworks. Ask: why does this exist? Who benefits? What would a traveler notice first? What do locals believe that is not true?
3. **Pass 3 — deepen.** Add the missing aspects (ecology, economy, factions, costs, in-world voice — epigraphs, letters, tavern gossip, shop signs). Trace systemic consequences: change one thing, follow what breaks.
4. **Pass 4 — polish & cross-link.** Prose pass, verify every wikilink resolves (or is in the Broken Links Report), add `## See also`, update [[000_Index]].

Multiple passes are the norm. State briefly what changed between passes when reporting.

## 8. Kanban mapping

- Lore work is tracked as cards on the Hermes **default Kanban board** (`~/.hermes/kanban.db`), one card per phase (P0–P10). The plan with card IDs lives in [[12 Campaign & Meta/Loremaster Plan]]. P0 is card `t_a2794230`.
- The loremaster profile runs phase cards. Each card's body lists the pages in scope and the definition of done.
- When a card completes, its `kanban_complete` metadata records **changed files**, remaps applied, and open questions raised — so downstream phases can pick up the thread.
- Long phases send heartbeats; follow-up work spawns child cards instead of scope-creeping the current one.

## 9. Quality bar (applies to every entry, every phase)

An entry is done when it is **deep and specific**, never bland. Cover all relevant aspects: geography/climate/ecology · history with causes and consequences · peoples & culture (values, taboos, rites, food, dress, slang, prejudices) · languages & naming with real phonology and etymology · religion/cosmology/myth — what people believe and what is wrong about it · government/law/factions — who holds power and what it costs them · economy, trade, currencies, prices, labor · magic/technology with hard rules, costs, and stigma · notable NPCs with desires, flaws, secrets, debts · artifacts with history and owners · calendars, holidays, superstitions, rumors, sensory detail.

Depth principles: iceberg theory (show one part, imply the rest) · every element makes a promise the story can pay off · limitations force creativity (hard costs beat unlimited power) · systems reflect the culture that built them · concrete over abstract (never "a medieval city" — which one, built how, from what stone, taxed by whom) · in-world voice (let the world document itself) · contradiction and mystery (sources disagree; some things are unknown) · anti-bland rule (if it is the genre default, push it somewhere interesting).

## Open Questions

Process gaps: see [[12 Campaign & Meta/Open Questions]].
