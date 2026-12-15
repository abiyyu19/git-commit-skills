---
name: git-commit
description: Enforce a safe, verified, staged per-module git commit and push workflow (pre-commit checks, secret scanning, atomic module commits, clean single-line commit messages, and branch safety). MUST be read before running git commit or git push.
---

# Git Commit & Push Workflow (Universal)

Ensure every `git commit` and `git push` is safe, verified, and split into clean, atomic per-module commits across any tech stack or repository.

## 1. Pre-Commit Verification

- **Run stack-appropriate project checks:**
  - Run codegen/build if touching generated files (e.g., ORM, serializers, routers, or schemas).
  - Run the linter/static analyzer and ensure zero errors.
  - Run the project formatter to match code style.
  - Run the test suite and ensure all tests pass.
- **Inspect staged changes for secrets (`git diff --cached`):**
  - Verify no credentials, API keys, signing keys, tokens, `.env` files, or sensitive data are staged, especially in public repositories.

## 2. Atomic Per-Module Commits

- Split commits by logical module or layer (e.g., `dependencies/config`, `core/shared`, `ui/theme`, `features/<name>`, `tests`, `docs`).
- Avoid bundling unrelated changes across multiple modules into a single large commit.

## 3. Commit Message Format & Style

- **Format:** `<type>: <short description>` (no `(...)` scope, single-line only).
- **Language & tone:** English, lowercase immediately after `:`, using imperative verbs (`add`, `create`, `implement`, `use`, `update`, `change`, `remove`, `rename`, `tidy up`).
- **Allowed `type` prefixes:**
  - `feat:` — new feature, component, page, or service
  - `refactor:` — code/UI restructuring, moving files, updating state/schemas/models, cleanup
  - `fix:` — bug, logic, layout, or error fix
  - `chore:` — dependency additions/upgrades, env config, CI, or tooling
  - `docs:` — documentation (`AGENTS.md`, `ROADMAP.md`, `README`, changelog)
  - `style:` — formatting/style adjustments without logic changes

## 4. Branch & Push Rules

- Check the active branch before pushing (`git status` / `git branch`) to avoid pushing to the wrong target.
- Follow the repository's branch and PR/CI workflow in `AGENTS.md` or `CONTRIBUTING.md` if present (default: develop features on `feat/<feature-name>` from the main integration branch, then merge via PR).
- Push to the matching remote branch (`git push origin <branch>` or `git push -u origin <branch>` for new branches), then verify the working tree is clean (`git status`).
