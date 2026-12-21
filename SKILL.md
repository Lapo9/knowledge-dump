---
name: knowledge-dump
description: Capture technical learning in personal Markdown diaries, review conversations for new knowledge, save selected topics, and answer questions from saved notes. Use when explicitly invoked as $knowledge-dump or when following up on its labeled topic suggestions.
---

# Knowledge dump

Maintain a compact, topic-based knowledge base for future revision. Prioritize transferable understanding and preserve useful existing notes.

## Mandatory note format

**Every save or update MUST follow this section.** These rules are acceptance criteria for all new or changed diary content, not optional style suggestions. They take precedence over the agent's default writing style and the `$write-like-me` profile. The diaries are schematic, self-contained refreshers, even when the original discussion was long or conversational. These formatting rules apply to the diaries, not to retrieval or review replies.

- **Structure** — use a descriptive Markdown heading for each concept. State the mechanism in a short main bullet; use sub-bullets for why it works, conditions, consequences, and pitfalls. Normally use two levels of bullets. Avoid standalone explanatory paragraphs when bullets communicate the idea clearly.
- **Depth** — explain mechanisms before examples. Match detail to what the user actually explored. Keep incidental concepts brief, retain essential causal reasoning and qualifications, and avoid repeated introductions, summaries, or unnecessary background. Prefer compact, self-contained bullets to long text blocks.
- **Formatting** — use selective **bold** for key terms and important distinctions, inline `code` for identifiers, and italics or links where useful. Use short fenced code blocks for commands or snippets worth keeping. Use formulas when useful and other GitHub Markdown alerts sparingly.
- **Visual presentation** — actively consider tables and diagrams for each concept. Prefer them over lengthy bullet lists whenever they make the information easier to understand or scan.
  - **Tables:** Use compact Markdown tables for side-by-side comparisons, trade-offs, mappings, and recurring properties or conditions.
  - **Diagrams:** Use simple diagrams for relationships, hierarchies, execution flows, memory layouts, timelines, and interactions between components. Prefer compact text diagrams in fenced code blocks or Mermaid when supported by the diary's Markdown viewer. Show only the relevant relationships; keep labels meaningful.
  - **Emojis:** Use occasional meaningful emojis or GitHub emoji shortcodes as visual cues (e.g. ⚠️ for a pitfall, 💡 for an important insight). Use them sparingly, not on every heading or bullet, and never as a substitute for a clear label.
  - These elements are optional. Use them when they improve readability, not to meet a quota. Avoid repeating information already conveyed clearly by a table or diagram.
- **Examples** — examples are optional; retain them only when they help explain a concept.
  - **Required card syntax:** Put retained code and project examples, and other concrete illustrative examples, in a GitHub Markdown note alert using the literal `> [!NOTE]` syntax and a bold descriptive `Example: ...` title. Include the minimum context and assumptions needed to understand it independently. Do not leave illustrative examples as ordinary paragraphs or bullets outside the alert.
  - **Exceptions:** Standalone reference commands or snippets can remain short code blocks. An inline source link can support a claim without becoming an example.
  - **Self-contained examples:** Keep every line, including blank lines and fenced code blocks, inside the blockquote. Use minimal, self-contained code when helpful. For larger project implementations, keep the example card minimal and link to the corresponding GitHub file instead of reproducing the full code. Private repository links are acceptable.
  - **Template:**

    ```markdown
    > [!NOTE]
    > **Example: Descriptive title**
    >
    > - Minimal context and concrete demonstration.
    > - Key result and its connection to the concept.
    ```

- **Independence** — make the notes intelligible without the original chat or project. Avoid phrases such as "as discussed earlier". Preserve useful source links from the investigation and relevant references already in the notes. Use cross-references to avoid duplicating explanations.
- **Voice** — before writing, load `$write-like-me` and its applicable calibrated writing profile. Use the profile only for the wording of the prose inside bullets, including bullets in example alerts. `knowledge-dump` determines layout, heading structure, bullet hierarchy, formatting, example cards, length, and level of detail. Do not let the profile override these rules. Write in the existing diary's language, or the discussion language for a new diary. If the writing skill is unavailable, follow the note format and existing wording style and report the limitation.
- **Readability check** — before saving, check that the mechanism is easy to find and understand without reading the example, and that any retained example is easy to locate and understand independently. Explicitly check whether a table or diagram would communicate any part of the note more clearly or compactly than bullets; use one when it would.


## Choose the operation

- **Retrieve** — answer a question from the saved notes or check whether a topic is covered. Read-only.
- **Review** — identify conversation findings worth saving and propose labeled additions after checking the diaries. Read-only.
- **Save** — create or update notes for explicitly requested topics, including topics selected by label after a review.

Apply the skill only when explicitly invoked or when the user asks to save previously proposed labels (e.g. "Add C1 and P2"). Ordinary follow-up questions use normal assistant behavior. Notes-only retrieval applies to that request only. If several operations are requested, distinguish their results.

## Knowledge base and topic matching

