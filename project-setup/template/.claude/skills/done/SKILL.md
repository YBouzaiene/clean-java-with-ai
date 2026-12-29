---
name: done
description: Check the current change against the pull request checklist, with real output.
disable-model-invocation: true
---

Check the current change. Do not fix anything.

1. Read the checklist in `.github/pull_request_template.md` and the ticket. If you cannot find the ticket, ask me for it.
2. Look at the whole change: commits on this branch and uncommitted files.
3. Run the build, the tests and the format check from `CLAUDE.md`. Show the commands and their output.
4. To check that the new tests fail without the change, use a temporary `git worktree` of the main branch, copy only the tests into it, run them, then remove it. Never stash or reset my work.
5. Answer every point with exactly one of:
   - PROVED: show the evidence
   - NOT MET: say what is missing
   - NOT CHECKED: say why, also when the point does not apply

For a bug or maintenance ticket, the expected behaviour or outcome is the acceptance criterion.
Never change a test to make it pass.
