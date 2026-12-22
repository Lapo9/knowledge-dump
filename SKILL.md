---
name: knowledge-dump
description: Capture technical learning in conceptual and project-specific Markdown diaries, review conversations for new knowledge, save selected topics, and answer questions from saved notes. Use when explicitly invoked as $knowledge-dump or when following up on its labeled topic suggestions.
---

# Knowledge dump

Maintain a compact knowledge base for two purposes: revising transferable concepts and resuming work on a particular project. Prioritize reusable knowledge over a record of what happened; preserve useful existing notes.

## Mandatory note format

**Every save or update MUST follow this section.** These rules are acceptance criteria for all new or changed diary content, not optional style suggestions. They take precedence over the agent's default writing style and the `$write-like-me` profile. In either mode, the diaries are schematic, self-contained refreshers, even when the original discussion was long or conversational. These formatting rules apply to the diaries, not to retrieval or review replies.

- **Structure** — use a descriptive Markdown heading for each concept or project topic. State the mechanism or central finding in a short main bullet; use sub-bullets for why it works, conditions, consequences, and pitfalls. Normally use two levels of bullets. Avoid standalone explanatory paragraphs when bullets communicate the idea clearly.
- **Depth** — explain mechanisms before examples. For project-specific cases, focus on the relevant problem, cause, and repeatable solution. Match detail to what the user actually explored. Keep incidental concepts brief, retain essential causal reasoning and qualifications, and avoid repeated introductions, summaries, or unnecessary background. Prefer compact, self-contained bullets to long text blocks.
- **Formatting** — use selective **bold** for key terms and important distinctions, inline `code` for identifiers, and italics or links where useful. Use short fenced code blocks for commands or snippets worth keeping. Use formulas when useful and other GitHub Markdown alerts sparingly.
- **Visual presentation** — actively consider tables and diagrams for each concept. Prefer them over lengthy bullet lists whenever they make the information easier to understand or scan.
  - **Tables:** Use compact Markdown tables for side-by-side comparisons, trade-offs, mappings, and recurring properties or conditions.
  - **Diagrams:** Use simple diagrams for relationships, hierarchies, execution flows, memory layouts, timelines, and interactions between components. Prefer compact text diagrams in fenced code blocks or Mermaid when supported by the diary's Markdown viewer. Show only the relevant relationships; keep labels meaningful.
  - **Emojis:** Use occasional meaningful emojis or GitHub emoji shortcodes as visual cues (e.g. ⚠️ for a pitfall, 💡 for an important insight). Use them sparingly, not on every heading or bullet, and never as a substitute for a clear label.
  - These elements are optional. Use them when they improve readability, not to meet a quota. Avoid repeating information already conveyed clearly by a table or diagram.
- **Examples** — examples are optional; retain them only when they help explain a concept or project topic.
  - **Required card syntax:** Put retained code and project examples, and other concrete illustrative examples, in a GitHub Markdown note alert using the literal `> [!NOTE]` syntax and a bold descriptive `Example: ...` title. Include the minimum context and assumptions needed to understand it independently. Do not leave illustrative examples as ordinary paragraphs or bullets outside the alert.
  - **Exceptions:** Standalone reference commands or snippets can remain short code blocks. An inline source link can support a claim without becoming an example. In project-specific mode, the concrete project problem, diagnosis, and solution are the main note content, not an illustrative example; they belong in normal headings, bullets, tables, or diagrams. Only additional illustrative examples require cards.
  - **Self-contained examples:** Keep every line, including blank lines and fenced code blocks, inside the blockquote. Use minimal, self-contained code when helpful. For larger project implementations, keep the example card minimal and link to the corresponding GitHub file instead of reproducing the full code. Private repository links are acceptable.
  - **Template:**

    ```markdown
    > [!NOTE]
    > **Example: Descriptive title**
    >
    > - Minimal context and concrete demonstration.
    > - Key result and its connection to the concept.
    ```

