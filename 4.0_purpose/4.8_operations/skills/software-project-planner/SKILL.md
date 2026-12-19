---
name: software-project-planner
description: >
  The one front door for planning a software project. Works out where the project
  stands (no idea yet, an idea, a defined feature, or a question of product direction)
  and hands it to the right compound-engineering skill: ce-ideate, ce-brainstorm,
  ce-plan or ce-strategy. Use when someone says "plan this app", "plan this feature",
  "plan this build", "what should I build next", "software project plan", "plan the
  code for", or starts planning anything that lives in a code repository. For a
  project that is not software, use project-planner.
metadata:
  version: "0.1.0"
---

# SOFTWARE PROJECT PLANNER

This skill is a signpost at a fork in the trail. It does no planning itself. It reads where the project stands, picks one of four planning skills and calls it. The four skills belong to the compound-engineering plugin (CE for short, by Kieran Klaassen at Every, MIT). They stay untouched and are never copied or rewritten here (the user, 2026-12-18).

## FILES

| File | What it holds |
| --- | --- |
| SKILL.md | The routing table, steps and rules. |
| reference/lessons.md | Lessons from past runs. Read before every run. |
## THE FLOW AT A GLANCE

1. Confirm the work is software and find its repository.
2. Read what planning already exists there.
3. Pick the stage from the routing table, asking one question only if the stage is unclear.
4. Call the matching CE skill and stay out of its way.
5. When it finishes, name the next stage in one line.

## PREFLIGHT

- The compound-engineering plugin is installed: the Skill tool lists `compound-engineering:ce-ideate`, `ce-brainstorm`, `ce-plan` and `ce-strategy`. If any is missing, say which and stop.
- The project has a code repository, or is about to get one. Code lives beside life-os in `~/Documents/Claude`, each with a private GitHub remote (CLAUDE.md Section 3). If the work has no code in it, hand over to `project-planner` and stop.
- Read reference/lessons.md first, every run. Lessons override the defaults below.

## INTAKE

Ask only what is missing, in one message: which repository, and what they want out of this session. Skip the question when their message or the open folder already answers it.

## STEPS

1. Find the repository. Use the folder the session is open in, or the one they name.
2. Read what exists, without changing anything: `STRATEGY.md` at the repository root, `docs/brainstorms/`, `docs/plans/`. These are the files the CE skills write, so they show how far the project has come.
3. Pick the stage from this table.

| Where the project stands | What they tend to say | Skill to call | What it leaves behind |
| --- | --- | --- | --- |
| No idea yet | "what should I build", "what would improve this", "give me ideas" | `compound-engineering:ce-ideate` | A ranked list of ideas grounded in the repository |
| An idea, not yet defined | "I want to add X", "I'm thinking about X", anything vague | `compound-engineering:ce-brainstorm` | A requirements document in `docs/brainstorms/`: WHAT to build |
| Defined, not yet planned | "plan X", a requirements document already exists, a clear feature or bug | `compound-engineering:ce-plan` | A plan in `docs/plans/`: HOW to build it |
| Direction is the question | "who is this for", "what are we optimising for", "is this the right product" | `compound-engineering:ce-strategy` | `STRATEGY.md` at the repository root, which the other three read |

4. If two rows fit, ask one question: "Is the open question what to build, or how to build it?" What goes to ce-brainstorm, how goes to ce-plan.
5. If there is no `STRATEGY.md` and the project is new, say so in one line and offer ce-strategy first. Carry on with their pick; do not insist.
6. Call the skill with the Skill tool and pass their request through in their own words. From here the CE skill runs the session. Do not add steps, questions or formats of your own on top of it.
7. When the CE skill finishes, name the next stage in one line: ideas go to ce-brainstorm, requirements go to ce-plan, a finished plan goes to `compound-engineering:ce-work` to build it.

## OUTPUT

Whatever the called skill produces, in the place it puts it. This skill adds two lines only: one before the call saying which skill it picked and why, and one after naming the next stage.

## RULES

- Never copy, rename or rewrite a CE skill. They update with their plugin; this skill only points at them.
- One question at most before routing. If the stage is clear, route without asking.
- This skill writes no files of its own. The CE skills write inside the project's repository, never inside life-os.
- Software only. Anything without code goes to `project-planner`.

## RETRO

