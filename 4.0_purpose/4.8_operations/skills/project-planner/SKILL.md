---
name: project-planner
description: >
  Plans a project that is not software, from first thought to a filed, running project in
  your MILO.LIFE.OS Notion. Reads your Notion for context, takes you through the planning
  questions, sequences the work, then files a Projects Pipeline row and its multi-step tasks
  as Action Items rows with dates for the timeline. Then it starts the steps Claude can do
  itself, and runs a weekly pulse and a clean close. Use when you say "plan this project",
  "new project", "start a project for", "project plan", "check on the project",
  "project pulse", "weekly project review", "close the project" or "wrap up the project".
metadata:
  version: "1.0.0"
---

# PROJECT PLANNER

Think of a building site. The Projects Pipeline row is the sign at the gate: what is being built, for whom, by when. The Claude project is the site itself, where the work happens. This skill is the site planner: it draws the plan with you, posts the sign, orders the work and gets the first crews moving.

## FILES

| File | What it holds |
| --- | --- |
| SKILL.md | Setup, the three modes, steps, output and rules. |
| reference/planning-questions.md | The planning questions, asked in chat. |
| reference/account.md | Your Notion IDs, saved by the first run. |
| reference/lessons.md | Lessons from past runs. Read before every run. |

## THE FLOW AT A GLANCE

1. SETUP, first run only: find your databases, confirm them with you, save their IDs.
2. PLAN: read your databases, ask the planning questions, sequence the work, get one yes on the plan.
3. File it: the pipeline row, the action items with dates, the Claude project handoff.
4. Start every step Claude can do itself, and report.
5. PULSE, weekly: look over the project's action items and dates, update them, set the next review.
6. CLOSE: mark it complete and remind the user to archive the Claude project.

## SETUP (first run only)

1. Check Notion is connected. If not, ask the user to connect it and stop.
2. If reference/account.md or memory already holds the IDs below, skip setup.
3. Search the workspace for the Projects Pipeline and the Action Items Pipeline, then the context databases: Life Pillars, Guiding Goals, Quarters, Notes & Ideas, Knowledge Topics, Media, Network, Goods & Services. A MILO.LIFE.OS workspace has all of them; some may be named a little differently.
4. Show what you found, one line each: name and link. Ask the user to confirm or correct, in one message. Ask also where quick tasks of 5 minutes or less go (a to-do app, a list, or the Action Items Pipeline).
5. Save every confirmed ID, the user's Notion user ID and the quick-task answer to reference/account.md, or to memory if the file can't be written. Never ask again.

## PREFLIGHT

- Read reference/lessons.md and reference/account.md first, every run. Lessons override the defaults below.
- Fetch both pipeline data sources and read the live schema. It wins over account.md.
- If the workspace has a Database Metadata Vault with a Maintenance Prompt for either pipeline, read and follow it.
- If the project lives in a code repository, say this skill plans non-software projects and stop.

## INTAKE

Work out the mode from the message. Ask only what is missing, in one message.

- PLAN needs the project in one line.
- PULSE and CLOSE need the project. If it isn't named, list the pipeline's Up Next and In Progress rows and ask which.

## STEPS

### PLAN

1. Check for a duplicate. Query the Projects Pipeline for a row with the same or a near name. If one exists, show it and plan onto that row.
2. Read for context, by ID, before asking anything: the Guiding Goals, the current Quarter, the pipeline's Up Next and In Progress projects (what this one competes with), and any Notes & Ideas, Knowledge Topics, Media, Network and Goods & Services rows that match the project. Keep the URLs of the matches; they become the row's relations.
3. Alignment. Open reference/planning-questions.md, Step 1. Draft an answer to each question from what step 2 found, then interview the user one question at a time, offering the draft as a starting point. Push on vague answers. If the project serves no guiding goal or should not start now, say so plainly and ask whether to file it as Future or drop it.
4. Brain dump. Planning-questions Step 2: stand 15 minutes after the project is finished and work backwards. Claude writes the first list from the context and the interview; the user adds and strikes.
5. Sequence. Order the brain dump into steps with their dependencies: what must happen first, what can run in parallel, what waits on someone else.
6. Sort every step into one of three bins.
   - Quick: 5 minutes or less and one step. These go where setup said quick tasks go.
   - Action item: more than one step, or longer. These go to the Action Items Pipeline, each with its next action in Sub-Actions and a Do Date; add a Due Date where a deadline exists.
   - Claude's: anything Claude can do itself with the tools in this session. Mark which fall under the ask-first list in RULES.
