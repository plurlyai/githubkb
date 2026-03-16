# githubkb GitHub Actions Agent

This repository stores the instruction and skill definitions for a custom GitHub Actions and CI/CD agent. It defines:

- Agent behavior rules and security guardrails
- Workflow best practices for triggers, matrix deployments, credentials, and reusable patterns
- Supported tool actions and tool bindings
- Domain knowledge and prompt templates for accurate, secure workflow outputs

## Repository Structure

| File | Purpose |
|------|---------|
| `.agent.md` | Agent registration and tool bindings |
| `gha.instructions.md` | Behavior rules and guardrails |
| `gha.skill.md` | Capabilities and output expectations |
| `gha.prompt.md` | Reusable prompt templates |
| `gha.changelog.md` | Changelog template for agent-generated projects |

## Purpose

Use this repo to capture and evolve GitHub Actions assistant behavior. It contains:

1. **Agent rules**: how to handle workflow requests, security checks, and style.
2. **Tool actions**: helper commands and retrieval actions.
3. **Domain knowledge**: curated GitHub Actions context and best practices.

## Agent Design Guidelines

- Always prefer secure, least-privilege workflow outputs.
- Use OIDC-based credentials over stored secrets.
- Pin action versions to specific tags or full SHA.
- Use GitHub Environments with protection rules for production.
- If uncertain, return verified GitHub documentation references and cite workflow context.
- Prefer structured responses with headings, YAML examples, and workflow diagrams when applicable.

## Extending the Agent

1. Add new `*.skill.md` actions for repo-specific workflow tasks.
2. Add triggered tools for workflow-level retrieval and validation.
3. Add tests or validation scripts if your agent execution layer supports them.

## Quick Verification

1. Open your repo in your editor.
2. Ask the agent: "Generate a deployment workflow for the networking component using CloudFormation."
3. Confirm output includes: triggers, matrix setup, OIDC credentials, deploy steps, and summary.
4. Confirm style: minimal permissions, pinned actions, error handling, and explicit assumptions.

---

## Platform Setup Guides

These guides tell the GitHub Actions agent how to adapt the `gha.*` template files in this repository to each platform's expected file structure and conventions.

### GitHub Copilot

Reference: [Adding repository custom instructions for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions)

When generating GitHub Actions agent configuration for a GitHub Copilot project, map the template files as follows:

| Template source | Target location | Notes |
|-----------------|-----------------|-------|
| `gha.instructions.md` | `.github/copilot-instructions.md` | Repository-wide custom instructions. Adapt the Project Context section to the target project. |
| `gha.skill.md` | `.github/instructions/gha.instructions.md` | Path-specific instructions. Add `applyTo` frontmatter to scope by file pattern (e.g., `"**/*.yml,**/*.yaml"`). |
| `gha.prompt.md` | Not directly mapped | Use as reference when crafting prompts. |
| `gha.changelog.md` | Not directly mapped | Use as reference when generating a `CHANGELOG.md` for the target project. |
| `.agent.md` | `AGENTS.md` at repository root | Convert YAML agent config to Markdown agent instructions. |

Expected target structure:

```
target-repo/
├── .github/
│   ├── copilot-instructions.md              ← from gha.instructions.md
│   └── instructions/
│       └── gha.instructions.md              ← from gha.skill.md (with applyTo frontmatter)
├── AGENTS.md                                ← from .agent.md
└── CHANGELOG.md                             ← from gha.changelog.md template
```

Add agent configuration paths to the target project's `.gitignore`:

```gitignore
# Agent configuration (GitHub Copilot)
.github/copilot-instructions.md
.github/instructions/
AGENTS.md
```

### AWS Kiro

Reference: [Kiro Steering and Skills](https://kiro.dev/docs/steering/)

When generating GitHub Actions agent configuration for an AWS Kiro project, map the template files as follows:

| Template source | Target location | Notes |
|-----------------|-----------------|-------|
| `gha.instructions.md` | `.kiro/steering/gha-instructions.md` | Steering file with always-on inclusion (default). Adapt the Project Context section to the target project. |
| `gha.skill.md` | `.kiro/skills/gha-skill.md` | Skill file for GitHub Actions capabilities. Add frontmatter with `inclusion: manual` so it can be activated via `#` context key in chat. |
| `gha.prompt.md` | Not directly mapped | Use as reference when crafting prompts. Prompt patterns can be embedded in steering or skill files. |
| `gha.changelog.md` | Not directly mapped | Use as reference when generating a `CHANGELOG.md` for the target project. |
| `.agent.md` | `.kiro/steering/agent-config.md` | Convert YAML agent config to a Markdown steering file. |

Steering file inclusion modes:

| Mode | Frontmatter | Behavior |
|------|-------------|----------|
| Always (default) | _(none or `inclusion: auto`)_ | Included in every agent interaction |
| Conditional | `inclusion: fileMatch` + `fileMatchPattern: '**/*.yml'` | Included only when matching files are in context |
| Manual | `inclusion: manual` | User activates via `#` context key in chat |

Expected target structure:

```
target-repo/
├── .kiro/
│   ├── steering/
│   │   ├── gha-instructions.md              ← from gha.instructions.md
│   │   └── agent-config.md                  ← from .agent.md
│   └── skills/
│       └── gha-skill.md                     ← from gha.skill.md
└── CHANGELOG.md                             ← from gha.changelog.md template
```

Add agent configuration paths to the target project's `.gitignore`:

```gitignore
# Agent configuration (AWS Kiro)
.kiro/steering/
.kiro/skills/
```

Example steering file with conditional inclusion (`gha-instructions.md`):

```markdown
---
inclusion: fileMatch
fileMatchPattern: "**/*.yml,**/*.yaml"
---

# GitHub Actions Agent Instructions

(contents adapted from gha.instructions.md)
```

Example skill file with manual inclusion (`gha-skill.md`):

```markdown
---
inclusion: manual
---

# GitHub Actions Agent Skill

(contents adapted from gha.skill.md)
```