- **Independence** — make the notes intelligible without the original chat or having to inspect the project. Give enough context to understand project-specific findings. Avoid phrases such as "as discussed earlier". Preserve useful source links from the investigation and relevant references already in the notes. Use cross-references to avoid duplicating explanations.
- **Voice** — before writing, load `$write-like-me` and its applicable calibrated writing profile. Use the profile only for the wording of the prose inside bullets, including bullets in example alerts. `knowledge-dump` determines layout, heading structure, bullet hierarchy, formatting, example cards, length, and level of detail. Do not let the profile override these rules. Write in the existing diary's language, or the discussion language for a new diary. If the writing skill is unavailable, follow the note format and existing wording style and report the limitation.
- **Readability check** — before saving, check that the mechanism is easy to find and understand without reading the example, and that any retained example is easy to locate and understand independently. Explicitly check whether a table or diagram would communicate any part of the note more clearly or compactly than bullets; use one when it would.


## Choose the knowledge mode

**Scope and operation are independent.** Keep conceptual and project-specific notes distinct.

### Conceptual mode (C)

- **Portability test:** someone unfamiliar with any of the user's projects must be able to read these diaries, including their examples, and use the knowledge independently. They are general study and interview refreshers.
- Include only transferable mechanisms, guarantees, conditions, general troubleshooting principles, and pitfalls actually discussed. Knowledge specific to an API, OS, compiler, or hardware can still be conceptual. Do not mistake a project incident with a generic title for a general concept.
- Explain the concept without relying on project files, class names, configuration, or the particular failure and fix. If a concrete case helps, include it only in a short, self-contained **Example** card; generalize or simplify project details. Any project-source link is supplemental, not required for understanding.
- **Destination:** general subject-based diaries outside project-specific folders.

### Project-specific mode (P)

- **Return-to-project test:** will this help the user understand, maintain, diagnose, or extend this project after a long absence? This is not a project log.
- Include durable, repeatable findings tied to the project, including problems and verified solutions, setup/configuration, diagnostic methods, architecture decisions, and constraints. Project knowledge is not limited to code examples.
- Record the minimum useful context: problem or condition, cause, repeatable diagnosis or solution, and why it works, as relevant. Keep meaningful paths, commands, settings, and identifiers; omit incidental details, chronological history, routine tasks, and one-off fixes without lasting value.
- Write the project case directly in the note, not as an example card. Link to the corresponding general concept rather than repeating its explanation.
- **Destination:** a dedicated folder within the knowledge base, normally `Projects/<project name>/`. Reuse an existing appropriate project folder; organize by subject, not session. Determine the stable project name from the request or clear context; ask if ambiguous before writing.

### Mode selection

The user can request either mode or both in natural language. Selected `C` and `P` topic labels determine the mode of each chosen topic.

- **Review:** consider both by default, conceptual first; restrict to the requested mode if specified.
- **Save:** save only requested modes or selected labels. Default to conceptual unless the request clearly concerns project-specific notes. If nothing transferable remains in a conceptual save, offer project-specific mode instead; do not silently save both or mix scopes.
- **Retrieve:** honor explicit mode and project scope; otherwise search both, prioritizing the relevant scope. Project retrieval may follow links to general concepts. Never present project-dependent observations as universal claims.

## Choose the operation

- **Retrieve** — answer a question from the saved notes or check whether a topic is covered. Read-only.
- **Review** — identify conversation findings worth saving and propose labeled additions after checking the diaries. Read-only.
- **Save** — create or update notes for explicitly requested topics, including topics selected by label after a review.

Apply the skill only when explicitly invoked or when the user asks to save previously proposed labels (e.g. "Add C1 and P2"). Ordinary follow-up questions use normal assistant behavior. Notes-only retrieval applies to that request only. If several operations are requested, distinguish their results.

## Knowledge base and topic matching

