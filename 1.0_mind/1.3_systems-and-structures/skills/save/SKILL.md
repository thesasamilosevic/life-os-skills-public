---
name: save
description: >
  Use when someone types /save or wants to save a chat before closing it: capture and file
  its context, strip it for decommissioning or archiving, and back the workspace up. Triggers
  include "/save", "save this chat", "save this", "back it up", "decommission this chat",
  "strip this chat", "pull the context before I close this", "capture this chat and file it".
  Folds durable pieces into the pillar memory and folders instead of writing new markdown,
  disposes of loose files, then commits and pushes the workspace backup repos. Moves, merges
  and archives without asking and reports them; only a permanent delete waits for approval.
metadata:
  version: "0.5.0"
---
# SAVE

Save one chat before it closes. Chats pile up and context gets compressed, so `/save` pulls everything durable out of this chat, files it where it belongs, clears the loose files, then runs BACKUP so the workspace on GitHub never falls behind. After it, the chat is safe to archive or delete.

**Operating principle: compress, do not accumulate.** The job is to pull value out of a chat and fold it into what already exists, not to generate more files or more lines. Every pass should leave the memory and folders flat or leaner, never bigger for its own sake. Keep only what will get reused and is not already living in Notion or CLAUDE.md; if it is, link to it rather than copy it.

## FILES

| File | What it holds |
| --- | --- |
| SKILL.md | The run: steps, backup, output, rules, retro |
| reference/where-pieces-go.md | Where each captured piece lands: memory, keeper files, index lines, loose files |
| reference/extraction-checklist.md | The checklist Step 1 works through |
| reference/account.md | The backup repos BACKUP commits and pushes |
| reference/lessons.md | Lessons from past runs, read before every run |
## THE FLOW AT A GLANCE

1. Check the pillar folders and memory are connected.
2. Extract, route, fold into memory, place keeper detail, dispose of loose files, add the work log lines.
3. BACKUP: commit and push every backup repo in reference/account.md.
4. Close with a receipt.
5. Moves, merges and archiving happen without asking and are reported. Only a permanent delete waits for a yes.

## PREFLIGHT

Check the target folders are connected. This skill writes into the user's own pillar folders and memory files, never into a scratch or outputs folder. Before writing anything, confirm the pillar project folders and memory are connected to the session. If they are not, ask the user to connect them and wait. Do not stage captured context in a temporary folder "for now"; it must land in its real home the first time.

Read reference/where-pieces-go.md before writing anything.

Read reference/lessons.md first, every run. Lessons override the defaults below.

## STEPS

Every durable piece goes to its existing home, following reference/where-pieces-go.md: facts into `X.0-memory.md`, keeper detail into one sub-pillar file with an `X.0-index.md` row, loose files moved or deleted.

Goal: pull everything durable out of a chat, fold it into memory and the pillar folders, dispose of the loose files, then hand the user a clean close.

1. **Extract.** Work through reference/extraction-checklist.md for THIS conversation. Fill every field from what actually happened. Do not invent. Mark inferences with [inferred]. This is a checklist to think through, not a file to save.
2. **Route.** Decide which pillar and sub-pillar each durable piece belongs to. One chat can touch several, so split the pieces by home.
3. **Fold into memory.** Read the sub-pillar section first, then compress the new pieces into it. Sharpen or replace an existing bullet rather than stacking a new one beside it; most new facts are really updates to an old line. Correct entries this chat superseded, retire anything it made obsolete, and prune stale lines while you are in there so the section ends flat or leaner. Add a genuinely new bullet only when nothing there already covers it. Flag contradictions rather than silently dropping them, and report what you added, merged, and retired.
   If this step creates a new memory file rather than editing one that exists, write its index line into that store's index in the same action. Never finish the step with an unregistered file. If the index cannot be written, say so rather than leaving the file orphaned.
