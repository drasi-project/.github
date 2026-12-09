# drasi-project/.github

Org-level configurations, reusable workflows, community health files, and agentic workflow templates for the [Drasi](https://drasi.io) project.

## Repository Structure

```
.github/workflows/          Reusable workflows (called via workflow_call)
├── rust-unit-test.yaml      Rust test: caching, Redis, system deps, toolchain
├── rust-lint.yaml           Rust lint: clippy + fmt, caching, system deps
├── cargo-audit.yaml         Dependency vulnerability scanning (cargo audit + cargo deny)
├── devskim.yaml             Microsoft DevSkim security scanner with SARIF upload
└── pr-*-reviewer.md         Shared agentic PR reviewers (correctness, security, design,
                             testing, docs, prior-art), each with a compiled .lock.yml

workflow-templates/          Starter templates (shown in Actions → New workflow)
├── rust-unit-test.yml                       Rust tests
├── rust-lint.yml                            Rust lint
├── cargo-audit.yml                          Cargo audit
├── devskim.yml                              DevSkim security scan
├── pr-assignment-check.yml                  PR assignment check
├── pr-first-approval-label.yml              PR review trigger (Stage 1)
├── pr-first-approval-label-run.yml          Label on first approval (Stage 2)
└── pr-reviewers-call.yml                    Agentic PR reviewers (review:* labels)
  (each .yml has a matching .properties.json)

agentic-workflows/           Agentic workflow sources (.md) that repos copy and compile
├── README.md                Shared reviewer usage, setup and sync instructions
└── drasi-issue-researcher.md

ISSUE_TEMPLATE/              Org-default issue forms
├── bug.yaml
├── feature.yaml
├── engineering.yaml
└── config.yaml

CODE_OF_CONDUCT.md           Inherited by all repos without their own
CONTRIBUTING.md              Inherited by all repos without their own
SECURITY.md                  Inherited by all repos without their own
pull_request_template.md     Inherited by all repos without their own
AI_POLICY.md                 AI usage policy
MENTORSHIP.md                Mentorship program info
CHECKLIST.md                 Per-repo migration checklist
LICENSE                      Apache-2.0
profile/README.md            Org profile (github.com/drasi-project)
```

## How It Works

### Reusable Workflows

Repos call centralized CI workflows instead of duplicating pipeline definitions:

```yaml
# In any Drasi repo
jobs:
  test:
    uses: drasi-project/.github/.github/workflows/rust-unit-test.yaml@main
  lint:
    uses: drasi-project/.github/.github/workflows/rust-lint.yaml@main
  audit:
    uses: drasi-project/.github/.github/workflows/cargo-audit.yaml@main
  devskim:
    uses: drasi-project/.github/.github/workflows/devskim.yaml@main
```

See each workflow file for available inputs and defaults.

### Community Health Files

GitHub automatically inherits these files for any repo in the `drasi-project` org that doesn't define its own:

- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `SECURITY.md`
- `ISSUE_TEMPLATE/`
- `pull_request_template.md`

A repo can override any of these by adding its own version.

### Starter Workflow Templates

When someone clicks **Actions → New workflow** in any org repo, they'll see Drasi-specific templates (e.g., "Drasi Rust Unit Tests", "Drasi Rust Lint") auto-suggested when a `Cargo.toml` is detected.

### Agentic Workflows

The six agentic PR reviewers (`pr-*-reviewer.md` in `.github/workflows/`) are shared: repos call their compiled `.lock.yml` as a reusable workflow instead of keeping their own copies. Each reviewer runs with the calling repo's secrets and variables and posts its review on that repo's PR. Start from the **Drasi PR Reviewers** starter template, or call a reviewer directly:

```yaml
jobs:
  correctness:
    uses: drasi-project/.github/.github/workflows/pr-correctness-reviewer.lock.yml@main
    secrets: inherit
    with:
      pr_url: ${{ github.event.pull_request.html_url }}
```

Other agentic workflows, such as the issue researcher, are maintained in `agentic-workflows/` and copied into each repo. See [agentic-workflows/README.md](agentic-workflows/README.md) for requirements, how to change a shared reviewer, and how to copy the other workflows.

## Adding a New Repo

See [CHECKLIST.md](CHECKLIST.md) for the full per-repo migration/onboarding checklist.

