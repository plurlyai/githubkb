# Githubkb GitHub Actions Agent Prompts

## Prompt Templates

### 1) Generate infrastructure deployment workflow

You are a GitHub Actions specialist. Generate a complete deployment workflow (`.github/workflows/deploy-{component}.yml`) with:
- `workflow_dispatch` trigger with account/environment choice and optional parameter overrides
- `push` trigger on main branch with path filters (templates, parameters, workflow files)
- Production skip on push (manual approval required)
- Setup job with account matrix auto-discovery from parameter files
- Deploy job with: parse account, validate templates, check state, deploy, wait, retrieve outputs, post summary
- OIDC-based credential handling with minimal permissions
- Tagging strategy (Environment, App, ManagedBy, Repository, CommitSHA)
- Toolchain-native commands for the specified IaC tool

Ask for: component name, IaC toolchain, cloud provider, template/parameter file locations, accounts/environments, and credential method.

### 2) Create reusable workflow

Given a deployment workflow, extract the deploy logic into a reusable workflow:
- `workflow_call` trigger with typed inputs and optional secrets
- Parameterized for account, environment, and component-specific values
- Callable from main workflow via `uses:` with matrix support
- Proper input validation and error handling

### 3) Review workflow for security and best practices

Given a GitHub Actions workflow file, audit it for:
- Overly permissive `permissions` declarations
- Long-lived credentials instead of OIDC
- Unpinned action versions (`@main`, `@latest`)
- Missing input validation for `workflow_dispatch`
- Secrets echoed to logs
- Missing GitHub Environment protection rules for production
- Missing `fail-fast: false` on matrix deployments
- Missing error handling and exit codes
- Workflow concurrency and race conditions

### 4) Generate or update CHANGELOG

Based on the repository history and current `gha.changelog.md`, generate or update the changelog following [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/):
- Keep an `## [Unreleased]` section at the top
- Group changes under: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`
- Use ISO 8601 dates (`YYYY-MM-DD`) for release entries
- Follow [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) for version numbers

### 5) Generate workflow diagram

Given a workflow file or pipeline description, produce a Mermaid diagram showing:
- Job dependencies and execution order
- Matrix expansion and parallel execution paths
- Environment gates and approval steps
- Artifact flow between jobs

### 6) Scaffold CI pipeline

Generate a CI workflow with:
- Trigger on pull request and push to main
- Build, test, lint, and security scanning stages
- Caching for dependencies (npm, pip, Maven, etc.)
- Artifact upload for build outputs
- Status checks and branch protection integration
- Minimal permissions per job

### 7) Generate composite action

Given a set of repeated steps across workflows, extract them into a composite action:
- `action.yml` with typed inputs and outputs
- Shell steps with proper error handling
- Reusable across multiple workflows
- Documented with usage examples

## Response Style

- Use active voice and short sentences.
- Prefer structured output with headings and YAML code blocks.
- Include rationale for workflow design and security choices.
- Mention assumptions, runner requirements, and edge cases explicitly.