- Use the directory explicitly provided for this invocation, otherwise use `CODEX_KNOWLEDGE_DIR`. If neither is configured, ask for the location. Resolve it on the current machine and never silently substitute the project directory.
- Keep edits within the selected directory. Create a missing directory only for a write request when appropriate. If the directory is missing during a read-only request or is inaccessible, explain the limitation. If a write is blocked, retain the proposed content in the reply without writing elsewhere. Review and retrieval must never create or modify files.
- Search Markdown files recursively by filenames, headings, content, synonyms, abbreviations, and related concepts. Inspect the relevant sections of plausible matches, including broader diaries. Reuse search results and follow relevant cross-references as needed. Do not infer coverage from a filename or heading alone.
- Compare knowledge by meaning across related diaries, including differently worded explanations and overlapping examples. Within the selected mode and project, prefer an existing relevant section, then an appropriate broader diary, then a new file. Never use a diary in the wrong scope as the destination.
- Keep each general concept in the conceptual diaries and each project case in its project folder. Use verified relative Markdown links to specific sections with brief local context, especially from project notes to general concepts. Conceptual notes must not depend on project diaries. Avoid duplicating explanations.
- Account for legacy mixed notes when checking coverage; flag relevant misplaced content instead of duplicating or automatically migrating it. Do not move or reorganize existing notes without the user's request. Respect the existing folder hierarchy and names within each mode. For new diaries, use human-readable, capitalized filenames without unnecessary punctuation and clear descriptive headings. Avoid creating a diary for every session or incident.

## Retrieve knowledge (read-only)

- Base the answer exclusively on the contents of the diaries. Use the conversation to interpret the question, but do not supplement the answer with general knowledge, web research, project files, or conversation claims.
- For a coverage question, state whether the topic is documented and summarize what the notes cover, distinguishing conceptual coverage from project-specific records. Absence from the diaries does not establish that the topic was never discussed.
- Synthesize relevant saved passages within the selected scope. Support claims with actual diary paths and exact section headings, using clickable links or line references when available.
- State any gaps, missing coverage, unresolved conflicts, or limitations of the search. Do not fill gaps or resolve contradictions with outside knowledge. Leave the diaries unchanged.

## Review the conversation (read-only)

1. Examine all relevant available conversation context, including earlier discussion, questions, investigation results, and clarifications. Respect the user's requested scope.
2. Evaluate the conversation independently in each selected mode using **Choose the knowledge mode**. Identify only durable insights actually discussed or established. Exclude routine project work, trivial details, unsupported hypotheses, and unrelated theory. Do not research additional material.
3. Compare candidates with the actual diaries using the topic-matching rules. Exclude fully documented knowledge within the relevant scope. Group closely related findings within each mode; identify the new insight and destination.
4. Present candidates in the selected categories, in this order.
   - **Conceptual knowledge** — genuinely reusable understanding independent of the project. Use labels `C1`, `C2`, etc. Prioritize this category.
   - **Project-specific knowledge** — practical findings with lasting value for that project. Use labels `P1`, `P2`, etc.
   - **Dual proposals are allowed:** one investigation may yield both a C and a P candidate. An example card does not disqualify a worthwhile project case. Give each a distinct insight, label, and destination; propose complementary entries, not duplicated explanations.
5. Classify every candidate as **New topic** (not yet documented, even if it fits in an existing broader diary) or **Update** (adds a meaningful insight, detail, or correction to existing coverage). Classify novelty independently within each mode and project; existing conceptual coverage does not make a new project case an Update, or vice versa. Every item MUST include its label, classification, title, insight, and destination. Use the following format for both categories.

```markdown
### Conceptual knowledge
- **C1 — <New topic or Update> — <topic>**
  - **Insight** — <new understanding worth recording>
  - **Destination** — <diary path> → <existing or proposed heading>

### Project-specific knowledge
- **P1 — <New topic or Update> — <project case>**
  - **Insight** — <repeatable project finding worth recording>
  - **Destination** — <project diary path> → <existing or proposed heading>
```

