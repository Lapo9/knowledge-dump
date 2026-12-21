---
name: knowledge-dump
description: Save, merge, retrieve, or identify durable technical knowledge for personal Markdown diaries. Use when the user explicitly invokes $knowledge-dump to capture learning, update previous notes, find topics worth saving from the conversation, save selected topics from a prior review, check whether a topic is covered, or answer a question from the saved notes.
---

# Knowledge dump

Maintain a personal knowledge base of Markdown diaries organized by subject. Capture the reusable understanding gained during a session so the user can revise it months or years later.

## Select the operation

- Apply this skill to the current request when the user explicitly invokes `$knowledge-dump`. Also treat a direct follow-up request to add topics by their previously proposed labels as an explicit write request, even if the user does not repeat `$knowledge-dump`. Ordinary follow-up questions use normal assistant behavior, including general knowledge and available research tools as appropriate. Do not carry the notes-only restriction into later turns.
- When the user asks to save, capture, or update learning, follow the write workflow below. When the user asks whether a topic is covered or asks a question about a concept, follow the read-only retrieval workflow. When the user asks what is worth adding to the diaries, follow the read-only review workflow. If explicitly asked to perform several operations, distinguish their results.

## Locate the knowledge base

- Use the directory the user explicitly specifies for this invocation, otherwise use the `CODEX_KNOWLEDGE_DIR` environment variable.
- Resolve the path on the current machine. If neither source specifies a directory, ask the user where the knowledge base lives before proceeding. Do not fall back to the current project or invent a second knowledge base.
- Use the configured directory for every topic, independent of the current project. If the configured directory does not exist, create it when appropriate for a write request. For read-only retrieval or review, report a missing or inaccessible directory without creating anything. If a write is blocked, explain the problem and preserve the proposed notes without silently writing elsewhere.
- Treat existing Markdown files, including those in subdirectories, as the authoritative knowledge base. Keep edits within the selected directory.

## Retrieve knowledge (read-only)

- Use only the contents of the Markdown diaries in the configured knowledge base as the factual basis for the answer. Use the user's question and conversation context to understand what to search for, but do not use general knowledge, web research, project files, or earlier conversation claims to fill gaps in the saved notes.
- Search across the diaries using the terminology in the question, synonyms, related concepts, headings, and relevant content. Read the matching passages in context before answering. A diary's title alone does not establish that it covers a concept.
- For a coverage question such as "Have we already talked about linkage?", state whether the topic is documented, summarize the relevant coverage briefly, and distinguish between a topic being absent from the notes and it never having been discussed.
- For a conceptual question such as "Why can I have a duplicate singleton?", explain the answer supported by the notes. Synthesize multiple relevant passages when useful, without adding facts or explanations that are absent from them.
- Always point to the source sections using the actual diary paths and exact Markdown heading names. Include line references or clickable file links when supported. If the answer combines several notes, identify which sections support the relevant claims.
- If the notes only partially answer the question, say what they establish and what is missing. If conflicting explanations exist, identify the conflict and cite the relevant sections without resolving it using outside knowledge. If no relevant notes are found, say so plainly.
- Do not create, modify, or reorganize any files during retrieval. Stop after answering from the saved notes. Resume unrestricted discussion if the user subsequently asks a normal question without invoking this skill.

## Review the conversation for learning (read-only)

- When asked what is worth adding to the diaries, examine the available conversation context, including earlier relevant messages, investigations, results, and clarifications. Respect any topic or scope specified by the user.
- Identify reusable knowledge that meets the criteria in **Extract the learning**. Prioritize transferable concepts, principles, mechanisms, and pitfalls behind concrete investigations. Use project-specific incidents as examples of the underlying knowledge when they illuminate it. Skip routine project work, trivial details, repeated explanations, and unsupported conclusions. Suggest only topics actually discussed or established in the conversation. Do not extrapolate into unrelated theory or research additional material.
- Compare each candidate against the actual diary contents using **Find the right diary** and **Merge, deduplicate, and correct**. Exclude topics whose relevant knowledge is already captured. Group closely related findings into one candidate when they belong together.
- Present worthwhile candidates in two categories, in this order.
  - **Conceptual knowledge** — transferable concepts, principles, mechanisms, and technical lessons. Prioritize these suggestions. Use labels `C1`, `C2`, and so on.
  - **Project-specific knowledge** — implementation details, architectural decisions, and concrete findings that have independent long-term value within the project. Use labels `P1`, `P2`, and so on. Omit an incident as a separate suggestion when it is sufficiently covered as an example of a conceptual topic.
