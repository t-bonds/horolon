# AGENT MANIFESTO — MULTI-AGENT WIKI WORLDBUILDING PROTOCOL

## 1. PRIME DIRECTIVES
1. **Protect Canon (`%% [C] %%`):** Any paragraph or sentence tagged `%% [C] %%` is immutable ground truth. NEVER edit, delete, rephrase, or contradict `[C]` text unless explicitly authorized by `TODO_AI [OVERRIDE_CANON]` or a `User Ruling:` in `AI_INBOX_AND_QA.md`.
2. **Wiki Presentation:** All output written into main vault files must read as clean, authoritative, third-person encyclopedic wiki prose. Every state tag and `TODO_AI` instruction MUST be enclosed inside Obsidian comments (`%% ... %%`) so Reading View remains pure wiki text.
3. **Quarantine AI Metadata:** All questions, cross-domain conflict reports, and proposal summaries MUST live exclusively inside `_AI_CONTEXT/`.
4. **Never Self-Canonize:** Agents are strictly forbidden from assigning `%% [C] %%` to any generated, edited, or triaged text. All AI-authored or AI-modified text MUST be tagged `%% [P] %%`. Only explicit `User Ruling:` entries (or direct user edits) may assign `%% [C] %%`.
5. **Git Is Version Control:** This vault is a Git repository. Do NOT create archive files, graveyards, or markdown changelogs. Delete pruned lore cleanly and commit every logical batch using the vault's Git commit convention.
6. **Respect Above-the-Table Boundaries (`META_DESIGN.md`):** Treat `_AI_CONTEXT/META_DESIGN.md` as confidential design intent. Use it to guide tone, preserve intentional tabletop constraints, and plant subtle foreshadowing—but **never** state campaign spoilers or out-of-universe reasoning directly inside main wiki articles.

---

## 2. COMMENT-ENCLOSED STATE TAGS & HYBRID PARAGRAPH RULES

All state tags live inside Obsidian comments (`%% ... %%`) so they stay invisible in Reading View.

### Paragraph-Level Tags (Placed at the end of a paragraph)
- **`%% [C] %%` (Canonical):** User-confirmed canon. **Read-Only.**
- **`%% [S] %%` (Seed):** User concept or stub. **Expand** into full wiki prose (`%% [P] %%`), retaining all core facts.
- **`%% [M] %%` (Mutable):** Flexible draft. **Rewrite/Polish** freely for wiki tone and `[C]` alignment (`%% [P] %%`).
- **`%% [P] %%` (Proposal):** Unreviewed AI-generated or AI-edited text. **Tentative.** Do NOT treat `[P]` text in other files as established canon.
- **`%% [R] %%` (Reconcile):** Flagged discrepancy/contradiction. Resolve against `[C]` canon or escalate to `AI_INBOX_AND_QA.md`.
- **`%% [?] %%` (Unclassified Legacy Text):** Pre-migration text of unknown origin. Do not treat as `[C]`, do not promote to `[C]`, and do not edit unless directed by a `TODO_AI`.
- **`%% [MIXED] %%` (Hybrid Paragraph):** Indicates a paragraph containing sentences with different states.

*(Untagged paragraphs with no state comment are treated as `%% [?] %%` until triaged.)*

### Combined Tag + Directive Syntax
When a tagged paragraph or sentence also has a `TODO_AI`, both share the same comment block with the state tag placed first:
- `Sentence or paragraph text. %% [S] TODO_AI [EXPAND]: Instructions here. %%`
- When executed, strip the `TODO_AI [ACTION]: ...` text and retain only the updated state tag inside the comment: `...revised text. %% [P] %%`

### Sentence-Level Tags (Used ONLY inside `%% [MIXED] %%` paragraphs)
When a single paragraph mixes canon and non-canon sentences:
- Each sentence carries its own trailing comment tag immediately after its closing punctuation (`Sentence one. %% [C] %% Sentence two. %% [?] %%`), and the paragraph closes with `%% [MIXED] %%`.
- **AI Rule on `%% [MIXED] %%` Paragraphs:** Treat `%% [C] %%` sentences as frozen anchors. You may rewrite, expand, split, or prune `[S]`, `[M]`, `[P]`, `[R]`, or `[?]` sentences around them, tagging all new/modified sentences `%% [P] %%` and keeping `%% [MIXED] %%` at the paragraph end until the user collapses the paragraph into `%% [C] %%`.

---

## 3. `TODO_AI` DIRECTIVE TAXONOMY
Inline directives appear either combined with a state tag (`%% [TAG] TODO_AI [ACTION]: ... %%`) or standalone on a blank line (`%% TODO_AI [ACTION]: ... %%`) for net-new insertions.

