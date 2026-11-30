---
name: create-merge-request
description: Create a GitLab merge request or GitHub pull request from committed changes, or update the description of an existing review. Use for requests to open a PR or MR, push and create a review, or rewrite its description.
metadata:
  requires:
    - skill:repo-info
    - skill:capture-review-evidence
---

# Create a Merge Request or Pull Request

Create a review with a description grounded in the complete diff and verification results.

## Use when

Use this skill for new reviews and requested description edits. Use `repo-info` for existing review status, CI, logs, and review lists.

## Prerequisites

```bash
git status --short --branch
git remote -v
```

Select the platform from the review's target remote. Use `glab` for GitLab and `gh` for GitHub. Verify authentication with `glab auth status` or `gh auth status` for that platform.

Confirm the source branch, target branch, and target repository. Use `repo-info` to find the review. For a creation request, report an existing match. For a description edit, read the current body and preserve the author's context and evidence.

## Procedure

1. Review all changes and commit messages against the target branch. Check verification results for the reviewed head. For a new review, complete the repository’s checks, stage the intended files, commit them using the repository’s conventions, and push when authorized. A description-only update uses the published commits.

   ```bash
   git diff <target>...HEAD
   git log <target>..HEAD
   git push -u origin HEAD
   ```

2. Check the diff for workflow, database, UI, CLI, or architecture changes. Use `capture-review-evidence` for the affected areas. Reuse earlier evidence when it still demonstrates the change on the same base and head. If evidence is missing, say what remains unverified.

3. Use the plain-language guidance and section choices in [DESCRIPTION.md](DESCRIPTION.md). Put each piece of evidence beside the change it demonstrates. Store the body outside the repository with `BODY="$(mktemp)"`.

4. Publish the requested change. For an existing description, edit only the body with `gh pr edit <number> --body-file "$BODY"` or `glab mr update <iid> --description "$(cat "$BODY")"`. For a new review, specify the confirmed source and target branches.

   ```bash
   # GitLab
   glab mr create --source-branch <source> --target-branch <target> \
     --title "Title" --description "$(cat "$BODY")" --yes

   # GitHub
   gh pr create --head <source> --base <target> \
     --title "Title" --body-file "$BODY"
   ```

5. Read back the published description. Use `repo-info` to confirm the URL, source branch, target branch, and head commit. Report the URL and verification results. Retain evidence until the description contains the required snippets and authorized uploads, then use the cleanup procedure from `capture-review-evidence`.

## Creation options

| Option | GitLab | GitHub |
|---|---|---|
| Draft | `--draft` | `--draft` |
| Reviewer | `--reviewer user` | `--reviewer user` |
| Assignee | `--assignee user` | `--assignee user` |
| Labels | `--label label` | `--label label` |
| Commit-derived body | `--fill` | `--fill` |

Prefer the evidence-based description over `--fill`. GitLab `--fill` also enables pushing. GitHub squash, auto-merge, and branch-deletion options belong to `gh pr merge`, not `gh pr create`; merging is a separate user action.

## Verification

Verify that the published body matches the intended text, covers the diff against the confirmed target, and identifies any missing evidence.