- Give each candidate a unique label, a concise descriptive topic title, the specific insight worth recording, and one of the following classifications within its category.
  - **New topic** — the knowledge is not yet documented. Indicate the proposed new diary or new section in a suitable existing diary.
  - **Update** — existing notes cover the topic but the conversation adds a meaningful finding, clarification, or correction. Identify the existing diary path and section heading, and briefly explain what would add value.
- Keep labels stable within the conversation. Preserve the label for the same topic across later reviews and assign unused labels to new candidates. Do not reuse a label for an unrelated topic. If a category has no worthwhile candidates, say so without inventing suggestions.
- Distinguish the novelty of the knowledge from the proposed file change: a new topic may fit into an existing broader diary. Use actual diary paths and headings for existing coverage and label any proposed file or section as such. If the knowledge base cannot be inspected, report that limitation and do not claim that a candidate is new or already covered.
- If no worthwhile new knowledge is found, say so plainly, mentioning relevant existing coverage when helpful. Do not fabricate suggestions to fill the list.
- Do not create or edit any diary during the review. Save selected topics only if the user subsequently requests it using the write workflow (e.g. "Add topic C1" or "Add topics C2 and P1"). Labels are conversation-local selection identifiers. Do not add them to the diaries or create a separate record for them. This mode may use conversation context to identify candidates and diary contents to assess novelty. The notes-only restriction in the retrieval workflow does not apply to a review.

## Extract the learning (write workflow)

- Use the requested topic and relevant conversation context, including earlier messages in the session. For an update, include all relevant new findings since prior saves that are still available in context.
- When the user selects one or more previously proposed topic labels, resolve them against the review in the available conversation and save only the selected topics. Recheck the existing diaries to account for any intervening changes. If a label cannot be resolved unambiguously, ask which topic the user means before writing that topic.
- Extract durable concepts, mechanisms, reasoning, and useful distinctions. Organize notes around the underlying concepts learned during the investigation. Use concrete problems, their symptoms, root causes, and solutions as illustrative examples. Preserve project-specific details when necessary to understand the concept or when they have independent long-term value.
- Prioritize what the user investigated, asked about, tested, or clarified. Include the relevant conceptual background needed to understand those findings independently.
- Preserve meaningful qualifications such as language version, operating system, ABI, compiler, linker, or hardware dependencies. Separate observed results from general guarantees and provisional explanations.
- Retain short, illustrative examples when they improve understanding. Omit irrelevant project history, repetitive troubleshooting, abandoned hypotheses, conversational filler, sensitive details, and implementation minutiae that do not teach a reusable lesson.
- Do not turn the notes into a broad tutorial on adjacent topics or assume that a tentative hypothesis was established. If a useful question remains unresolved, mark it explicitly. Do not invent missing details or imply that unavailable conversation history was reviewed.
- Preserve useful source links established during the investigation and relevant references already in the diaries. Do not fabricate citations.

## Find the right diary

1. Inventory the Markdown files recursively and inspect relevant filenames, headings, and contents. Search using both the requested terms and related concepts, alternative names, abbreviations, and technologies.
2. Read every plausible matching diary, including broader subjects that might already contain the topic. Use the actual contents to determine relevance instead of choosing a path from the filename alone.
3. Prefer updating the existing file or section that already covers the concept. If an existing broader diary has a natural place for the topic, update it there. Create a focused, descriptively named Markdown diary only if no existing diary is a good fit.
4. If the session spans genuinely distinct topics, update the appropriate diaries separately. Keep each fact in one primary location and add a short relative Markdown link only when it helps readers connect related concepts and avoid duplication.
5. Follow the existing folder hierarchy, filenames, naming conventions, and section structure wherever practical. For a new topic with no established convention, use a short lowercase, hyphenated filename and a clear descriptive heading. Do not create a new daily or project-specific file for every session.

## Merge, deduplicate, and correct

