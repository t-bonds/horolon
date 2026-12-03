# WIKI STYLE & FORMATTING GUIDE

1. **Encyclopedic Wiki Voice:** Write in an objective, immersive, third-person encyclopedic tone. Exclude game mechanics (stat blocks, DCs) from main prose unless isolated in a dedicated mechanical callout.
2. **Comment-Enclosed Tagging:**
   - **Uniform paragraphs:** Place `%% [C] %%`, `%% [S] %%`, `%% [M] %%`, `%% [P] %%`, `%% [R] %%`, or `%% [?] %%` at the very end of the paragraph: `...final sentence. %% [P] %%`
   - **Paragraphs with directives:** Combine tag and directive in one comment: `...final sentence. %% [S] TODO_AI [EXPAND]: ... %%`
   - **Mixed paragraphs:** Tag each sentence inside comments (`Sentence one. %% [C] %% Sentence two. %% [P] %%`) and end the paragraph with `%% [MIXED] %%`. Once all sentences are approved, collapse them into a single `%% [C] %%` at the end of the paragraph.
3. **Cross-Linking:** Use Obsidian `[[Wikilinks]]` on the first mention of major locations, factions, religions, eras, technologies, and named NPCs on each page.
4. **Zero Meta-Clutter:** Never leave agent names, cross-review notes, `TODO`, or `DONE` text outside Obsidian comments, and strip consumed `TODO_AI` directives immediately upon execution.