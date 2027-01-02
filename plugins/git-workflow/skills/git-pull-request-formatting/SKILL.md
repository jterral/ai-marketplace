---
name: git-pull-request-formatting
description: PR title and description format using Conventional Commit types and functional scope. Use when creating or editing a GitHub pull request.
---

## Prerequisites

- **Git**: Branch must be pushed to remote before creating a PR
- **GitHub access**: Must have write access to the repository
- **PR template**: `.github/pull_request_template.md` should exist in the repository

## Titles

- Format: `<type>(<scope>): <description>`
- Use the same types as commits (see `git-conventional-commit`): `feat`, `fix`, `chore`, `docs`, `refactor`
- Mark breaking changes with `!` after the scope (`feat(api)!: ...`); the PR title becomes the squash commit message, so it drives the version bump
- Scope: a functional noun describing the area of the codebase (e.g., `auth`, `api`, `ci`)
- Description: imperative, lowercase, no period

### Examples

- `feat(auth): add login flow`
- `fix(api): correct timeout handling`
- `chore(ci): migrate to github actions`

## Technical Requirements

When creating a PR via the GitHub MCP `create_pull_request` tool:

- The `body` parameter MUST use real line breaks (multi-line string), NOT escaped `\n` sequences
- Markdown formatting must be preserved as-is with actual newlines between sections
- Use the `gh` CLI with a HEREDOC as fallback if MCP tool does not render markdown correctly

## Description

The PR description should use the template found in `.github/pull_request_template.md`.

If the template is not present, use the following template:

```markdown
# 📋 Description

<!--- Describe your changes in detail -->

- Please include a summary of the changes, as a list of bullet points.

## 💡 Type of Change

Please select options that are relevant to your changes:

- [ ] ✨ New feature (`feat`): non-breaking change which adds functionality
- [ ] 🐛 Bug fix (`fix`): non-breaking change which fixes an issue
- [ ] ♻️ Refactoring (`refactor`): code change which neither fixes a bug nor adds a feature
- [ ] 🏗️ Chore (`chore`): maintenance, cleanup, tooling, deps
- [ ] 📚 Documentation (`docs`): documentation only change
- [ ] ⚠️ Breaking change (`!` in the title): fix or feature that would cause existing functionality to not work as expected
```
