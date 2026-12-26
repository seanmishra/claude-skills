---
name: handoff
description: Save the current session to .scratch/handoff.md so a later session can pick it up.
argument-hint: "What will the next session be used for?"
---

A handoff is a short note from this session to the next one. It holds only session-scoped state and lives until `/pickup` consumes it. Lasting facts move to their permanent homes, and open work that outlives the next session goes to the backlog.

1. **Check for an unpicked handoff.** If `.scratch/handoff.md` exists, nobody picked it up. Read it and ask the user whether to merge it into this one, overwrite it, or delete it because its work is done. `.scratch/handoff.prev.md` is the consumed copy from the last `/pickup`; leave it alone.
   Done when: the user has chosen, or there was no file.

2. **Promote lasting facts.** Go through the session (and any handoff you are merging) for decisions, conventions and gotchas that will still hold after the next session. Pick each one's home: the project's `CLAUDE.md` or docs, the Gotchas of the skill it concerns, or auto-memory for facts about the user or how they work. Show the user every fact in one Markdown table in your message, with the columns `#`, `Fact` and `Destination` (the file and, where it helps, the section). Then ask for one approval, and apply the table with any edits they make. Put the table in the message itself and not inside a question tool's options, which can't render one. Skip facts already written down there.
   Done when: every lasting fact is either in its home or dropped by the user.

3. **Update the backlog.** Open items the next session won't finish go to the project's own tracker if it has one, otherwise to `.planning/backlog.md`, which is committed. If neither exists and there is a `.scratch/backlog.md`, the user is keeping the backlog out of git: update it there, put its plan files in `.scratch/backlog/<slug>.md`, and create nothing in `.planning/`. Each entry is a few lines: what, why, and what blocks it. A plan too detailed for a few lines gets its own file in `.planning/backlog/<slug>.md`, and its entry points to it. Remove entries this session finished, and delete their plan files.
   Done when: every open item outside the next session's scope is in the backlog, and nothing finished remains there.

4. **Commit and push what steps 2 and 3 changed.** Do this before writing the handoff, so the commit it records is the last one. In a git repo, commit only the backlog, plan and doc edits this handoff made, by path, following the project's commit rules. Leave the session's other uncommitted work alone; the handoff lists it. If one of those files also holds changes this session didn't make, ask before including them. Then push if the branch has an upstream. When the push would also send earlier commits, name them and ask first. If the push fails or there is no upstream, carry on and say so in step 6. Skip this step when nothing changed or the files are gitignored.
   Done when: `git status --short` shows none of this handoff's edits, and the commit is pushed or the user knows why it isn't.

5. **Write `.scratch/handoff.md`, or stop at a clean point.** When no next steps or in-flight context remain, write no file: the next session starts from the backlog. Otherwise aim for about 60 lines. Going over means something belongs in step 2 or 3. Cover:
   - **Written**: date, `git rev-parse --short HEAD`, and the uncommitted files from `git status --short`, with what each change is. Read both after step 4.
   - **Goal**: what the next session works toward and which files it concerns.
   - **Done**: what this session finished, with paths or commits.
   - **Next**: the open steps for the next session, in order, each specific enough to act on.
   - **Context**: in-flight state the files alone don't show, such as half-made choices, questions waiting on the user, or why something was paused.
   - **Pointers**: backlog entries and docs the next session should read.
   - **Suggested skills**: skills the next session should load.

   Point to existing material by path or URL; summarize only what lives in the conversation. Redact API keys, passwords and personal information. If the user passed arguments, treat them as the next session's focus and shape Goal and Next around it.
   Done when: the file is saved and under about 60 lines (or the user accepted the overage), or the session ended at a clean point with no file.

6. **Report.** Tell the user what was promoted, what changed in the backlog, what was committed and pushed, and either that `/pickup` resumes from the handoff or that this is a clean point and `/pickup` will offer the backlog.

   In the Claude desktop app (the `mcp__ccd_turn__wrap_up` tool is available), also offer to archive the session. Do this when the steps above are finished, this session's work is committed and pushed (or there was nothing to commit), nothing is still running, and no question is waiting on the user. A handoff file for the next session still counts as finished. If anything is uncommitted, unpushed or unanswered, leave the offer out. To make it, call `wrap_up` with `ask` set to "Archive this session?" and `actions` set to `[{"action": "archive"}]` as the only button, then write the report. If the tool refuses the archive action, call it again with the recap alone. Offer once per session, and archive only when the user clicks. In a terminal, skip this silently.
   Done when: the user has the report, and the archive button if the session qualifies.

## Gotchas

- `.scratch/` is gitignored, so the handoff exists on one machine only. Everything that must survive goes through steps 2 and 3. A backlog in `.scratch/` is on one machine only too, so say so in the report when you update one.
- Leave the handoff itself out of git.
- If anything is committed after the handoff is written, even in a later turn, update its Written line with the new sha and uncommitted files, plus any step the commit finished. Otherwise the handoff points at an old commit and looks stale. Pushing alone doesn't change the sha, so it needs no update.
- In a worktree session, read and write `.scratch/` in the main checkout (`git worktree list` names it first), since the worktree has no `.scratch/` and `/pickup` looks in the main checkout.
- Sean's default for an unpicked handoff in step 1 is to merge: keep its contents and add this session's state to it. Don't overwrite it, and skip the question unless its work looks finished.
- In the Claude desktop app, text written before the turn's wrap-up call can be cut down to a short summary, so the step 2 table may never reach the user. Put the table in the closing message, after the wrap-up call, and keep the wrap-up recap and question short.
