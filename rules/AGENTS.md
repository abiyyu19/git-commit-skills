# Git Commit & Push Guard

Before running any `git commit` or `git push` command, ALWAYS read and follow the `git-commit` skill (`skills/git-commit/SKILL.md`):
1. Run stack-appropriate pre-commit checks (codegen, lint/analyze, format, tests) and inspect staged changes for secrets.
2. Stage and commit atomically per module using `<type>: <lowercase imperative description>`.
3. Verify the active branch before pushing and confirm a clean working tree afterward.
