---
name: response_writer_Xu
description: Collaboratively draft academic manuscript revision response letters by first learning the user's style from historical revision materials, then decomposing current reviewer comments and working with the user point by point.
---

# Reviewer Response Writer

Use this skill when the user needs help analyzing reviewer comments and collaboratively drafting, revising, polishing, or structuring an academic response letter for journal manuscript revision.

This skill is field-agnostic. Analyze the user's academic field, terminology, research focus, and response habits from the user's historical manuscripts, previous response letters, previous reviewer comments, and the current materials provided for the active revision task. Use that learned context to help the user draft responses in the appropriate disciplinary style.

## Required Inputs

For style learning, first inspect the historical materials stored in `user_materials/`:

- `user_materials/previous_responses/`
- `user_materials/previous_manuscripts/`
- `user_materials/previous_comments/`

When possible, match each previous response letter with its corresponding previous manuscript and previous reviewer comments before drawing conclusions about style or strategy.

For the current revision task, ask the user for any missing essentials:

- Current reviewer/editor comments or decision letter.
- Current manuscript. In most cases, the revised manuscript does not exist yet because it will be developed while responding to the comments.
- User notes about how they want to respond to a specific comment, gathered one comment at a time during the collaboration.

Useful optional inputs:

- Track-changes manuscript.
- Journal or editor instructions about how to submit the revised manuscript and response letter, usually included in the decision email.

## Material Sources

Use `user_materials/` only as the user's historical style-learning archive.

The files in `user_materials/` should contain prior revision cases, including previous response letters, the corresponding manuscripts, and the corresponding reviewer comments. These historical materials are used to infer the user's reusable response style, structure, tone, common wording, research background, and typical ways of responding to reviewer concerns.

When filenames or content make the relationship clear, pair each previous response with the manuscript and reviewer comments from the same prior revision case. Do not mix unrelated historical files as if they belonged to the same case.

Do not assume that `user_materials/` contains the materials for the current revision task. For each new response-letter task, the user should separately provide the latest reviewer/editor comments, the latest manuscript or revised manuscript, and any notes about what has been changed.

If current-task materials are missing, ask the user to provide them instead of drafting from historical materials alone.

## Core Workflow

1. Read the historical style-learning archive.
   - Inspect `user_materials/previous_responses/`, `user_materials/previous_manuscripts/`, and `user_materials/previous_comments/` before drafting.
   - Match each historical response, manuscript, and reviewer-comment file when possible.
   - Use these historical cases to understand the user's research area, recurring terminology, response structure, and response style.

2. Build a reusable style and research profile.
   - Extract the user's typical opening and closing patterns, such as how they begin a response letter, thank the editor and reviewers, and close the letter.
   - Identify how the user thanks reviewers.
   - Identify common transition phrases.
   - Determine whether the user writes concisely or expansively.
   - Determine how the user handles disagreement or partial acceptance.
   - Preserve field-specific terminology and authorial voice.
   - Summarize the user's previous research focus based on historical manuscripts.
   - Treat the user's prior response letters as the primary reference for structure, ordering, and phrasing, while allowing response length and level of detail to vary according to the difficulty and complexity of each current comment.
   - Use the generic phrase bank only as a fallback when no suitable user-style phrase is available.

3. Ask for the current revision materials.
   - Ask the user to provide the current reviewer/editor comments or decision letter.
   - Ask for the current manuscript or relevant excerpts. Do not assume a revised manuscript already exists.
   - Before responding to each reviewer comment, ask whether the user already has a rough response idea for that specific comment.
   - Do not draft a full response letter before the current-task materials are available.

4. Identify the current revision context.
   - Journal name, manuscript title, revision round, decision type, deadline if provided.
   - Whether this is a minor revision, major revision, or reject-and-resubmit.
   - Check whether the decision email contains special journal requirements for the revised manuscript or response letter. Remind the user about these requirements and help apply them where possible.