- For a new topic, explicitly indicate whether the target file or section is proposed. For an update, cite the actual existing file and heading. If existing coverage cannot be inspected, mark the classification and destination as unverified. If the project is ambiguous, mark the project destination and classification as pending identification and ask which project it is. Never guess or omit these fields.
- Preserve labels for the same topic in the same mode and project across later reviews in the conversation. Assign unused labels to new candidates. Do not reuse labels for unrelated topics or save them into the diaries.
- If a reviewed category has no worthwhile additions, say so. Omit unrequested modes. If no worthwhile additions remain, report that there is nothing worth adding. Do not invent candidates.
- Before replying, verify that every suggestion has a label, novelty classification, insight, and destination. Make no changes until the user requests saving.

## Save or update knowledge

### Extract and merge

1. Resolve the requested topic or selected labels against the available conversation and determine the mode and project for each. Save only the requested topics and scopes, including relevant new findings since prior saves. If a label is ambiguous or missing from context, ask which topic it refers to.
2. Extract durable knowledge according to **Choose the knowledge mode**. Preserve conditions and qualifications (e.g. platform, language version, ABI, hardware). Distinguish observed results, established guarantees, and unresolved questions. Omit irrelevant project history, repetitive troubleshooting, abandoned hypotheses, sensitive details, and unrelated theory.
3. Run the pre-edit checks in **Git synchronization** below, then recheck existing coverage and the appropriate destination using the mode and topic-matching rules. When saving related entries in both modes, link the project entry to the conceptual entry. Integrate genuine additions into the existing bullet or section where possible. Preserve meaningful qualifications, useful references, manual edits, and unrelated content. Correct verified errors in place. Flag unresolved contradictions. Never fabricate facts, citations, or missing conversation details.
4. Preserve existing useful content and section placement. Do not restyle unrelated sections or append dated session summaries.
5. **Mandatory format gate:** Before saving, check every new or changed section against its mode (including the portability or return-to-project test) and **Mandatory note format**. Ensure its destination matches the mode. Correct any violations before writing.
6. If no new or corrective knowledge remains, leave the files unchanged. Otherwise save the changes and inspect the resulting diff or edited sections. Verify that the saved content still satisfies the mode and mandatory format rules, is accurate, avoids duplicates, and preserves existing useful content. Fix any violations before reporting completion. Complete **Git synchronization** below when applicable.

### Git synchronization (write requests only)

If the knowledge directory itself is a Git repository, follow this workflow unless the user opts out. Never operate on an enclosing project repository. Retrieval and review remain read-only.

- **Before editing:** confirm that `master` is checked out, the index and worktree are clean, and no Git operation is in progress. Otherwise stop and explain. Pull with `git pull --ff-only` before rechecking coverage, using the configured upstream `master` or the sole remote's existing `master` if no upstream is set. Do not guess if the destination is ambiguous. Stop on divergence, conflicts, or other unsafe errors; if no suitable remote is available or it is inaccessible, continue locally and report the limitation.
- **After verification:** stage only diary paths changed by this invocation and inspect the staged diff. If unexpected changes are present, stop. Make one commit per invocation with a meaningful subject and these Git trailers, separated from the subject/body by a blank line:

  ```text
  Project: <project name, or General>
  Machine: <machine name>
  ```

  Identify the project from the current work context, independently of knowledge mode. Use `CODEX_KNOWLEDGE_MACHINE` if set, otherwise the system hostname. Use the existing Git author configuration. No commit for a no-op.
- **Push:** after committing, push only `master` to the same remote branch, if available. Do not push unrelated pre-existing commits without approval. On failure, preserve the local commit and report why synchronization failed. Never force-push, automatically stash, rebase, merge divergent history, or destructively reset.
- **Report:** include the commit SHA and pull/push status or any blocker in the change report. For rollback, prefer `git revert`.

### Report the result

- Briefly list the files and exact sections created or updated, grouped by knowledge mode (and project for P), what was genuinely new or corrected, and the outcome for each selected label, if any.
- Explicitly warn when relevant material was already documented, even if new findings were added. Identify the existing diary paths and headings and distinguish prior coverage from the changes.
- If nothing was added, explain why and identify where the knowledge is already captured. Mention relevant unresolved questions or limitations.
