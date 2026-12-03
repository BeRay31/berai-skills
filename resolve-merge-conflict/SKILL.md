---
name: resolve-merge-conflict
description: Resolve merge conflicts on a GitLab MR using glab CLI — check out the branch, rebase onto the target, resolve conflicts with AI judgment, and push back. Trigger on "resolve merge conflict", "fix conflicted MR", or "unblock MR conflicts".
---

Rebase a conflicted GitLab MR onto its target, resolve conflicts where intent is clear, push back, and post a result comment.

Use when: user provides an MR URL or IID and asks to resolve merge conflicts.

## Requirements

- `glab` installed and authenticated: `glab auth status`

## Workflow

### Step 1 — Fetch MR details

```bash
# By IID (current repo)
glab mr view <iid> --output json

# By full URL
glab mr view <mr-url> --output json
```

Extract `source_branch` and `target_branch` from the output.

### Step 2 — Check out the branch

```bash
glab mr checkout <iid>
```

### Step 3 — Rebase onto target

```bash
git fetch origin <target_branch>
git rebase origin/<target_branch>
```

If the rebase exits cleanly, skip to step 6.

### Step 4 — Identify conflicted files

```bash
git diff --name-only --diff-filter=U
```

### Step 5 — Resolve conflicts

Read the target-side behavior and the source commit being replayed (`git rebase --show-current-patch`). During a rebase, “ours” is the target plus any commits already replayed, and “theirs” is the source commit being applied. Follow the affected callers on both sides. Compare inputs, results, errors, and ownership before reusing either implementation. Preserve both intended contracts with clear names and straightforward branches. If their requirements conflict or intent remains unclear, stop and describe the decision needed on the MR.

Keep the resolution focused. If you spot a worthwhile extraction, ownership move, or consolidation outside the approved work, propose it separately using **AskUser**. Name the source and destination, the shared rule, affected callers, tradeoff, and preservation checks. Wait for approval before restructuring.

Keep comments that explain a surviving ordering or compatibility constraint. Remove stale narration in the resolved lines and preserve required docs, directives, and attribution.

Stage each resolved file, then continue once all conflicts for the current commit are resolved.

```bash
git add <file>
GIT_EDITOR=true git rebase --continue
```

Repeat until the rebase completes.

### Step 6 — Verify and push

Run the affected behavior checks and the project's required checks against the rebased result. Look for an interaction neither branch tested, such as a new caller reaching a changed fallback. Extend a nearby test or add a focused case when that interaction could regress undetected. A mechanical conflict already covered by existing checks needs no new test. Include any new regression coverage in the branch before pushing.

```bash
git push origin HEAD:<source_branch> --force-with-lease
```

### Step 7 — Post result

On success:

```bash
glab mr note create <iid> --message "Rebased !<iid> onto \`<target_branch>\` and resolved all conflicts.

Files resolved:
- \`<file>\`: <how it was resolved>"
```

If conflicts were too ambiguous:

```bash
glab mr note create <iid> --message "Rebase onto \`<target_branch>\` has conflicts requiring human judgment in:
- \`<file>\`: <why it is ambiguous>

Please resolve manually."
```

## Safety rules

1. Never force-push without `--force-with-lease`.
2. Defer to a human when a conflict is ambiguous.
3. Never commit secrets or sensitive data.
4. Always post a result comment on the MR.
