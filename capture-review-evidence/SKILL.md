---
name: capture-review-evidence
description: Capture before-and-after evidence for changes to workflows, database schemas or data, user interfaces, CLI behavior, or architecture. Use when preparing evidence for a new or existing PR or MR.
metadata:
  requires: []
---

# Capture Review Evidence

Capture reproducible before/after artifacts and description-ready snippets for changed behavior.

## Use when

The user asks to demonstrate a change, prepare evidence for a review, or update an existing review with evidence. Review creation is handled by the caller's selected publication workflow.

## Procedure

```bash
<skill-dir>/scripts/evidence help
<skill-dir>/scripts/evidence -C <repo> init --target <target-branch>
<skill-dir>/scripts/evidence -C <repo> help <command>
```

`<skill-dir>` is the absolute skill directory reported by the skill tool. Every helper invocation starts with that path. Pass `-C <repo>` instead of changing directories. Do not assign the helper path to a shell variable, add environment-variable prefixes, or run it through `bash`. Use `help <command>` for command details instead of reading the helper source.

Read the diff against the review's target branch. Check which of these changes a reviewer needs to see:

- **Workflow.** Follow the same task before and after the change. Record who starts it, what happens, and where it ends. Capture a rejection or retry when it explains the change. Use a flowchart or sequence diagram when several steps, actors, or states are easier to follow visually.
- **Database.** Compare schema definitions and migrations, including data-only updates. Summarize the affected tables, columns, or rows and what happens to existing records. Identify any backfill or required deployment order. Use a relationship diagram when it clarifies a changed link between tables. Distinguish reading SQL from observing its effect on a test database.
- **UI.** Capture the same screen before and after with matching data, state, and viewport. Include an error or empty state when it demonstrates the fix. Caption each pair with the difference a user can see or act on.

Run captures from the review checkout. Compare the merge-base worktree with the current checkout using the same inputs and environment. Pass `--setup` only when both trees need the same build or install command.

Inspect every text diff, image, and local cast. Confirm the intended state and remove secrets or personal data before sharing. Render and inspect each Mermaid block. Return the artifact directory, scenario commands, and description-ready snippets. Explain missing evidence and capture limits.

Follow the plain-language principles of [ISO 24495-1:2023](https://www.iso.org/standard/78907.html) for captions, diagram labels, and evidence summaries. Name the task and observed result so a reviewer can find the evidence and judge what it shows. Keep exact identifiers where the reviewer needs to look something up.

If a tool timeout backgrounds a helper command, wait for its output instead of running it again. Write scenario scripts into `OUT` with the file-write tool, not shell heredocs. Upload and cleanup only when authorized.

## Surfaces

| Changed surface | Reference |
|---|---|
| CLI output, flags, exit codes, errors | [CLI](references/cli.md) |
| Finite terminal behavior | [Terminal GIFs](references/gif.md) |
| Terminal UI | [TUI](references/tui.md) |
| Web frontend | [Frontend](references/web.md) |
| Architecture | [Architecture](references/architecture.md) |
| Checking, uploading, and cleanup | [Images](references/images.md) |
| Managed employee setup | [Setup](references/setup.md) |

## Setup

See [the dated setup and availability note](references/setup.md). If GIF tools are unavailable or the recorder lacks `--cols` or `--rows`, use CLI text or TUI evidence.