7. Timeline and priority. Planning-questions Step 4: propose Timeline Dates from the sequence, a Priority against the other active projects, the Quarter, and a Review Date no more than 14 days out for a project that starts now.
8. Checkpoint, the only one. Show the plan in the OUTPUT format and wait for a yes or changes. Everything after this is filed without a second ask.
9. File the project row: Title in ALL CAPS, Status, Priority, Timeline Dates, Review Date, and every relation found in step 2 (one Guiding Goal only, at least one Life Pillar). The page body holds three short lines: the outcome, why now, and where the work lives.
10. File the action items. One row per item: Outcome, Status, Owner (the user, unless delegated), Priority, Do Date, Due Date, Sub-Actions, and the relation to the new project row. The dates place each item on the project timeline.
11. Hand over the Claude project. Give, in one block: the project name and instructions text holding the outcome, why now, the plan's steps, the link to the Notion row, and a pointer to this skill for the weekly pulse. The user creates the Claude project and pastes its link back; write it into the row if the pipeline has a property for it.
12. Start Claude's steps. Do each routine one now. Hold the ask-first ones and name them under NEEDS YOU.
13. Report in the OUTPUT format.

### PULSE

1. Fetch the project row and query its action items.
2. Read what moved since the last Review Date: items completed, items past their Do Date, items with no next action.
3. Update what is plainly out of date: statuses confirmed in the message, Sub-Actions that are done, dates that slipped with the new date. Ask nothing the rows already answer.
4. Check the Timeline Dates still hold. If the sequence no longer fits, propose new dates.
5. Sort any new steps into the three bins and file them as in PLAN.
6. Set the next Review Date, 7 days out by default, never more than 14.
7. A project In Progress for more than 30 days with no action item completed goes to the user as a question: re-scope, pause or archive.
8. Report.

### CLOSE

1. Fetch the row and its action items. List any still open and ask whether each is done, dropped or moved to another project.
2. Set the project's Status to Complete, and Timeline Dates' end to today if it was open.
3. Remind the user to archive the Claude project; Claude can't do it.
4. Report, with one line on what the project produced.

## OUTPUT

The plan at the checkpoint, and every report, in this order. Leave a heading out when it has nothing under it.

- NEEDS YOU: only what the user must decide or check, one line each.
- DONE: one line per change, each with its Notion link.
- THE PLAN (checkpoint only): outcome in one line; why now in one line; the steps in order with dates; Priority, Timeline Dates and Review Date.
- QUICK TASKS: one per line, ready to paste into wherever they go.
- ACTION ITEMS: Outcome, next action, Do Date.
- CLAUDE STARTED: what Claude did or began itself.
- New lessons, if the run wrote any.

## RULES

- Resolve every Notion page and database by ID from reference/account.md. Search by name only during setup, or to find a row inside a data source whose ID is already known.
- Fetch a page in full before editing it. Never rewrite a whole existing page.
- The pipeline row is an index. The work, notes and drafts stay in the Claude project. Never apply a page template to a new row unless the user asks.
- One yes covers the filing. After the checkpoint, the row, the action items and the dates are written without a second ask.
- Never invent a goal, a deadline or a relation. A field with no source stays empty and is named under NEEDS YOU.
- Ask before permanent deletes, anything sent to another person, and money.
- Learn from changes. If a database, property or option this skill uses was renamed, moved or deleted and you can't find it, stop. Ask the user what changed, save the answer to reference/account.md, and carry on. Never guess.

## RETRO

Read reference/lessons.md before each run. At the end of a run, write down anything the user corrected and any friction, as a general rule with the date, and show each new lesson in the report. Changes to SKILL.md are proposed and wait for the user's yes.
