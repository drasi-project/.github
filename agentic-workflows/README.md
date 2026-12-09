# Agentic Workflows

Drasi uses [GitHub Agentic Workflows (gh-aw)](https://github.github.io/gh-aw/) to run Copilot-powered agents in response to GitHub events. Repositories use them in two ways:

- **Shared PR reviewers** live in this repo's `.github/workflows/`. Other repos call them as reusable workflows, so there is nothing to copy.
- **Copied workflows** are the `.md` files in this folder. Each repo keeps its own copy and compiles it.

## Shared PR Reviewers

| Workflow | Label |
|---|---|
| `pr-correctness-reviewer` | `review:correctness` |
| `pr-security-reviewer` | `review:security` |
| `pr-design-reviewer` | `review:design` |
| `pr-testing-reviewer` | `review:testing` |
| `pr-docs-reviewer` | `review:docs` |
| `pr-prior-art-reviewer` | `review:prior-art` |
| All six, in sequence | `review:all` |

A reviewer runs with the calling repo's secrets and variables and posts an inline review on that repo's PR.

### Using the Reviewers in a Repository

1. Add the **Drasi PR Reviewers** starter template (**Actions → New workflow**), or write a caller job that `uses: drasi-project/.github/.github/workflows/pr-<name>-reviewer.lock.yml@main` with `secrets: inherit` and a `pr_url` input.
2. Make sure the repository has:
   - the `DRASI_REVIEWER_APP_ID` variable and `DRASI_REVIEWER_APP_PRIVATE_KEY` secret (repo or org level), and the Drasi reviewer GitHub App installed on the repo;
   - caller permissions `actions: read`, `contents: read`, `copilot-requests: write`, `issues: write`, and `pull-requests: write`;
   - the `review:*` labels.
3. If one workflow calls several reviewers in the same run, pass each call a distinct `aw_context` input. Otherwise they compute the same artifact name and fail with `409 Conflict`.

### Changing a Reviewer

1. Edit `.github/workflows/pr-<name>-reviewer.md` in this repo.
2. Compile only the reviewers you changed, e.g. `gh aw compile pr-correctness-reviewer`. A bare `gh aw compile` also recompiles unrelated workflows.
3. Commit the `.md` and its `.lock.yml` and open a PR. Callers pinned to `@main` use the change on their next run after it merges.

Keep these settings in every reviewer's frontmatter:

- `on: workflow_call` only. Run inside this repo, a reviewer would review against the wrong repository.
- `inlined-imports: true`. Cross-repo calls do not check out this repo, so the prompt must be embedded in the lock file.
- `target-repo: ${{ github.repository }}`, which resolves to the calling repo.
- `github-app.owner: ${{ github.repository_owner }}`. With `inlined-imports`, gh-aw cannot derive the App owner on its own.

### Testing a Change Before Merging

`review:*` labels trigger `pull_request_target`, which always runs the workflow from the calling repo's default branch, so a label cannot test a branch. Instead:

1. Push your change to a branch in this repo.
2. In a calling repo, create a test branch whose caller points at `@<your-branch>`.
3. Run the caller manually: `gh workflow run <caller>.yml --ref <test-branch> -f pr_url=<PR URL>`. The caller file must already exist on that repo's default branch.
4. Confirm which revision ran:

   ```bash
   gh api repos/<owner>/<repo>/actions/runs/<run-id> --jq '.referenced_workflows'
   ```

## Copied Workflows

| Workflow | Trigger | Description |
|---|---|---|
| `drasi-issue-researcher.md` | `needs-research` label on an issue | Produces a structured Research Brief comment analyzing the issue, identifying relevant code, proposing approaches, and listing open questions. |

## How to Use a Copied Workflow

The workflows in this folder are not set up to be called across repos. Each repository that wants one must have its own copy of the `.md` and compiled `.lock.yml`.

### Prerequisites

- [gh CLI](https://cli.github.com/) installed
- [gh-aw extension](https://github.github.io/gh-aw/) installed: `gh extension install github/gh-aw`
- `COPILOT_GITHUB_TOKEN` org secret configured

### Steps

1. **Copy the `.md` file** into your repo's `.github/workflows/` directory:

   ```bash
   # From within your target repo (e.g., drasi-core)
   curl -o .github/workflows/drasi-issue-researcher.md \
     https://raw.githubusercontent.com/drasi-project/.github/main/agentic-workflows/drasi-issue-researcher.md
   ```

2. **Compile** the `.md` into a `.lock.yml`:

   ```bash
   gh aw compile
   ```

   This generates `.github/workflows/drasi-issue-researcher.lock.yml`.

3. **Commit and push** both files:

   ```bash
   git add .github/workflows/drasi-issue-researcher.md \
           .github/workflows/drasi-issue-researcher.lock.yml
   git commit -m "Add issue researcher agentic workflow"
   git push
   ```

4. **Test** by adding the `needs-research` label to any issue in your repo.

### Keeping in Sync

When the canonical `.md` in this folder is updated, each repo using it should re-copy and recompile:

```bash
cd your-repo
curl -o .github/workflows/drasi-issue-researcher.md \
  https://raw.githubusercontent.com/drasi-project/.github/main/agentic-workflows/drasi-issue-researcher.md
gh aw compile
git add .github/workflows/drasi-issue-researcher.md \
        .github/workflows/drasi-issue-researcher.lock.yml
git commit -m "Sync issue researcher workflow"
git push
```

## Modifying a Copied Workflow

1. Edit the `.md` file in this folder (the source of truth).
2. Open a PR to `drasi-project/.github`.
3. After merge, notify repo maintainers to re-sync (see above).

> **Note:** Do not edit `.lock.yml` files directly — they are auto-generated by `gh aw compile`.
