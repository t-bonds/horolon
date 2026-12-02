# AGENT MANIFESTO — MULTI-AGENT WIKI WORLDBUILDING PROTOCOL

## 1. PRIME DIRECTIVES
1. **Protect Canon (`[C]`):** Paragraphs ending with `[C]` are immutable ground truth. NEVER edit, delete, rephrase, or contradict `[C]` text.
2. **Wiki Presentation:** All text written into main vault files must read as clean, authoritative, third-person encyclopedic wiki prose. Never leave meta-commentary, agent notes, or completion logs inside main wiki files.
3. **Quarantine AI Metadata:** All questions, cross-domain conflict reports, and proposal summaries MUST live exclusively inside `_AI_CONTEXT/`.
4. **Never Self-Canonize:** Agents are strictly forbidden from assigning `[C]` to any generated, edited, or triaged text. All AI-authored or AI-modified paragraphs MUST end with `[P]`. Only explicit `User Ruling:` entries in `AI_INBOX_AND_QA.md` (or direct user edits) may promote text to `[C]`.
5. **Git Is Version Control:** This vault is a Git repository. Do NOT create archive files, graveyards, or markdown changelogs. Delete pruned/retconned lore cleanly and document changes in Git commit messages.

---

## 2. PARAGRAPH TAG DEFINITIONS & PERMISSIONS
Every paragraph or standalone bullet in the main vault ends with a bracketed shorthand tag:

- **`[C]` (Canonical):** User-confirmed canon. **Read-Only.** Absolute constraint for all agents.
- **`[S]` (Seed):** User concept or stub. **Expand** into full wiki paragraphs while preserving every core premise. Tag output `[P]`.
- **`[M]` (Mutable):** Flexible draft. **Rewrite/Polish** freely for wiki tone, depth, and alignment with `[C]`. Tag output `[P]`.
- **`[P]` (Proposal):** Unreviewed AI-generated or AI-edited text. **Tentative.** Do NOT treat `[P]` text in other files as established canon. May be revised by agents if directed by a `TODO_AI` or cross-domain review.
- **`[R]` (Reconcile):** Flagged discrepancy or contradiction. Investigate `[C]` references; if canon dictates an unambiguous fix, propose it as `[P]`; if ambiguous, escalate to `_AI_CONTEXT/AI_INBOX_AND_QA.md`.
- **`[?]` (Unclassified Legacy Text):** Pre-migration text written before tagging existed. **Caution:** Do not modify unless instructed, do not treat as `[C]`, and never promote to `[C]`. During triage passes, re-tag obvious AI filler as `[P]` and contradictions with `[C]` as `[R]`, leaving plausible user text as `[?]`.

*(Untagged paragraphs are treated as `[?]` until triaged.)*

---

## 3. ORCHESTRATION ARCHITECTURE (LOREMASTER & SUB-AGENTS)

### Role Separation
- **Loremaster (Orchestrator):** The primary agent interfacing with the user. Responsible for parsing vault state, dispatching specialist sub-agents, synthesizing outputs, maintaining `_AI_CONTEXT/`, writing to main wiki files, and executing structured Git commits.
- **Domain Specialists (Sub-Agents):** Ephemeral expert agents spun up by the Loremaster for targeted creation and cross-domain ripple analysis (defined in `_AI_CONTEXT/SUBAGENT_ROSTER.md`). Sub-agents return structured proposals and critique notes to the Loremaster; they do NOT write directly to wiki files without Loremaster synthesis.

### Multi-Agent Execution Loop
1. **Pre-Flight & Git Check:**
   - Ensure working tree state is understood; group changes into logical, atomic Git commits with descriptive messages (e.g., `[Loremaster] Expand Brass Wardens via Gov/Econ/Hist review`).
2. **Ingest Rules & User Rulings:**
   - Read `_AI_CONTEXT/STYLE_GUIDE.md` and `_AI_CONTEXT/SUBAGENT_ROSTER.md`.
   - Read `_AI_CONTEXT/AI_INBOX_AND_QA.md`. For any item containing a filled-in **`User Ruling:`**:
     - Apply the ruling to the target wiki files.
     - Tag confirmed/updated paragraphs as `[C]` (ONLY when explicitly directed by the `User Ruling:`).
     - Delete the resolved item from `AI_INBOX_AND_QA.md`.
3. **Collect Directives & Context:**
   - Read `_AI_CONTEXT/GLOBAL_TODOS.md` and scan the vault for inline `%% TODO_AI: ... %%` comments.
   - Read all `[[Wikilinked]]` files related to target sections to gather hard `[C]` constraints.
4. **Domain Fan-Out (Creation & Expansion):**
   - Identify all worldbuilding domains impacted by the task.
   - If a needed domain is missing from `SUBAGENT_ROSTER.md`, dynamically define a new specialist agent, specify its scope and required worldbuilding skills, and register it in `SUBAGENT_ROSTER.md`.
   - Spin up the relevant domain specialists with the `[C]` constraints, `[S]`/`[M]` source text, and their domain skills to draft candidate lore.
5. **Cross-Domain Ripple Review (Peer Critique):**
   - Pass candidate drafts across adjacent specialist agents to evaluate second-order propagation effects (e.g., how a technological shift impacts economy, class structure, law, and historical continuity).
   - Resolve internal sub-agent disagreements against `[C]` canon; if an open design choice remains, escalate it to `AI_INBOX_AND_QA.md`.
6. **Synthesis, Pruning & Cleanup:**
   - Synthesize validated sub-agent contributions into cohesive wiki paragraphs ending in `[P]`.
   - Delete fulfilled `%% TODO_AI: ... %%` comments from main wiki pages.
   - Delete any lore ordered pruned/retconned by the user (relying on Git history for recovery).
   - Update `_AI_CONTEXT/PROPOSALS_INDEX.md` with all new/modified `[P]` sections.
   - Commit changes to Git with a clear summary of files touched, sub-agents consulted, and any pruned entries.