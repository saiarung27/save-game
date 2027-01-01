---
name: save-game
description: Keep coding work safe from usage limits, crashes and lost sessions by saving to git after every small step. Use at the start of any coding task that changes files and will take more than a few minutes, and whenever the user says "save game", "save progress" or "continue from the last save".
---

# Save Game

You can be cut off at any moment with no warning. Work that isn't committed and pushed may be lost. Never plan to save "at the end".

## Start

1. Run `git status`, `git branch --show-current` and `git remote -v`.
2. Look for an earlier save. A new copy of the project opens on the main branch, so the save may be on another one:

   ```bash
   git remote set-branches --add origin 'work/*' && git fetch origin
   for b in HEAD $(git for-each-ref --format='%(refname:short)' refs/remotes/origin/work); do
     git cat-file -e "$b:HANDOFF.md" 2>/dev/null && echo "$b"
   done
   ```

   - If one matches this task, switch to its branch (`git switch work/<name>`), run `git pull --ff-only`, read `HANDOFF.md` and the last 10 commits, then continue from "Next". Don't redo finished work.
   - If several could match, or the user asked to continue and none does, ask which branch to use.
3. If there are uncommitted changes you didn't make, tell the user and leave them out of your commits.
4. If you're on `main`, `master` or another shared branch, create a branch: `git switch -c work/<short-task-name>`.
5. Write `HANDOFF.md` (format below), commit it and push with `git push -u origin HEAD`. Pushing now shows early whether pushing works at all.

## Save after every small step

A step is one change you could describe in a single line. Save when a step is finished, before anything risky or slow, and at least every 10 minutes of work.

1. Update `HANDOFF.md`.
2. Stage only the files you changed, by name: `git add <files> HANDOFF.md`. Don't use `git add -A`.
3. Commit. If the code is broken or unfinished, start the message with `WIP:` and say what's broken.
4. Run `git push`.

A broken save is better than no save. Don't wait for tests to pass.

## HANDOFF.md

Keep it under 30 lines, written for someone who has never seen this conversation.

```markdown
# Goal
What the user asked for, in their words.
# Done
What works, and how it was checked.
# Next
The exact next step, with file names.
# Broken or unsure
Failing tests, open questions, things tried that didn't work.
```

## Rules

- Never commit secrets: `.env` files, keys, tokens or passwords.
- Never force-push, and never push to a shared branch.
- If the repository is public, ask once before the first push, because unfinished work will be visible.
- If there's no remote, or a push fails, keep committing locally and tell the user straight away that the work exists only on this machine.
- Follow the project's own commit rules, including the author name.

## Finish

Remove `HANDOFF.md` in the last commit unless the user wants to keep it. Tell the user the branch name and whether everything is pushed.