4. **Place any keeper detail.** If a piece needs its full text, save one file into the matching sub-pillar folder and add its row to `X.0-index.md`. If placing it means replacing an existing file, move the old one to `00_archive` in the same pass and report it.
5. **Dispose of loose files.** Build the list from the files this chat actually wrote (every Write, every save path in its tool calls), not from memory: drafts, temp and scratch folders, renders, handoffs, plus any earlier capture files sitting loose. Check every one; a draft left behind is how clutter builds (life-os-folder-audit F4, 2026-11-27). Give each file one disposition, carry it out, and list what was done:
   - Move: still useful, so move it into the right sub-pillar folder and add its index row.
   - Delete: actioned, throwaway, superseded, or already folded into memory. Deletes go to `life-os-cortex/00_to-delete`.
   - Artifacts: list every artifact this chat published. For one whose calls are all answered and applied, and whose outcomes already live in the skill, memory or Notion, propose deleting it (the delete waits for the user's yes and cannot be undone), then move its local source file to the sub-pillar's `00_archive` and mark its index row archived. Keep an artifact only when it still has a job: open questions, a live readout, or a page someone else uses.
   Checkpoint: moves into a sub-pillar, `00_archive` or `00_to-delete` need no approval, since each can be put back. Deleting a published artifact and emptying `00_to-delete` wait for the user's yes.
6. **Log the work.** Add one line per finished piece of work from this chat to `life-os-cortex/1.0_work-log/YYYY-MM.md` (this month; make the file if it is missing), as `- YYYY-MM-DD · what was done`, in plain words, newest at the bottom. Skip lines already there.
7. **Back up.** Run BACKUP.
8. **Close with a receipt.** See OUTPUT.

## BACKUP

Commit and push every repo listed in reference/account.md, so the GitHub copy matches the Mac. Pushing to the user's own private backup repos is routine and needs no ask; that is what /save is for. For each repo:

1. **Check the lock.** If `.git/index.lock` exists and no git process is running (`pgrep -x git`), it is stale: remove it and say so. A stale lock makes commits fail silently.
2. **Sync first.** `git fetch`, then compare `main` with `origin/main`. If behind, `git pull --ff-only`. If the two have split, stop for that repo and report it; never force-push.
3. **Stage by name.** List changes with `git status --porcelain`. Look at every path before staging it, then stage the paths by name (`git add -- <path> ...`), never `git add -A` or `git add .`. Skip anything that looks private (money, health, people matters, contracts, contact lists) and add a matching rule to that repo's `.gitignore` instead, or move it into the `00_private/` folder of its sub-pillar, which the backup repo ignores everywhere.
4. **Scan for secrets.** Run `git diff --cached` through a check for keys and tokens (`sk-`, `sk-ant-`, `ghp_`, `gho_`, `github_pat_`, `AKIA`, `xox`, `AIza`, `ntn_`, `sk_live_`, `-----BEGIN ... PRIVATE KEY`) and for `.env` files. On a hit, unstage that file, leave it out, and put it in NEEDS YOU.
5. **Commit and push.** One commit per repo, message saying what this chat changed in a line. Push, then confirm `main` and `origin/main` match.
6. **Report.** One line per repo in the receipt: commit hash and file count, or "nothing to commit", or what stopped it.

A repo in the list that is missing on disk gets a line in NEEDS YOU, never a new clone.

## OUTPUT

**Receipt.** Give a one-line tally of the net change: facts added, merged, retired; files moved, deleted; then the BACKUP line per repo. It makes the compression visible. Then tell the user the chat is safe to archive or delete in the app. This skill never touches app chat history itself.


## RULES

- Safety rule: only a permanent, irreversible action waits for a clear yes (deleting a published artifact, emptying `00_to-delete`, anything outside the workspace). Moves, merges, archiving and memory corrections proceed and are reported (the user, 2026-12-18).
- Never rewrite the body of an archived transcript; decode or banner instead.
- Never touch app chat history.
- Never force-push, never `git add -A`, never commit a file the secret scan flagged.
- Never stage captured context in a scratch, outputs, or temporary folder.
- A new memory file and its index line are written in the same action.
- Follow the workspace's own voice and formatting rules in everything you write.

## RETRO