- Compare the extracted findings against the existing notes by meaning, including differently worded explanations and overlapping examples. Match concepts across sections and related diaries, not just exact text.
- Leave an already documented fact unchanged unless the conversation adds an important distinction, mechanism, counterexample, or correction.
- Integrate genuine additions into the relevant existing bullet or section. Expand an existing explanation when new information completes it, and add a new bullet or section only when it introduces distinct knowledge.
- If a verified finding contradicts an existing note, correct the affected passage in place. Preserve qualifications and other valid information. If the contradiction cannot be resolved from reliable evidence, flag it clearly instead of silently replacing the old claim.
- Preserve the user's existing useful notes, manual edits, and unrelated content. Do not rewrite entire diaries to impose a new style, add repeated session summaries, or reorganize unrelated files.
- Make repeated invocations idempotent in practice. Saving the same discussion twice should produce no meaningful change. If nothing new or corrective remains, leave the files unchanged and report that the knowledge is already captured.
- Re-read the affected sections before and after editing to check that the update adds genuine information, avoids duplicates, and has not lost useful existing knowledge.

## Writing style

- Before drafting new notes or editing existing notes, locate and load the `$write-like-me` skill, including its applicable writing profile and references. Use it to match the user's calibrated writing style while keeping the explicit knowledge-diary requirements below. Apply it only to new or changed content, without restyling unrelated existing notes. If the writing skill is unavailable, state that in the update report and follow the diary's existing style and the requirements below.
- Write in the existing diary's language, or in the language of the user's discussion when creating a diary.
- Organize knowledge by concept with descriptive Markdown headings and concise multilevel bullets. Use two levels of bullets in most cases and deeper nesting only when it clarifies a complicated relationship.
- Explain the concept and its mechanism first, followed by practical implications, pitfalls, or a concrete example when useful.
- Use **bold** selectively to highlight important concepts, key distinctions, mechanisms, and takeaways for quick revision. Use *italics*, inline `code`, links, and other Markdown formatting where they improve clarity. Avoid highlighting so much that emphasis loses meaning.
- Make each bullet express a meaningful, self-contained idea. Use sub-bullets for why it works, conditions, consequences, and examples.
- Use technical terms precisely. Favor compact explanations that retain the causal reasoning over telegraphic fragments or long paragraphs.
- Use tables for comparisons and mappings when they make the notes easier to scan or more compact. Use other formatting elements such as short code snippets, commands, diagrams, formulas, and GitHub Markdown alerts whenever they improve readability or understanding. GitHub emoji shortcodes (e.g. `:warning:`) are allowed sparingly when they convey useful meaning. Keep examples minimal and avoid unnecessary project-specific code.
- Make the notes usable as a standalone revision resource. Avoid phrases such as "as discussed earlier" and links to conversation history as a substitute for explanation.
- When referencing code or a project, provide a minimal, self-contained example in a GitHub Markdown alert (begin with `> [!NOTE]`, followed by a bold descriptive `Example` title and the example content), including the files or assumptions needed to understand it. Alternatively, introduce the relevant context and link directly to the corresponding GitHub files. Private repository links are acceptable for these personal notes.
- Treat the diaries as compact refreshers. Match the depth of each topic to what the user actually explored, giving more detail to mechanisms they asked about and keeping incidental topics brief. Use short bullets, tables and simple diagrams where they communicate the idea more clearly than prose. Prefer enriching a bullet with a new nuance to repeating its explanation. Retain the qualifications needed for correctness without expanding into adjacent details.
- Use human readable names for the diaries. Capitalize the first letter and avoid non-alphanumeric characters unless they are necessary.

## Finish

- Save the changes to the chosen diary files. Inspect the resulting diff or reread the edited sections to verify that the intended changes were saved and unrelated content was preserved.
- Do not commit or push the knowledge base unless the user asks. Leave version control to the user's normal workflow.
- Give a brief change report after every write request. List the files and exact sections created or updated, the main genuinely new findings, and any corrections or meaningful expansions. When saving selected topics by label, report the outcome for each selected label.
- Explicitly warn the user when the requested topic was already covered, even if the update introduced additional knowledge. Point to the original diary paths and section headings, and distinguish the previously documented concepts from the new additions. If only part of the topic was documented, indicate which part.
- If there are no new findings, say so and identify exactly where the existing coverage is stored. Leave the files unchanged. Report missing information, unresolved contradictions, or style-skill availability problems when they affect the result.
