# 909 Labs AI Skills

A collection of skills for coding agents. Each directory has a `SKILL.md` with instructions for a specific task. Skills that need scripts, templates, or reference material keep those files alongside the instructions.

## Install the skills from GitHub

Run these commands from any directory. Agent Marketplace downloads the skills from [909labs/ai-skills on GitHub](https://github.com/909labs/ai-skills). A personal install makes them available across your projects.

### 1. Sign in to GitHub

Install Git and the [GitHub CLI](https://cli.github.com/) (`gh`). Check which GitHub account is active.

```sh
gh auth status --hostname github.com
```

If you need to sign in, use an account with read access to the repository.

```sh
gh auth login --hostname github.com --git-protocol https --web
```

Let Git use that login for HTTPS downloads, then check repository access.

```sh
gh auth setup-git --hostname github.com
gh repo view 909labs/ai-skills
```

Continue when the repository details appear. If access fails, check the active account and ask a repository owner for read access.

### 2. Choose your coding agents

Follow the [Agent Marketplace installation instructions](https://agent-marketplace.io/), then run `agent-marketplace --version` to check the installation. On first use, run the following command and select the coding agents you use. If you have already configured your agents, skip to step 3.

```sh
agent-marketplace init
```

### 3. Install all published skills

List the skills available on the remote `main` branch, install them for your user account, then check the result. Use the HTTPS clone URL ending in `.git` so the download uses the GitHub login from step 1.

```sh
agent-marketplace list --kind skill --from https://github.com/909labs/ai-skills.git --ref main
agent-marketplace install --from https://github.com/909labs/ai-skills.git --ref main --scope user
agent-marketplace status
```

In the status report, look for the skills from `909labs/ai-skills` and the agents you selected. The live list shows what you can install today. The table below describes the skills in this checkout.

### 4. Try a skill

Open a fresh session in one of your selected agents and send this message.

> Use the grill-me skill to help me plan a feature.

The agent should ask one question at a time and give its recommended answer.

## Skills

| Skill | When to use it |
| --- | --- |
| [argus](argus/SKILL.md) | Search code across repositories, trace pull requests and failing pipelines, and look up issues using the read-only `argus` CLI. |
| [grill-me](grill-me/SKILL.md) | Stress-test a plan one decision at a time. The agent checks the codebase for answers before asking the next question. |
| [ponytail](ponytail/SKILL.md) | Before writing code, look for an existing implementation, standard library feature, or smaller change that solves the problem. |
| [open-code-review-delegate](open-code-review-delegate/SKILL.md) | Review a diff using your coding agent’s model. Alibaba’s OCR CLI selects files and supplies review rules. |
| [open-code-review](open-code-review/SKILL.md) | Run Alibaba’s native review pipeline with a separately configured model provider. Includes a GitHub PR helper. |
| [receiving-code-review](receiving-code-review/SKILL.md) | Evaluate review comments against the current change, verify fixes, and draft evidence-backed replies. |
| [using-git-worktrees](using-git-worktrees/SKILL.md) | Find or create an isolated checkout for a task and preserve existing branches and local work. |
| [build-frontend-feature](build-frontend-feature/SKILL.md) | Build a web feature from its entry point to the rendered outcome, using the host’s framework, data flow, and design system. |
| [nir-release](nir-release/SKILL.md) | Publish a NiR GitHub Release, verify API migrations when applicable, guide staging testing, and promote the approved version to production. |
| [nir-frontend](nir-frontend/SKILL.md) | Extend the frontend baseline for NIR storefront and staff workflows, including app-specific routing, permissions, and shared `nir-ui` components. Requires `build-frontend-feature`. |
| [build-backend-feature](build-backend-feature/SKILL.md) | Build an endpoint, job, or provider integration in an existing backend. Trace a comparable feature, resolve open decisions, and verify the result through the real entry point and database. |
| [explainer](explainer/SKILL.md) | Turn a technical change or design decision into a standalone interactive HTML presentation. Open Studio to browse and edit existing explainers. |
| [capture-review-evidence](capture-review-evidence/SKILL.md) | Capture the same scenario before and after a CLI, terminal UI, web, or architecture change so reviewers can compare the results. |
| [repo-info](repo-info/SKILL.md) | Inspect GitHub pull requests or GitLab merge requests, check CI status, and read failed job logs with `gh` or `glab`. |
| [create-merge-request](create-merge-request/SKILL.md) | Open a GitHub pull request or GitLab merge request with a description based on the diff, review evidence, and verification results. Requires `capture-review-evidence`, `repo-info`, and an authenticated `gh` (GitHub) or `glab` (GitLab). |
| [resolve-merge-conflict](resolve-merge-conflict/SKILL.md) | Rebase a conflicted GitLab merge request onto its target branch, resolve conflicts, and update the MR using `glab`. |
| [slop-slicer](slop-slicer/SKILL.md) | Split a large change into a stack of reviewable merge requests and verify each commit independently. |
| [log-request](log-request/SKILL.md) | Turn one NiR work request (bug, feature, data fix, or ops task) into a structured ClickUp task in the NiR Dev space, after a preview and explicit confirmation. Requires the ClickUp MCP connector. |

## Run Open Code Review

Both skills use Git 2.41 or newer and the [Alibaba Open Code Review CLI](https://github.com/alibaba/open-code-review/tree/v1.14.17). Install the tested release once, then preview changes from the repository you want to review.

```sh
npm install -g @alibaba-group/open-code-review@1.14.17
ocr --version
ocr delegate preview --format json
```

If macOS reports an older Git and you have Xcode installed, try `env DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer git --version`. If it reports Git 2.41 or newer, use the same prefix for `ocr` commands.

For a **local checkout** of this collection, link the skills from the repository root to make them available in this project. Skip this step if you installed them through Agent Marketplace.

```sh
mkdir -p .agents/skills
ln -s ../../open-code-review .agents/skills/
ln -s ../../open-code-review-delegate .agents/skills/
```

Start a fresh agent session in the project. **Delegation mode** uses your existing agent login. The preview lists files and exclusions. Ask the agent to perform the review.

> Use open-code-review-delegate to review my uncommitted changes. Report findings with file and line numbers. Leave the files untouched.

For committed work, ask it to review a specific commit or compare the current branch against `main`. A branch comparison excludes uncommitted changes. In this repository, [project rules](.opencodereview/rule.json) include Markdown and check skill instructions, references, and commands.

**Native mode** sends review context to the model provider you configure. Set it up in your terminal, then ask the agent to “Use open-code-review to review my changes.” The GitHub PR helper also requires Python 3 and an authenticated `gh`. It uses built-in and user rules, so check the reported exclusions for Markdown-only PRs.

```sh
ocr config provider
ocr config model
ocr llm test
```

## Build the explainer example from a local checkout

To try the explainer from the repository root, build the bundled example with Python 3.9 or newer, then open `.explainers/hello-kit-explainer.html` in a browser.

```sh
python3 explainer/assemble.py explainer/reference-sources/hello-kit.html
```
