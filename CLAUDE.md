# CLAUDE.md

This file provides guidance for AI assistants (Claude, etc.) working in this repository.

## Repository Overview

- **Repository**: `realname77/Claude-sglee`
- **Status**: Newly initialized repository — project structure is being established.

## Development Workflow

### Branch Strategy

- **Main branch**: `main` (default)
- Feature branches: `feature/<description>` or `claude/<description>`
- Always develop on feature branches, never commit directly to `main`
- Create pull requests for code review before merging

### Commit Conventions

- Write clear, descriptive commit messages
- Use imperative mood in commit subjects (e.g., "Add feature" not "Added feature")
- Keep subject lines under 72 characters
- Include a body for non-trivial changes explaining the "why"

### Code Quality

- Review code before committing — check for security vulnerabilities, unused imports, and dead code
- Write tests for new functionality
- Ensure existing tests pass before pushing

## Key Conventions

### File Organization

- Keep the project root clean — configuration files only
- Source code belongs in dedicated directories (e.g., `src/`, `lib/`)
- Tests should mirror the source structure (e.g., `tests/`, `__tests__/`)

### Style Guidelines

- Follow the existing code style and formatting conventions in the project
- Use consistent naming conventions throughout the codebase
- Prefer clarity over cleverness in code

## AI Assistant Guidelines

### When Working in This Repository

1. **Read before writing** — Always read existing files before modifying them
2. **Minimal changes** — Make only the changes requested; avoid unnecessary refactoring
3. **No speculation** — Don't add features, error handling, or abstractions beyond what's needed
4. **Security first** — Never commit secrets, credentials, or sensitive data
5. **Test your work** — Run available tests and linters after making changes

### Git Operations

- Always push to the designated feature branch
- Use `git push -u origin <branch-name>` for pushes
- Retry network failures up to 4 times with exponential backoff
- Do not force-push or amend published commits without explicit permission

### Things to Avoid

- Do not create unnecessary documentation files
- Do not add comments to code you didn't change
- Do not introduce new dependencies without justification
- Do not modify CI/CD pipelines without explicit approval
