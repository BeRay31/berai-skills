# Writing the Title and Description

Write for a reviewer who has not seen the conversation. They should be able to tell from the title and body alone what changed, why, and how it was verified. Read the full diff against the target branch (`git diff <target>...HEAD`) and every commit message first.

## Plain language by default

Use [ISO 24495-1:2023](https://www.iso.org/standard/78907.html) as the writing standard for titles, descriptions, diagram labels, captions, and evidence summaries. Write for the people reviewing this change:

- Give them what they need. Name the affected person, task, and outcome.
- Make it easy to find. Lead with the reason for the change. Put evidence beside the behavior it explains and use headings that name the topic.
- Make it easy to understand. Use familiar words and active verbs. Explain unfamiliar terms on first use and keep exact command, column, and API names where precision matters.
- Make it easy to act. State any choice the reviewer needs to make and what each option would mean.

## Title

- State the outcome in the imperative ("Cache unchanged saves"), under 72 characters.
- Match the prefix and casing of recent titles in the repo (`glab mr list` / `gh pr list`), including ticket ids when they use them.

## Body

Open every description with **Why this PR exists**. In one or two sentences, say who faces the problem, what happens today, and what the change lets them do. Use MR terminology on GitLab.

Read the diff and choose only the sections that apply. Use a short paragraph for a small fix.

| Section | What to include |
|---|---|
| Workflow | Walk through the same task before and after the change. Show who acts, what happens, and where the flow ends. Include a diagram or a failure path when it clarifies the change. |
| Database changes | Summarize changed tables, columns, or stored data in a compact before-and-after table. Describe the effect on existing rows and any required backfill or deployment order. Add a relationship diagram when it helps. |
| UI changes | Put matched screenshots next to a caption that says what users can now see or do. If a capture is missing, describe what still needs to be checked. |
| Reviewer decision | When the reviewer has a real choice, ask a specific question. Explain the current behavior, the proposed alternative, and the practical consequence. |

Cover other meaningful changes, including CLI behavior, where relevant. Close with verification: what you checked, what happened, and anything still unverified. Distinguish your own checks from results reported by others. Omit empty headings.

## Views

Pick the smallest view that makes the point, place it next to the bullet it supports, and keep only the calls, files, props, and states that bullet needs. Most descriptions use one view; few need more than two. Both GitLab and GitHub render `diff` and `mermaid` fenced blocks.

- **Diff-shaped tree**, the default when the surrounding shape already exists: a `diff` block of the call tree, component tree, file tree, or control flow, with `+`/`-` only on the lines that change.

  ```diff
   submitForm
     createSession
       persistPrompt
  +    expandSkillMention
       launchAgent
  ```

  ```diff
   src/
   ├── commands/
  +│   └── show-me.ts       # expands the slash command
  -└── transport.ts
  +└── transport/
  +    ├── client.ts
  +    └── stream.ts
  ```

- **Pseudocode or call tree** for new logic or new runtime flow with no prior shape to diff against.
- **Mermaid** (`sequenceDiagram`, `flowchart`) when the point is interaction or data flow between components; an architectural change gets a before/after pair.
- **Whole block** of code only when most of it is new or the reviewer needs the exact target shape.

Use real names from the diff.
