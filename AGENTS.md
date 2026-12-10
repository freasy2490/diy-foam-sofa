---
description: Repository workflow rules — automatically commit, push to a new branch, and open a PR after completing changes.
---

# Repository Rules

## Automatic Commit, Push, and Pull Request Workflow

After completing any task that creates, modifies, or deletes files in this repository:

1. **Review changes before committing**
   - Run `git status` and `git diff` to verify all changes are intended.
   - Never commit secrets, credentials, tokens, API keys, or unwanted temporary/build files.

2. **Use a dedicated branch (never push directly to `main`)**
   - Never push directly to `main` or `master` unless the user explicitly instructs otherwise.
   - If currently on `main`/`master` (or starting an unrelated task), create and switch to a new descriptive branch (for example: `feat/<topic>`, `fix/<topic>`, `docs/<topic>`, or `chore/<topic>`).
   - If already working on a feature branch for the current task, continue committing to that branch.

3. **Commit and push**
   - Stage relevant files (`git add`), commit with a clear, concise commit message summarizing the change, and push to `origin` (`git push -u origin <branch>`).

4. **Create or update a Pull Request**
   - If no open PR exists for the current branch, automatically create a PR targeting `main` using `gh pr create --base main --head <branch> --title "..." --body "..."`.
   - If an open PR already exists for the current branch, pushing new commits updates it automatically.
   - Always share the resulting PR URL with the user in the final response.
