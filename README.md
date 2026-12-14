# Git Commit Workflow Skill

A cross-stack Agent Skill for safe, verified, atomic per-module git commits and clean branch pushes.

## What It Does
- **Pre-commit verification & secret checks:** Runs stack-appropriate checks (codegen, linter/analyzer, formatter, tests) and inspects staged diffs to prevent leaking credentials or `.env` files.
- **Atomic per-module commits:** Splits changes cleanly by logical module or layer instead of creating giant multi-module commits.
- **Clean single-line commit format:** Enforces `<type>: <lowercase imperative description>` (`feat`, `refactor`, `fix`, `chore`, `docs`, `style`).
- **Branch & push safety:** Verifies the active branch before pushing, follows repository branch/PR conventions, and ensures a clean working tree afterward.
- **Always-on trigger guard:** Includes a lightweight `rules/AGENTS.md` guard so the `git-commit` skill is automatically enforced before every `git commit` or `git push`.

## Installation (Antigravity Plugin)
```bash
git clone https://github.com/abiyyu19/git-commit-skills.git /tmp/git-commit-skills
agy plugin install /tmp/git-commit-skills
```

## Standalone Skill (Other Agents)
Copy or symlink `skills/git-commit` into your agent's skills directory (e.g., `~/.agents/skills/git-commit`).
