---
name: pickup
description: Resume work from .scratch/handoff.md, or from the backlog when there is none. Use when the user says pick up, or asks to continue from the last session or a handoff.
argument-hint: "Optional title for this session"
---

1. **Read the handoff.** Read `.scratch/handoff.md` in the project root. If it is missing, the last session ended at a clean point: read the backlog (the project's own tracker, or `.planning/backlog.md`, or failing those `.scratch/backlog.md`), offer its top few entries as a starting point, and wait for the user to pick. With no backlog either, tell the user there is nothing to resume and stop. Mention `.scratch/handoff.prev.md` only if the user asks about the last handoff. Steps 3 to 6 apply only when a handoff exists.
   Done when: the file is read, or the user has the backlog's top entries, or knows there is nothing to resume.

2. **Title the session.** Rename this session after the work, so the session list doesn't just say "pickup". If the user passed arguments, use them as the title, word for word. If not, write 3 to 6 words that lead with the task, such as "Fix token graph gaps", from the handoff's Goal and first next step, or from the backlog entry once the user picks it. If you have no way to rename the session, put `/rename <title>` on its own line in the report for the user to paste. Retitle once if the user chooses different work and didn't pass a title.
   Done when: the session is renamed, or the user has the `/rename` line, or there was nothing to name it after.

3. **Check for drift.** Note the handoff's age from its Written date and flag it if it is more than 7 days old. In a git repo, run `git log --oneline <sha>..HEAD` with the sha it recorded, and compare `git status --short` with the uncommitted files it listed. Confirm the files and folders it names are where it says. Commits that only save files the handoff listed as uncommitted, or only touch the backlog or docs, are bookkeeping: mention them, but don't call the handoff stale because of them.
   Done when: every commit since the sha, every working-tree difference and every missing path is noted.

4. **Load the skills** listed under Suggested skills, and read the backlog entries and docs under Pointers.

5. **Report and wait.** In a few lines: the goal, what is done, the first next step, and any drift from step 3. If the handoff is stale, ask whether it still applies. Wait for the user's go-ahead.

6. **Consume the handoff.** On the go-ahead, rename `.scratch/handoff.md` to `.scratch/handoff.prev.md`, replacing any older one, so the next `/pickup` can't resume it twice. The session now carries its contents, and `/handoff` writes a fresh one at the end.
   Done when: `.scratch/handoff.md` no longer exists.

## Gotchas

- `.scratch/` is gitignored, so a worktree session has none of its own. Look for the handoff and any `.scratch/backlog.md` in the main checkout's `.scratch/` (`git worktree list` names it first), and rename the handoff there.
- A task named in the same message as "pick up" isn't the go-ahead. Run every step, give the full report, and wait before starting the work or renaming the handoff.