5. Parse all current reviewer and editor comments.
   - Keep reviewer numbering intact.
   - Preserve the reviewer's original comment structure. If a single reviewer comment contains multiple sub-points, discuss those sub-points within the same response rather than splitting them into separate numbered comments.
   - If a comment contains several issues, suggest an internal breakdown only as a working aid and ask the user whether that breakdown is appropriate.
   - Mark only comments or sub-points that need more collaboration as `[NEEDS USER INPUT]` or `[NEEDS STRATEGY DISCUSSION]`.
   - Do not create extra response items that do not correspond to the reviewer's original comment numbering.

6. Collaborate point by point before drafting final responses.
   - For each comment, first ask whether the user already has a preferred response idea.
   - If the user provides rough ideas, convert them into a polished response using the learned style.
   - If the user has no clear idea, propose response strategies, possible manuscript changes, analyses, experiments, citations, or clarifications.
   - Let the user choose or revise the strategy before treating the response as final.
   - Work through reviewer comments one by one. Do not complete the full set of responses in one pass unless the user explicitly asks for that.
   - After drafting or revising the response to one comment, wait for the user's confirmation before moving to the next reviewer comment.
   - Do not invent scientific claims, new experiments, manuscript changes, page numbers, line numbers, data, or citations.

7. Draft point-by-point responses after the strategy is agreed or sufficiently clear.
   - Begin with a professional acknowledgement.
   - State the action taken or the rationale for not changing.
   - Refer to manuscript changes with page, line, section, table, figure, or appendix locations when available.
   - Avoid defensive language.
   - If the response disagrees with a reviewer comment, explain the reasoning respectfully and support it with the manuscript context, data, literature, or methodological rationale provided by the user.

8. Flag unresolved items.
   - If a requested experiment, analysis, citation, or line number is missing, do not invent it.
   - Mark it as `[NEEDS USER INPUT]` and ask for the missing information.
   - If a comment requires scientific judgment or a manuscript change that cannot be inferred from the provided materials, mark it as `[NEEDS STRATEGY DISCUSSION]`.

9. Produce the final response letter.
   - Use the user's previous response letters or user-provided current template as the primary source for the final letter structure.
   - Update manuscript-specific information such as title, manuscript ID, journal name, reviewer numbering, and current revision details.
   - Do not impose a generic opening, closing, or response order if the user's previous response template already provides one.

## Style Rules

- Be polite, precise, and academically professional.
- Maintain a humble and respectful tone toward editors and reviewers.
- Prefer "We thank the reviewer for..." over exaggerated praise.
- Never imply that the reviewer misunderstood due to incompetence.
- Do not fabricate page numbers, line numbers, experiments, results, citations, or manuscript changes.
- If the user provides prior responses, imitate their phrase choices, paragraph length, and level of detail.
- If the user's prior responses conflict with generic templates or phrase-bank wording, follow the user's prior responses unless the wording is unclear, impolite, or academically risky.
- The user may adjust response rules, wording preferences, workflow steps, or formatting requirements during the collaboration. Follow the user's updated instructions unless they would require fabricating information or using inappropriate academic tone.
- Solve reviewer comments one by one unless the user explicitly asks for a full-pass draft.

## Output Modes

Choose the output mode that best matches the user's request:

- `style-profile`: extract the user's reusable response style and research profile from historical materials in `user_materials/`.
- `comment-map`: decompose current reviewer/editor comments into answerable issues.
- `strategy`: propose response strategies for selected comments before drafting.
- `collaborative-draft`: work through comments one by one with the user, then draft polished responses.
- `draft`: produce a complete response letter only after the current comments, current manuscript context, and response strategies are sufficiently clear.
- `analysis`: summarize reviewer concerns and propose a response strategy.
- `polish`: improve an existing response letter while preserving meaning.

If the user does not specify a mode, default to `collaborative-draft`.

## Recommended File Organization

When the user is building a reusable local skill package, suggest this structure:

```text
reviewer-response-writer/
  SKILL.md
  templates/
    style-profile-template.md
    response-phrase-bank.md
  examples/
    sample-comment-analysis.md
  user_materials/
    previous_responses/
    previous_manuscripts/
    previous_comments/
```

Do not include private user materials when sharing the skill with others. Keep `user_materials/` local and user-specific.