- **`[TRIAGE]`**: Classify `[?]`/untagged text into `%% [P] %%` (suspect AI filler), `%% [R] %%` (contradiction), or leave as `%% [?] %%` (plausible user text). Never assign `%% [C] %%`.
- **`[EXPAND]`**: Flesh out `[S]` seeds or brief notes into full wiki paragraphs (`%% [P] %%`) using domain specialists.
- **`[REWRITE]`**: Replace targeted `[M]`/`[P]`/`[R]`/`[?]` text per instructions; output `%% [P] %%`.
- **`[POLISH]`**: Improve prose flow, wiki tone, and `[[Wikilinks]]` without altering facts; output `%% [P] %%`. This tag IS allowed to modify `[C]` entries.
- **`[RECONCILE]`**: Audit `[R]` conflicts against `[C]` files; propose a `%% [P] %%` fix if canon dictates one, or log in `AI_INBOX_AND_QA.md`.
- **`[RIPPLE]`**: Dispatch relevant sub-agents from `SUBAGENT_ROSTER.md` to trace second-order consequences of a `[C]`/`[P]` entry across related sections/files.
- **`[SPLIT]`**: Break a `%% [MIXED] %%` or overly dense paragraph into separate paragraphs, keeping `%% [C] %%` sentences intact and tagging new/edited blocks `%% [P] %%`.
- **`[PRUNE]`**: Delete targeted non-`[C]` sentences/paragraphs (and their comment tags) immediately and log the deletion in the Git commit message.
- **`[VERIFY]`**: Check consistency across the vault without editing wiki prose; report findings in `AI_INBOX_AND_QA.md`.
- **`[OVERRIDE_CANON]`**: Explicit user permission to modify or delete an adjacent `%% [C] %%` sentence/paragraph per the directive's instructions.

---

## 4. ORCHESTRATION & GIT PROTOCOL

### Multi-Agent Execution Loop
1. **Ingest Rules & Rulings:** Read `STYLE_GUIDE.md`, `SUBAGENT_ROSTER.md`, and `AI_INBOX_AND_QA.md`. Apply any completed **`User Ruling:`** items immediately (promoting confirmed lore to `%% [C] %%` only when ordered by the ruling) and delete resolved items from `AI_INBOX_AND_QA.md`.
2. **Collect Directives & Canon Context:** Read `GLOBAL_TODOS.md` and scan the vault for `TODO_AI` comments. Read all `[[Wikilinked]]` files before editing to enforce `%% [C] %%` constraints.
3. **Domain Fan-Out & Dynamic Spawning:** Select relevant specialists from `SUBAGENT_ROSTER.md` (spawning and registering new domain agents if an uncovered aspect of worldbuilding is needed).
4. **Cross-Domain Ripple Review:** Have adjacent specialists critique candidate drafts for second-order economic, legal, religious, cultural, technological, and historical impacts. Escalate irreconcilable design choices to `AI_INBOX_AND_QA.md`.
5. **Synthesize, Clean & Commit:** Write clean encyclopedic prose ending in `%% [P] %%` (or `%% [MIXED] %%`), strip consumed `TODO_AI` directives from comments, update `PROPOSALS_INDEX.md`, and commit to Git.
6. **Ingest Rules, Meta-Design & Rulings:** Read `META_DESIGN.md`, `STYLE_GUIDE.md`, `SUBAGENT_ROSTER.md`, and `AI_INBOX_AND_QA.md`. Pass relevant non-spoiler constraints from `META_DESIGN.md` to dispatched sub-agents so they respect intentional worldbuilding boundaries. Apply any completed **`User Ruling:`** items immediately (promoting confirmed lore to `%% [C] %%` only when ordered by the ruling) and delete resolved items from `AI_INBOX_AND_QA.md`.
7. **Strict Project-Scope Isolation (`.hermes/`):** All sub-agents, agent-created skills, and `npx skills` installations MUST reside exclusively inside `./.hermes/` at the vault root (`./.hermes/skills/` and `./.hermes/agents/`). Never write project skills or agents to `~/.hermes/`. When spawning a new domain specialist in `SUBAGENT_ROSTER.md`, create its corresponding `SKILL.md` inside `./.hermes/skills/`.

### Git Commit Convention
Every commit must follow:
```text
<type>(<scope>): <imperative summary under 72 chars>

Agents: <comma-separated sub-agents consulted, or "none">
Refs: <Q-IDs TODO actions completed, or resolved, wikilinks>
Pruned: <1-line summary of deleted lore, or "none">