# Where captured pieces go: chat-context-manager

The routing rules both modes follow. Read before every run. Moved here from SKILL.md (where it was titled What this produces) on 2026-11-23 to keep SKILL.md near 1,500 words; text unchanged.

The goal is not a pile of new markdown files. It is to pull the pieces that were learned, decided, created, or changed and fold them into their existing homes:

- Durable facts and decisions go into the matching pillar memory file (`X.0-memory.md`), under the right sub-pillar heading, as short bullets with a pointer to any detail file.
- **A new memory file gets its index line in the same action.** Any memory store with an index (`MEMORY.md`, a pillar `X.0-index.md`) only surfaces what its index names. A file written without its index line is invisible to the next session, which is how a store drifts dozens of files behind. Writing the file and registering it are one step, never two.
- A piece worth keeping in full (a spec, a runbook, a schema) goes into the matching sub-pillar folder as one file, and gets one row in that pillar's `X.0-index.md`.
- Pillar memory lines stay one line plus a pointer. Run logs, round-by-round decisions and commit lists go in the sub-pillar file or skill CHANGELOG they describe, because `4.0-memory.md` loads into every session (2026-11-26).
- Claude outputs (renders, screenshots, PDFs, mockups) go to the sub-pillar they serve, in a folder named for their contents that builds up there as the work grows, or the asset folder that already holds that kind of file (site renders in `4.4_marketing/3.0_milo-site-context/3.0_screenshots`, font tests in `4.4_marketing/6.0_branding/brand-assets/6.0_font-tests`). Never at the workspace root or at a pillar root.
- Context or working markdown the chat already produced gets a decision: move it into the right sub-pillar folder, or delete it. Do not leave loose files behind.

Write a standalone capture or transcript file only if there is no better home and the user asks for one, or the capture is uncertain, since the archive is insurance against a bad extraction, not a record of everything.