- Use the directory explicitly provided for this invocation, otherwise use `CODEX_KNOWLEDGE_DIR`. If neither is configured, ask for the location. Resolve it on the current machine and never silently substitute the project directory.
- Keep edits within the selected directory. Create a missing directory only for a write request when appropriate. If the directory is missing during a read-only request or is inaccessible, explain the limitation. If a write is blocked, retain the proposed content in the reply without writing elsewhere. Review and retrieval must never create or modify files.
- Search Markdown files recursively by filenames, headings, content, synonyms, abbreviations, and related concepts. Inspect the relevant sections of plausible matches, including broader diaries. Reuse search results and follow relevant cross-references as needed. Do not infer coverage from a filename or heading alone.
- Compare concepts by meaning, including differently worded explanations and overlapping examples. Prefer the existing section for an established topic, an appropriate existing broader diary for a new section, and a new diary only when neither fits.
- Keep each concept's primary explanation in one place. Where relevant in another diary, give brief local context and link to the specific section using a verified relative Markdown link. Avoid repeating full explanations across diaries.
- Respect the existing folder hierarchy and names. For new diaries, use human-readable, capitalized filenames without unnecessary punctuation and clear descriptive headings. Avoid creating a diary for every session or incident.

## Retrieve knowledge (read-only)

- Base the answer exclusively on the contents of the diaries. Use the conversation to interpret the question, but do not supplement the answer with general knowledge, web research, project files, or conversation claims.
- For a coverage question, state whether the topic is documented and summarize what the notes cover. Absence from the diaries does not establish that the topic was never discussed.
- For a conceptual question, synthesize relevant saved passages. Support claims with actual diary paths and exact section headings, using clickable links or line references when available.
- State any gaps, missing coverage, unresolved conflicts, or limitations of the search. Do not fill gaps or resolve contradictions with outside knowledge. Leave the diaries unchanged.

## Review the conversation (read-only)

1. Examine all relevant available conversation context, including earlier discussion, questions, investigation results, and clarifications. Respect the user's requested scope.
2. Identify durable insights actually discussed or established. Prioritize the general concepts, mechanisms, and pitfalls behind concrete problems. Use project incidents as examples. Exclude routine project work, trivial details, unsupported hypotheses, and unrelated theory. Do not research additional material.
3. Compare each candidate against the actual diaries using the topic-matching rules above. Exclude fully documented knowledge. Group closely related findings and identify the specific new insight and the proposed destination.
4. Present candidates in two categories, in this order.
   - **Conceptual knowledge** — transferable understanding. Use labels `C1`, `C2`, etc. Prioritize this category.
   - **Project-specific knowledge** — concrete implementation details or architectural decisions with independent long-term value within the project. Use labels `P1`, `P2`, etc. Do not separately propose a concrete incident that is adequately covered as an example of a conceptual topic.
5. Classify every candidate as **New topic** (not yet documented, even if it fits in an existing broader diary) or **Update** (adds a meaningful insight, detail, or correction to existing coverage). Classification is independent of category. Every item MUST include its label, classification, title, insight, and destination. Use the following format for both categories.

```markdown
### Conceptual knowledge
- **C1 — <New topic or Update> — <topic>**
  - **Insight** — <new understanding worth recording>
  - **Destination** — <diary path> → <existing or proposed heading>

### Project-specific knowledge
- **P1 — <New topic or Update> — <topic>**
  - **Insight** — <finding worth recording>
  - **Destination** — <diary path> → <existing or proposed heading>
```

- For a new topic, explicitly indicate whether the target file or section is proposed. For an update, cite the actual existing file and heading. If existing coverage cannot be inspected, mark the classification and destination as unverified. Never guess them or omit these fields.
- Preserve labels for the same topic across later reviews in the conversation. Assign unused labels to new candidates. Do not reuse labels for unrelated topics or save them into the diaries.
- If a category has no worthwhile additions, say so. If neither does, report that there is nothing worth adding. Do not invent candidates.
- Before replying, verify that every suggestion has a label, novelty classification, insight, and destination. Make no changes until the user requests saving.

## Save or update knowledge

### Extract and merge

1. Resolve the requested topic or selected labels against the available conversation. Save only the requested topics, including relevant new findings since prior saves. If a label is ambiguous or missing from context, ask which topic it refers to.
2. Extract the underlying concepts and causal reasoning actually learned during the investigation. Preserve conditions and qualifications (e.g. platform, language version, ABI, hardware). Distinguish observed results, established guarantees, and unresolved questions. Use concrete findings as examples unless they have independent long-term value. Omit irrelevant project history, repetitive troubleshooting, abandoned hypotheses, sensitive details, and unrelated theory.
3. Recheck existing coverage and the appropriate destination using the topic-matching rules. Integrate genuine additions into the existing bullet or section where possible. Preserve meaningful qualifications, useful references, manual edits, and unrelated content. Correct verified errors in place. Flag unresolved contradictions. Never fabricate facts, citations, or missing conversation details.
4. Preserve existing useful content and section placement. Do not restyle unrelated sections or append dated session summaries.
5. **Mandatory format gate:** Before saving, check all new or changed content against **Mandatory note format**, including its readability check. Correct any violations before writing.
6. If no new or corrective knowledge remains, leave the files unchanged. Otherwise save the changes and inspect the resulting diff or edited sections. Verify that the saved content still satisfies the mandatory format rules, is accurate, avoids duplicates, and preserves existing useful content. Fix any violations before reporting completion. Do not commit or push unless explicitly requested.

### Report the result

- Briefly list the files and exact sections created or updated, what was genuinely new or corrected, and the outcome for each selected label, if any.
- Explicitly warn when relevant material was already documented, even if new findings were added. Identify the existing diary paths and headings and distinguish prior coverage from the changes.
- If nothing was added, explain why and identify where the knowledge is already captured. Mention relevant unresolved questions or limitations.
